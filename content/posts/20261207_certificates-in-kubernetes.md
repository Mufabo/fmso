---
title: "Certificates in Kubernetes: The Cluster's Own PKI"
date: 2026-12-07
draft: true
description: "Which certificates a Kubernetes cluster runs on and who uses them: the three kubeadm CAs, every file in /etc/kubernetes/pki, the kubeconfigs, kubelet client and serving certificates, the CSR API and its signers, expiry and renewal, CA rotation, revocation, monitoring and debugging, as of v1.37."
summary: "A Kubernetes cluster is held together by a dozen or more X.509 certificates that nobody looks at until one expires. Here is which certificate does what, how they are issued and renewed, and what to do when one runs out."
tags: ["kubernetes", "security", "tls", "x509", "pki", "kubeadm"]
categories: ["Programming"]
---

Every connection inside a Kubernetes control plane is TLS, and most of it is **mutual** TLS. The API server shows a certificate to kubectl, kubectl shows one back. The API server is a client of etcd and of every kubelet. The scheduler and the controller manager are clients of the API server. Each of those connections has its own certificate, signed by one of up to three certificate authorities, and each certificate has an expiry date.

That is a lot of PKI, and most of it is invisible. kubeadm generates it in one step during `kubeadm init`, renews it silently during upgrades, and you never think about it until, a year after a cluster was built and never upgraded, kubectl suddenly answers with `x509: certificate has expired or is not yet valid`.

This post is a map of that PKI. Several earlier posts touch parts of it: [how TLS works, with etcd as an example]({{< relref "20261105_tls-explained-etcd-https.md" >}}), [X.509 client certificates as an authentication method]({{< relref "20261121_authentication-in-kubernetes.md" >}}), [issuing user certificates with the CSR API]({{< relref "20261120_kubernetes-account-management.md" >}}), and [building every certificate by hand]({{< relref "20261120_kubernetes-the-hard-way.md" >}}). Certificates for your *workloads* (Ingress, Gateways, webhooks) are a different topic, covered in the [cert-manager post]({{< relref "20261120_intro-to-cert-manager-on-kubernetes.md" >}}). Here the subject is the certificates that the cluster itself runs on.

Everything here is based on Kubernetes v1.37 and a cluster built with kubeadm, the current release and the most common self-managed setup at the time of writing. Other installers use the same certificates under different file names.

## Why a cluster needs so many certificates

Kubernetes uses certificates for two separate jobs:

- **Server identity.** A client connecting to the API server, etcd or a kubelet checks that the server's certificate is signed by a CA it trusts and contains the name or IP it dialled. This is ordinary HTTPS.
- **Client identity.** The API server, etcd and the kubelet ask the *client* for a certificate too. For the API server, the certificate is also an authentication method: the Common Name (`CN`) becomes the user name and each Organization (`O`) becomes a group.[^1]

The second job is why a certificate in Kubernetes is more than an encryption detail. A certificate with `O=system:masters` is a cluster-admin credential that bypasses RBAC entirely, and it stays valid until it expires.

## The three certificate authorities

kubeadm creates three separate CAs, each with its own trust domain:[^2]

| CA | Files | Signs | Trusted by |
|---|---|---|---|
| **Kubernetes CA** | `pki/ca.crt`, `pki/ca.key` | API server serving cert, all client certs for the API server, kubelet certs | API server (`--client-ca-file`), kubelets, every kubeconfig, every Pod (via `kube-root-ca.crt`) |
| **etcd CA** | `pki/etcd/ca.crt`, `pki/etcd/ca.key` | etcd server and peer certs, etcd client certs | etcd (`--trusted-ca-file`, `--peer-trusted-ca-file`), API server (`--etcd-cafile`) |
| **Front proxy CA** | `pki/front-proxy-ca.crt`, `pki/front-proxy-ca.key` | the client cert the API server uses towards aggregated API servers | API server (`--requestheader-client-ca-file`), aggregated API servers such as metrics-server |

Why three and not one? Because trust in a CA is trust in *everything it signs*. If etcd trusted the Kubernetes CA, any user certificate you ever issued for kubectl would also open a direct connection to etcd, where all Secrets live unencrypted unless you turned on encryption at rest. A separate etcd CA means only holders of etcd client certificates can talk to etcd: the API server, the etcd liveness probe, and you when you run `etcdctl` on a control plane node.

The front proxy CA exists for the same reason. An aggregated API server trusts requests that come with a valid front proxy client certificate *and* `X-Remote-User` / `X-Remote-Group` headers. It believes the headers because only the API server holds that certificate. If the front proxy certificate were signed by the main CA, any user certificate could pretend to be the API server and set those headers to whatever it liked.

There's also a key pair that isn't a certificate: `pki/sa.key` and `pki/sa.pub`. The API server signs [service account tokens]({{< relref "20261107_kubernetes-service-account-tokens.md" >}}) with `sa.key`, and everyone who checks them uses `sa.pub`. It has no expiry date, but you rotate it the same way: replacing it invalidates every token signed with the old key.

## Every file in /etc/kubernetes/pki

On a kubeadm control plane node:

```text
/etc/kubernetes/pki/
├── ca.crt, ca.key                          Kubernetes CA
├── apiserver.crt, .key                     API server serving cert (SANs!)
├── apiserver-kubelet-client.crt, .key      API server → kubelet client cert
├── apiserver-etcd-client.crt, .key         API server → etcd client cert
├── front-proxy-ca.crt, .key                front proxy CA
├── front-proxy-client.crt, .key            API server → aggregated APIs
├── sa.key, sa.pub                          service account token signing keys
└── etcd/
    ├── ca.crt, ca.key                      etcd CA
    ├── server.crt, .key                    etcd serving cert (client port 2379)
    ├── peer.crt, .key                      etcd ↔ etcd (peer port 2380)
    └── healthcheck-client.crt, .key        liveness probe client cert
```

And the connections they protect:

```text
client                    certificate it presents          server        CA that signed it
─────────────────────────────────────────────────────────────────────────────────────────
kubectl                   admin.conf                    ─▶ API server    Kubernetes CA
kube-scheduler            scheduler.conf                ─▶ API server    Kubernetes CA
kube-controller-manager   controller-manager.conf       ─▶ API server    Kubernetes CA
kubelet                   kubelet-client-current.pem    ─▶ API server    Kubernetes CA
API server                apiserver-kubelet-client.crt  ─▶ kubelet       Kubernetes CA
API server                apiserver-etcd-client.crt     ─▶ etcd          etcd CA
etcd                      etcd/peer.crt                 ─▶ etcd          etcd CA
API server                front-proxy-client.crt        ─▶ aggregated    front proxy CA
                                                           API server
```

In the other direction, the API server presents `apiserver.crt`, etcd presents `etcd/server.crt`, and the kubelet presents a serving certificate that is self-signed by default (more on that below).

A few of these deserve a closer look.

**`apiserver.crt`** is the one people regenerate most often, because its Subject Alternative Names (SANs) must contain every name and IP clients use to reach the API server: the node's IP, the `controlPlaneEndpoint`, the first IP of the Service CIDR (the `kubernetes` Service in `default`), and `kubernetes.default.svc.cluster.local` and friends. Connect through a name that isn't listed and you get `x509: certificate is valid for ..., not ...`. That's why the [load balancer post]({{< relref "20261122_load-balancer-for-the-kubernetes-api-server.md" >}}) and the [kubeadm post]({{< relref "20261122_deploy-kubernetes-cluster-with-kubeadm.md" >}}) both insist on adding the load balancer name to `apiServer.certSANs` before `kubeadm init`.

To see what a certificate actually contains:

```sh
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout \
  -subject -issuer -enddate -ext subjectAltName
```

**`apiserver-kubelet-client.crt`** has `O=kubeadm:cluster-admins` (older clusters: `system:masters`). The API server uses it for `kubectl logs`, `exec`, `port-forward` and metrics, which are all proxied to the kubelet.

**`etcd/healthcheck-client.crt`** lets the etcd static Pod's liveness probe query etcd's health without using the API server's credentials.

## The kubeconfig files

The control plane components that act as *clients* of the API server don't read their certificates from `pki/`. Their certificates are embedded, base64 encoded, in kubeconfig files in `/etc/kubernetes/`:[^2]

| File | Subject | What it is |
|---|---|---|
| `admin.conf` | `CN=kubernetes-admin, O=kubeadm:cluster-admins` | Your admin kubeconfig. The group is bound to `cluster-admin` through a ClusterRoleBinding |
| `super-admin.conf` | `CN=kubernetes-super-admin, O=system:masters` | Break-glass credential that bypasses RBAC. Only on the first control plane node |
| `controller-manager.conf` | `CN=system:kube-controller-manager` | kube-controller-manager |
| `scheduler.conf` | `CN=system:kube-scheduler` | kube-scheduler |
| `kubelet.conf` | `CN=system:node:<node>, O=system:nodes` | The kubelet. After bootstrap it points to a rotating file instead of embedding the cert |

The split between `admin.conf` and `super-admin.conf` came in kubeadm v1.29, and it matters. Before that, `admin.conf` was in `system:masters`, a group that RBAC never checks. You couldn't take its rights away without rotating the whole CA. Now the everyday admin credential gets its rights from a ClusterRoleBinding you can delete, and the RBAC-proof credential stays on one node for emergencies, such as someone deleting that binding.

To inspect the certificate inside any kubeconfig:

```sh
kubectl config view --raw --minify \
  -o jsonpath='{.users[0].user.client-certificate-data}' \
  | base64 -d | openssl x509 -noout -subject -enddate
```

Or ask the API server who it thinks you are:

```sh
kubectl auth whoami
```

## The kubelet's two certificates

Every kubelet has two certificates, and they are handled very differently.

### The client certificate: rotated automatically

The kubelet authenticates to the API server as `system:node:<nodename>` in group `system:nodes`. That identity is what the Node authorizer and the NodeRestriction admission plugin use to limit a kubelet to its own node's Pods, Secrets and Node object.

A new node doesn't start with that certificate. It goes through **TLS bootstrapping**:[^3]

1. `kubeadm join` gives the kubelet a short-lived **bootstrap token** (in group `system:bootstrappers`).
2. The kubelet generates a key pair and submits a `CertificateSigningRequest` with signer `kubernetes.io/kube-apiserver-client-kubelet`.
3. The `csrapproving` controller in kube-controller-manager **auto-approves** it, because the bootstrap group is allowed to create node client CSRs.
4. The `csrsigning` controller signs it with `ca.key`.
5. The kubelet writes the result to `/var/lib/kubelet/pki/kubelet-client-<timestamp>.pem` and points the symlink `kubelet-client-current.pem` at it.

From then on the kubelet **rotates its own client certificate** (`rotateCertificates: true`, the kubeadm default). Somewhere between 70% and 90% of the certificate's lifetime it submits a new CSR, this time as the node itself, which is auto-approved too, and swaps the symlink. That's why `kubeadm certs check-expiration` doesn't list `kubelet.conf`: kubeadm isn't responsible for it.

The catch: rotation only works while the node is running. A node that was powered off for longer than its certificate's lifetime comes back with an expired certificate and can't request a new one, because it can no longer authenticate. You'll see `x509: certificate has expired` in the kubelet log. The fix is to delete the old certificate, create a new bootstrap token and rejoin, or to issue a node certificate by hand.

### The serving certificate: self-signed unless you say otherwise

The kubelet also runs an HTTPS server on port 10250, which the API server connects to for logs, exec and metrics. By default the kubelet generates a **self-signed** certificate for it (`/var/lib/kubelet/pki/kubelet.crt`), signed by no CA anyone trusts.

That works only because kubeadm doesn't set `--kubelet-certificate-authority` on the API server, so the API server **doesn't verify kubelet serving certificates at all**. It's also why so many metrics-server installation guides tell you to add `--kubelet-insecure-tls`.

To fix it properly, set `serverTLSBootstrap: true` in the KubeletConfiguration. The kubelet then requests its serving certificate with the signer `kubernetes.io/kubelet-serving`. Those CSRs are **not** auto-approved. The controller manager can't check whether a node is really entitled to the IPs and DNS names it puts in the request. A compromised node could ask for a certificate for any name. So someone has to look:

```sh
kubectl get csr --field-selector spec.signerName=kubernetes.io/kubelet-serving
kubectl get csr <name> -o jsonpath='{.spec.request}' | base64 -d \
  | openssl req -noout -text | grep -A1 'Subject Alternative Name'
kubectl certificate approve <name>
```

This isn't a one-time chore at node join. With `serverTLSBootstrap: true` the kubelet also **rotates** its serving certificate as it nears expiry, and every rotation is another CSR that waits for approval. A cluster where someone approved the first round by hand works fine for most of a year. Then the serving certificates expire one by one, and `kubectl logs`, `exec` and metrics scraping fail on those nodes. So you automate approval with a controller that compares the requested SANs to the Node object's addresses. kubelet-csr-approver is a common choice.[^4] Once every kubelet has a CA-signed serving certificate, you can set `--kubelet-certificate-authority=/etc/kubernetes/pki/ca.crt` on the API server and drop `--kubelet-insecure-tls` from metrics-server.

## The CSR API and its signers

The `certificates.k8s.io/v1` `CertificateSigningRequest` resource is how anything in the cluster asks for a certificate. A CSR names a **signer**, and the built-in signers are:[^5]

| Signer | Purpose | Signed by kube-controller-manager? | Auto-approved? |
|---|---|---|---|
| `kubernetes.io/kube-apiserver-client` | Client certs for users and tools | Yes | No |
| `kubernetes.io/kube-apiserver-client-kubelet` | Kubelet client certs | Yes | Yes, for bootstrap and node identities |
| `kubernetes.io/kubelet-serving` | Kubelet serving certs | Yes | No |
| `kubernetes.io/legacy-unknown` | Old behaviour, no guarantees | No | No |

kube-controller-manager signs with whatever `--cluster-signing-cert-file` and `--cluster-signing-key-file` point to. On kubeadm, that's the Kubernetes CA. Certificates are valid for `--cluster-signing-duration` (default one year) unless the CSR asks for less with `spec.expirationSeconds` (minimum 10 minutes).

Two things make the CSR API sharp:

- **Approving is a security decision.** Approving a `kube-apiserver-client` CSR creates a credential for whatever user name and groups the requester wrote into it. The API server doesn't stop a CSR from asking for `O=system:masters`. Always decode and read the request before approving it, and limit who can approve. Approving takes two permissions: `update` on the subresource `certificatesigningrequests/approval`, and `approve` on the resource `signers`, scoped with `resourceNames` to a signer such as `kubernetes.io/kube-apiserver-client`. `signers` isn't a real object you can list. It exists only so RBAC can say *which* signers someone may approve for.
- **The certificate can't be revoked.** More on that below.

The [account management post]({{< relref "20261120_kubernetes-account-management.md" >}}) walks through issuing a user certificate with this API, and why OIDC is usually the better choice for people.

## How Pods trust the API server

Every namespace contains a ConfigMap called **`kube-root-ca.crt`**, published by the `root-ca-cert-publisher` controller. It holds the Kubernetes CA certificate. The projected service account volume mounts it into every Pod at:

```text
/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
```

That's how in-cluster clients such as client-go verify the API server when they connect to `https://kubernetes.default.svc`. It also means every Pod depends on that CA. Replace it without care, and every in-cluster controller and operator stops trusting the API server at once.

### Pod certificates and cluster trust bundles

Kubernetes v1.37 made two newer APIs generally available that move certificates closer to workloads:[^6]

- **ClusterTrustBundle** (`certificates.k8s.io/v1`) is a cluster-scoped object that holds CA certificates. A Pod can mount it with a `clusterTrustBundle` projected volume source, either by name or by signer name and label selector. It is a cleaner way to distribute private CA bundles than copying a ConfigMap into every namespace.
- **Pod certificates**: a `podCertificate` projected volume source makes the kubelet request an X.509 certificate for the Pod through a `PodCertificateRequest`, mount it, and refresh it before it expires. The certificate identifies the Pod, its namespace and its service account.

Kubernetes doesn't ship a signer for pod certificates yet, so you have to install one. Until there's a mature one, a [service mesh]({{< relref "20261125_service-meshes-on-kubernetes.md" >}}) or cert-manager's CSI driver is still the practical way to give workloads their own mTLS identities. But this is where things are heading: workload certificates as a native Kubernetes feature, with lifetimes measured in hours.

## Expiry and renewal

kubeadm issues the CA certificates for **ten years** and everything else for **one year**. Since kubeadm's `v1beta4` configuration (v1.31), you can change both with `certificateValidityPeriod` and `caCertificateValidityPeriod` in the ClusterConfiguration.[^2]

### Checking

```sh
sudo kubeadm certs check-expiration
```

The output looks roughly like this (shortened):

```text
CERTIFICATE                EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf                 Nov 22, 2027 10:04 UTC   349d            ca                      no
apiserver                  Nov 22, 2027 10:04 UTC   349d            ca                      no
apiserver-etcd-client      Nov 22, 2027 10:04 UTC   349d            etcd-ca                 no
...
CERTIFICATE AUTHORITY      EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
ca                         Nov 20, 2036 10:04 UTC   9y              no
etcd-ca                    Nov 20, 2036 10:04 UTC   9y              no
front-proxy-ca             Nov 20, 2036 10:04 UTC   9y              no
```

Run it on **every** control plane node. Each node has its own serving and client certificates, and they don't necessarily expire on the same day.

### Renewing

The easy way is to [upgrade the cluster]({{< relref "20261107_kubeadm-cluster-upgrade.md" >}}) at least once a year: `kubeadm upgrade apply` and `kubeadm upgrade node` renew all kubeadm-managed certificates on the node. A cluster that keeps up with Kubernetes releases, which ship roughly every four months, never sees an expired control plane certificate.

To renew without upgrading:

```sh
sudo kubeadm certs renew all
```

This rewrites the files on disk, signed by the same CAs. Some components pick up the new files on their own: the API server reloads its serving certificate and client CA bundle from disk, and etcd reloads its certificates for new connections. Others don't. The API server keeps presenting its old *outgoing* client certificates to etcd and the kubelets, and the controller manager and scheduler keep the certificate embedded in their kubeconfigs. The kubeadm documentation therefore says to restart all control plane Pods after renewing, because dynamic reload doesn't cover every component and certificate.[^2]

Since they're static Pods, you restart them by moving their manifests out of the directory the kubelet watches, waiting until the containers are gone, and moving them back:

```sh
sudo mkdir -p /etc/kubernetes/manifests-off
sudo mv /etc/kubernetes/manifests/*.yaml /etc/kubernetes/manifests-off/
# wait until kube-apiserver, kube-controller-manager, kube-scheduler and etcd
# no longer show up in `sudo crictl ps` (usually 20 seconds or so)
sudo mv /etc/kubernetes/manifests-off/*.yaml /etc/kubernetes/manifests/
```

The holding directory has to be *outside* `manifests/`. The kubelet tries to run every file it finds in there, so a `kube-apiserver.yaml.bak` next to the real manifest is a second API server Pod, not a backup.

On a multi-node control plane, do one node at a time so the API stays available. `admin.conf` is renewed too, so copy it to `~/.kube/config` again. Any other kubeconfig you made from the old one keeps the old certificate.

Renewal needs `ca.key` on disk. That's also why it works even after everything has expired: kubeadm signs the new certificates locally, without talking to the API server.

If your organisation's CA signs the cluster certificates and `ca.key` never touches the nodes (kubeadm's **external CA mode**), `kubeadm certs generate-csr` writes the CSRs for you to submit, and `check-expiration` shows those certificates as externally managed.

## Rotating a CA

Renewal keeps the CA. Rotating a CA replaces it, for example because `ca.key` leaked, the CA is reaching its ten-year end, or you're moving to an external CA. It's one of the most disruptive operations a cluster has, because everything trusts the CA: every kubeconfig, every kubelet, every Pod via `kube-root-ca.crt`, and every aggregated API and webhook that verifies client certificates.

There's no single command for it. The documented manual procedure works in phases, so nothing loses trust at any point:[^7]

1. Distribute a **bundle** containing both the old and the new CA certificate to everything that verifies (API server `--client-ca-file`, kubelets, kubeconfigs, `kube-root-ca.crt`), so both are trusted.
2. Switch the **signing** side (controller manager, kubeadm-issued certificates) to the new CA, and reissue every certificate.
3. Restart everything that caches the CA, including Pods that read `ca.crt` only at startup.
4. Once nothing uses an old-CA certificate any more, remove the old CA from the bundles.

Managed clusters wrap this in one operation: `gcloud container clusters update --start-credential-rotation` on GKE and `az aks rotate-certs` on AKS, both of which restart nodes and invalidate existing credentials.[^8] [^9] On a self-managed cluster, a ten-year CA is a reason to put a calendar reminder somewhere that will survive you changing jobs.

## Revocation: there isn't any

The API server doesn't check certificate revocation lists or OCSP for client certificates.[^1] A client certificate is valid until it expires, full stop. If one leaks:

- If its groups get their rights from RBAC bindings (such as `kubeadm:cluster-admins`), remove the binding or bind something else. The certificate still authenticates, but it can't do anything.
- If it's in `system:masters`, RBAC can't help. Your options are to wait for it to expire or to rotate the CA.

That's the real reason to keep client certificates for machines and break-glass access, to issue them with short lifetimes (`kubeadm kubeconfig user --client-name=alice --validity-period=24h`, or `expirationSeconds` on a CSR), and to give people [OIDC]({{< relref "20261121_authentication-in-kubernetes.md" >}}) instead. It's also why `super-admin.conf` should never leave the node it was created on. And it's why `/etc/kubernetes/` belongs in your [backups]({{< relref "20261117_kubernetes-backup-and-disaster-recovery.md" >}}), with the same protection as the most sensitive Secret you have: it contains the CA keys.

## Monitoring certificate expiry

`kubeadm certs check-expiration` only tells you something when you run it. Some better options:

- **API server metric** `apiserver_client_certificate_expiration_seconds`: a histogram of the remaining lifetime of client certificates the API server sees. A non-zero count in the low buckets means something is about to lose access. It only counts certificates that are actually used, so a break-glass kubeconfig in a vault or a backup job that runs once a month doesn't show up until the day someone needs it.
- **Kubelet metric** `kubelet_certificate_manager_client_ttl_seconds`: the remaining lifetime of each kubelet's client certificate. It catches nodes whose rotation silently stopped.
- **x509-certificate-exporter**: a Prometheus exporter that reads certificate files and kubeconfigs on the host, and certificates in Secrets.[^10] Point it at `/etc/kubernetes/` and `/var/lib/kubelet/pki/` on every node and alert at 30 days.

## Debugging certificate errors

| Error | Usual cause | Fix |
|---|---|---|
| `x509: certificate has expired or is not yet valid` | Expired cert, **or** the client's or server's clock is wrong | `kubeadm certs check-expiration`; check `timedatectl` on both ends. A clock that jumps makes valid certificates look expired, one of the reasons [`CAP_SYS_TIME` is dangerous]({{< relref "20261205_why-cap-sys-time-is-dangerous.md" >}}) |
| `x509: certificate is valid for A, B, not C` | Connecting via a name or IP missing from `apiserver.crt` | Add it to `certSANs`, delete `apiserver.{crt,key}`, `kubeadm init phase certs apiserver --config ...`, restart the API server |
| etcd fails to start or peers can't connect after a control plane node got a new IP | `etcd/server.crt` and `etcd/peer.crt` contain the node's old IP in their SANs (and the etcd member list does too) | Changing a control plane node's IP means reissuing its etcd and API server certificates and updating the etcd member. It's often easier to replace the node |
| `x509: certificate signed by unknown authority` | The kubeconfig's `certificate-authority-data` is from another cluster or an old CA | Get a fresh kubeconfig. Never "fix" it with `insecure-skip-tls-verify` ([why]({{< relref "20261111_kubeconfig-treat-like-a-shell-script.md" >}})) |
| `Unauthorized` after renewal | Still using a kubeconfig with the old, expired client cert | Copy the renewed `admin.conf` again |
| kubectl works, but `logs`/`exec` fail with TLS errors | API server ↔ kubelet: expired `apiserver-kubelet-client`, or the API server verifies kubelet serving certs that aren't signed by its CA | Renew; check `--kubelet-certificate-authority` and `serverTLSBootstrap` |
| Node `NotReady`, kubelet log shows expired certificate | Node was off longer than its client cert's lifetime, so rotation never ran | Remove the old cert from `/var/lib/kubelet/pki/` and rejoin with a new bootstrap token |
| API server can't reach etcd after renewal | API server not restarted, still presenting the old `apiserver-etcd-client` | Restart the API server static Pod |

To see the certificate a server actually presents, which isn't always the one on disk:

```sh
openssl s_client -connect k8s-api.lab.internal:6443 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -enddate -ext subjectAltName
```

Don't use this to check whether a renewal "took". The API server reloads `apiserver.crt` by itself, so you'll see the new expiry date right after `kubeadm certs renew`, even though its client certificates for etcd and the kubelets, and the controller manager's and scheduler's certificates, are still the old ones until you restart.

## Good practices

- **Upgrade at least once a year.** It renews every kubeadm-managed certificate as a side effect.
- **Monitor expiry** with metrics and alerts, not with an annual `check-expiration`.
- **Get the SANs right before `kubeadm init`.** Use a DNS name for `controlPlaneEndpoint` and list every name in `certSANs`.
- **Keep `super-admin.conf` on the node.** Use `admin.conf`, or better, personal OIDC identities, for daily work.
- **Issue short-lived client certificates**, and only to machines or for break-glass access. You can't revoke them.
- **Turn on `serverTLSBootstrap`** with an approver that checks the SANs, then make the API server verify kubelet serving certificates.
- **Treat `/etc/kubernetes/pki/*.key` like the crown jewels.** Back them up encrypted, restrict access to the control plane nodes, and know that whoever has `ca.key` can mint a cluster-admin.
- **Know where your ten-year CA ends**, and plan a rotation long before it does.

## Bottom line

A kubeadm cluster runs on three CAs, around a dozen certificates per control plane node, and two per kubelet. Kubernetes renews some of them on its own (kubelet client certificates), kubeadm renews others when you upgrade or ask it to, and some it leaves to you (kubelet serving certificates, CAs). Most outages come from not knowing which is which. Once you know, the whole PKI comes down to a short list: check expiry, upgrade regularly, restart after renewing, never hand out certificates you can't afford to have leaked, and protect the CA keys.

## References

[^1]: [Authenticating: X.509 client certificates](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#x509-client-certificates), Kubernetes documentation.
[^2]: [PKI certificates and requirements](https://kubernetes.io/docs/setup/best-practices/certificates/) and [Certificate Management with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/), Kubernetes documentation.
[^3]: [TLS bootstrapping](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/) and [Configure Certificate Rotation for the Kubelet](https://kubernetes.io/docs/tasks/tls/certificate-rotation/), Kubernetes documentation.
[^4]: [postfinance/kubelet-csr-approver](https://github.com/postfinance/kubelet-csr-approver), a controller that approves kubelet serving certificate CSRs after checking their SANs.
[^5]: [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/), Kubernetes documentation.
[^6]: [Kubernetes v1.37: Pod Certificates and Cluster Trust Bundles](https://kubernetes.io/blog/2026/08/28/kubernetes-v1-37-pod-certificates-and-cluster-trust-bundles/), Kubernetes blog; [KEP-3257: Cluster Trust Bundles](https://www.kubernetes.dev/resources/keps/3257/) and [KEP-4317: Pod Certificates](https://www.kubernetes.dev/resources/keps/4317/), Kubernetes Enhancement Proposals.
[^7]: [Manual Rotation of CA Certificates](https://kubernetes.io/docs/tasks/tls/manual-rotation-of-ca-certificates/), Kubernetes documentation.
[^8]: [Rotate your cluster credentials](https://cloud.google.com/kubernetes-engine/docs/how-to/credential-rotation), Google Kubernetes Engine documentation.
[^9]: [Certificate rotation in Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/certificate-rotation), Microsoft Learn.
[^10]: [enix/x509-certificate-exporter](https://github.com/enix/x509-certificate-exporter), Prometheus exporter for certificate expiration.
