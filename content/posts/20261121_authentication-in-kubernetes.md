---
title: "Authentication in Kubernetes"
date: 2026-12-09
draft: true
description: "How the Kubernetes API server works out who is making a request: users without user objects, X.509 client certificates, service account tokens, OIDC and structured authentication configuration, webhook token authentication, authenticating proxies, anonymous requests, kubeconfig credential plugins and kubelet authentication, as of v1.37."
summary: "Kubernetes has no user database, yet every request has to be tied to an identity. Here is how authentication works, which methods exist, how to configure them, and which ones to avoid."
tags: ["kubernetes", "security", "authentication", "oidc", "x509", "service-accounts"]
categories: ["Programming"]
---

Every request to the Kubernetes API server goes through three gates. **Authentication** works out who is asking. **Authorization** decides whether they may do what they ask. **Admission control** looks at the object and may change or reject it. The earlier post on [authorization]({{< relref "20261116_authorization-in-kubernetes.md" >}}) covered the second gate. This one is about the first.

Authentication in Kubernetes surprises people coming from other systems, because there is no `User` object. You can't `kubectl create user`. Kubernetes doesn't store passwords and doesn't keep a list of who exists. Instead it trusts a set of **authenticators** to tell it who a request comes from, and then forgets about it again until the next request.

This post covers what an identity looks like inside Kubernetes, how authenticators are combined, each authentication method in turn, the structured authentication configuration that replaced the `--oidc-*` flags, how clients get their credentials, the kubelet's own API, and the mistakes worth avoiding.

Everything here is based on Kubernetes v1.37, the current release at the time of writing.

## Where authentication fits

```text
request ─▶ authentication ─▶ authorization ─▶ admission ─▶ etcd
           "who are you?"    "may you do      "is this object
                              this?"           acceptable?"
```

Two status codes tell you which gate rejected a request:

- **`401 Unauthorized`** means authentication failed. The API server couldn't (or wouldn't) work out who you are, for example because your token expired or your certificate isn't signed by a trusted CA.
- **`403 Forbidden`** means authentication worked, but authorization said no. The API server knows exactly who you are; you just don't have the permission.

Keeping these apart saves a lot of debugging time. A `403` is never fixed by refreshing a token.

Like authorization, authentication happens **on every request**. There are no sessions on the API server. Each call carries its credential, and each call is authenticated again.

## Users without user objects

Kubernetes distinguishes two kinds of identity[^1]:

- **Normal users** are managed outside the cluster: by a certificate authority, an identity provider such as Entra ID, Okta, Keycloak or Google, or a cloud IAM system. Kubernetes has no objects for them, and you can't add them through the API.
- **Service accounts** are managed by Kubernetes. They are namespaced `ServiceAccount` objects, and the API server issues tokens for them. They are meant for workloads, not people.

A request that carries no credential at all can be treated as a third kind, an **anonymous** request (more on that below).

Whatever the method, a successful authenticator hands the rest of the API server the same small structure, called the **user info**:

| Field | Example | Notes |
| --- | --- | --- |
| username | `jane@example.com`, `system:serviceaccount:shop:ci` | A string. Kubernetes doesn't interpret it, except for the reserved `system:` prefix. |
| UID | `8b3c…` | Optional. More stable than the username, if the identity source provides it. |
| groups | `developers`, `system:authenticated` | A list of strings. |
| extra | `{"scopes": ["view"]}` | Optional key/value lists, passed through to authorizers and audit logs. |

That's the entire identity. Authorization only ever sees these four fields, which is why RBAC bindings name users and groups as plain strings. If your OIDC provider says the user is in the group `shop-team`, a RoleBinding to `shop-team` applies. Nothing checks that the group "exists" anywhere.

Every authenticated user is also put in the group **`system:authenticated`**. That makes it convenient, and dangerous: anything bound to `system:authenticated` applies to every identity in the cluster, including every service account.

## How authenticators are combined

The API server can run several authenticators at the same time, and normally does: at least one for service accounts and at least one for people[^1]. For each request, they are tried in turn, and **the first one that successfully authenticates the request wins**. The API server doesn't guarantee the order (the diagram below is only illustrative), you can't configure it, and the authenticators don't vote.

```text
             ┌──────────────┐   ┌──────────────┐   ┌──────────┐   ┌───────────┐
request ───▶ │ client cert  │──▶│ bearer token │──▶│  proxy   │──▶│ anonymous │──▶ 401
             │ (--client-ca)│   │ SA / OIDC /  │   │ headers  │   │ (if on)   │
             └──────┬───────┘   │ webhook/file │   └────┬─────┘   └─────┬─────┘
                    │           └──────┬───────┘        │               │
                    ▼                  ▼                ▼               ▼
                 user info          user info        user info   system:anonymous
```

A detail that matters: a request with an **invalid** credential is rejected with `401`, even if anonymous access is enabled[^1]. Anonymous only applies to requests that present no credential at all. A broken token doesn't silently downgrade you to anonymous.

## X.509 client certificates

The oldest and simplest method. You start the API server with `--client-ca-file`, and any client certificate signed by that CA is accepted[^1]:

- The certificate's **common name** (`CN`) becomes the username.
- Each **organization** (`O`) becomes a group.
- Since v1.34 (beta, on by default), a UID can be set with a dedicated OID, `1.3.6.1.4.1.57683.2`.

So a certificate with the subject `CN=jane,O=developers,O=shop-team` authenticates as user `jane` in the groups `developers`, `shop-team` and `system:authenticated`.

```bash
# Create a key and a CSR for jane
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=developers"
```

You don't need access to the CA key to get this signed. The **CertificateSigningRequest** API lets someone with the right permission approve it, and the controller manager signs it with the cluster CA[^6]:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64 of jane.csr>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400   # one day
  usages: ["client auth"]
```

```bash
kubectl apply -f jane-csr.yaml
kubectl certificate approve jane
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
```

Client certificates are how the control plane components, kubelets and the `kubeadm` admin kubeconfig authenticate. For people, they have one serious problem: **Kubernetes can't revoke them**. There is no CRL or OCSP checking; a certificate is valid until it expires[^1]. If a laptop with a year-long admin certificate is stolen, your options are waiting a year or rotating the cluster CA. If you use certificates for humans at all, keep them short-lived (hours or days, which `expirationSeconds` makes easy) and never put them in privileged groups.

Group membership is also baked into the certificate. Removing someone from `developers` means waiting for their certificate to expire.

## Bearer tokens

Most other methods send a token in the `Authorization` header:

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6...
```

What the token *is* depends on which authenticator recognises it.

### Static token file

`--token-auth-file` points at a CSV file of `token,user,uid,"group1,group2"` lines[^1]. Tokens never expire, and changing the list requires restarting the API server. It exists for bootstrapping and test clusters. Don't use it for anything else; a plaintext file of eternal credentials on every control plane node is not an identity system.

### Bootstrap tokens

Bootstrap tokens are short, expiring tokens stored as Secrets in `kube-system`, in the form `abcdef.0123456789abcdef`. They exist for one job: letting a new node authenticate just long enough to request its kubelet client certificate. `kubeadm join --token` uses them[^8]. The API server only accepts them with `--enable-bootstrap-token-auth`. They authenticate as `system:bootstrap:<token-id>` in the group `system:bootstrappers` (plus any extra groups set on the token), and the RBAC rules kubeadm creates let them submit CSRs for new nodes, which are then approved automatically.

### Service account tokens

Service account tokens are JWTs signed by the API server. A token for the service account `ci` in namespace `shop` authenticates as[^5]:

- username `system:serviceaccount:shop:ci`
- groups `system:serviceaccounts`, `system:serviceaccounts:shop` and `system:authenticated`

Modern service account tokens are **bound tokens**, issued by the **TokenRequest** API. They have:

- an **expiry** (one hour by default for Pods, renewed automatically by the kubelet; note that with `--service-account-extend-token-expiration`, on by default, the API server stretches tokens injected into Pods to up to a year so old clients that never reload their token keep working[^11]),
- an **audience**, so a token meant for one service isn't accepted by another,
- a **binding** to the Pod they were issued for, so they stop working when the Pod is deleted. Pod-bound tokens also record the node, and tokens can be bound directly to a Node object as well.

Pods get them through a projected volume, mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. You can request one by hand:

```bash
kubectl create token ci -n shop --duration=10m
```

The old style, a non-expiring token stored in a Secret of type `kubernetes.io/service-account-token`, is no longer created automatically. Auto-generated ones left over from older clusters are labelled invalid by the controller manager after a year without use, and deleted after another unused year[^12]. You can still create such a Secret by hand, but you almost never should. The post on [service account tokens]({{< relref "20261107_kubernetes-service-account-tokens.md" >}}) goes into the details.

The API server signs tokens with the key given by `--service-account-signing-key-file`, and verifies them with the keys in `--service-account-key-file`. Since v1.36, it can instead hand signing to an **external signer** such as a cloud KMS or an HSM, through a gRPC plugin listening on the local socket given by `--service-account-signing-endpoint`[^4][^11]. The private key then never touches the control plane's disk.

Because the API server publishes its OIDC discovery document and public keys (`/.well-known/openid-configuration` and `/openid/v1/jwks`), service account tokens can also be verified **outside** the cluster. This is how workload identity federation works on the major clouds: a Pod presents its Kubernetes-issued token to the cloud's STS and gets cloud credentials back, with no static keys involved.

## OpenID Connect

For people, the standard answer is **OpenID Connect (OIDC)**: use the identity provider your organization already has, with its single sign-on, MFA and offboarding.

The flow looks like this:

```text
┌──────┐  1. log in (browser)   ┌──────────────┐
│ user │ ─────────────────────▶ │   identity   │
│      │ ◀───────────────────── │   provider   │
└──┬───┘  2. ID token (JWT)     └──────┬───────┘
   │                                   │ 4. public keys (JWKS),
   │ 3. kubectl sends                  │    fetched and cached
   │    Authorization: Bearer <JWT>    │
   ▼                                   ▼
┌───────────────────────────────────────────┐
│              kube-apiserver               │
│ verify signature, issuer, audience, expiry│
│ map claims ─▶ username, groups, uid, extra│
└───────────────────────────────────────────┘
```

The important property: **the API server never talks to the identity provider during a request**, apart from fetching and caching its signing keys. It validates the JWT locally. That makes OIDC fast and robust, and it also means a token stays valid until it expires, even if the user is disabled at the provider in the meantime. Keep ID token lifetimes short.

### The old way: `--oidc-*` flags

For years, OIDC was configured with flags on `kube-apiserver`:

```bash
kube-apiserver \
  --oidc-issuer-url=https://login.example.com \
  --oidc-client-id=kubernetes \
  --oidc-username-claim=email \
  --oidc-username-prefix=oidc: \
  --oidc-groups-claim=groups \
  --oidc-groups-prefix=oidc:
```

This works, but it allows only **one** identity provider, offers almost no control over how claims become an identity, and every change needs an API server restart.

### The new way: structured authentication configuration

The **AuthenticationConfiguration** file fixes all of that. It went alpha in v1.29, beta in v1.30 and stable in v1.34[^2][^3]. You point the API server at it with `--authentication-config`, which can't be combined with any `--oidc-*` flag; if both are set, the API server refuses to start[^1].

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration

# Anonymous access only for health checks (see below).
anonymous:
  enabled: true
  conditions:
    - path: /livez
    - path: /readyz
    - path: /healthz

jwt:
  # Employees, from the corporate identity provider.
  - issuer:
      url: https://login.example.com
      audiences: ["kubernetes"]
    claimValidationRules:
      # Only accept tokens for our own domain.
      - expression: 'claims.hd == "example.com"'
        message: "only example.com accounts may log in"
      - expression: 'claims.email_verified == true'
        message: "email must be verified"
    claimMappings:
      username:
        expression: '"corp:" + claims.email'
      groups:
        expression: 'claims.groups.map(g, "corp:" + g)'
      uid:
        claim: sub
      extra:
        - key: "example.com/department"
          valueExpression: 'claims.department'
    userValidationRules:
      - expression: "!user.username.startsWith('system:')"
        message: "usernames may not use the reserved system: prefix"

  # CI pipelines, using the CI system's own OIDC tokens.
  - issuer:
      url: https://token.actions.githubusercontent.com
      audiences: ["https://k8s.example.com"]
    claimValidationRules:
      - expression: 'claims.repository_owner == "example-org"'
        message: "only workflows from example-org"
    claimMappings:
      username:
        expression: '"ci:" + claims.repository + ":" + claims.ref'
      groups:
        expression: '["ci:" + claims.repository]'
```

What this gives you over the flags:

- **Multiple issuers.** Here, employees log in through the corporate IdP while CI jobs authenticate with their own short-lived OIDC tokens, with no stored kubeconfig secret in the pipeline.
- **CEL everywhere.** `claimValidationRules` reject tokens based on any claim (`claims` is the decoded JWT). `claimMappings` build the username, groups, UID and extra fields with expressions, not just "take this claim and add a prefix". `userValidationRules` check the final user info (`user`) before it is accepted.
- **Several audiences** per issuer, with `audienceMatchPolicy: MatchAny`.
- **`discoveryURL`**, for when the discovery document is hosted somewhere other than the issuer URL, for example inside the cluster.
- **`certificateAuthority`**, to trust a private CA for the issuer's TLS endpoint.
- **`egressSelectorType`** (beta since v1.34), to reach the issuer through the cluster's egress proxy.
- **Automatic reload.** The API server watches the file and applies changes without a restart. Write it atomically (write a new file, then rename) so it never sees half a file.

**Prefix everything.** In the example, every username and group from the corporate IdP starts with `corp:` and every CI identity with `ci:`. Without prefixes, an IdP that lets users pick their own display name or create groups could hand someone the username `admin` or the group `cluster-admins`, and an RBAC binding meant for something else would suddenly apply. With prefixes, your RBAC says `corp:platform-team`, and nothing from another source can collide with it.

## Webhook token authentication

If your tokens aren't JWTs the API server can verify itself, it can ask an external service. With `--authentication-token-webhook-config-file`, the API server sends each unknown bearer token to the webhook in a **TokenReview**[^1]:

```json
{
  "apiVersion": "authentication.k8s.io/v1",
  "kind": "TokenReview",
  "spec": {
    "token": "opaque-token-from-the-client",
    "audiences": ["https://k8s.example.com"]
  }
}
```

and expects back:

```json
{
  "apiVersion": "authentication.k8s.io/v1",
  "kind": "TokenReview",
  "status": {
    "authenticated": true,
    "user": {
      "username": "jane@example.com",
      "uid": "42",
      "groups": ["developers"]
    }
  }
}
```

Results are cached (two minutes by default, `--authentication-token-webhook-cache-ttl`). Set `--authentication-token-webhook-version=v1`; the default is still `v1beta1`.

This is how some managed offerings map their cloud IAM identities to cluster users, and how you'd integrate an opaque-token system. The trade-off is the usual one for webhooks: a network call and an external dependency on the authentication path. Prefer OIDC when your identity provider speaks it.

The same TokenReview API also works the other way: any component can post a TokenReview to the API server to check whether a token is valid. That's how the kubelet and many in-cluster proxies authenticate callers using Kubernetes' own tokens.

## Authenticating proxy

The API server can also trust a **front proxy** that has already authenticated the user and passes the result in HTTP headers[^1]:

```bash
kube-apiserver \
  --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt \
  --requestheader-allowed-names=front-proxy-client \
  --requestheader-username-headers=X-Remote-User \
  --requestheader-group-headers=X-Remote-Group \
  --requestheader-extra-headers-prefix=X-Remote-Extra-
```

The headers are only believed if the request comes with a client certificate signed by `--requestheader-client-ca-file` (and, if set, with a CN in `--requestheader-allowed-names`). Otherwise anyone could send `X-Remote-User: admin`.

You meet this mechanism even if you never set up such a proxy yourself: it's how the API server talks to **aggregated API servers** such as metrics-server. The main API server authenticates the user, then forwards the request with these headers, signed with the front-proxy client certificate. Use a dedicated CA for it, never the cluster CA, or every client certificate in the cluster could pose as the proxy.

## Anonymous requests

A request with no credential at all becomes the user **`system:anonymous`** in the group **`system:unauthenticated`**, if anonymous access is enabled[^1]. It's enabled by default (for any authorization mode other than `AlwaysAllow`), mainly so that load balancers can call health endpoints.

Anonymous requests still go through authorization, so by default they can do very little. The risk is a single careless binding: grant anything to `system:anonymous` or `system:unauthenticated` and it is open to the internet if your API server is.

You have two options:

- **`--anonymous-auth=false`** turns it off entirely. Health checks then need a credential. (This flag can't be combined with an `anonymous` section in the AuthenticationConfiguration.)
- The **`anonymous`** section of the AuthenticationConfiguration (stable since v1.34) keeps it on but only for the paths you list, such as `/livez`, `/readyz` and `/healthz`, as in the example above. Requests to any other path without a credential get `401`. This is the better default for most clusters.

## Impersonation

Strictly speaking, impersonation isn't an authenticator. A user authenticates normally, then sets `Impersonate-User`, `Impersonate-Group`, `Impersonate-Uid` or `Impersonate-Extra-*` headers. If they have the `impersonate` permission for those values, the request is then handled as the impersonated identity[^9]:

```bash
kubectl get pods -n shop --as=jane --as-group=developers
```

This is a matter of authorization, so it's covered in the [authorization post]({{< relref "20261116_authorization-in-kubernetes.md" >}}), including the constrained impersonation that is beta since v1.36. For authentication, the point is: whoever may impersonate an identity effectively has its credentials.

## The client side: kubeconfig

On the client, the credentials live in a **kubeconfig** file. The `users` section says how to authenticate:

```yaml
users:
  # A client certificate
  - name: jane-cert
    user:
      client-certificate: /home/jane/.kube/jane.crt
      client-key: /home/jane/.kube/jane.key

  # A static bearer token
  - name: ci-token
    user:
      token: eyJhbGciOiJSUzI1NiIs...

  # An exec credential plugin (OIDC login)
  - name: jane-oidc
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - --oidc-issuer-url=https://login.example.com
          - --oidc-client-id=kubernetes
        interactiveMode: IfAvailable
```

The first two put a long-lived secret in a file on disk. The third is the one to prefer.

### Exec credential plugins

With **`exec`**, `kubectl` (or any client-go program) runs a command to get a credential whenever it needs one[^1]. The command prints an `ExecCredential` to standard output:

```json
{
  "apiVersion": "client.authentication.k8s.io/v1",
  "kind": "ExecCredential",
  "status": {
    "token": "eyJhbGciOiJSUzI1NiIs...",
    "expirationTimestamp": "2026-11-21T14:00:00Z"
  }
}
```

The client caches the credential until it expires or the API server answers `401`, then runs the plugin again. The plugin can return a token or a client certificate and key.

This is how every cloud provider's CLI plugs in (`gke-gcloud-auth-plugin`, `kubelogin` for AKS, `aws eks get-token`), and how you do OIDC on self-managed clusters: [kubelogin](https://github.com/int128/kubelogin)[^10] opens a browser for the IdP's login page, receives the ID token, caches and refreshes it, and hands it to `kubectl`. The kubeconfig itself then contains no secret at all, which makes it safe to share across a team.

Note that a kubeconfig with an `exec` section runs a command on your machine. Only use kubeconfig files from sources you trust.

## Checking who you are

When you're not sure which identity a request ends up as, ask the API server:

```bash
kubectl auth whoami
# ATTRIBUTE                                  VALUE
# Username                                   corp:jane@example.com
# UID                                        00u1a2b3c4
# Groups                                     [corp:developers corp:shop-team system:authenticated]
# Extra: example.com/department              [payments]
```

This uses the **SelfSubjectReview** API: the API server authenticates the request as usual and returns the resulting user info. It's the quickest way to check that your claim mappings and prefixes do what you think, before writing RBAC bindings against them.

For service accounts, `kubectl auth whoami --as=system:serviceaccount:shop:ci` (with impersonation rights), or running it from inside a Pod, shows the same.

## Authenticating to the kubelet

Each kubelet has its own HTTPS API on port 10250, for logs, exec, port-forwarding and metrics. It is a second front door into every node, and it needs the same care as the API server[^7]:

```yaml
# KubeletConfiguration
authentication:
  anonymous:
    enabled: false          # the --anonymous-auth flag defaults to true. Set it explicitly.
  webhook:
    enabled: true           # verify bearer tokens with a TokenReview
    cacheTTL: 2m
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt   # accept client certs from the cluster CA
authorization:
  mode: Webhook             # ask the API server with a SubjectAccessReview
```

With this, the kubelet accepts client certificates signed by the cluster CA (this is how the API server itself calls the kubelet, using `--kubelet-client-certificate`) and bearer tokens that it checks with a TokenReview. A kubelet started from a config file defaults to these safe settings, but the command-line flags still default to anonymous access and `AlwaysAllow`[^7]. `kubeadm` sets this up for you; hand-built clusters and some older distributions leave anonymous access on, which, combined with `AlwaysAllow` authorization, is a well-known route to running commands in any container on the node.

## Common pitfalls

| Pitfall | Why it hurts |
| --- | --- |
| Long-lived client certificates for people | Can't be revoked. A stolen file is valid until it expires, and group changes don't take effect until then. |
| Certificates in `system:masters` | Bypass authorization entirely, and can't be revoked except by rotating the CA. |
| Static token files | Plaintext, never expire, need a restart to change. |
| Long-lived service account token Secrets | Never expire and aren't bound to a Pod. They end up in CI variables and Git repositories. |
| OIDC without username and group prefixes | An identity from one source can collide with a name your RBAC uses for something else. |
| Mapping OIDC claims users can edit | If users can change a claim (display name, unverified email, self-service groups), they choose their own identity. |
| Long ID token lifetimes | The API server validates tokens locally, so disabling a user at the IdP doesn't stop a token that's already issued. |
| Anonymous access left fully open | One binding to `system:unauthenticated` exposes the API to anyone who can reach it. |
| Kubelet with anonymous authentication enabled | A second, often forgotten, unauthenticated entry point on every node. |
| Shared admin kubeconfigs | Every action in the audit log shows the same user, so you can't tell who did what. |

## Good practices

- **Use OIDC for people**, through your existing identity provider, configured with the **AuthenticationConfiguration** file rather than `--oidc-*` flags.
- **Prefix usernames and groups** from every external source, and only map claims the user can't change themselves.
- **Keep tokens short-lived**: short ID token lifetimes at the IdP, and an exec plugin such as kubelogin to refresh them, so kubeconfigs contain no secrets.
- **Use bound service account tokens** from the TokenRequest API for workloads, and federate them to cloud IAM instead of storing cloud keys in Secrets.
- **Authenticate CI with its own OIDC tokens** where the CI system supports it, instead of storing a kubeconfig in the pipeline.
- **Reserve client certificates** for control plane components, kubelets and a single break-glass admin credential kept offline. If people must use certificates, issue them through the CSR API with a short `expirationSeconds`.
- **Restrict anonymous access** to health endpoints with the `anonymous.conditions` setting, or turn it off.
- **Disable anonymous authentication on the kubelet** and use webhook authentication and authorization.
- **Give every person their own identity**, so the audit log means something.
- **Check with `kubectl auth whoami`** after any change to claim mappings, before writing RBAC against the result.

## Bottom line

- **Kubernetes has no user objects.** Authenticators turn a credential into a username, UID, groups and extras, and that is all authorization ever sees.
- **Several authenticators run side by side**; the first that recognises a credential wins. A bad credential is a `401`, a missing permission is a `403`.
- **Client certificates** are simple but can't be revoked. Keep them for components and break-glass access.
- **Service account tokens** are short-lived, audience-scoped and bound to their Pod, and since v1.36 they can be signed by an external KMS or HSM.
- **OIDC is the right choice for people.** The structured AuthenticationConfiguration (stable since v1.34) adds multiple issuers, CEL-based claim validation and mapping, scoped anonymous access and reload without a restart.
- **Webhook token authentication** and **authenticating proxies** cover the cases where the API server can't verify the credential itself.
- **On the client**, exec credential plugins keep long-lived secrets out of kubeconfig files.

## References

[^1]: [Authenticating](https://kubernetes.io/docs/reference/access-authn-authz/authentication/), Kubernetes documentation: authentication strategies, X.509 certificates, static tokens, OIDC, the AuthenticationConfiguration file, webhook token authentication, authenticating proxy, anonymous requests and client-go credential plugins.
[^2]: [KEP-3331: Structured Authentication Config](https://www.kubernetes.dev/resources/keps/3331/), Kubernetes Enhancement Proposal (alpha v1.29, beta v1.30, stable v1.34).
[^3]: [Kubernetes 1.30: Structured Authentication Configuration Moves to Beta](https://kubernetes.io/blog/2024/04/25/structured-authentication-moves-to-beta/), Kubernetes blog.
[^4]: [Kubernetes v1.36: ハル (Haru)](https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/), Kubernetes blog, and [KEP-740: Support external signing of service account tokens](https://www.kubernetes.dev/resources/keps/740/) (alpha v1.32, beta v1.34, stable v1.36).
[^5]: [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/), Kubernetes documentation.
[^6]: [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/), Kubernetes documentation.
[^7]: [Kubelet authentication/authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/), Kubernetes documentation.
[^8]: [Authenticating with Bootstrap Tokens](https://kubernetes.io/docs/reference/access-authn-authz/bootstrap-tokens/), Kubernetes documentation.
[^9]: [User Impersonation](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/), Kubernetes documentation.
[^10]: [int128/kubelogin](https://github.com/int128/kubelogin), kubectl plugin for Kubernetes OpenID Connect authentication.
[^11]: [kube-apiserver command-line reference](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/), Kubernetes documentation: `--service-account-extend-token-expiration` and `--service-account-signing-endpoint`.
[^12]: [Managing Service Accounts](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/), Kubernetes documentation: bound service account tokens and the legacy service account token cleaner.
