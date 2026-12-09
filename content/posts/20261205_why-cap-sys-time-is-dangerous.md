---
title: "Why CAP_SYS_TIME Is a Dangerous Capability"
date: 2026-12-09
draft: true
description: "CAP_SYS_TIME looks like the most harmless Linux capability: it only sets the clock. But the wall clock is not namespaced, so a container holding it changes the time for the whole host, and time underpins TLS, tokens, Kerberos, TOTP, logs, cron, leases and databases. What the capability allows, what breaks when the clock moves, a real 2026 CVE, and how to keep it out of your cluster."
summary: "Setting the clock sounds harmless. It isn't: the real-time clock is one of the few things in Linux that no namespace isolates, and almost every security mechanism you rely on quietly assumes the clock is honest. Here is why CAP_SYS_TIME belongs on the same list as SYS_ADMIN and NET_ADMIN."
tags: ["linux", "containers", "kubernetes", "security", "capabilities", "time"]
categories: ["Programming"]
---

When people review container capabilities, `CAP_SYS_ADMIN` gets the attention. It's the "almost root" grab-bag, everyone knows it's dangerous, and every hardening guide tells you to drop it. `CAP_SYS_TIME` usually gets waved through. It sounds boring: it lets a process set the clock. What's the worst that can happen, the logs show the wrong time?

Quite a lot, it turns out. Two facts make it dangerous:

1. **The wall clock is a single, host-wide resource.** No namespace isolates it. A container that changes the time changes it for the host and every other container on it.
2. **Time is a security primitive.** Certificate validity, token expiry, Kerberos tickets, one-time passwords, replay protection, log integrity, scheduled jobs, leases and conflict resolution in databases all assume the clock is honest.

Put those together and a single container with `CAP_SYS_TIME` can break, or bend, security for everything on the node.

This post builds on [process isolation in Linux]({{< relref "20261123_process-isolation-in-linux-and-containers.md" >}}), which covers capabilities and namespaces in general.

## What CAP_SYS_TIME allows

Per the capabilities man page, `CAP_SYS_TIME` lets a process set the system clock and the real-time (hardware) clock.[^1] In practice it gates these system calls and interfaces:

| Interface | What it does |
|---|---|
| `settimeofday(2)`, `stime(2)` | Jump the system clock to an arbitrary time |
| `clock_settime(2)` on `CLOCK_REALTIME` | Same, with nanosecond precision[^2] |
| `adjtimex(2)`, `clock_adjtime(2)` | Slew the clock gradually, change its frequency, set NTP status flags, schedule a leap second[^3] |
| `ioctl(RTC_SET_TIME)` on `/dev/rtc` | Write the hardware clock, so the change survives a reboot (if the device is visible) |
| `/proc/<pid>/timens_offsets` | Set monotonic/boot-time offsets for a time namespace (needs the capability in the owning user namespace)[^4] |

Reading the time needs no privilege at all. Only changing it does, which is exactly why it's a capability: the kernel's designers considered the clock important enough to protect.

Notice `adjtimex`. Jumping the clock by a year is loud: things break immediately and someone notices. Slewing it by a few hundred milliseconds per second for an hour, or nudging the frequency, is quiet. The clock drifts minutes away from reality while every individual reading still looks plausible.

## The clock is not namespaced

Most capabilities become much less scary inside a container because they apply only to resources the container's namespaces own. `CAP_NET_ADMIN` in a container lets you mess with the container's own network namespace: its interfaces, its routes, its firewall rules. The host's network is untouched.

There's no equivalent for wall-clock time. Linux 5.6 added **time namespaces**, but they only virtualize `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`. The man page is explicit that `CLOCK_REALTIME` is not virtualized, because doing so would add too much complexity and overhead to the kernel.[^4] When kernel developers were asked about adding it later, timekeeping maintainer Thomas Gleixner's answer began with "Not really."[^5]

So the picture looks like this:

```text
            Container A             Container B           Host
          ┌─────────────┐        ┌─────────────┐     ┌──────────────┐
 netns    │ own routes  │        │ own routes  │     │ own routes   │   isolated
 pidns    │ own PIDs    │        │ own PIDs    │     │ own PIDs     │   isolated
 timens   │ own uptime  │        │ own uptime  │     │ own uptime   │   isolated
          └──────┬──────┘        └──────┬──────┘     └──────┬───────┘
                 │                      │                   │
                 └──────────────────────┼───────────────────┘
                                        ▼
                          CLOCK_REALTIME (one per kernel)      ← shared
```

Docker knows this. Its default capability set leaves out `SYS_TIME`, and its default seccomp profile blocks `settimeofday`, `stime` and `clock_settime`, only allowing them when you explicitly add the capability.[^6][^17] (`adjtimex` and `clock_adjtime` are allowed for everyone, because they are also used read-only; the kernel's own capability check is what stops an unprivileged caller from changing the clock with them.[^7]) Jessie Frazelle listed time as one of the two things the kernel doesn't namespace, back in 2017.[^8] Nothing about that has changed.

**Adding `CAP_SYS_TIME` to a container is equivalent to giving it control of the host's clock.**

## What breaks when the clock moves

Here's what depends on that one shared clock. Each item is an outage if the clock jumps by accident, and an opportunity if an attacker moves it on purpose.

### TLS and X.509 certificates

Every certificate has a `notBefore` and `notAfter` field, and every TLS client checks the current time against them. Move the clock:

- **Forward**, past `notAfter`: every certificate on the node looks expired. Outbound HTTPS calls fail, the kubelet can't talk to the API server, sidecars reject their peers. With short-lived certificates (cert-manager, service mesh mTLS with 24-hour certs), you don't need to jump far.
- **Backward**, before `notBefore`: freshly issued certificates aren't valid yet. A rotation that just happened looks like it failed.
- **Backward**, before an old certificate's `notAfter`: a certificate that expired, perhaps one whose key leaked, is accepted again. OCSP responses and CRLs have validity windows too, so revocation data looks fresh when it isn't.

The [cert-manager post]({{< relref "20261120_intro-to-cert-manager-on-kubernetes.md" >}}) recommends short-lived certificates for good reasons. Their security depends entirely on the clock.

### Tokens: JWTs, OIDC, SAML

JWTs carry `exp`, `nbf` and `iat` claims. A service that validates tokens locally (an ingress doing OIDC, an API gateway, a sidecar checking Kubernetes bound service account tokens) compares them against its own clock. Rewind that clock and a stolen token that expired an hour ago works again on that node. Kubernetes moved to short-lived, audience-bound tokens precisely to limit the damage of a leaked token (see [authentication in Kubernetes]({{< relref "20261121_authentication-in-kubernetes.md" >}})); a rewound clock quietly undoes that.

### Kerberos and Active Directory

Kerberos uses timestamps to prevent replay attacks and, by default, rejects any peer whose clock is more than **five minutes** off.[^9] MIT's documentation says this exists precisely so that intruders can't turn their clock back to keep using expired tickets.[^10] Move a domain-joined host's clock by six minutes and it can no longer authenticate: a trivial denial of service. If you've [joined Linux or GCP VMs to AD]({{< relref "20261122_ad-join-gcp-vms-to-on-prem-domain-controllers.md" >}}), you've probably met this error by accident already.

### One-time passwords

TOTP codes are computed from the current time divided into 30-second steps.[^11] A verifier with a shifted clock accepts the wrong codes: rewind it, and codes an attacker phished or shoulder-surfed earlier become valid again.

### Logs, audit trails and forensics

Every log line, audit record and file `mtime` is stamped with the wall clock. An attacker with `CAP_SYS_TIME` can:

1. Set the clock back to last Tuesday.
2. Do whatever they came to do.
3. Set the clock forward again.

The host's own logs now place their activity in a window nobody will look at, and correlation with other systems in your SIEM falls apart. Worse, retention policies are time-based too: jump the clock a year forward and `logrotate`'s `maxage`, journald's `MaxRetentionSec` or your log shipper's cleanup will happily delete logs that are "too old." Evidence destruction without ever touching a log file.

### Scheduled jobs

cron and systemd timers fire when the wall clock passes a scheduled time. Jump forward and jobs fire early, or all at once; jump backward and they run twice, or not at all until the clock catches up. Backups get skipped, certificate renewals get triggered or postponed, and batch jobs that assume "once a day" run five times.

### Distributed systems and databases

Many systems compare wall-clock timestamps from different machines:

- **Last-write-wins** stores (Cassandra and others) resolve conflicting writes by timestamp. A node whose clock is ahead wins every conflict; one whose clock is behind silently loses writes.
- **Leases and leader election** assume clocks advance at roughly the same rate everywhere. The Fission advisory below calls out Kubernetes lease renewal as one of the things a shifted node clock corrupts.[^12]
- **Metrics and time series** get points in the wrong place, and alerting rules that look at "the last 5 minutes" see nothing or everything.
- **DNSSEC** signatures have inception and expiration times; a validating resolver with a wrong clock rejects valid zones.

### Leap seconds and frequency

`adjtimex` can also schedule a leap second insertion and change the clock's tick frequency.[^3] The leap second in June 2012 famously sent Java processes, MySQL and other software into CPU-burning loops on Linux hosts around the world. The kernel bug behind that was fixed long ago, but software that mishandles a repeated second still exists, and `CAP_SYS_TIME` lets anyone trigger one whenever they like.

### What isn't affected

Well-written code measures durations and timeouts with `CLOCK_MONOTONIC`, which `settimeofday` doesn't change. That's why a clock jump doesn't usually break a `sleep(5)`. But expiry checks against absolute timestamps (a certificate's `notAfter`, a token's `exp`, a ticket's end time) *have* to use the wall clock, because those timestamps were written by another machine. There's no monotonic workaround for them.

## A real example: CVE-2026-50570 in Fission

This isn't theoretical. In June 2026, an advisory was published for **Fission**, the serverless framework for Kubernetes.[^12] Fission 1.24.0 had added validation of tenant-supplied pod specs, and part of that validation rejected dangerous capabilities. It used a **denylist** of six: `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE`, `SYS_MODULE`, `DAC_READ_SEARCH`, `DAC_OVERRIDE`.

`SYS_TIME` wasn't on it (nor were `SYS_RAWIO`, `BPF`, `SYS_RESOURCE` and `MAC_ADMIN`). A tenant who could create a Function or Environment could ask for `SYS_TIME`, pass validation, and rewrite the node's wall clock, affecting TLS validity, lease renewal, token expiry and scheduling for every other tenant's workload on that node. It was rated High (CVSS 8.5) and fixed in 1.25.0. The advisory's own conclusion is the important part: denylists can't work for capabilities, and the right model is an allowlist with all defaults dropped.[^12]

## Why people add it anyway

Almost always for the same reason: **running an NTP daemon in a container.** Red Hat's own container security guide used `--cap-add SYS_TIME` for an `ntpd` container as its example of adding a capability.[^13] chrony packaged as a container needs it, and bug reports about chrony not starting in Podman or Docker usually end with "add SYS_TIME" or "disable seccomp."[^7]

Other reasons you'll see:

- An embedded or kiosk app with a "set date and time" screen, containerized as-is.
- An application that checks for the capability (or calls `adjtimex`) to find out whether the clock is synchronized, and refuses to start without it.
- Testing time-dependent code by actually changing the clock.
- A Helm chart that adds it "just in case."

None of these needs the container to own the host clock.

## Keeping it out

### Sync time on the host, not in a container

Time synchronization is a host responsibility. Run chrony or systemd-timesyncd on the node itself, pointed at your cloud provider's time service or your internal NTP/PTP servers. If you really must run time sync as a Kubernetes workload (some appliance-style distributions do), treat it like the CNI or CSI drivers: a DaemonSet in a dedicated, locked-down namespace, owned by the platform team, and the only workload allowed the capability.

### Allowlist capabilities, never denylist

The Fission bug is the textbook case. Start from nothing and add only what's needed:

```yaml
securityContext:
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]   # only if you genuinely need it
```

Then enforce it cluster-wide. The Pod Security Standards' **Baseline** level already does the right thing: adding capabilities beyond the runtime's default list is disallowed, and `SYS_TIME` isn't on that list.[^14] **Restricted** goes further and requires dropping `ALL`. Turning it on is a namespace label:

```bash
kubectl label namespace team-a \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted
```

If you need exceptions, use a policy engine with an explicit allowlist rather than a hand-written list of bad capabilities. The [Kyverno post]({{< relref "20261120_kyverno-policy-as-code-for-kubernetes.md" >}}) and [preventing privilege escalation]({{< relref "20261116_preventing-privilege-escalation-in-kubernetes.md" >}}) cover how.

### Keep seccomp on

Docker's and containerd's default seccomp profiles block `settimeofday`, `stime` and `clock_settime` unless `CAP_SYS_TIME` is present.[^6][^17] That's a second layer if someone adds the capability by mistake. Remember that Kubernetes runs pods `Unconfined` unless you set `seccompProfile.type: RuntimeDefault` or enable `--seccomp-default` on the kubelet.

### Use user namespaces

Setting the real-time clock is checked against the **initial** user namespace. A process that is root with `CAP_SYS_TIME` inside its own user namespace still can't change the host clock: it gets `EPERM`.[^18] (This confused LXC users for years: unprivileged containers reported `CAP_SYS_TIME` in their capability set but couldn't actually use it.[^15]) With Kubernetes user namespaces, GA since v1.36, set `hostUsers: false` and an accidentally added `SYS_TIME` becomes harmless for the wall clock.[^16]

### Fake time instead of changing it

To test time-dependent code, don't touch the real clock:

- Inject a clock interface in your code and pass a fake in tests.
- Use `libfaketime` (`LD_PRELOAD`) to lie to a single process about the time.
- Use a time namespace to shift the monotonic and boot-time clocks for a process tree.

### Detect clock changes

Assume someone will get it wrong eventually, and watch for it:

- **auditd**: the CIS benchmarks include a rule for exactly this.

  ```bash
  # /etc/audit/rules.d/time-change.rules
  -a always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime,clock_adjtime -k time-change
  -a always,exit -F arch=b32 -S adjtimex,settimeofday,clock_settime,clock_adjtime,stime -k time-change
  -w /etc/localtime -p wa -k time-change
  ```

  Then `ausearch -k time-change` shows who changed the clock and from which process; on a container host you map the PID back to its container. (`clock_adjtime` isn't in every CIS version of the rule, but it can change the clock just like `adjtimex`, so it belongs in the list.) Note that `adjtimex` is also called read-only by time daemons and monitoring, so expect noise from those.
- **Runtime security** tools like Falco or Tetragon can alert on those syscalls from any process that isn't your time daemon.
- **Clock offset monitoring**: node_exporter's `timex` collector exposes `node_timex_offset_seconds` and `node_timex_sync_status`. Alert when the offset exceeds a few hundred milliseconds or sync is lost. chrony also logs large step corrections when it pulls a tampered clock back.
- **Admission audit**: periodically list every pod with an added `SYS_TIME`:

  ```bash
  kubectl get pods -A -o json | jq -r '
    .items[] | . as $p
    | (.spec.containers + (.spec.initContainers // []))[]
    | select(.securityContext.capabilities.add // [] | map(ltrimstr("CAP_")) | index("SYS_TIME"))
    | "\($p.metadata.namespace)/\($p.metadata.name) \(.name)"'
  ```

## Hands-on lab

> **Do this in a throwaway VM.** Step 2 changes the host's real clock. Don't run it on your laptop, and definitely not on a domain-joined machine or a cluster node.

You need Docker and util-linux. Stop time sync first so it doesn't immediately correct your changes:

```bash
sudo systemctl stop chronyd 2>/dev/null; sudo systemctl stop systemd-timesyncd 2>/dev/null
date
```

### 1. The default container can't set the clock

```bash
docker run --rm alpine date -s "2030-01-01 00:00:00"
# date: can't set date: Operation not permitted

docker run --rm alpine grep CapEff /proc/self/status
# CapEff: 00000000a80425fb
capsh --decode=00000000a80425fb | tr ',' '\n' | grep -i time
# (nothing: sys_time isn't in the default set)
```

### 2. Add SYS_TIME and change the host's clock

```bash
docker run --rm --cap-add SYS_TIME alpine date -s "2030-01-01 00:00:00"
# Tue Jan  1 00:00:00 UTC 2030

date                    # on the host: it's 2030 here too
curl -sSI https://kubernetes.io | head -1
# curl: (60) SSL certificate problem: certificate has expired
```

One flag on one container, and TLS is broken for the entire host. Notice that seccomp didn't need to be disabled: the default profile allows the clock syscalls as soon as the capability is present.

Put it back:

```bash
sudo systemctl start chronyd 2>/dev/null || sudo systemctl start systemd-timesyncd
sudo chronyc makestep 2>/dev/null     # step immediately instead of slewing
date
```

### 3. Root in a user namespace can't do it

As a normal user:

```bash
unshare --user --map-root-user bash -c 'id; grep CapEff /proc/self/status; date -s "2030-01-01"'
# uid=0(root) gid=0(root) ...
# CapEff: 000001ffffffffff          ← "has" every capability, including SYS_TIME
# date: cannot set date: Operation not permitted
```

The capability exists in the namespace but doesn't reach the host clock. This is what `hostUsers: false` gives you in Kubernetes.

### 4. Time namespaces shift uptime, not the date

```bash
sudo unshare --time --fork --boottime 31536000 --monotonic 31536000 bash -c 'uptime -p; date'
# up 1 year, ...                 ← boot-time clock shifted by a year
# (today's real date)            ← wall clock untouched
```

### 5. Catch it with auditd

```bash
sudo auditctl -a always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime,clock_adjtime -k time-change
docker run --rm --cap-add SYS_TIME alpine date -s "$(date -u +'%Y-%m-%d %H:%M:%S')"
sudo ausearch -k time-change -i | tail -20
# ... syscall=clock_settime ... comm=date exe=/bin/busybox ...
sudo auditctl -d always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime,clock_adjtime -k time-change
```

The record includes the PID, which you can map back to the container (`/proc/<pid>/cgroup`) while it's running.

## Cheat sheet

```text
CAP_SYS_TIME   settimeofday · stime · clock_settime(REALTIME) · adjtimex · clock_adjtime
               RTC_SET_TIME on /dev/rtc · timens offsets
Problem        CLOCK_REALTIME is NOT namespaced → container changes the HOST clock
               time namespaces only cover MONOTONIC + BOOTTIME
Breaks         TLS notBefore/notAfter · OCSP/CRL freshness · JWT exp/nbf · Kerberos (5 min skew)
               TOTP · log timestamps + age-based retention · cron/timers · leases
               last-write-wins DBs · DNSSEC · leap second handling (adjtimex)
Not affected   timeouts using CLOCK_MONOTONIC
Real CVE       CVE-2026-50570 Fission: denylist forgot SYS_TIME → tenant rewrote node clock
Why added      NTP/chrony in a container (almost always)
Defend         time sync on the host · capabilities drop ALL (allowlist!) · PSS baseline/restricted
               seccomp RuntimeDefault · hostUsers: false · libfaketime/clock injection for tests
Detect         auditd -S adjtimex,settimeofday,clock_settime,clock_adjtime -k time-change
               node_timex_offset_seconds · Falco/Tetragon · audit pods with capabilities.add SYS_TIME
```

## References

[^1]: [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html), Linux manual page.
[^2]: [clock_getres(2), clock_settime(2)](https://man7.org/linux/man-pages/man2/clock_getres.2.html), Linux manual page.
[^3]: [adjtimex(2)](https://man7.org/linux/man-pages/man2/adjtimex.2.html), Linux manual page.
[^4]: [time_namespaces(7)](https://man7.org/linux/man-pages/man7/time_namespaces.7.html), Linux manual page.
[^5]: [Re: Question regarding CLOCK_REALTIME support plans in Linux time namespaces](https://lore.kernel.org/lkml/871rhfoo7z.fsf@nanos.tec.linutronix.de/), Thomas Gleixner, LKML, October 2020.
[^6]: [Seccomp security profiles for Docker](https://docs.docker.com/engine/security/seccomp/), Docker documentation.
[^7]: [Bug 1778133: Chrony in container started to fail with Operation not permitted even with SYS_TIME capability](https://bugzilla.redhat.com/show_bug.cgi?id=1778133), Red Hat Bugzilla.
[^8]: [Two Objects not Namespaced by the Linux Kernel](https://blog.jessfraz.com/post/two-objects-not-namespaced-linux-kernel/), Jessie Frazelle.
[^9]: [Maximum tolerance for computer clock synchronization](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/maximum-tolerance-for-computer-clock-synchronization), Microsoft Learn.
[^10]: [Clock Skew](https://web.mit.edu/kerberos/krb5-1.5/krb5-1.5.4/doc/krb5-admin/Clock-Skew.html), MIT Kerberos V5 System Administrator's Guide.
[^11]: [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238), IETF.
[^12]: [GHSA-qf5v-m7p4-95rp / CVE-2026-50570: Incomplete capability denylist in Fission Environment/Function PodSpec validation allows tenant-added CAP_SYS_TIME](https://github.com/fission/fission/security/advisories/GHSA-qf5v-m7p4-95rp), Fission security advisory on GitHub. See also the [NVD entry](https://nvd.nist.gov/vuln/detail/CVE-2026-50570).
[^13]: [Linux Capabilities and Seccomp](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_atomic_host/7/html/container_security_guide/linux_capabilities_and_seccomp), Red Hat Enterprise Linux Atomic Host 7 Container Security Guide.
[^14]: [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/), Kubernetes documentation.
[^15]: [Unprivileged container and capabilities](https://discuss.linuxcontainers.org/t/unprivileged-container-and-capabilities/3533), Linux Containers forum.
[^16]: [User Namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/), Kubernetes documentation.
[^17]: [Default seccomp profile (default.json)](https://github.com/moby/profiles/blob/main/seccomp/default.json), moby/profiles on GitHub; containerd's equivalent is [contrib/seccomp/seccomp_default.go](https://github.com/containerd/containerd/blob/main/contrib/seccomp/seccomp_default.go).
[^18]: [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html), Linux manual page.
