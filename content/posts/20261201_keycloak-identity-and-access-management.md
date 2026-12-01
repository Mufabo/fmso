---
title: "Keycloak: What It Is, What It's Good For, and When to Pick Something Else"
date: 2026-12-01
draft: false
description: "An introduction to Keycloak, the open-source identity and access management server: realms, clients, roles, identity brokering and LDAP federation, how an OIDC login works, what it is good for, what it costs to run, a five-minute Docker setup and a production checklist."
summary: "Every application wants a login page, and every login page wants MFA, password resets and offboarding. Keycloak takes all of that out of your apps and puts it in one place. Here is what it does, where it shines and where it is overkill."
tags: ["keycloak", "identity", "iam", "oidc", "saml", "sso", "security", "kubernetes"]
---

Count the login pages in a typical self-hosted setup: Grafana, GitLab, Jenkins, Harbor, Nextcloud, ArgoCD, the Kubernetes API, a couple of internal web apps. Each one stores its own users, its own password hashes, its own idea of "admin". Each one needs MFA configured separately, if it supports MFA at all. When someone leaves, you disable eight accounts and hope you didn't forget a ninth.

**Keycloak** is the most widely used open-source answer to this. It is a server that does only one thing: it knows who your users are, logs them in, and hands your applications a signed statement saying so. The applications stop handling passwords entirely.

This post covers what Keycloak is, its core concepts, how a login actually flows through it, what it is good for, what it costs you to run, a five-minute local setup, and a checklist for production.

## What Keycloak is

Keycloak is an **identity and access management (IAM)** server, or in more modern terms an **identity provider (IdP)**. It speaks the standard protocols that applications already understand:

- **OpenID Connect (OIDC)** and **OAuth 2.0** for web apps, single-page apps, mobile apps and APIs.
- **SAML 2.0** for older enterprise software that predates OIDC.
- **LDAP** and **Kerberos** on the back side, to read users from an existing directory.

It started in 2014 as a JBoss community project at Red Hat, which still sells a supported version (formerly Red Hat SSO, now the "Red Hat build of Keycloak").[^1] It is Apache 2.0 licensed, written in Java, and since version 17 runs on Quarkus instead of the old WildFly application server, which made it much faster to start and friendlier to containers. In April 2023 it joined the **Cloud Native Computing Foundation** as an incubating project.[^2] As of this writing the current release line is 26.8, released in October 2026.[^3]

What you get out of the box:

- **Single sign-on and single logout** across every connected application.
- **A login UI** with password reset, email verification, registration, "remember me" and themable pages, so no application has to build its own.
- **MFA**: TOTP apps, WebAuthn security keys and passkeys, and recovery codes.
- **Identity brokering**: "Log in with Google / GitHub / Microsoft / any OIDC or SAML provider".
- **User federation**: use an existing LDAP or Active Directory as the user store.
- **An admin console** for administrators and an **account console** where users manage their own password, sessions and MFA devices.
- **Admin REST API** and a CLI (`kcadm.sh`), so everything in the console can be automated.

## The core concepts

Keycloak's admin console looks intimidating at first because it exposes a lot of knobs. Almost all of them hang off six concepts.

### Realms

A **realm** is a fully isolated tenant: its own users, applications, roles, login theme, password policy and signing keys. Users in one realm can't log in to another. Every installation has a `master` realm that exists only to administer Keycloak itself; you create separate realms for your actual users, for example `company` for employees and `customers` for the public.

Don't put your applications in `master`. Admins of `master` can manage every realm, so it should contain a handful of admin accounts and nothing else.

### Clients

A **client** is an application that asks Keycloak to authenticate users, or a service that requests tokens for itself. Grafana is a client. So is your backend API, so is `kubectl`. Each client has:

- A **client ID** and, for server-side apps, a **client secret** (a "confidential" client). Browser and mobile apps can't keep a secret and are "public" clients that rely on PKCE instead.
- **Redirect URIs**: the exact URLs Keycloak may send the user back to after login. Keep these tight; a wildcard here is a classic way to leak tokens.
- The protocol (OIDC or SAML) and which flows it may use.

### Users, groups and roles

**Users** have credentials, attributes and required actions ("must set up MFA on next login"). **Groups** collect users, can be nested, and are usually what you map from your org chart. **Roles** express permissions and come in two flavours:

- **Realm roles** apply across the whole realm (`employee`, `admin`).
- **Client roles** belong to one application (`grafana: editor`, `jenkins: admin`).

You normally assign roles to groups and put users into groups, instead of giving roles to individual users. Offboarding then means removing someone from groups, or disabling the user once.

### Client scopes and mappers

Applications learn about the user through claims in the token: `email`, `preferred_username`, `groups`, `roles`. **Client scopes** bundle these claims, and **protocol mappers** decide what goes into them. If an application wants group membership in a claim called `groups`, you add a group-membership mapper to a scope that client uses. This is where most "why doesn't my app see the user's groups" problems are solved.

### Identity providers

An **identity provider** in Keycloak terms is an *external* login source that Keycloak delegates to: Google, GitHub, Entra ID, another Keycloak, any OIDC or SAML IdP. The user clicks "Log in with Microsoft", authenticates there, and comes back to Keycloak, which creates or links a local user and then issues its own token to the application. Your applications only ever trust Keycloak, no matter how many upstream providers you add.

### User federation

**User federation** goes the other way: Keycloak reads users and passwords from an LDAP server or Active Directory, either on every login or with periodic sync. This is the usual way to give an existing directory modern web SSO, OIDC and MFA without migrating anyone. The [LDAP post](/posts/20261125_ldap-openldap-vs-entra-id/) on this blog covers the directory side.

### Authentication flows

Finally, **authentication flows** define the steps of a login as a configurable tree: username form, then password, then OTP if the user has one configured, or a conditional step that only asks for WebAuthn when the user has a certain role. Most installations use the built-in "browser" flow with small tweaks, but this is also how you build step-up authentication or custom logic.

## How a login actually works

Here is what happens when a user opens Grafana behind Keycloak, using the OIDC **authorization code flow with PKCE**,[^4] which is the one you should use for almost every interactive login:

1. The user opens `https://grafana.example.com`. Grafana sees no session and redirects the browser to Keycloak's authorization endpoint, with its client ID, the redirect URI, the requested scopes and a PKCE challenge.
2. Keycloak shows its login page. The user enters their password and their OTP code, or taps a passkey. If they already have a Keycloak session from logging in to GitLab earlier, this step is skipped entirely. That is single sign-on.
3. Keycloak redirects the browser back to Grafana with a short-lived, one-time **authorization code**.
4. Grafana's backend exchanges the code (plus its client secret and the PKCE verifier) for tokens at Keycloak's token endpoint, server to server.
5. Grafana receives an **ID token** (who the user is), an **access token** (what they may do, for calling APIs) and a **refresh token** (to get new access tokens without another login).
6. Grafana verifies the token's signature against Keycloak's public keys, reads the claims, and logs the user in with the matching role.

Two properties make this model valuable. First, Grafana never sees the user's password, MFA secret or passkey. If Grafana is compromised, the credentials are not. Second, all the policy lives in Keycloak: password rules, MFA requirements, lockout after failed attempts, session lifetimes and the decision to disable an account all apply to every application at once.

Every realm publishes its endpoints and signing keys at a discovery URL, so most applications only need the issuer URL, a client ID and a secret:

```text
https://sso.example.com/realms/company/.well-known/openid-configuration
```

## What Keycloak is good for

### SSO for self-hosted tools

This is the most common use. Nearly every self-hosted tool supports OIDC or SAML login: Grafana, GitLab, Gitea and Forgejo, Jenkins, Harbor, ArgoCD, Nextcloud, Vault, MinIO, Rancher, Portainer, Mattermost. Connect them all to one Keycloak realm and you get one login, one MFA setup and one place to offboard. Map Keycloak groups to each tool's roles and access management becomes group membership.

### Central MFA and passkeys

Many applications have weak or no MFA support. Behind Keycloak, they all get TOTP, WebAuthn and passkeys for free, enforced consistently. You can require MFA for everyone, or only for members of an `admins` group, or only when the user comes from outside the company network.

### A modern front door for LDAP and Active Directory

If your users live in OpenLDAP or AD, Keycloak's user federation turns that directory into an OIDC and SAML provider with MFA, without moving a single account. Servers and old appliances keep talking LDAP; web apps talk OIDC to Keycloak.

### Identity brokering

Contractors log in with their own company's Entra ID, open-source contributors with GitHub, customers with Google. Keycloak normalizes all of them into one user model and one token format, so your applications don't need a separate integration per provider.

### Securing APIs and service-to-service calls

APIs don't need a login page; they need to verify a token. Your backend validates the access token's signature, issuer, audience and expiry against Keycloak's published keys, and reads the roles from it. Services calling other services use the **client credentials** grant: they authenticate as themselves and get a token with their own roles. Recent releases also add newer standards like DPoP (tokens bound to a key, so a stolen token is useless on its own) and token exchange with delegation, where a service or an AI agent acts on behalf of a user with that user's consent.[^3][^5]

### Kubernetes authentication

The Kubernetes API server can accept OIDC tokens directly. Point it at a Keycloak realm and humans log in to `kubectl` with their company account and MFA, and RBAC can bind to Keycloak groups instead of individual users:

```text
--oidc-issuer-url=https://sso.example.com/realms/company
--oidc-client-id=kubernetes
--oidc-username-claim=preferred_username
--oidc-groups-claim=groups
```

On the client side, a `kubectl` plugin such as `kubelogin` (`kubectl oidc-login`) handles the browser login and token refresh.[^6] The [account management post](/posts/20261120_kubernetes-account-management/) explains why an identity provider beats client certificates for humans.

### Customer and B2B identity

Keycloak isn't only for employees. Self-registration, social login, email verification and themable login pages make it usable as the login system for a public product. For B2B software, the **Organizations** feature models customer companies inside one realm, each with its own members, groups and identity providers, so customer A can log in with their Entra ID and customer B with their Okta.[^5][^3]

### User lifecycle automation

Newer releases go further than login. **Workflows** automate administrative tasks such as disabling inactive users or sending invitations, and the **SCIM API**, supported since 26.8, lets other systems provision and deprovision users in Keycloak automatically.[^5][^3]

## What it costs you

Keycloak is free to download, not free to run. Be honest about these points before adopting it:

- **It becomes critical infrastructure.** When Keycloak is down, nobody can log in to anything. That calls for at least two replicas, a highly available database and monitoring, which is a lot more than "one more container".
- **It is a Java application.** Quarkus made it far leaner than it used to be, but it still needs more memory than lightweight alternatives written in Go. For a Raspberry Pi homelab that matters; for a company cluster it doesn't.
- **The learning curve is real.** Realms, clients, scopes, mappers, flows and the dozens of token lifetime settings take time to understand. Misconfigurations, like wildcard redirect URIs or overly long sessions, are security problems.
- **Upgrades are not optional.** Keycloak has a fast release cadence and a steady stream of security fixes; most 2026 patch releases were primarily security patches.[^3] An IdP that is two years behind is a liability. Recent versions support zero-downtime rolling updates within a minor version, which helps.[^5]
- **Configuration drift.** Clicking realms together in the admin console works until you need a second environment. Plan from the start to manage configuration as code (see the checklist below).

### Alternatives

| Option | Type | Where it fits better than Keycloak |
|---|---|---|
| **Authentik** | Open source, Python | Homelabs and small teams; friendlier UI, built-in proxy for apps without SSO support |
| **Authelia** | Open source, Go | Very lightweight; mostly a forward-auth portal in front of a reverse proxy, with OIDC support |
| **Zitadel** | Open source, Go | Multi-tenant SaaS products; event-sourced, API-first |
| **Dex** | Open source, Go | Only a thin OIDC layer in front of other IdPs (common for Kubernetes); no user management of its own |
| **Entra ID, Okta, Auth0** | Managed services | You'd rather pay than operate an IdP, or you already live in that ecosystem |

Keycloak is the strongest choice when you need the full feature set (SAML and OIDC, LDAP federation, brokering, fine-grained flows, multi-tenancy), need to self-host for data protection reasons or air-gapped environments, or want a CNCF-governed project with a large community. If you only want SSO in front of five homelab apps, it is probably more than you need.

## Try it in five minutes

The official getting-started guide runs Keycloak in development mode with Docker:[^7]

```sh
docker run -p 127.0.0.1:8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.8.2 start-dev
```

`start-dev` disables HTTPS, relaxes the hostname checks and stores everything in a local file database. It is for experiments only. If something else already uses port 8080, change only the host side (`-p 127.0.0.1:18080:8080`) and use that port in the URLs below. Then:

1. Open `http://localhost:8080/admin` and log in as `admin` / `admin`.
2. Create a realm called `myrealm` (realm dropdown at the top left, "Create realm").
3. Under **Users**, create a user, and under **Credentials** give them a non-temporary password.
4. Log in as that user at the account console, `http://localhost:8080/realms/myrealm/account`.
5. Under **Clients**, create an OIDC client for an application, for example a confidential client with "Client authentication" on and a redirect URI of `http://localhost:3000/*` while testing.

To see a token without writing an application, create a client called `demo-service` with **Client authentication** on and only **Service accounts roles** enabled, copy its secret from the **Credentials** tab, and use the client credentials grant:

```sh
curl -s -X POST \
  http://localhost:8080/realms/myrealm/protocol/openid-connect/token \
  -d grant_type=client_credentials \
  -d client_id=demo-service \
  -d client_secret=<secret-from-credentials-tab>
```

The response contains an `access_token`: a JWT you can paste into any JWT decoder to see the issuer, expiry and roles Keycloak put inside.

## Production checklist

The jump from `start-dev` to production is where most of the work is. Keycloak's production configuration guide is the reference;[^8] the short version:

- **Use a real database.** The default `dev-file` database is explicitly not for production.[^9] PostgreSQL is the most common choice; MariaDB, MySQL, Oracle and SQL Server are also supported. Back it up like any other critical database: it holds every user and every client secret.
- **Run `start`, not `start-dev`**, with a fixed `--hostname`, TLS (either in Keycloak or terminated at a reverse proxy with `--proxy-headers` set correctly), and an optimized image built with `kc.sh build`.
- **Run at least two replicas.** Keycloak nodes share sessions through an embedded Infinispan cache, so they need to discover each other. On Kubernetes, the **Keycloak Operator** handles clustering, the database connection and TLS for you.[^10]
- **Don't expose the admin console to the internet.** Restrict `/admin` and the `master` realm to an internal network or VPN.
- **Manage configuration as code.** Export realm configuration and apply it through the Terraform provider for Keycloak[^11] or a tool like `keycloak-config-cli`, so dev, staging and production stay consistent and every change is reviewed.
- **Set sensible token and session lifetimes.** Short-lived access tokens (minutes), longer refresh tokens, and an SSO session limit that matches your security needs.
- **Enforce MFA** at least for administrators, and ideally for everyone. Offer passkeys.
- **Enable metrics and event logging**, and alert on login failures, brute-force lockouts and admin events.
- **Subscribe to release announcements** and patch within days for security releases.

## Summary

Keycloak moves authentication out of your applications and into one dedicated server. Applications get a standard OIDC or SAML integration and never see passwords; users get one login, one set of MFA devices and single sign-on; administrators get one place to enforce policy and one switch to turn off an account. It connects to what you already have, LDAP and AD on one side, Google, GitHub and Entra ID on the other.

The price is running it well: a real database, multiple replicas, configuration as code and regular upgrades. For a company with more than a handful of internal tools, or anyone building a product that needs serious login features without a SaaS bill per user, that price is usually worth paying. For a small homelab, look at Authentik or Authelia first.

[^1]: [Keycloak](https://en.wikipedia.org/wiki/Keycloak), Wikipedia.
[^2]: [Keycloak joins CNCF as an incubating project](https://www.cncf.io/blog/2023/04/11/keycloak-joins-cncf-as-an-incubating-project/), Cloud Native Computing Foundation, April 2023.
[^3]: [Keycloak 26.8.0 released](https://www.keycloak.org/2026/10/keycloak-2680-released), Keycloak project, October 2026. Later patch releases: [Keycloak 26.8.2 released](https://www.keycloak.org/2026/11/keycloak-2682-released).
[^4]: [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636), IETF.
[^5]: [Keycloak 26.6.0 released](https://www.keycloak.org/2026/04/keycloak-2660-released), Keycloak project, April 2026.
[^6]: [Authenticating: OpenID Connect Tokens](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#openid-connect-tokens), Kubernetes documentation.
[^7]: [Get started with Keycloak on Docker](https://www.keycloak.org/getting-started/getting-started-docker), Keycloak project.
[^8]: [Configuring Keycloak for production](https://www.keycloak.org/server/configuration-production), Keycloak project.
[^9]: [Configuring the database](https://www.keycloak.org/server/db), Keycloak project.
[^10]: [Keycloak Operator installation](https://www.keycloak.org/operator/installation), Keycloak project.
[^11]: [Keycloak provider](https://registry.terraform.io/providers/keycloak/keycloak/latest/docs), Terraform Registry.
