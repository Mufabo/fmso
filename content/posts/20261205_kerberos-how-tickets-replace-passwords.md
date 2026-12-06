---
title: "Kerberos: How Tickets Replace Passwords"
date: 2026-12-06
draft: true
description: "A practical guide to Kerberos v5: realms, principals and the KDC, the AS, TGS and AP exchanges and what each message encrypts with which key, pre-authentication, encryption types and the 2026 end of RC4 in Active Directory, SPNs and DNS, GSSAPI and SPNEGO, cross-realm trust, delegation, the classic attacks (Kerberoasting, AS-REP roasting, golden and silver tickets) and how to defend against them, plus a hands-on lab with an MIT KDC in a container."
summary: "Kerberos lets you prove who you are to dozens of services without ever sending your password over the network. It does it with three short exchanges, a trusted third party and a clock. Here is how the protocol actually works, why it breaks in the ways it does, and how attackers abuse it."
tags: ["kerberos", "authentication", "security", "active directory", "linux", "gssapi", "networking"]
categories: ["Programming"]
---

If you log in to a Windows domain, mount an NFSv4 share with `sec=krb5`, SSH into a server without typing a password, or open an intranet site that just knows who you are, you are probably using Kerberos. It's one of the oldest authentication protocols still in everyday use, and one of the least understood. Most people meet it through its error messages: *Clock skew too great*, *Server not found in Kerberos database*, *Pre-authentication failed*.

Those errors make a lot more sense once you know what's happening on the wire. This post covers:

1. **The problem Kerberos solves** and where it came from
2. **Vocabulary**: realms, principals, the KDC, tickets, authenticators, keytabs
3. **The three exchanges**, message by message, and which key protects what
4. **Pre-authentication, encryption types and time**
5. **SPNs, DNS and GSSAPI**: how applications actually use Kerberos
6. **Cross-realm trust and delegation**
7. **Active Directory specifics**, including the 2026 RC4 removal
8. **Attacks and defenses**
9. **A hands-on lab** with an MIT KDC in a container

It connects to a few earlier posts: [joining GCP VMs to Active Directory]({{< relref "20261122_ad-join-gcp-vms-to-on-prem-domain-controllers.md" >}}) is Kerberos in practice, and [why CAP_SYS_TIME is dangerous]({{< relref "20261205_why-cap-sys-time-is-dangerous.md" >}}) explains why Kerberos cares so much about your clock.

## The problem

Picture a campus network in the mid-1980s: hundreds of workstations, a handful of file, mail and print servers, and a network anyone can sniff. Users need to prove who they are to every server. The obvious options are all bad:

- **Send the password to each server.** Anyone on the wire collects it. Every server has to store something password-equivalent for every user.
- **Trust the client's word** (the `rsh` model: "I'm alice, from a trusted host"). Anyone who controls a workstation is anyone they like.
- **Public-key cryptography.** Too slow on 1980s hardware, and there was no PKI.

MIT's Project Athena built Kerberos to fix this, based on the Needham–Schroeder symmetric-key protocol from 1978.[^1] MIT's own explanation, written as a play in which two engineers design the protocol by finding holes in each other's ideas, is still the best introduction to *why* every piece exists.[^2] Version 4 was MIT-internal; version 5 was standardized as RFC 1510 in 1993 and revised as **RFC 4120** in 2005, which is the spec everyone implements today.[^3]

The design goals translate to a few properties you can keep in your head:

- **The password never crosses the network**, not even encrypted. It's only used locally to derive a key.
- **You type it once** per session. After that, tickets do the work (single sign-on).
- **Services don't talk to the authentication server** to verify a user. They can check a ticket on their own.
- **Both sides can authenticate each other.** The client can verify it's talking to the real service.
- **Everything is based on shared secret keys** and a trusted third party, not certificates.

## Vocabulary

| Term | Meaning |
|---|---|
| **Realm** | An administrative domain, written in uppercase by convention: `EXAMPLE.COM`. In Active Directory, the realm is the domain name in uppercase. |
| **Principal** | A named identity in a realm. Users: `alice@EXAMPLE.COM`. Services: `HTTP/web.example.com@EXAMPLE.COM`, `host/server1.example.com@EXAMPLE.COM`, `nfs/files.example.com@EXAMPLE.COM`. |
| **KDC** | Key Distribution Center. Holds a database with the long-term key of every principal. Logically two services: the **Authentication Service (AS)** and the **Ticket-Granting Service (TGS)**. In AD, every domain controller is a KDC. |
| **Long-term key** | A secret key per principal. For users, derived from the password. For services, usually random and stored in a keytab. |
| **Session key** | A short-lived key the KDC generates and hands to two parties so they can talk to each other. |
| **Ticket** | A blob encrypted with a *service's* long-term key. Says "this session key belongs to this client, valid from X to Y". The client carries it but can't read or modify it. |
| **TGT** | Ticket-Granting Ticket. A ticket for the special service `krbtgt/EXAMPLE.COM@EXAMPLE.COM`, i.e. for the TGS itself. |
| **Authenticator** | A small structure (client name, timestamp, optional sub-key and sequence number) encrypted with the session key. Proves the client holds the session key *right now*. |
| **Keytab** | A file holding one or more long-term keys, used by services (and scripts) to authenticate without a password. **A keytab is a password.** Protect it like one. |
| **Credential cache** | Where a client keeps its tickets and session keys: `FILE:/tmp/krb5cc_1000`, `KEYRING:persistent:1000`, `KCM:` (sssd-kcm), or LSA memory on Windows. |

The KDC listens on port **88** (UDP and TCP). Password changes use **464** (kpasswd), and MIT's admin protocol uses **749**.

## The three exchanges

Kerberos authentication is three request/reply pairs. The trick to understanding it is to keep track of **which key encrypts what**, because that determines who can read it.

```text
   Client (alice)                    KDC                          Service (HTTP/web)
        │                     ┌──────────────┐                           │
        │ ① AS-REQ ──────────▶│  AS          │                           │
        │ ◀────────── AS-REP  │              │                           │
        │   (TGT + session    │              │                           │
        │    key K_tgs)       │              │                           │
        │                     │              │                           │
        │ ② TGS-REQ ─────────▶│  TGS         │                           │
        │ ◀───────── TGS-REP  │              │                           │
        │   (service ticket + └──────────────┘                           │
        │    session key K_svc)                                          │
        │                                                                │
        │ ③ AP-REQ (service ticket + authenticator) ────────────────────▶│
        │ ◀──────────────────────────────────────── AP-REP (optional)    │
```

### ① AS exchange: getting a TGT

Alice runs `kinit` (or logs in to her workstation). The client sends an **AS-REQ** to the KDC: "I am `alice@EXAMPLE.COM`, I'd like a ticket for `krbtgt/EXAMPLE.COM`, and I support these encryption types."

The KDC looks up Alice and the `krbtgt` principal, generates a fresh session key **K_tgs**, and replies with an **AS-REP** containing two parts:

| Part | Encrypted with | Contains |
|---|---|---|
| The **TGT** | `krbtgt`'s long-term key | Alice's name, K_tgs, start/end times, flags, authorization data |
| The **encrypted part** | **Alice's long-term key** | K_tgs, the same times, the KDC's nonce |

Alice's client derives her long-term key from the password she typed and decrypts the second part. If the password is wrong, decryption fails. That's the whole password check: it happens on the client, and the password itself never leaves the machine.

Alice now has K_tgs and a TGT she can't read (it's encrypted with a key only the KDC knows). She can throw her password-derived key away.

### ② TGS exchange: getting a service ticket

Alice wants to use `HTTP/web.example.com`. Her client sends a **TGS-REQ** containing:

- the TGT (opaque to her, passed back to the KDC),
- an **authenticator** encrypted with K_tgs,
- the name of the service she wants.

The TGS decrypts the TGT with the `krbtgt` key, pulls out K_tgs, uses it to decrypt the authenticator, checks that the names match and the timestamp is fresh, and issues a service ticket in a **TGS-REP**:

| Part | Encrypted with | Contains |
|---|---|---|
| The **service ticket** | the service's long-term key | Alice's name, a new session key K_svc, times, flags, authorization data |
| The **encrypted part** | K_tgs | K_svc, times, nonce |

Notice that the TGS is **stateless**: it doesn't remember issuing the TGT. Everything it needs is inside the TGT, protected by the `krbtgt` key. This is why the `krbtgt` key is the crown jewels of any realm (more on that under golden tickets).

### ③ AP exchange: talking to the service

Alice's client sends an **AP-REQ** to the web server: the service ticket plus a new authenticator encrypted with K_svc.

The service decrypts the ticket with its own long-term key (from its keytab), extracts K_svc and Alice's name, decrypts the authenticator, and checks:

- the name in the authenticator matches the name in the ticket,
- the timestamp is within the allowed clock skew (5 minutes by default),
- it hasn't seen this exact authenticator before (the **replay cache**),
- the ticket is within its validity period.

If everything checks out, the service knows it's talking to Alice. It never contacted the KDC.

If the client asked for **mutual authentication**, the service replies with an **AP-REP**: the authenticator's timestamp, encrypted with K_svc. Only the real service could have decrypted the ticket to get K_svc, so the client now knows the service is genuine.

After that, both sides share K_svc (or a sub-key negotiated in the authenticator) and can use it to sign or encrypt the rest of the conversation. Whether they do is up to the application protocol.

### Why it holds together

It's worth stating the logic, because every attack below breaks one link of it:

- Only the KDC and Alice know Alice's key → only Alice can read the AS-REP → only Alice gets K_tgs.
- Only the KDC knows the `krbtgt` key → nobody can forge or modify a TGT.
- Only the KDC and the service know the service's key → nobody else can forge a service ticket, and only the service can read it.
- A stolen ticket on its own is useless without the session key, because you can't build a valid authenticator.
- A captured authenticator can't be replayed, because it's timestamped and the service keeps a replay cache.

## Pre-authentication

In the AS exchange as described, *anyone* can send an AS-REQ for `alice` and get back a blob encrypted with Alice's key, then try to brute-force her password offline. To stop that, Kerberos 5 added **pre-authentication**. The most common type, `PA-ENC-TIMESTAMP`, has the client encrypt the current time with its long-term key and include it in the AS-REQ. The KDC only replies if it can decrypt it and the time is fresh.[^3]

In practice the client sends the first AS-REQ without it, the KDC answers with the error `KDC_ERR_PREAUTH_REQUIRED` (listing the supported methods and the salt to use), and the client retries. That's why you see two AS-REQs in every packet capture and a "pre-authentication required" line in every trace. It's normal.

Active Directory requires pre-authentication for every account by default. MIT only requires it for principals with the `+requires_preauth` flag, so set it, or set `default_principal_flags = +preauth` in `kdc.conf`.

Other pre-authentication types replace the password altogether: **PKINIT** uses certificates and smart cards, and **FAST** (Flexible Authentication Secure Tunneling, RFC 6113) wraps the AS exchange in a tunnel protected by another key, typically the machine's TGT, so password-based exchanges can't be attacked offline at all.[^4] AD calls FAST "Kerberos armoring".

## Encryption types

Every key has an **encryption type** (enctype). Clients, services and the KDC negotiate which to use, and a principal can hold keys for several enctypes at once.

| Number | Name | Status |
|---|---|---|
| 1, 3 | `des-cbc-crc`, `des-cbc-md5` | Broken. Removed from MIT since 1.18. |
| 16 | `des3-cbc-sha1` | Deprecated by RFC 8429.[^5] |
| 17 | `aes128-cts-hmac-sha1-96` | Fine. |
| 18 | `aes256-cts-hmac-sha1-96` | Fine. The de facto default today.[^6] |
| 19 | `aes128-cts-hmac-sha256-128` | Newer AES suite from RFC 8009.[^7] |
| 20 | `aes256-cts-hmac-sha384-192` | Newer AES suite from RFC 8009. |
| 23 | `rc4-hmac` (`arcfour-hmac`) | Deprecated by RFC 8429. Being removed from Active Directory in 2026. |

How a password becomes a key matters as much as the cipher:

- **AES** enctypes use PBKDF2 with a **salt** (by default, the realm plus the principal name) and thousands of iterations. Two users with the same password get different keys, and brute force is slower.
- **RC4** uses the **NT hash**: an unsalted MD4 of the password, the same value Windows stores for NTLM. It's fast to compute, identical across every system where the user has the same password, and doubles as a usable credential on its own ("overpass-the-hash": a stolen NT hash is enough to request a TGT).

That second point is why RC4 has been the attacker's best friend in AD for twenty years.

### The end of RC4 in Active Directory

RC4 lingered in AD because of old systems that didn't support AES and because accounts without an explicit `msDS-SupportedEncryptionTypes` value were treated as RC4-capable. Microsoft finally removed it in three phases in 2026, tied to CVE-2026-20833:[^8][^9]

| Phase | Update | What changed |
|---|---|---|
| Audit | January 2026 | New KDCSVC events on domain controllers flag RC4 use. No behavior change. A new `RC4DefaultDisablementPhase` registry value lets you opt in early. |
| Enforcement by default | April 2026 | The assumed default enctype for accounts without explicit configuration becomes AES only (`0x18`). The registry value can still roll back temporarily. |
| Full enforcement | July 2026 | The rollback is gone. RC4 tickets are issued only to accounts that are explicitly configured for RC4. |

If something broke in your domain this year with an "unsupported etype" error, this is why. The fix is to find what's still asking for RC4 (Security events 4768 and 4769 show the ticket enctype, and the new KDCSVC events point at the account), give those service accounts AES keys by resetting their passwords, and set `msDS-SupportedEncryptionTypes` explicitly. Don't re-enable RC4 as a workaround unless you also have a plan and a date to remove it again.

MIT Kerberos is on the same path from the other side: recent releases warn when initial credentials use `des3-cbc-sha1` or `arcfour-hmac`, and the release notes say both will be disabled by default and eventually removed.[^6]

To see which enctypes your tickets use on Linux:

```bash
klist -e
# Valid starting     Expires            Service principal
# 12/05/26 09:12:01  12/05/26 19:12:01  krbtgt/EXAMPLE.COM@EXAMPLE.COM
#         Etype (skey, tkt): aes256-cts-hmac-sha1-96, aes256-cts-hmac-sha1-96
```

## Time

Kerberos replaces "has this message been seen before?" with "is this message recent?", which only works if everyone agrees on what time it is. By default, MIT and Windows reject anything more than **five minutes** off.[^10] Tickets also carry absolute start and end times.

Practical consequences:

- **Every client, service and KDC must sync time.** In AD, members sync from domain controllers and the PDC emulator syncs from an external source.
- A VM restored from a snapshot, or a host whose time sync broke, fails with `KRB_AP_ERR_SKEW` / *Clock skew too great*.
- A process that can change the clock can break Kerberos for the whole host, or keep expired tickets alive. That's one of the reasons [CAP_SYS_TIME is dangerous]({{< relref "20261205_why-cap-sys-time-is-dangerous.md" >}}) in containers.

Ticket lifetimes are policy. MIT defaults to a 1-day ticket lifetime; AD defaults to 10 hours for user tickets and 7 days for renewal. A **renewable** ticket can be extended (`kinit -R`) up to its renewal limit without the password, which is how long-running jobs keep working.

## SPNs, DNS and the "Server not found" error

When a client wants a ticket for a service, it has to know the service's principal name. For host-based services, the convention is `service/fully.qualified.hostname@REALM`, called a **Service Principal Name** (SPN):

| Application | SPN |
|---|---|
| SSH, login, generic host services | `host/server1.example.com` |
| HTTP (SPNEGO) | `HTTP/web.example.com` (uppercase `HTTP`) |
| NFS | `nfs/files.example.com` |
| LDAP | `ldap/dc1.example.com` |
| PostgreSQL | `postgres/db.example.com` |
| MS SQL Server | `MSSQLSvc/sql1.example.com:1433` |

The client builds the SPN from the hostname you connected to. That makes DNS part of the security story, and most "Server not found in Kerberos database" errors come down to one of these:

- **No principal exists** for that exact name. You connected to `web` instead of `web.example.com`, or to a CNAME/load balancer alias that has no SPN.
- **Canonicalization** changed the name. By default, MIT clients may resolve the hostname and use the canonical name, and with `rdns = true` (the old default) they also do a reverse lookup. If reverse DNS points somewhere unexpected, the client asks for the wrong SPN. Set `rdns = false` and, if you have aliases, either register SPNs for them or set `dns_canonicalize_hostname` deliberately.[^11]
- **Duplicate SPNs** in AD: two accounts claim the same SPN and the KDC doesn't know which key to use. `setspn -X` finds them.

For load-balanced services, every backend must accept tickets for the *public* name. In AD, register the SPN on one service account (or a gMSA) and give every backend that account's key. In MIT, add the shared principal's key to each backend's keytab.

## GSSAPI and SPNEGO: how applications use Kerberos

Applications rarely speak Kerberos directly. They use **GSS-API** (Generic Security Services API), a mechanism-independent interface where the application just passes opaque tokens back and forth. The Kerberos mechanism for GSS-API is specified in RFC 4121.[^12] The AP-REQ becomes a GSS token; the session key protects later messages through `gss_wrap` and `gss_get_mic`.

**SPNEGO** (RFC 4178) sits on top and negotiates *which* mechanism to use, usually Kerberos with NTLM as a fallback.[^13] Over HTTP it appears as the `Negotiate` scheme (RFC 4559):[^14]

```text
GET /app HTTP/1.1                         ─▶
                                          ◀─  HTTP/1.1 401 Unauthorized
                                              WWW-Authenticate: Negotiate
GET /app HTTP/1.1
Authorization: Negotiate YIIGhgYGKwYBBQUC...  ─▶   (base64 SPNEGO token wrapping an AP-REQ)
                                          ◀─  HTTP/1.1 200 OK
                                              WWW-Authenticate: Negotiate oYG3MIG0...   (AP-REP)
```

Common integrations:

```bash
# SSH: client side (~/.ssh/config or /etc/ssh/ssh_config)
Host *.example.com
    GSSAPIAuthentication yes
    GSSAPIDelegateCredentials no    # yes forwards your TGT; only to hosts you trust

# SSH: server side (/etc/ssh/sshd_config) needs host/server.example.com in /etc/krb5.keytab
GSSAPIAuthentication yes

# HTTP with curl
curl --negotiate -u : https://web.example.com/app

# PostgreSQL (pg_hba.conf)
host  all  all  10.0.0.0/8  gss  include_realm=0  krb_realm=EXAMPLE.COM

# NFSv4
mount -t nfs4 -o sec=krb5p files.example.com:/export /mnt
```

NFS's `sec=` option shows the three levels Kerberos-protected protocols typically offer: `krb5` (authentication only), `krb5i` (plus integrity on every message) and `krb5p` (plus encryption). LDAP over SASL/GSSAPI and SMB signing and sealing work the same way.

## Cross-realm trust

Two realms can trust each other by sharing a key for a special principal. For users in `A.EXAMPLE` to reach services in `B.EXAMPLE`, both KDCs hold a key for `krbtgt/B.EXAMPLE@A.EXAMPLE`:

1. Alice gets a normal TGT from realm A.
2. She asks A's TGS for a ticket to `HTTP/web.b.example`. A's KDC doesn't have that principal, but it can issue a **referral TGT** for `krbtgt/B.EXAMPLE@A.EXAMPLE`, encrypted with the shared inter-realm key.
3. She presents that referral TGT to B's KDC, which can decrypt it, and gets the service ticket.

Trust is directional; a two-way trust is two such principals. AD forests set these up automatically between parent and child domains and through explicit forest trusts. The classic Linux use case is a **one-way trust from an AD forest to an MIT or FreeIPA realm**, so Linux admin accounts live in a separate realm but AD users can still log in to Linux hosts.

## Delegation

Sometimes a service needs to act as the user towards another service: a web app that queries a database as the logged-in user, for example. Kerberos has several ways to do this, and they're a favorite topic in AD security reviews:[^15]

| Type | How it works | Risk |
|---|---|---|
| **Forwarded TGT** (unconstrained delegation in AD) | The client sends its TGT and session key to the service, which can then request tickets to *anything* as the user. | Anyone who compromises that server harvests the TGTs of everyone who connects, including domain admins. |
| **Constrained delegation** (S4U2Proxy) | The service presents the user's service ticket to the KDC and asks for a ticket to a specific, pre-approved list of back-end services. | Much smaller, but the list is set on the front-end account and is easy to forget about. |
| **Protocol transition** (S4U2Self) | The service asks the KDC for a ticket to itself *on behalf of* a user who authenticated some other way (forms login, certificate). Combined with S4U2Proxy, it can then reach back ends. | Lets the service impersonate any user to its allowed back ends without their involvement. |
| **Resource-based constrained delegation** (RBCD) | The *back end* lists which front-end accounts may delegate to it (`msDS-AllowedToActOnBehalfOfOtherIdentity`). | Whoever can write that attribute on a computer object can make it trust an account they control. A common privilege escalation path. |

Rules of thumb: don't use unconstrained delegation outside domain controllers, mark privileged accounts as "sensitive and cannot be delegated" (or put them in **Protected Users**[^16]), and audit who can write RBCD attributes.

## Active Directory specifics

AD is a Kerberos implementation with extensions. The ones worth knowing:

- **Every DC is a KDC**, and the database is the directory. User and computer accounts are principals, and SPNs are an attribute (`servicePrincipalName`) on the account that runs the service.
- **The PAC** (Privilege Attribute Certificate) is authorization data the KDC puts into every ticket: the user's SID, group SIDs and other attributes, signed with the `krbtgt` key and the service key.[^17] Windows services build the user's access token from the PAC, so they don't need to query the directory for group memberships. MIT Kerberos 1.20 and later also put minimal PACs into tickets for interoperability.[^6]
- **The `krbtgt` account** holds the key that signs every TGT in the domain. Its password is random and doesn't rotate on its own. Reset it periodically, and **twice** (with a wait for replication in between) after a compromise, because the KDC still accepts tickets signed with the previous key.
- **Computer accounts** are principals too (`HOST$@EXAMPLE.COM`), with passwords that rotate automatically every 30 days. That's what the machine's `/etc/krb5.keytab` contains on a domain-joined Linux host.
- **Linux clients** join with realmd and SSSD (see the [AD join post]({{< relref "20261122_ad-join-gcp-vms-to-on-prem-domain-controllers.md" >}})). SSSD handles ticket acquisition at login, renewal and the KCM credential cache.

## Attacks and defenses

Most real-world Kerberos attacks don't break the cryptography. They either attack weak keys offline or steal keys and tickets from memory. Each one maps to a broken link in the logic from earlier.

### Kerberoasting

Any authenticated user can ask for a service ticket to any SPN. The ticket is encrypted with the service account's long-term key. If that key is derived from a human-chosen password, the attacker takes the ticket offline and guesses passwords until one decrypts it.[^18] With RC4 tickets it's especially fast, which is why the 2026 RC4 removal matters so much.

**Defend:** service accounts with SPNs should use long random passwords. In AD, that means **group Managed Service Accounts** (gMSA) or delegated MSAs, which have 120-character passwords that rotate automatically. Enforce AES. Detect it: one account requesting service tickets for many SPNs in a short time, or any RC4 (etype `0x17`) ticket request, in event 4769.

### AS-REP roasting

If pre-authentication is disabled for an account, anyone can request an AS-REP for it and brute-force the part encrypted with the user's key.[^19]

**Defend:** keep pre-authentication on (it's the default; find accounts with `DONT_REQ_PREAUTH` set and fix them). Use FAST/armoring where you can.

### Pass-the-ticket and overpass-the-hash

Tickets and session keys live in memory (LSASS on Windows, the credential cache on Linux). An attacker with admin rights on a machine can copy them and use them elsewhere until they expire. With an NT hash or AES key, they can request fresh TGTs without knowing the password.

**Defend:** limit where privileged accounts log on (tiering), use Protected Users (no RC4, no delegation, no cached credentials, 4-hour TGTs) and Credential Guard. On Linux, prefer `KEYRING:` or `KCM:` caches over world-readable `/tmp` files, and keep keytab permissions tight.

### Silver ticket

With a *service's* long-term key, an attacker can forge service tickets for that service, for any user and any group membership, without talking to the KDC at all. The service can't tell the difference because it never contacts the KDC either.

**Defend:** protect keytabs and service account passwords, rotate them, and enable PAC validation where the platform supports it.

### Golden ticket

With the `krbtgt` key, an attacker can forge TGTs for any user, with any groups and any lifetime.[^20] It's total domain compromise, and it survives password resets of every other account.

**Defend:** protect domain controllers as tier 0, rotate `krbtgt` regularly and twice after any suspected compromise, and watch for TGTs with impossible lifetimes or for service ticket requests with no matching TGT issuance.

### Summary

| Attack | Needs | Abuses | Main defense |
|---|---|---|---|
| Kerberoasting | Any domain account | Weak service account passwords, RC4 | gMSA, AES only, detection on 4769 |
| AS-REP roasting | Network access | Accounts without pre-auth | Require pre-auth, FAST |
| Pass-the-ticket | Admin on a machine | Tickets in memory | Tiering, Protected Users, Credential Guard |
| Overpass-the-hash | NT hash / AES key | RC4 = NT hash | Remove RC4, Protected Users |
| Silver ticket | A service's key | Services don't call the KDC | Protect keytabs, PAC validation |
| Golden ticket | The `krbtgt` key | TGS is stateless | Protect DCs, rotate `krbtgt` twice |
| Unconstrained delegation | Admin on a delegating host | Forwarded TGTs | Don't use it; "sensitive" flag |

## Kerberos and containers

Kerberos predates containers by decades, and it shows. A few patterns that work:

- **Mount the keytab as a Secret** and treat it like any other credential: one keytab per service, not one shared across everything, and never baked into an image.
- **Refresh tickets in a sidecar.** A small container runs `kinit -k -t /keytab/svc.keytab svc@EXAMPLE.COM` in a loop (or `k5start`), writing to a shared `emptyDir` credential cache that the app reads through `KRB5CCNAME`. See [multi-container pods]({{< relref "20261117_multi-container-pods.md" >}}).
- **Use a stable hostname.** Pod names change, so tie the SPN to a Service's DNS name, not the pod.
- **Keep time sync on the node.** Containers share the host's clock, which is good here.

## Hands-on lab

This runs an MIT KDC, a user and a service principal in a single throwaway container. You need Docker.

```bash
docker run -it --rm --hostname kdc.example.test debian:trixie bash
```

### 1. Install and configure

Inside the container:

```bash
cat > /etc/krb5.conf <<'EOF'
[libdefaults]
    default_realm = EXAMPLE.TEST
    dns_lookup_kdc = false
    dns_lookup_realm = false
    rdns = false
    # Lab only: MIT clients normally correct for clock skew using the KDC's time.
    # Turning that off lets step 5 show the skew error.
    kdc_timesync = false

[realms]
    EXAMPLE.TEST = {
        kdc = localhost
        admin_server = localhost
    }
EOF

export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y krb5-kdc krb5-admin-server krb5-user faketime
```

### 2. Create the realm and start the KDC

```bash
kdb5_util create -s -r EXAMPLE.TEST -P masterpassword
krb5kdc                     # forks into the background, listens on 88

kadmin.local -q "addprinc +requires_preauth -pw alicepassword alice"
kadmin.local -q "addprinc -randkey HTTP/web.example.test"
kadmin.local -q "ktadd -k /root/http.keytab HTTP/web.example.test"
kadmin.local -q "listprincs"
# HTTP/web.example.test@EXAMPLE.TEST
# K/M@EXAMPLE.TEST
# alice@EXAMPLE.TEST
# kadmin/admin@EXAMPLE.TEST
# ...
# krbtgt/EXAMPLE.TEST@EXAMPLE.TEST
```

`K/M` is the master key principal (it protects the database itself) and `krbtgt/EXAMPLE.TEST` is the TGS.

### 3. Watch the exchanges

`KRB5_TRACE` makes the MIT library log every step:

```bash
echo alicepassword | KRB5_TRACE=/dev/stderr kinit alice
```

In the output, look for:

- `Sending request ... to EXAMPLE.TEST` followed by `Received error from KDC: -1765328359/Additional pre-authentication required`: the first AS-REQ and the `KDC_ERR_PREAUTH_REQUIRED` reply.
- `Selected etype info: etype aes256-cts, salt "EXAMPLE.TESTalice"`: the KDC telling the client how to turn the password into a key. Note the salt is realm plus principal.
- `Encrypted timestamp ...` and a second request: pre-authentication.
- `AS key obtained ... Decrypted AS reply`: the client decrypted the part encrypted with Alice's key. That's the password check.

Then get a service ticket:

```bash
KRB5_TRACE=/dev/stderr kvno HTTP/web.example.test
# ... Requesting tickets for HTTP/web.example.test@EXAMPLE.TEST ...
# HTTP/web.example.test@EXAMPLE.TEST: kvno = 2

klist -e
# Ticket cache: FILE:/tmp/krb5cc_0
# Default principal: alice@EXAMPLE.TEST
#   ... krbtgt/EXAMPLE.TEST@EXAMPLE.TEST
#         Etype (skey, tkt): aes256-cts-hmac-sha1-96, aes256-cts-hmac-sha1-96
#   ... HTTP/web.example.test@EXAMPLE.TEST
#         Etype (skey, tkt): aes256-cts-hmac-sha1-96, aes256-cts-hmac-sha1-96
```

`kvno` is the key version number. It increments every time the service's key changes, so a service can keep several versions in its keytab during rotation.

### 4. Keytabs are passwords

```bash
klist -kte /root/http.keytab
# KVNO Timestamp         Principal
#    2 12/05/26 10:00:00 HTTP/web.example.test@EXAMPLE.TEST (aes256-cts-hmac-sha1-96)
#    2 12/05/26 10:00:00 HTTP/web.example.test@EXAMPLE.TEST (aes128-cts-hmac-sha1-96)

kdestroy
kinit -k -t /root/http.keytab HTTP/web.example.test
klist
# Default principal: HTTP/web.example.test@EXAMPLE.TEST
```

No password typed: whoever has the file *is* the service. This is also all an attacker needs to forge silver tickets for it.

### 5. Clock skew

`faketime` lies to one process about the time, so the KDC keeps the real clock while `kinit` thinks it's ten minutes later:

```bash
kdestroy
echo alicepassword | faketime -f '+10m' kinit alice
# kinit: Clock skew too great while getting initial credentials

echo alicepassword | faketime -f '+4m' kinit alice && klist | head -3
# works: within the 5-minute window
```

The KDC rejected the pre-authentication timestamp because it was outside the allowed window. That's the replay protection doing its job.

### 6. Clean up

Exit the container. `--rm` deletes everything, including the "realm".

## Cheat sheet

```text
Realm            EXAMPLE.COM (uppercase) · AD: domain name in caps
Principal        user@REALM · service/host.fqdn@REALM (SPN)
KDC              AS + TGS · port 88 TCP/UDP · 464 kpasswd · 749 kadmin (MIT)
Exchanges        AS-REQ/REP  → TGT (encrypted with krbtgt key) + K_tgs (with user's key)
                 TGS-REQ/REP → service ticket (with service key) + K_svc (with K_tgs)
                 AP-REQ/REP  → ticket + authenticator (with K_svc) · AP-REP = mutual auth
Pre-auth         PA-ENC-TIMESTAMP · first "PREAUTH_REQUIRED" error is normal · FAST/armoring
Enctypes         18 aes256-cts-hmac-sha1-96 (default) · 19/20 AES-SHA2 (RFC 8009)
                 23 rc4-hmac = NT hash, unsalted → gone from AD by default since April/July 2026
Time             5 min max skew · tickets ~10 h (AD) / 1 d (MIT) · renewable 7 d · kinit -R
Common errors    Clock skew too great → fix time sync
                 Server not found in Kerberos database → SPN/DNS/alias/rdns
                 Pre-authentication failed → wrong password or key
                 KDC has no support for encryption type → RC4/DES left somewhere
Tools            kinit · klist -e · kvno · kdestroy · klist -kte keytab · KRB5_TRACE=/dev/stderr
                 AD: setspn -L/-Q/-X · klist (Windows) · events 4768/4769/4771 · KDCSVC 201-209
Attacks          Kerberoasting · AS-REP roasting · pass-the-ticket · overpass-the-hash
                 silver ticket (service key) · golden ticket (krbtgt key) · delegation abuse
Defend           AES only · gMSA for SPN accounts · pre-auth on · Protected Users
                 no unconstrained delegation · rotate krbtgt (twice after compromise) · tier 0 DCs
                 keytabs as secrets, one per service · time sync everywhere
```

## References

[^1]: [Using encryption for authentication in large networks of computers](https://doi.org/10.1145/359657.359659), Roger Needham and Michael Schroeder, Communications of the ACM, 1978.
[^2]: [Designing an Authentication System: a Dialogue in Four Scenes](https://web.mit.edu/kerberos/dialogue.html), Bill Bryant, MIT, 1988.
[^3]: [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120), IETF.
[^4]: [RFC 6113: A Generalized Framework for Kerberos Pre-Authentication](https://www.rfc-editor.org/rfc/rfc6113), IETF.
[^5]: [RFC 8429: Deprecate Triple-DES (3DES) and RC4 in Kerberos](https://www.rfc-editor.org/rfc/rfc8429), IETF.
[^6]: [Kerberos 5 Release 1.22](https://web.mit.edu/kerberos/krb5-latest/), MIT Kerberos release notes: enctype deprecation warnings, PAC transitions.
[^7]: [RFC 8009: AES Encryption with HMAC-SHA2 for Kerberos 5](https://www.rfc-editor.org/rfc/rfc8009), IETF.
[^8]: [Beyond RC4 for Windows authentication](https://www.microsoft.com/windows-server/blog/2025/12/03/beyond-rc4-for-windows-authentication/), Microsoft Windows Server blog, December 2025.
[^9]: [What Changed in RC4 with the January 2026 Windows Update and Why it is Important](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/what-changed-in-rc4-with-the-january-2026-windows-update-and-why/ba-p/4504732), Microsoft Core Infrastructure and Security blog, March 2026.
[^10]: [Clock Skew](https://web.mit.edu/kerberos/krb5-1.5/krb5-1.5.4/doc/krb5-admin/Clock-Skew.html), MIT Kerberos V5 System Administrator's Guide.
[^11]: [krb5.conf](https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/krb5_conf.html), MIT Kerberos documentation: `rdns`, `dns_canonicalize_hostname`, `kdc_timesync`, `ticket_lifetime`.
[^12]: [RFC 4121: The Kerberos Version 5 GSS-API Mechanism: Version 2](https://www.rfc-editor.org/rfc/rfc4121), IETF.
[^13]: [RFC 4178: The Simple and Protected GSS-API Negotiation Mechanism](https://www.rfc-editor.org/rfc/rfc4178), IETF.
[^14]: [RFC 4559: SPNEGO-based Kerberos and NTLM HTTP Authentication in Microsoft Windows](https://www.rfc-editor.org/rfc/rfc4559), IETF.
[^15]: [[MS-SFU]: Kerberos Protocol Extensions: Service for User and Constrained Delegation Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-sfu/), Microsoft Open Specifications.
[^16]: [Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group), Microsoft Learn.
[^17]: [[MS-PAC]: Privilege Attribute Certificate Data Structure](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-pac/), Microsoft Open Specifications.
[^18]: [Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/), MITRE ATT&CK.
[^19]: [Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)](https://attack.mitre.org/techniques/T1558/004/), MITRE ATT&CK.
[^20]: [Steal or Forge Kerberos Tickets: Golden Ticket (T1558.001)](https://attack.mitre.org/techniques/T1558/001/), MITRE ATT&CK.
