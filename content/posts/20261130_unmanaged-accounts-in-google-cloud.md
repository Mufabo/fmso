---
title: "Unmanaged Accounts in Google Cloud"
date: 2026-11-30
draft: true
description: "What unmanaged (consumer) Google accounts are, why they appear when you set up Cloud Identity or Google Workspace, the risks they pose to a Google Cloud organization, how to find, migrate, evict and prevent them, and what changes when your identities live in Entra ID."
summary: "Long before your company set up Cloud Identity, employees were signing up for Google services with their work email. Those accounts still exist, you don't control them, and some of them may hold IAM roles in your projects."
tags: ["gcp", "google cloud", "identity", "iam", "security", "cloud identity", "entra id"]
---

Every Google Cloud organization starts with a domain: you verify `example.com` in Cloud Identity or Google Workspace, and from then on you create and manage user accounts for that domain. The catch is that Google accounts for `example.com` addresses may already exist. Anyone can create a Google account with any email address they can receive mail on, so over the years employees have signed up for Google Ads, YouTube, Analytics, a Cloud free trial or a shared Google Doc using `alice@example.com`.

Once you verify the domain, Google calls these accounts **unmanaged**. They carry your company's domain in their name, but you have no control over them. This post explains where they come from, why they matter for Google Cloud in particular, and what to do with them.

## Managed, unmanaged and Gmail

Google distinguishes several kinds of user accounts:[^1]

- **Managed accounts** are created and controlled by your Cloud Identity or Google Workspace administrators (or synced from an external identity provider like Entra ID). You set their password policy, enforce MFA, suspend them when someone leaves and own their data.
- **Unmanaged personal accounts** (Google Cloud's architecture docs also call them **consumer accounts**) use an email address on one of your verified domains, but they are "fully owned and managed by the individual who created it".[^2]
- **Unmanaged work accounts** (also called unmanaged teams) are self-service business accounts that employees create when they sign up for products like Google Workspace Essentials or Google Cloud on their own.[^1]
- **Gmail accounts** (`someone@gmail.com`) are consumer accounts with no visible link to your company at all.

The important point: verifying a domain doesn't change any existing account. The consumer account `alice@example.com` keeps working exactly as before. Alice notices nothing. It just shows up in your Admin console as an account you could ask to take over.

## Why they matter in Google Cloud

In Google Cloud, IAM roles are granted to principals like `user:alice@example.com`. To anyone reading an IAM policy, that binding looks like a corporate account. If it is actually a consumer account, the company has none of the controls it assumes it has. Google lists the risks:[^1]

- **No lifecycle control.** When Alice leaves, HR offboards her from the identity provider. Her consumer account isn't affected. If it holds roles in your projects or is attached to a billing account, she keeps access and can keep spending money.
- **No policy enforcement.** You can't enforce MFA, password rules, session length or which Google services the account may use. You can't control where documents created with it are stored, which can be a compliance problem.
- **Social engineering.** An address on your domain looks trustworthy. A former employee can use it to ask colleagues or partners for access ("I'm locked out of the project, can you add me back?").
- **Shadow resources.** Someone who signed up for a Cloud free trial with their work address may have projects and a billing account that live outside your organization's resource hierarchy, where your organization policies, audit logs and security tooling don't reach.

Gmail accounts carry the same risks, and one more: since `gmail.com` reveals nothing about who owns the account, there is no systematic way to find the ones used for company work, other than going through your IAM policies.[^1] A variant is a Gmail account that lists a corporate address as an *alternate* email, which looks just as trustworthy as a consumer account on your domain.

## Finding unmanaged accounts

Google's **transfer tool** lists consumer accounts on your verified domains. As a super administrator:[^3]

1. Add and verify every domain your company uses for email, including secondary domains. Alias domains don't count; the tool only matches the account's **primary** email address.
2. In the Admin console, go to **Directory → Unmanaged users**.
3. Choose **Personal accounts** for consumer accounts, or **Work accounts** for unmanaged teams. Download the list as CSV.

New accounts can take up to 24 hours to appear after you verify a domain.[^3]

If you use an external identity provider, compare the CSV with it. Google's guide sorts the results into groups that each call for a different action:[^1]

| Account | Probably | Action |
|---|---|---|
| Consumer account that matches a user in your IdP | A current employee | Migrate |
| Consumer account with no match | A former employee, or a naming mismatch (`john.doe` vs `johndoe`, `example.org` vs `example.com`) | Migrate and reconcile, or evict |
| Gmail account with company access | An employee using a private account | Revoke access, issue a managed account |
| Gmail account with a corporate alternate email | Same, but looks official | Sanitize: revoke access, take back the address |
| Managed account with no match in your IdP | Created by hand, a typo, or a leaver | Reconcile |

For the Gmail rows, run through your IAM policies. A quick start is to search all policies in the organization for principals ending in `gmail.com`:

```sh
gcloud asset search-all-iam-policies \
  --scope=organizations/ORG_ID \
  --query="policy:gmail.com" \
  --format="table(resource, policy.bindings.members)"
```

This doesn't find consumer accounts on your own domain, because their principal string looks exactly like a managed account. For those, the transfer tool's CSV is the source of truth.

## Option 1: migrate

Migrating turns a consumer account into a managed one. The account keeps its identity, its data moves into your organization, and from then on it falls under your policies. Its IAM bindings stay valid because it is the same account.

You can't force this. In the transfer tool, select users and click **Email transfer request**. Each user receives an email with a **Transfer my account** button, signs in, accepts the terms, and the account becomes managed.[^3] Users can't decline the request, only ignore it. Some limits:[^3]

- Only primary addresses on verified domains qualify. Gmail accounts can't be migrated.[^4]
- Members of a Google family group can't be transferred.
- Sites and secondary calendars created before the transfer can't be managed by the new account.
- Make sure your organization has enough storage for the incoming data.

Two practical points from Google's migration guide:[^4]

- **Single sign-on changes the login.** If you federate with an external IdP, a migrated user can no longer use their old Google password. They're redirected to your IdP, and if the IdP doesn't know them, the account is locked out. Make sure every user you invite exists in the IdP first.
- **Go in batches.** Start with about ten users and increase the batch size. Tell people in advance; an unexpected email asking them to hand their account over to "the organization" looks a lot like phishing. Plan for people on vacation or parental leave.

## Option 2: evict

For accounts you don't want, such as those of former employees or ones you can't attribute to anyone, you evict the account: you take the corporate address away from it. The account itself survives with all its data, but under a different name.[^5]

Eviction works through a **conflicting account**: a managed account and a consumer account with the same address. Two accounts can't share an email address, so Google forces the consumer account to give it up. When its owner next signs in, they're told the account has changed and must either convert it to a Gmail address, attach another email address they own, or postpone. Postponing gives the account a temporary `gtempaccount.com` address and repeats the prompt at every sign-in.[^3][^4]

Google's eviction guide does this by creating a managed user with the same address (choosing **Create new user** when the Admin console warns about the conflict), giving it a random password, and deleting it right away.[^5] The quick delete avoids the "ballot" screen, where the owner is asked to choose between the managed and the consumer account; choosing the managed account there gives them an empty new account without their old data.[^4]

Two caveats from the guide:[^5]

- Eviction removes the address, not the account. Any IAM bindings, billing accounts or projects tied to the account need to be cleaned up separately; revoke corporate access before or alongside the eviction.
- If the old address can still receive email (for example, a shared mailbox or a catch-all), the owner can change the account back to it. Make sure the address is either a managed account or truly dead.

## Conflicting accounts management

If you provision users automatically, through Google Cloud Directory Sync, an IdP connector or the Directory API, you will create conflicting accounts whether you mean to or not. The Admin console setting **Account → Account settings → Conflicting accounts management** decides what happens then:[^6]

- **Automatically invite users to transfer**: each conflicting user gets a transfer invitation and daily follow-ups for a period you choose. You also pick a fallback for those who don't accept in time.
- **Replace conflicting accounts with managed ones**: the address becomes managed immediately. The user has to rename the old account at next sign-in, and their data stays in it.
- **Preserve conflicting accounts**: nothing changes automatically. You handle them with the transfer tool.

Google's architecture guide recommends avoiding conflicting accounts when you want to migrate, because they push users to a confusing choice.[^4] So decide on the setting before you turn on provisioning, not after.

## If you use Entra ID

Many companies don't manage identities in Google at all. Users live in Microsoft Entra ID, and Google Cloud is just one more application. It's tempting to think unmanaged Google accounts are then someone else's problem, since Entra is the source of truth. The opposite is true: **an unmanaged Google account never signs in through Entra**. It has its own Google password, so none of your Entra controls apply to it.

| Entra control | Managed Google account (SAML SSO) | Unmanaged account `alice@example.com` |
|---|---|---|
| Disable the user when they leave | Sign-in to Google fails | Keeps working |
| Conditional Access, MFA, device compliance | Enforced at every sign-in | Not applied; MFA is the owner's choice |
| Password policy, leaked-credential detection | Applies (Google never sees the password) | Doesn't apply |
| Sign-in logs | In Entra | Neither in Entra nor in your Google directory |

With SAML single sign-on, Google Cloud delegates authentication to Entra.[^8] But SSO only covers accounts in your Cloud Identity or Workspace directory. A consumer account isn't in that directory, so Google never redirects it to Entra. That means offboarding in Entra does nothing to it. If the account holds an IAM role or is attached to a billing account, a former employee keeps that access. If its password is phished, you have no sign-in logs to investigate; you only see what the account does inside your projects, in Cloud Audit Logs.

The same table also explains why these accounts are easy to overlook. In an IAM policy, `user:alice@example.com` looks exactly like an account that Entra controls. Reviewers assume the controls are there.

What this means depends on how you connect Entra to Google Cloud:

- **Provisioning and SSO into Cloud Identity.** The usual setup syncs Entra users into Cloud Identity and uses Entra for SAML sign-in. Google's federation guide notes that when provisioning creates a user whose address a consumer account already uses, that consumer account is evicted.[^8] So the moment you turn on provisioning, the **Conflicting accounts management** setting decides whether users get a transfer invitation or simply lose the address. Migrate first if you want to keep their data. Also invite users to migrate only after they exist in Entra; otherwise SSO locks them out of their freshly migrated account.[^4]
- **UPN versus email.** Entra identifies users by UPN, Cloud Identity by email address, and you choose how to map one to the other.[^8] If UPNs differ from mail addresses (`a.smith@corp.example.com` vs `alice@example.com`), the transfer tool's list won't line up with Entra one-to-one. Match on the mail attribute when you compare.
- **Workforce Identity Federation.** Here Entra users access Google Cloud without Google accounts at all; nothing is synced into Cloud Identity.[^9] Federated users appear in IAM as `principal://iam.googleapis.com/locations/global/workforcePools/POOL_ID/subject/…` or as `principalSet://…` groups. That makes the check easy: in such an organization, any `user:…@example.com` binding cannot be one of your federated users, and needs explaining.

An unmanaged account with no access to company resources is mostly a social engineering and reputation risk. The serious risk starts when one of them gets an IAM role, a billing account or shared data, and because the address looks legitimate, that happens without anyone noticing. With Entra in place, the fix is the same as before, just with Entra as the reference list: migrate accounts that match an active Entra user so that from then on they sign in through Entra, evict the rest after removing their access, and enforce domain-restricted sharing.

### Deleting the user in AD or Entra doesn't delete the Google account

A common assumption is that offboarding in the directory takes care of everything. For an unmanaged account it doesn't. The two accounts share nothing but an email string, and Google's guide says plainly: "You cannot control the lifecycle of the consumer account."[^1] The person who created it "has full control of the account and any data created by using the account."[^10]

Directory sync doesn't help either. Provisioning from Entra (or from Active Directory with Google Cloud Directory Sync) works one way, writing changes from your directory into Cloud Identity.[^8] An unmanaged account was never in Cloud Identity, so there's nothing for the sync to suspend or delete. When the user is removed in AD:

- The Google account keeps its own password and keeps working, together with any IAM roles, billing accounts and Drive data it holds. Google's guide names exactly this risk: "An employee who leaves the company might continue to use the user account to access corporate resources."[^1]
- Deleting the mailbox only takes away a recovery option. It doesn't sign the owner out.
- Google may eventually delete the account under its inactive-account policy, which covers personal accounts that haven't "been used within a 2-year period".[^11] That is two years, and only if the owner never signs in. Don't count on it.

So offboarding needs one extra step on the Google side: look for the person's address in your IAM policies and remove what you find, then evict the account if you no longer want it to carry your domain.

```sh
gcloud asset search-all-iam-policies \
  --scope=organizations/ORG_ID \
  --query="policy:alice@example.com"
```

## Preventing new ones

Cleaning up once doesn't stop employees from creating new consumer accounts tomorrow. Three things help:

- **Provision proactively.** The simplest prevention is to create a managed account for every employee as soon as they join. If `alice@example.com` already exists as a managed account, nobody can create a consumer account with that address.[^5]
- **Restrict who can be granted roles.** The organization policy **domain-restricted sharing** (`iam.allowedPolicyMemberDomains`, or the newer managed constraint `iam.managed.allowedPolicyMembers`) limits IAM bindings to principals from your Cloud Identity or Workspace customer. It's configured with your customer ID (`is:C0xxxxxxx`), not with a domain name.[^7] For organizations created on or after 3 May 2024 it is enforced by default with your own domain as the only allowed value. The policy only stops new grants; it doesn't remove bindings that existed before, so you still have to audit those.
- **Repeat the check.** Make the transfer tool's CSV and a search for `gmail.com` principals part of a regular access review, for example every quarter.

## A cleanup checklist

1. Verify all company domains in Cloud Identity or Workspace.
2. Choose a **Conflicting accounts management** setting before you turn on any user provisioning.
3. Download the unmanaged personal and work accounts from the transfer tool.
4. Match them against your IdP or HR list.
5. Announce the migration, then send transfer requests in small batches. Make sure each user exists in your IdP if you use SSO.
6. Evict accounts that belong to former employees or to no one, after removing their IAM roles and billing access.
7. Find Gmail principals in your IAM policies, replace them with managed accounts, and remove the old bindings.
8. Enforce domain-restricted sharing on the organization.
9. Provision every new employee a managed account on day one, and re-run the review regularly.
10. Add an IAM search for the leaver's address to your offboarding process. Deleting them in AD or Entra doesn't touch an unmanaged Google account.

None of this is technically hard. The difficult part is that it depends on people clicking a button in an email, which is why Google's own guidance is mostly about communication and patience. The sooner you start, the fewer accounts there are to chase.

[^1]: [Assessing existing user accounts](https://docs.cloud.google.com/architecture/identity/assessing-existing-user-accounts), Google Cloud Architecture Center.
[^2]: [Transfer unmanaged personal accounts](https://knowledge.workspace.google.com/admin/users/find-and-add-unmanaged-users), Google Workspace Admin Help.
[^3]: [Use the transfer tool to migrate unmanaged users](https://knowledge.workspace.google.com/admin/users/use-the-transfer-tool-to-migrate-unmanaged-users), Google Workspace Admin Help.
[^4]: [Migrating consumer accounts](https://docs.cloud.google.com/architecture/identity/migrating-consumer-accounts), Google Cloud Architecture Center.
[^5]: [Evicting unwanted consumer accounts](https://docs.cloud.google.com/architecture/identity/evicting-consumer-accounts), Google Cloud Architecture Center.
[^6]: [Transfer unmanaged personal accounts: conflicting accounts management](https://knowledge.workspace.google.com/admin/users/find-and-add-unmanaged-users), Google Workspace Admin Help. See also [Conflict accounts management tool](https://workspaceupdates.googleblog.com/2023/08/conflict-accounts-management-tool.html), Google Workspace Updates.
[^7]: [Restricting identities by domain](https://docs.cloud.google.com/organization-policy/restrict-domains), Google Cloud documentation.
[^8]: [Federating Google Cloud with Microsoft Entra ID](https://docs.cloud.google.com/architecture/identity/federating-gcp-with-azure-active-directory), Google Cloud Architecture Center.
[^9]: [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation), Google Cloud documentation.
[^10]: [Overview of Google identity management](https://docs.cloud.google.com/architecture/identity/overview-google-authentication), Google Cloud Architecture Center.
[^11]: [Inactive Google Account Policy](https://support.google.com/accounts/answer/12418290), Google Account Help.
