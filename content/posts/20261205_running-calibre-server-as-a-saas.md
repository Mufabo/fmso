---
title: "Running a Calibre Server as a SaaS"
date: 2026-12-06
draft: true
description: "Turning the calibre Content server into a hosted multi-user ebook service: tenancy models, SQLite-safe storage, Kubernetes, SSO, backups and high availability."
summary: "calibre already ships a web server with a decent in-browser reader, per-user accounts and per-library permissions. With some care around SQLite, isolation and authentication, it becomes a small hosted service where every user gets their own library. Here is how to build it, and where it stops scaling."
tags: ["calibre", "ebooks", "self-hosting", "saas", "multi-tenancy", "kubernetes", "docker", "sqlite"]
categories: ["Programming"]
---

calibre is usually a desktop app: you add books, fix metadata, convert formats and push them to an e-reader. Less well known is that it also ships a full web application, the **Content server**, which lets you browse a library, edit it and read books directly in the browser.[^1] Add user accounts and a little infrastructure and you have the core of a hosted ebook service: people sign up, upload their books, organize them and read them anywhere.

This post is about building exactly that: a "calibre as a service" for a family, a club, a team or a small paid offering. It covers:

1. **What the Content server gives you** out of the box
2. **Users, permissions and library restrictions**
3. **Three tenancy models** and how to pick one
4. **Storage**: why SQLite drives the whole design
5. **A container image** for `calibre-server`
6. **Per-tenant deployment on Kubernetes**
7. **Authentication and SSO** in front of calibre
8. **Provisioning** new tenants
9. **Backups, disaster recovery and high availability**
10. **Security hardening**
11. **When to use Calibre-Web or Calibre-Web Automated instead**
12. **The legal side** of hosting other people's books

It builds on a few earlier posts: [storage and block devices]({{< relref "20261122_linux-storage-block-devices-filesystems-lvm.md" >}}), [process isolation]({{< relref "20261123_process-isolation-in-linux-and-containers.md" >}}), [Kustomize]({{< relref "20261122_intro-to-kustomize.md" >}}) and [cert-manager]({{< relref "20261120_intro-to-cert-manager-on-kubernetes.md" >}}).

## What you're building

A minimal ebook SaaS needs:

| Requirement | What it means |
|---|---|
| **Accounts** | Users sign up or are invited, log in, reset passwords. |
| **Own library** | Each user (or household, or team) sees only their books. |
| **Library management** | Upload books, edit metadata and covers, organize with tags, series and shelves, delete. |
| **Read online** | A browser reader that works on phones, remembers your position and syncs it across devices. |
| **E-reader access** | OPDS for reading apps, ideally Kobo/Kindle delivery. |
| **Conversion** | EPUB ↔ AZW3 ↔ PDF and friends, done on the server. |
| **Operations** | TLS, backups, quotas, updates, monitoring. |

calibre covers the middle four rows. The first and last rows are your job.

## The calibre building blocks

A **calibre library** is just a folder:

```text
Library/
├── metadata.db              # SQLite: books, authors, tags, series, custom columns, annotations
├── full-text-search.db      # SQLite: optional full-text index
├── .calnotes/               # notes on authors, tags, etc.
├── Terry Pratchett/
│   └── Guards! Guards! (42)/
│       ├── Guards! Guards! - Terry Pratchett.epub
│       ├── cover.jpg
│       └── metadata.opf     # per-book metadata backup
└── ...
```

Two programs work on it:

- **`calibre-server`** serves one or more libraries over HTTP. It exposes your libraries over the network, and if you don't pass any library paths it serves every library the desktop app knows about.[^2]
- **`calibredb`** is the command-line interface to a library: add, remove, list, set metadata, export. You'll use it for provisioning and maintenance scripts.

### What the Content server does

Recent releases have made the server a lot more capable. As of calibre 9.20 (December 2026), the relevant features are:[^1][^4]

- A **web UI** for browsing, searching and filtering by any field. Calibre 9.10 added a new "modern" interface with a navigation sidebar.
- **Library management from the browser** for users with write access: add books, edit metadata and covers, delete, and convert between formats.
- An **in-browser reader** with tap and swipe navigation, preferences, highlights and **reading positions and highlights that sync across devices** through the server.
- **Offline reading**: open a book, let it load, and with HTTPS the service worker keeps it available offline.
- **OPDS feeds** at `/opds`, including OPDS 2.0 with page-by-page comic streaming for CBZ and full-text search when the library is indexed.
- **Sync with the desktop viewer** by pointing it at a server user.
- Since 9.12, **server plugins** can add new backend endpoints, which opens the door to custom features (say, a self-service signup endpoint) without forking calibre.

What it doesn't have is anything SaaS-specific: no signup page, no password reset by email, no billing, no quotas per user, no SSO. Authentication is HTTP Basic or Digest against its own SQLite user database.

## Users, permissions and library restrictions

Authentication is off by default. Without it, the server runs in read-only mode so anonymous visitors can't change your libraries.[^2] To turn it on, create a user database and start the server with `--enable-auth`:[^1]

```bash
calibre-server --userdb /srv/calibre/users.sqlite --manage-users     # interactive
calibre-server --userdb /srv/calibre/users.sqlite --enable-auth /srv/calibre/libraries/*
```

For automation, `--manage-users` has a non-interactive mode: put `--` after it and add a subcommand.[^3]

```bash
U="calibre-server --userdb /srv/calibre/users.sqlite --manage-users --"

$U add alice                        # reads the password from stdin
$U add bob 'S3cret!' --readonly     # read-only account
$U list
$U chpass alice                     # password from stdin
$U readonly bob show                # set | reset | toggle | show
$U change_set_password alice set    # allow changing own password in the web UI
$U remove bob
```

Each user has three permission dimensions:

| Dimension | Values | Effect |
|---|---|---|
| **Read/write** | read-only or read-write | Read-write users can add, edit, delete and convert books. |
| **Libraries** | all, only these, all except these | Which libraries the user can open at all. |
| **Per-library restriction** | a calibre search expression | Within a library, the user only sees books matching the search. |

Libraries are identified by their folder name. The `libraries` subcommand manages the last two:[^3]

```bash
# Alice may only open the library in /srv/calibre/libraries/alice
$U libraries --action allow alice alice

# Bob may open the "family" library, but only sees books tagged "kids"
$U libraries --action allow bob family
$U libraries --action per-library bob family 'tags:"=kids"'

# Show what a user can see
$U libraries alice
```

A per-library restriction behaves like a calibre **virtual library** applied on the server side. If you want to combine several virtual libraries for one user, write a single search that ORs their conditions together.[^5]

One subtlety matters for the design below: **read-only users can't sync reading positions from KOReader**.[^1] If you want readers to have full position sync, give them write access, and then you need to be sure that write access only reaches *their own* library.

## Three tenancy models

"Tenant" here means a unit that owns a library: a person, a household, a team.

### Model 1: one shared library, per-user search restrictions

Everybody's books go into one library. A custom column (say `#owner`) records who owns each book, and each user gets a per-library restriction like `#owner:"=alice"`.

This is tempting and wrong for anything beyond a family. The restriction filters what users *see*, but write users act on the whole library: anything they upload lands in the shared library without an owner unless you add it, and authors, tags and series are shared across tenants. One user renaming a tag renames it for everyone. Use it only for a shared collection where people are meant to see each other's books with a few filtered views (for example, a "kids" view).

### Model 2: one library per tenant, one shared server

Each tenant gets their own library folder, and one `calibre-server` serves all of them. Each user may open only their tenant's library and has write access to it.

```text
/srv/calibre/
├── users.sqlite
└── libraries/
    ├── alice/        → alice: allow [alice], read-write
    ├── smith-family/ → jane, john: allow [smith-family], read-write; kid: read-only
    └── bookclub/     → 12 members: allow [bookclub]
```

This is cheap and simple, and calibre enforces the separation for you. The downsides: the set of libraries is fixed when the server starts, so adding a tenant means a restart (a few seconds); all tenants share one process, one set of conversion workers and one blast radius; and a bug in calibre's library permission checks would expose everyone's books.

### Model 3: one server per tenant

Each tenant gets its own container with its own library, user database and volume. A front proxy routes `alice.books.example.com` to Alice's container.

This costs a process per tenant, but you get real isolation: a malicious ebook that exploits a conversion bug only reaches that tenant's files, CPU and memory limits are per tenant, you can upgrade or restore tenants one at a time, and deleting a tenant (and their data, for GDPR) is deleting a namespace or volume.

### Choosing

| | Model 1: shared library | Model 2: library per tenant | Model 3: server per tenant |
|---|---|---|---|
| Isolation | Visibility filter only | calibre's permission checks | Process, filesystem, network |
| Adding a tenant | Add a user | Add a user and a library, restart | Deploy a new instance |
| Resource cost | Lowest | Low | ~One process per tenant |
| Noisy neighbors | Yes | Yes | Bounded by limits |
| Per-tenant upgrades and restores | No | No | Yes |
| Untrusted uploads | Risky | Risky | Contained |
| Good for | One household | Friends, a small club, internal team | Anything paid or open to strangers |

The rule of thumb: **if you'd be uncomfortable with one tenant seeing another tenant's books after a calibre bug, use model 3.** The rest of this post assumes model 3, with notes where model 2 differs.

## Storage: SQLite decides

`metadata.db` is a SQLite database, and SQLite's own documentation is blunt about network filesystems: don't. NFS and SMB implement locking and `fsync()` less reliably than local filesystems, problems are intermittent and don't show up in testing, and concurrent access from different machines is not safely supported.[^6]

That gives you three hard rules:

1. **One writer process per library.** Never have two `calibre-server` instances, or a server and a desktop calibre, open the same library at the same time. In Kubernetes, that means `replicas: 1` and a `Recreate` strategy, so the old pod is gone before the new one starts.
2. **Local or block storage, not NFS.** Use a `ReadWriteOnce` volume backed by a block device (cloud persistent disk, Ceph RBD, local NVMe with LVM). Not an RWX share, not EFS/Filestore, not an object-storage FUSE mount. See the [storage post]({{< relref "20261122_linux-storage-block-devices-filesystems-lvm.md" >}}) for the layers involved.
3. **No horizontal scaling per tenant.** You scale by adding tenants to more nodes, not replicas to one tenant. A single calibre-server handles a household or a book club easily; it was never designed to serve thousands of concurrent users from one library.

If someone wants to manage their library from the calibre desktop app *and* read online, they can't both point at the same files. The desktop app can instead connect to the server as a remote library over the network, or they sync with a tool designed for that and accept the risk. In a SaaS, tell users the server is the source of truth.

## A container image

There's no official `calibre-server` image. The popular `linuxserver/calibre` image runs the full desktop GUI behind a web VNC, which is far more than you need. Building your own from the official binary installer is straightforward. The installer itself is a Python script and needs `python3`, `wget`, `xz-utils` and `xdg-utils`; the calibre it installs bundles its own Python. Since 9.20, calibre needs glibc 2.38 or newer, which Debian trixie has:[^7][^4]

```dockerfile
FROM debian:trixie-slim

# python3, wget, xz-utils, xdg-utils: required by the installer.
# The rest: runtime libraries the calibre binaries need even without a display.
# If calibre-server fails to start, `ldd /opt/calibre/lib/*.so* | grep "not found"` tells you what's missing.
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates python3 wget xz-utils xdg-utils tini \
        libegl1 libopengl0 libgl1 libglx0 libxkbcommon0 libxcb-cursor0 \
        libfontconfig1 libfreetype6 libnss3 libxcomposite1 libxdamage1 \
        libxrandr2 libxtst6 libxkbfile1 libasound2 \
    && rm -rf /var/lib/apt/lists/*

ARG CALIBRE_VERSION=9.20.0
RUN wget -nv -O- https://download.calibre-ebook.com/linux-installer.sh \
      | sh /dev/stdin install_dir=/opt isolated=y version=${CALIBRE_VERSION} \
    && rm -rf /tmp/calibre-installer-cache

# /data must exist and belong to the calibre user: a fresh Docker named volume
# copies this ownership, otherwise it is created root-owned and unwritable.
RUN useradd --uid 10001 --create-home --home-dir /home/calibre calibre \
    && mkdir /data && chown 10001:10001 /data

ENV CALIBRE_CONFIG_DIRECTORY=/data/config \
    CALIBRE_CACHE_DIRECTORY=/data/cache \
    CALIBRE_TEMP_DIR=/tmp \
    PATH=/opt/calibre:$PATH

COPY entrypoint.sh /entrypoint.sh
USER 10001
EXPOSE 8080
ENTRYPOINT ["/usr/bin/tini", "--", "/entrypoint.sh"]
```

Pin the version. calibre releases roughly every two weeks, and you want upgrades to be deliberate and tested, not a side effect of a pod restart.

The entrypoint creates an empty library on first start and runs the server with SaaS-appropriate options. If you pass it a command, it runs that instead, which is handy for one-off admin tasks:

```bash
#!/bin/sh
set -eu

LIB=/data/library
mkdir -p "$LIB" /data/config /data/cache /data/logs

# An empty folder becomes a new, empty calibre library the first time calibredb touches it.
[ -f "$LIB/metadata.db" ] || calibredb --library-path "$LIB" list >/dev/null

# `docker run IMAGE some-command ...` runs that command instead of the server.
[ "$#" -gt 0 ] && exec "$@"

exec calibre-server \
  --listen-on 0.0.0.0 \
  --port 8080 \
  --enable-auth \
  --auth-mode basic \
  --userdb /data/users.sqlite \
  --max-request-body-size 200 \
  --worker-count 2 \
  --max-job-time 15 \
  --access-log /data/logs/access.log \
  --disable-use-bonjour \
  --disable-log-not-found \
  "$LIB"
```

What the options do:[^2]

| Option | Why |
|---|---|
| `--enable-auth`, `--userdb` | Accounts are required; the user DB lives on the tenant's volume. |
| `--auth-mode basic` | TLS terminates at the proxy, so the server itself sees plain HTTP. Without this it would choose Digest. |
| `--max-request-body-size 200` | Upload limit in MB. Large PDFs and comics need more than you'd think. |
| `--worker-count`, `--max-job-time` | Conversions and book preparation run in worker processes. Cap them so one tenant converting 300 PDFs doesn't take over the node. |
| `--disable-use-bonjour` | No point advertising OPDS via mDNS from a data center. |
| `--disable-log-not-found` | Bots probing for `/wp-login.php` would otherwise fill the log. |

One option is deliberately missing: **`--ban-after`/`--ban-for`**, calibre's ban after repeated failed logins. calibre bans by the address of the TCP connection; it reads `X-Forwarded-For` only for the access log.[^31] Behind a Gateway, every request comes from the proxy, so five wrong passwords from anyone would ban the proxy and lock *every* user of that tenant out. Rate-limit logins at the proxy instead. (The ban is fine on a server that clients reach directly.)

For model 2, pass every library folder instead of one (`/data/libraries/*`) and keep `users.sqlite` next to them.

Run it locally:

```bash
docker build -t calibre-server:9.20.0 .
docker volume create alice-data
docker run --rm -v alice-data:/data calibre-server:9.20.0 \
  calibre-server --userdb /data/users.sqlite --manage-users -- add alice 'change-me'
docker run -d --name alice -p 8080:8080 -v alice-data:/data calibre-server:9.20.0
# → http://localhost:8080, log in as alice, add a book from the "+" menu
```

## Per-tenant deployment on Kubernetes

Each tenant gets a namespace with a PVC, a single-replica Deployment, a Service, an HTTPRoute and a NetworkPolicy. Kustomize keeps that to one base plus a tiny overlay per tenant.

```text
deploy/
├── base/
│   ├── kustomization.yaml
│   ├── pvc.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── httproute.yaml
│   └── networkpolicy.yaml
└── tenants/
    ├── alice/kustomization.yaml
    └── smith-family/kustomization.yaml
```

The Deployment is where the SQLite rules turn into YAML:

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calibre
spec:
  replicas: 1                 # one writer per library, always
  strategy:
    type: Recreate            # old pod must release the volume before the new one starts
  selector:
    matchLabels: { app: calibre }
  template:
    metadata:
      labels: { app: calibre }
      annotations:
        kubectl.kubernetes.io/default-container: calibre   # for kubectl exec/cp once the backup sidecar is added
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        fsGroup: 10001
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: calibre
          image: registry.example.com/calibre-server:9.20.0
          ports:
            - { name: http, containerPort: 8080 }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          resources:
            requests: { cpu: 50m, memory: 256Mi }
            limits:   { memory: 1Gi }        # conversions spike; measure and adjust
          # With auth enabled, "/" returns 401, so check the socket rather than HTTP.
          readinessProbe:
            tcpSocket: { port: http }
            periodSeconds: 10
          livenessProbe:
            tcpSocket: { port: http }
            initialDelaySeconds: 30
            periodSeconds: 30
          volumeMounts:
            - { name: data, mountPath: /data }
            - { name: tmp,  mountPath: /tmp }
      volumes:
        - name: data
          persistentVolumeClaim: { claimName: calibre-data }
        - name: tmp
          emptyDir: { sizeLimit: 2Gi }       # conversion scratch space
```

```yaml
# base/pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: calibre-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: ssd-retain        # block storage, reclaimPolicy: Retain
  resources:
    requests: { storage: 10Gi }       # this is the tenant's quota
```

The PVC size doubles as a storage quota. When a tenant fills it, uploads fail. Pick a storage class that supports online volume expansion so upgrading a plan is just editing the request.

Routing uses one hostname per tenant and a wildcard certificate from [cert-manager]({{< relref "20261120_intro-to-cert-manager-on-kubernetes.md" >}}) with a DNS-01 solver, attached to a shared Gateway. The route lives in the tenant's namespace and the Gateway in its own, so the Gateway's listener needs `allowedRoutes.namespaces` set to `All` or to a selector that matches the tenant namespaces:

```yaml
# base/httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: calibre
spec:
  parentRefs:
    - name: public
      namespace: gateway
  hostnames: ["tenant.books.example.com"]   # placeholder, replaced per tenant (must be lowercase)
  rules:
    - backendRefs:
        - name: calibre
          port: 8080
```

Remember the upload limit at the proxy as well. calibre's own docs point out that nginx needs `client_max_body_size` raised before large books can be uploaded through it,[^1] and most Gateway implementations have an equivalent setting.

A NetworkPolicy keeps tenants from talking to each other. calibre-server doesn't need outbound internet access unless you use metadata download from online sources. The policy applies to every pod in the namespace, so it already allows the HTTPS egress that the backup sidecar (added [below](#layer-2-logical-database-copies-and-file-backups-off-cluster)) needs to reach object storage. Narrow it to your storage endpoint's address range if you can; plain NetworkPolicy can't match hostnames. If you put oauth2-proxy in its own namespace (see [SSO](#authentication-and-sso)), allow ingress from that namespace instead of, or as well as, the Gateway's:

```yaml
# base/networkpolicy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: calibre
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: gateway }
      ports:
        - { port: 8080 }
  egress:
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { port: 53, protocol: UDP }
        - { port: 53, protocol: TCP }
    - to:                                   # backup sidecar → object storage
        - ipBlock:
            cidr: 0.0.0.0/0                 # narrow to the storage endpoint if you can
            except: ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]
      ports:
        - { port: 443, protocol: TCP }
```

A tenant overlay is a handful of lines:

```yaml
# tenants/alice/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: books-alice
resources:
  - ../../base
  - namespace.yaml
labels:
  - pairs: { tenant: alice }
patches:
  - target: { kind: HTTPRoute, name: calibre }
    patch: |
      - op: replace
        path: /spec/hostnames/0
        value: alice.books.example.com
  - target: { kind: PersistentVolumeClaim, name: calibre-data }
    patch: |
      - op: replace
        path: /spec/resources/requests/storage
        value: 25Gi
```

Deploy with `kubectl apply -k deploy/tenants/alice`, or let Argo CD or Flux pick up new tenant folders from Git.

### Sizing

A calibre-server idling for a small library uses little CPU, and memory grows with library size and with conversions. Don't guess: deploy a few test tenants with real libraries, run some conversions and full-text indexing, and size requests from the measurements. The [right-sizing post]({{< relref "20261119_right-sizing-kubernetes-resource-requests.md" >}}) has the method. The important point is a **memory limit**, because conversion of a malformed PDF is exactly the kind of job that balloons.

## Authentication and SSO

calibre-server knows only its own user database with Basic or Digest auth. That's fine for a handful of users, but a real service wants signup, password resets, MFA and probably "log in with Google". You have three options.

**Option A: calibre accounts only.** Your control plane (a signup page and some code) creates calibre users through `--manage-users --` inside the tenant's pod. Password resets are handled by your control plane calling `chpass`. Simple, and OPDS clients and e-readers just work, because they all support Basic auth. The downside is no MFA and no SSO, and calibre's browser login is the native Basic auth dialog.

**Option B: SSO at the edge plus calibre accounts.** Put an identity-aware proxy such as oauth2-proxy in front of each tenant's route, so only members of that tenant can reach the hostname at all, and keep calibre's own login behind it. You get MFA and SSO as a first gate, at the cost of logging in twice. You'll also need a bypass for OPDS (`/opds` with calibre's Basic auth only), because e-reader apps can't do an OAuth flow.

**Option C: SSO at the edge, credentials injected.** oauth2-proxy can pass a Basic auth header upstream, using the authenticated user's identity as the username and a fixed password you configure.[^8] Create calibre users named after each user's email with that password, and the proxy logs them in transparently. This only works if calibre is unreachable except through the proxy (the NetworkPolicy above), because anyone who can reach port 8080 directly and knows the scheme can log in as anyone. Treat it as an advanced option.

Two settings to avoid regardless of which option you pick:

- **`--trusted-ips`** lets unauthenticated requests from given IPs make changes.[^2] Behind a proxy, every request comes from the proxy's IP, so this would give write access to the internet.
- **`--enable-local-write`** lets any program on the same machine make changes. The man page warns that this includes websites running in a local Firefox.[^2] In a container it's less dangerous, but there's no reason to turn it on.

## Provisioning

The control plane does a few things when a tenant signs up:

```text
signup ──▶ create tenant record ──▶ render overlay (tenants/<id>/) ──▶ commit / apply
                                                                          │
              send welcome mail ◀── create first calibre user ◀── wait for pod Ready
```

Creating users in a running tenant is a `kubectl exec`. Besides the tenant's first user, create a read-write service account (`svc` here) with a random password stored in a Secret. Your control plane and runbooks use it for `calibredb` against the server:

```bash
TENANT=alice
U="calibre-server --userdb /data/users.sqlite --manage-users --"
# printf, not echo or <<<: calibre doesn't strip the trailing newline from a password read from stdin
printf %s "$INITIAL_PASSWORD" | kubectl -n books-$TENANT exec -i deploy/calibre -c calibre -- $U add alice@example.com
kubectl -n books-$TENANT exec deploy/calibre -c calibre -- $U change_set_password alice@example.com set
printf %s "$SVC_PASSWORD" | kubectl -n books-$TENANT exec -i deploy/calibre -c calibre -- $U add svc
```

The user database is read by the running server, so new users can log in without a restart. For model 2, adding a *library* is different: the server only serves the libraries it was started with, so the control plane creates the folder, adds the user with `libraries --action allow`, and restarts the server.

Seeding a library is a `calibredb add`. `calibredb` writes to `metadata.db`, so while the server is running, never point it at the library files (`--library-path /data/library`): that makes it a second writer. Point it at the *server* instead, which then does the writing:

```bash
POD=$(kubectl -n books-$TENANT get pod -l app=calibre -o name | cut -d/ -f2)
kubectl -n books-$TENANT cp ./import/ "$POD":/tmp/import -c calibre
printf %s "$SVC_PASSWORD" | kubectl -n books-$TENANT exec -i deploy/calibre -c calibre -- \
  calibredb --with-library "http://localhost:8080/#library" --username svc --password '<stdin>' \
  add --recurse /tmp/import
```

The alternative is to stop the server first. Two writers on one SQLite file is the one thing that reliably corrupts a library.

Offboarding is deleting the namespace, after a final export if the user asked for one. With a `Retain` reclaim policy, the persistent volume survives the namespace deletion. That's good for accidents and bad for GDPR erasure requests, so delete the volume explicitly once the retention period is over.

## Backups, disaster recovery and high availability

A hosted library is something people build up over years, with reading positions and highlights on top. Losing it is the one failure users don't forgive. This section starts with what can go wrong, sets recovery targets, and then builds backups, restores and failover to meet them.

### What can fail

Two numbers frame every decision here. The **RPO** (recovery point objective) is how much recent work you can afford to lose. The **RTO** (recovery time objective) is how long the service can be down. They differ a lot depending on the failure:

| Failure | Example | What protects you |
|---|---|---|
| Process crash | OOM kill during a PDF conversion | Kubernetes restarts the container |
| Node failure | Hypervisor dies, kernel panic | Rescheduling plus volume re-attach |
| Zone outage | Cloud zone or one rack is down | Replicated storage or snapshots stored outside the zone |
| Region or cluster loss | Region outage, cluster deleted, botched upgrade | Off-site backups plus a cluster rebuilt from Git |
| Data corruption | Bad calibre upgrade, disk error, two writers on one database | Point-in-time backups from *before* the corruption |
| Operator error | `kubectl delete ns books-alice` | `Retain` volumes, snapshots, backups |
| User error | "I deleted my whole Discworld shelf" | calibre's trash, file-level backups |
| Compromise | Leaked cloud credentials, ransomware | Immutable backups in a separate account |

Replication protects against the first three and makes the next three *worse*, because it faithfully copies a corrupted database or a deletion to the replica within milliseconds. **High availability is not a backup.** You need both, and they're built differently.

Reasonable targets for a small service, which you can sell as plan tiers:

| | Basic | Standard | Premium |
|---|---|---|---|
| RPO, metadata and positions | 24 h | 1 h | ~1 min |
| RPO, book files | 24 h | 1 h | 1 h |
| RTO, node failure | 15 min | 5 min | 2 min |
| RTO, zone failure | Hours (restore) | 1 h (restore) | Minutes (regional storage) |
| RTO, region failure | 1 day | 4 h | 4 h |
| Backup retention | 7 days | 30 days | 1 year |

### What to back up

Everything a tenant owns lives on one volume, but not every file deserves the same treatment:

| Data | Path | Type | Treatment |
|---|---|---|---|
| Library database | `/data/library/metadata.db` | SQLite | Consistent copy, frequently. The most important file. |
| User database | `/data/users.sqlite` | SQLite | Consistent copy. Easy to forget; without it nobody can log in. |
| Notes database | `/data/library/.calnotes/` | SQLite plus files | Consistent copy of the database, files as files. |
| Book files, covers, `metadata.opf` | `/data/library/<Author>/<Title (id)>/` | Files, rarely changed | Incremental, deduplicated. |
| Library preferences backup | `/data/library/metadata_db_prefs_backup.json` | File | As files. |
| Server configuration | `/data/config/` | Files | As files. |
| Full-text index | `/data/library/full-text-search.db` | SQLite | Skip. calibre rebuilds it. |
| Cache, logs | `/data/cache/`, `/data/logs/` | Files | Skip (ship logs elsewhere). |

And outside the tenant volumes:

- **Tenant manifests** live in Git (the Kustomize overlays). Git is the backup, as long as the repository itself is mirrored somewhere.
- **The control plane database** (tenant records, plans, billing state) needs its own backups. Use a managed PostgreSQL with point-in-time recovery rather than inventing something.
- **Secrets**: oauth2-proxy client secrets, backup repository passwords, the restic and Velero credentials. If they only exist in the cluster, losing the cluster loses the keys to your backups. Keep them in an external secret manager or a sealed, offline copy.
- **Certificates and DNS** are reproducible: cert-manager reissues certificates, and DNS records should be in code (external-dns or Terraform).

### SQLite and consistent copies

You can't back up `metadata.db` by copying the file while calibre writes to it; you can end up with half of one transaction. There are two safe ways.

**Point-in-time block snapshots.** A volume snapshot is *crash-consistent*: it looks exactly like the disk would after a sudden power cut. SQLite is designed to survive power cuts. calibre's database code opens `metadata.db` without setting a journal mode, so it uses SQLite's default rollback journal,[^18][^19] and on the next open SQLite rolls back any half-finished transaction using the `-journal` file left in the same directory. Because the database and its journal sit on the same volume, a snapshot of that volume captures both together.

**Logical copies through SQLite itself.** The sqlite3 shell's `.backup` command and `VACUUM INTO` both read the database inside a transaction and write a consistent copy.[^20] They take a read lock for as long as the copy takes, which is under a second for most libraries. calibre waits up to 10 seconds for a lock before it gives up,[^18] so a short backup doesn't cause errors.

Logical copies have two advantages over snapshots: you can run `PRAGMA integrity_check` on the copy before you trust it, and they're small enough to keep for a year. Do both.

### Layered backups

No single mechanism covers every failure in the table, so use three layers with different trade-offs:

```text
                    frequency   retention    location               restores
Layer 1  snapshots     hourly     2 days     same region (CSI)      whole volume, fast
Layer 2  logical       hourly    30 days     off-cluster object     single files, DBs,
         + files                 + monthly   storage, other account   whole tenant
Layer 3  immutable     daily     1 year      other region,          everything, slowly
         copy                                object lock / WORM
```

That's the old 3-2-1 rule (three copies, two media, one off-site) adapted to Kubernetes.

#### Layer 1: CSI volume snapshots

Kubernetes `VolumeSnapshot`s are cheap, fast and incremental on most cloud storage.[^21] They're your first restore option for node, zone and "it broke ten minutes ago" problems. Kubernetes has no built-in snapshot schedule, so let Velero (or a small CronJob) create them:

```yaml
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: books-hourly
  namespace: velero
spec:
  schedule: "0 * * * *"
  template:
    labelSelector:
      matchExpressions:
        - { key: tenant, operator: Exists }   # every resource the overlays label with tenant=<id>
    snapshotVolumes: true
    snapshotMoveData: false     # keep snapshots on the storage system: fast, same region
    ttl: 48h
```

Snapshots that stay on the storage system share its fate: if the region or the cloud account goes, so do they. That's what layer 2 is for.

#### Layer 2: logical database copies and file backups, off-cluster

A small sidecar in each tenant pod copies the SQLite databases consistently, checks them and pushes everything to an object storage bucket with restic. As a sidecar, it shares the pod's volume without fighting the `ReadWriteOnce` access mode, which a separate CronJob scheduled on another node would (see [multi-container pods]({{< relref "20261117_multi-container-pods.md" >}}) for the pattern).

```sh
#!/bin/sh
# backup.sh: runs in the sidecar, same pod as calibre-server
set -eu
STAGE=/backup-stage
INTERVAL="${BACKUP_INTERVAL:-3600}"

while true; do
  mkdir -p "$STAGE" && find "$STAGE" -mindepth 1 -delete

  # 1. Consistent copies of every SQLite database except the rebuildable FTS index
  find /data -type f \( -name '*.db' -o -name '*.sqlite' \) ! -name 'full-text-search.db' |
  while read -r db; do
    out="$STAGE/$(echo "${db#/data/}" | tr '/' '_')"
    sqlite3 -readonly "$db" ".backup '$out'"
    [ "$(sqlite3 "$out" 'PRAGMA integrity_check')" = "ok" ] \
      || { echo "integrity check failed: $db" >&2; exit 1; }
  done

  # 2. Files plus the copies; skip the live databases, caches and indexes
  restic backup --host "$TENANT" --tag calibre \
    --exclude '/data/**/*.db' --exclude '/data/**/*.db-journal' \
    --exclude '/data/**/*.sqlite' --exclude '/data/**/*.sqlite-journal' \
    --exclude /data/cache --exclude /data/logs \
    /data "$STAGE"

  date +%s > /tmp/last-success     # exported as a metric, see "Monitoring backups"
  sleep "$INTERVAL"
done
```

```yaml
# added to the Deployment's containers
- name: backup
  image: registry.example.com/calibre-backup:1.0   # sqlite3 + restic
  command: ["/backup.sh"]
  env:
    - { name: TENANT, valueFrom: { fieldRef: { fieldPath: metadata.namespace } } }
    - { name: RESTIC_REPOSITORY, value: "s3:https://s3.eu-central-1.example.com/books-backup/$(TENANT)" }
    - { name: RESTIC_CACHE_DIR, value: /tmp/restic-cache }   # the root filesystem is read-only
  envFrom:
    - secretRef: { name: backup-credentials }        # RESTIC_PASSWORD, append-only S3 keys
  securityContext:
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    capabilities: { drop: ["ALL"] }
  resources:
    requests: { cpu: 10m, memory: 64Mi }
    limits:   { memory: 256Mi }
  volumeMounts:
    - { name: data, mountPath: /data, readOnly: true }  # the backup can never damage the library
    - { name: tmp,  mountPath: /backup-stage, subPath: backup-stage }
    - { name: tmp,  mountPath: /tmp, subPath: tmp }
```

Some details matter:

- **Mount the library read-only** in the sidecar. Whatever goes wrong in the backup, it can't corrupt the data. The cost is that if a crash left a hot journal behind, `sqlite3 -readonly` can't roll it back and the backup fails until calibre has opened the database again, which is what you want to be alerted about anyway.
- **One restic repository per tenant**, each with its own password. That keeps restores and deletions per tenant, and it makes **crypto-shredding** possible: to honor a GDPR erasure request across a year of immutable backups, destroy the tenant's repository password, and the encrypted data that remains becomes unreadable. restic's key files live inside the repository, so in an object-locked bucket you can't delete them; what makes the data unreadable is that the password is gone. That only works if the password exists solely in your secret manager (and its backups, which need the same retention rule). Write that into your retention policy.
- **Append-only credentials.** The sidecar's S3 keys can write new objects but not delete them, so a compromised tenant pod can't destroy its own history. One exception: restic creates and removes lock files under `locks/` on every run, so allow `DeleteObject` on that prefix only, or restic fails or leaves stale locks behind. (restic's rest-server has a proper `--append-only` mode if you'd rather not hand-craft the IAM policy.) Pruning old snapshots (`restic forget --prune`) runs from a separate job with full delete permissions that never runs inside tenant pods.
- **Use a different cloud account** (or at least a different project and IAM boundary) for the backup bucket than for the cluster.
- Restic deduplicates, so book files that never change cost almost nothing per hourly run. The hourly cost is basically the database copies.

Velero can do this job too: with `snapshotMoveData: true`, it takes a CSI snapshot and uploads the snapshot's contents to object storage with Kopia, which is consistent because it reads from the snapshot rather than the live volume.[^22] Its older file-system backup reads the live volume and is less consistent, so prefer data movement when your CSI driver supports snapshots.[^23] The trade-off: Velero backs up whole volumes and Kubernetes resources and is great for "restore the whole tenant elsewhere", while the sidecar gives you checked, per-file, per-database history. Many setups use Velero for layers 1 and 3 and the sidecar for layer 2.

#### Layer 3: immutable, off-site copies

Replicate the backup bucket to a second region with **object lock** (WORM) enabled in compliance mode, so nobody, including you with stolen admin credentials, can delete or overwrite objects until their retention expires. Daily is enough. This is the copy you restore from after a ransomware incident or a deleted cloud account, and the one you hope never to use.

#### Optional: near-zero RPO for metadata with Litestream

Hourly copies mean a failure can lose up to an hour of reading positions, highlights and metadata edits. Book files rarely change after upload, so for most users that's the part that matters. **Litestream** streams SQLite changes to object storage about once a second.[^24]

It has requirements that need care with calibre:

- Litestream only works with **WAL mode** and switches the database to it if it isn't already.[^24] calibre doesn't use WAL by default, so you're running calibre in a configuration it isn't tested in. It should work, because WAL is a property of the file and transparent to applications, but test it seriously first.
- Litestream controls **checkpointing**. Under very heavy write load, an application's own checkpoints can make it miss changes, and it recovers by taking a fresh snapshot.[^24] calibre's write load is tiny, so this shouldn't matter.
- Only one replicator may write to a given replica location.[^24] With one pod per tenant, that's natural.
- After a restore, run `PRAGMA integrity_check` before you put the database back into service.[^24]
- It breaks the read-only backup sidecar. In WAL mode, even readers need to write the `-shm` file next to the database, so `sqlite3 -readonly` on a read-only mount fails.[^19] Mount `/data` read-write in the sidecar (and lose that safety net), or let Litestream's replica take over the role of the hourly database copies. Either way, add `*-wal` and `*-shm` to the restic excludes.

Offer it as the Premium tier's metadata RPO, and keep layers 1–3 in place regardless. Litestream doesn't cover book files or the notes folder.

### calibre's own safety nets

Before you reach for backups, check whether calibre already has what you need:

- **The trash.** calibre moves deleted books into a `.caltrash` folder inside the library and keeps them there for a configurable number of days before deleting them for good. Most "I deleted something" tickets end here.
- **Per-book `metadata.opf` files.** Every book folder contains an OPF with its metadata. If `metadata.db` is lost, `calibredb restore_database --really-do-it` (the flag is required) rebuilds it by scanning the library folders, and since 9.18 it exits non-zero on failure, so it works in scripts.[^4] It's a last resort: the OPFs are written in the background and can lag behind the database, and data stored only in the database (such as annotations) may not come back.

### Restore runbooks

Write these down before you need them, and practice them. A few common ones:

**A user deleted a book.** Check `.caltrash` first. The Content server doesn't document a way to restore from the trash in the browser, so either copy the files out of `.caltrash` and re-add them, or open a copy of the library in desktop calibre and use its trash dialog. If the book isn't in the trash, restore its folder from restic to a scratch directory and re-add it through the server with the service account:

```bash
restic -r "$REPO" restore latest --target /tmp/r \
  --include "/data/library/Terry Pratchett/Guards! Guards! (42)"
printf %s "$SVC_PASSWORD" | \
  calibredb --with-library "http://localhost:8080/#library" --username svc --password '<stdin>' \
  add "/tmp/r/data/library/Terry Pratchett/Guards! Guards! (42)/"*.epub
```

The book gets a new ID, so reading positions tied to the old ID don't come back unless you restore the database too.

**`metadata.db` is corrupted** (calibre errors on start, or `integrity_check` fails):

```bash
kubectl -n books-alice scale deploy/calibre --replicas=0        # stop the only writer
kubectl -n books-alice apply -f restore-pod.yaml                # debug pod mounting the PVC
kubectl -n books-alice exec -it restore -- sh
  cd /data/library
  mv metadata.db metadata.db.corrupt
  # A leftover journal belongs to the corrupt database. If it stays, SQLite would
  # "roll it back" into the restored file on the next open and corrupt that too.
  [ ! -e metadata.db-journal ] || mv metadata.db-journal metadata.db-journal.corrupt
  restic -r "$REPO" restore latest --target /tmp/r --include /backup-stage
  cp /tmp/r/backup-stage/library_metadata.db metadata.db
  sqlite3 metadata.db 'PRAGMA integrity_check'                  # must print: ok
kubectl -n books-alice delete pod restore
kubectl -n books-alice scale deploy/calibre --replicas=1
```

Books added after that backup are on disk but missing from the restored database. Find them by comparing the book folders against `calibredb list`, and re-add them, or use `restore_database` if the gap is large. Tell the user what time you restored to.

**A tenant's volume is lost or a namespace was deleted.** If the `PersistentVolume` survived thanks to `Retain`, rebind it to a new PVC. Otherwise restore the tenant from the newest Velero backup:

```bash
velero backup get | grep books-hourly | head -3
velero restore create --from-backup books-hourly-20261205030000 --include-namespaces books-alice
```

If you take snapshots without Velero, create the PVC from a `VolumeSnapshot` instead:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: calibre-data
  namespace: books-alice
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: ssd-retain
  resources:
    requests: { storage: 25Gi }
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: calibre-data-2026120503    # the snapshot to restore from
```

Then re-apply the tenant's overlay from Git.

**The cluster or region is gone.** Build a new cluster with your infrastructure as code (see [CI/CD for infrastructure as code]({{< relref "20261116_cicd-for-infrastructure-as-code.md" >}})), install the platform pieces (Gateway, cert-manager, Velero) from Git, restore tenant volumes from the off-site copies (Velero restore, or empty PVCs filled by a restore job that runs `restic restore`), apply all tenant overlays, and repoint DNS. With 200 tenants, this takes hours, mostly spent copying data. Script it, and measure how long it actually takes.

### Testing restores

A backup you haven't restored is a hope, not a backup. Automate the test:

1. Every night, a job picks a random tenant and restores their latest restic snapshot into a scratch namespace.
2. It runs `PRAGMA integrity_check` on every restored database and compares `calibredb list` counts and a sample of file checksums with production.
3. It starts a calibre-server on the restored copy and fetches `/opds` with a test user.
4. It reports success or failure, records how long the restore took, and deletes the namespace.

Once a quarter, do a full disaster recovery exercise into a fresh cluster in the other region. The first one usually finds a missing secret.

### Monitoring backups

Alert on facts, not on job exit codes:

| Signal | Alert when |
|---|---|
| Age of the newest successful backup, per tenant | Older than 2× the backup interval |
| Age of the newest snapshot, per volume | Older than 2 h |
| Result of the nightly restore test | Failed, or restore time above your RTO |
| Size of each tenant's backup | Drops sharply (lost data?) or grows abnormally (abuse?) |
| `integrity_check` result in the sidecar | Anything other than `ok` |

The sidecar writes a timestamp on success, which you can expose as a Prometheus gauge with a tiny exporter or a textfile collector. Ship the alerts to the same place as everything else (see the [EFK post]({{< relref "20261120_intro-to-logging-with-the-efk-stack.md" >}}) for the logging side).

### High availability

calibre-server can't run active-active. `metadata.db` allows exactly one writer, there's no clustering, and two servers on one library is the fastest way to corrupt it. **High availability here means making the single instance come back quickly**, not running several of it. For an ebook service that's acceptable: users can keep reading books they've already opened while the server is briefly down, since offline reading caches them in the browser (with HTTPS),[^1] and nobody loses money because their library was unreachable for three minutes.

What actually happens for each failure:

| Failure | What happens | Recovery | Typical RTO | RPO |
|---|---|---|---|---|
| Container crash or OOM kill | kubelet restarts it | Automatic | Seconds | 0 |
| Node drain (maintenance) | Pod stops, volume detaches and attaches elsewhere | Automatic | 1–2 min | 0 |
| Node crash | Pod stuck `Terminating`, volume still attached | Fence the node, then automatic | Minutes, or until someone acts | 0 |
| Zone outage, zonal disk | Volume unreachable | Restore snapshot in another zone | 30–60 min | Snapshot interval |
| Zone outage, regional disk | Volume replicated to a second zone | Force attach in the other zone | Minutes | 0 |
| Region or cluster loss | Everything gone | Rebuild and restore from off-site | Hours | Off-site interval |

The RTOs are rough figures to plan with. Measure your own.

#### Node failures and the RWO trap

When a node crashes instead of draining, Kubernetes can't confirm that the pod has stopped. It marks the pod for deletion, but the pod stays `Terminating`, the volume stays attached to the dead node, and the replacement pod fails with a `Multi-Attach error` until something intervenes.[^25] This is deliberate: if the node were only cut off from the network, a second pod writing to the same disk would corrupt it. For SQLite, that protection is exactly what you want.

The supported way out is the **non-graceful node shutdown** feature: once you are *sure* the node is down, taint it with `node.kubernetes.io/out-of-service`. Kubernetes then force-deletes its pods and detaches their volumes so they can be attached elsewhere:[^26][^27]

```bash
# Only after confirming the node is really off (cloud console, IPMI, hypervisor):
kubectl taint node worker-3 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
# ...pods move, volumes re-attach...
# When the node is repaired and back:
kubectl taint node worker-3 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-
```

"Sure" is the important word. Taint a node that is still running and you get two writers on one database. In the cloud, the node auto-repair or cloud controller usually deletes the VM, which ends the problem. On premises, automate it only together with real fencing (powering the node off through its management controller), or keep it as a manual, paged step. Some storage systems automate this: Longhorn, for example, can force-delete pods on a node that's down so their volumes are released.[^28]

Don't add a `PodDisruptionBudget` to a single-replica tenant. With `minAvailable: 1`, it blocks every node drain forever. Accept a minute of downtime during maintenance, drain nodes one at a time, and do it in a quiet hour.

#### Zone failures

A normal cloud block volume lives in one zone. If the zone goes down, the volume goes with it, and your options are to wait or to restore a snapshot into another zone (cloud snapshots are usually stored outside the zone, so this works, with the snapshot interval as RPO).

For tenants who pay for better, use storage that replicates across zones synchronously:

- **GKE regional persistent disks** replicate synchronously between two zones in a region.[^29] A StorageClass with `replication-type: regional-pd` creates them, and `allowedTopologies` restricts which two zones are used.[^30] GKE's **Stateful HA Operator** automates failover: it detects the node failure, detaches the disk and attaches it in the healthy zone. Note that it works with StatefulSets, so for these tenants you'd switch the Deployment to a single-replica StatefulSet. The application is still unavailable while the pod moves.[^29]
- **Azure** offers zone-redundant (ZRS) managed disks with a similar effect.
- **AWS EBS** volumes are zonal, so zone failover there means restoring from snapshots.
- **On premises**, replicated block storage such as Ceph RBD or Longhorn keeps copies on several nodes or racks.

Regional storage costs more, roughly double for the disk plus cross-zone traffic, which is why it fits a premium tier rather than the default.

Remember that synchronous replication copies corruption and deletions too. It changes your RTO for zone failures, not your need for backups.

#### Region failures

Running a warm standby in a second region doesn't pay off for a service like this. Treat a region failure as disaster recovery: rebuild from Git, restore from the off-site layer, change DNS. Your RTO is however long that takes (measure it in the quarterly exercise) and your RPO is the age of the newest off-site copy. Use DNS records with short TTLs for tenant hostnames so the switch takes effect quickly.

#### The rest of the platform

The tenant pods are the hard part, but they aren't the only single points of failure:

- Run the **Gateway / ingress** with at least two replicas across zones, with a `PodDisruptionBudget` there, since it's stateless.
- Run **oauth2-proxy** (if you use it) the same way. If it goes down, every tenant goes down.
- Make the **control plane** highly available or at least degrade gracefully: existing tenants must keep working when signup or billing is down.
- Keep the **container registry** close and mirrored. A node replacement that can't pull the calibre image turns a 2-minute failover into an outage.

#### Upgrades are the most common outage

In practice, most downtime and most data scares come from your own changes, not hardware. calibre upgrades its database schema when a newer version opens a library, and older versions can't necessarily open it afterwards. So treat each calibre upgrade as a one-way door:

1. Take a snapshot and a logical backup of the tenant immediately before the upgrade (a Velero backup triggered by your rollout pipeline, or a pre-sync hook in Argo CD).
2. Roll out to an internal canary tenant, then a small percentage of tenants, then everyone, with time in between to catch errors.
3. "Rollback" means restoring the pre-upgrade backup *and* the old image together, not just changing the image tag back.

With `strategy: Recreate`, every upgrade is a short outage for that tenant. Tell users about maintenance windows, and roll tenants in batches so support tickets don't all arrive at once.

## Security hardening

A multi-tenant ebook service accepts arbitrary files from users and feeds them to complex parsers. That deserves some respect:

- **Patch quickly.** In 2026 alone, calibre fixed path traversal bugs in its CHM and EPUB input handling (CVE-2026-25635, CVE-2026-25636) and in RB input (CVE-2026-30853), all triggered by malicious ebook files.[^4] Version 9.2.1 stopped the Content server from running template-based searches, because they were unsafe with unauthenticated users.[^4] Watch the changelog and roll updates through a canary tenant first.
- **Isolate conversion.** This is the real argument for model 3. A path traversal in a converter running in Alice's container can only reach Alice's volume. Add the container hardening from the Deployment above (non-root, read-only root filesystem, no capabilities, seccomp) and see the [process isolation post]({{< relref "20261123_process-isolation-in-linux-and-containers.md" >}}) for what each of those buys you.
- **Limit resources.** Memory limits, a `sizeLimit` on the scratch `emptyDir`, `--max-job-time` and `--worker-count`.
- **TLS everywhere** at the proxy. The manual recommends HTTPS for remote access anyway, and offline reading depends on it.[^1]
- **Rate-limit login** at the proxy. calibre's own `--ban-after` sees only the proxy's address, so behind a proxy it would lock out everyone at once.
- **Restrict egress** to DNS and your backup endpoint, plus metadata sources only for tenants who need online metadata download.
- **Log access** (`--access-log`) and ship logs centrally, so you can answer "who downloaded what" when you need to.

## Calibre-Web, Calibre-Web Automated and other alternatives

You don't have to use calibre's own server as the front end. **Calibre-Web** is a separate Flask app that reads a calibre `metadata.db` and adds several things a SaaS wants: LDAP, Google and GitHub OAuth and reverse-proxy authentication, public user registration, fine-grained per-user permissions, hiding content per user by category or custom column, sending books to e-readers, and Kobo sync.[^9] Kobo sync works by giving each user a token-based API endpoint that their Kobo talks to instead of (or in addition to) the Kobo store.[^10]

**Calibre-Web Automated** (CWA) builds on Calibre-Web and bundles calibre's tools, with automatic import from a watch folder, automatic conversion and metadata enforcement. It's actively maintained, with releases in the 4.0.x series during 2026.[^11] Its Kobo integration can sync only selected shelves, and removing a book from a sync shelf removes it from the device on the next sync.[^12] **Autocaliweb**, a fork of both, adds support for generic OIDC providers.[^13]

The catch for multi-tenancy is the same as before: Calibre-Web serves **one library** per instance, and all its users share it. Per-user content hiding is a visibility filter, like model 1. For real per-tenant libraries, you still run one instance per tenant, and the Kubernetes layout above applies unchanged; only the container and the probes differ.

| | calibre-server | Calibre-Web / CWA |
|---|---|---|
| Libraries per instance | Many, with per-user access | One |
| Auth | Built-in Basic/Digest | Built-in, LDAP, OAuth, proxy header, OIDC (Autocaliweb) |
| Self-registration | No | Yes |
| Browser reader | Very good, position and highlight sync | Good |
| Kobo sync, send to e-reader | No | Yes |
| Editing and conversion | Full calibre | Good; CWA adds automation |
| Maintained by | calibre upstream | Separate projects |

If your users are mostly Kobo owners or you need self-registration without writing a control plane, Calibre-Web or CWA per tenant is a better front end. If you want the best browser reader, multiple libraries per instance and upstream support, stay with calibre-server.

If you don't need calibre's metadata model at all, standalone servers such as **Kavita** (strong for comics and manga, multi-user with age restrictions) don't depend on `metadata.db` at all.[^14]

## The legal side

Running this for yourself and your family is one thing. Offering it to the public means you host files other people upload, most of which are copyrighted. I'm not a lawyer, and this isn't legal advice, but these are the questions to answer before you open signups:

- **Hosting liability.** In the US, the DMCA safe harbor for user-uploaded content depends on having a designated agent and acting on takedown notices.[^15] In the EU, the Digital Services Act sets similar notice-and-action duties for hosting services.[^16] A strictly private library (no sharing between tenants, no public links) is a much easier position than anything that lets users share books with each other.
- **DRM.** calibre doesn't remove DRM, and your service shouldn't help users do it. Make "DRM-free books you own" part of your terms.
- **Personal data.** Reading history, highlights and library contents are personal data and can be sensitive. Data location, processors, deletion and export all apply; see [DSGVO for cloud architects]({{< relref "20261120_dsgvo-for-cloud-architects.md" >}}).
- **Licensing.** calibre and Calibre-Web are GPLv3. Running them, even modified, as a network service doesn't oblige you to publish source; that's the gap the AGPL was written to close.[^17] If you *distribute* your modified container image, the GPL's source obligations apply.

## Cheat sheet

```text
Library          folder + metadata.db (SQLite) + per-book metadata.opf
Server           calibre-server --enable-auth --auth-mode basic --userdb users.sqlite LIB...
Users            calibre-server --userdb DB --manage-users -- add|remove|list|chpass USER
                 ... -- readonly USER set|reset|toggle|show
                 ... -- libraries --action allow|block|allow-all|per-library|show USER [LIB ...]
                 ... -- libraries --action per-library USER LIB 'tags:"=kids"'
Tenancy          1 shared library + search restriction → one household only
                 2 library per tenant, one server      → small trusted groups, restart to add
                 3 server per tenant                   → anything public or paid
SQLite rules     one writer per library · replicas: 1 · strategy: Recreate · RWO block storage · no NFS
Hardening        non-root · read-only rootfs · drop ALL · memory limit · --max-job-time · --worker-count
                 TLS + login rate limit at proxy · NetworkPolicy · patch fast (2026 CVEs in CHM/EPUB/RB input)
Never            --trusted-ips behind a proxy · --enable-local-write · two calibres on one library
                 --ban-after behind a proxy (bans the proxy) · calibredb --library-path on a live library
Probes           tcpSocket (HTTP / returns 401 with auth)
Backups          L1 CSI snapshots hourly · L2 sidecar: sqlite3 .backup + integrity_check + restic, off-cluster
                 L3 immutable off-site (object lock) · per-tenant repo key (crypto-shred) · skip FTS db, cache
                 don't forget users.sqlite · check .caltrash first · restore_database is the last resort
                 restic: delete allowed on locks/ only · RESTIC_CACHE_DIR · move stale -journal aside on restore
DR / HA          HA ≠ backup · no active-active · node crash → fence, then out-of-service taint
                 zone → regional disk (premium) or snapshot restore · region → rebuild from Git + off-site
                 no PDB on single replicas · snapshot before every calibre upgrade · test restores nightly
SSO              edge proxy (oauth2-proxy) · keep Basic auth path for OPDS
Alternatives     Calibre-Web / CWA: OAuth/LDAP/proxy auth, Kobo sync, one library per instance
```

## References

[^1]: [The calibre Content server](https://manual.calibre-ebook.com/server.html), calibre User Manual.
[^2]: [calibre-server(1)](https://manpages.debian.org/unstable/calibre/calibre-server.1.en_AU.html), Debian manual page.
[^3]: [manage_users_cli.py](https://github.com/kovidgoyal/calibre/blob/master/src/calibre/srv/manage_users_cli.py), calibre source code: non-interactive user management subcommands.
[^4]: [What's new](https://calibre-ebook.com/whats-new), calibre changelog: releases 9.0 to 9.20, Content server changes and 2026 security fixes.
[^5]: [Restricting users to virtual libraries](https://www.mobileread.com/forums/showthread.php?p=3948947), MobileRead forums, answer by calibre author Kovid Goyal.
[^6]: [SQLite Over a Network, Caveats and Considerations](https://www.sqlite.org/useovernet.html), SQLite documentation.
[^7]: [calibre for Linux](https://calibre-ebook.com/download_linux), official binary installer instructions.
[^8]: [oauth2-proxy configuration](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview), oauth2-proxy documentation: `--pass-basic-auth` and `--basic-auth-password`.
[^9]: [Calibre-Web](https://github.com/janeczku/calibre-web), project README.
[^10]: [Kobo Integration](https://github.com/janeczku/calibre-web/wiki/Kobo-Integration), Calibre-Web wiki.
[^11]: [Calibre-Web Automated](https://github.com/crocodilestick/Calibre-Web-Automated), project repository and releases.
[^12]: [Kobo Integration & Sync](https://github.com/crocodilestick/Calibre-Web-Automated/wiki/Kobo-Integration-&-Sync), Calibre-Web Automated wiki.
[^13]: [Autocaliweb](https://hub.docker.com/r/gelbphoenix/autocaliweb), project page and container image.
[^14]: [Kavita vs Calibre-Web](https://selfhosting.sh/compare/kavita-vs-calibre-web/), selfhosting.sh comparison, 2026.
[^15]: [17 U.S. Code § 512: Limitations on liability relating to material online](https://www.law.cornell.edu/uscode/text/17/512), Legal Information Institute.
[^16]: [Regulation (EU) 2022/2065 (Digital Services Act)](https://eur-lex.europa.eu/eli/reg/2022/2065/oj), EUR-Lex.
[^17]: [Why the Affero GPL](https://www.gnu.org/licenses/why-affero-gpl.html), GNU Project.
[^18]: [backend.py](https://github.com/kovidgoyal/calibre/blob/master/src/calibre/db/backend.py), calibre source code: database connection setup and busy timeout.
[^19]: [Write-Ahead Logging](https://www.sqlite.org/wal.html), SQLite documentation.
[^20]: [Using the SQLite Online Backup API](https://www.sqlite.org/backup.html) and [VACUUM INTO](https://www.sqlite.org/lang_vacuum.html#vacuuminto), SQLite documentation.
[^21]: [Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), Kubernetes documentation.
[^22]: [CSI Snapshot Data Movement](https://velero.io/docs/main/csi-snapshot-data-movement), Velero documentation.
[^23]: [File System Backup](https://velero.io/docs/main/file-system-backup/), Velero documentation.
[^24]: [Tips & Caveats](https://litestream.io/tips/), Litestream documentation.
[^25]: [Recovering applications with RWO storage](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.9/html/recovering_a_metro-dr_stretch_cluster/recovering-applications-with-rwo-storage), Red Hat OpenShift Data Foundation documentation.
[^26]: [Node Shutdowns: non-graceful node shutdown](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/#non-graceful-node-shutdown), Kubernetes documentation.
[^27]: [Detach volumes after non-graceful node shutdown](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/storage/ephemeral-storage-csi-vol-detach-non-graceful-shutdown), Red Hat OpenShift documentation.
[^28]: [Node Failure Management](https://documentation.suse.com/external-tree/en-us/cloudnative/storage/latest/en/high-availability/node-failure.html), SUSE Storage (Longhorn) documentation.
[^29]: [Increase stateful app availability with Stateful HA Operator](https://cloud.google.com/kubernetes-engine/docs/how-to/stateful-ha), Google Kubernetes Engine documentation.
[^30]: [Provisioning regional persistent disks](https://cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/regional-pd), Google Kubernetes Engine documentation.
[^31]: [auth.py](https://github.com/kovidgoyal/calibre/blob/master/src/calibre/srv/auth.py) and [http_request.py](https://github.com/kovidgoyal/calibre/blob/master/src/calibre/srv/http_request.py), calibre source code: the login ban is keyed on the connection's remote address; `X-Forwarded-For` is only recorded for the access log.
