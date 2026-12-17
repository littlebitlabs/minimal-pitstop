# How to bring your own identity provider

Goal: people sign in to your Minimal with Okta, Microsoft Entra ID, another OpenID Connect provider or SAML. Nothing in Minimal changes: its identity service takes the sign-in from your provider and issues its own token.

**What has been tried.** Google sign-in has completed on a LAN install with a real account (29 October 2026, an earlier release). The Generic OIDC, Microsoft and SAML forms below are the console's own on release 0.5.3, but none has yet been completed against a real company tenant. GitHub has not been tried.

## Preconditions

- A [LAN](../guides/install-lan.md) or [Hosted](../guides/install-hosted.md) install, so the callback address is `https`.
- The admin account of your install.
- An application registered at your provider, with its client ID and secret (for SAML, its metadata).

## 1. Pick the provider

Open `https://auth.<your-name>/ui/console`, then **Settings → Identity Providers**, and choose a template under **Add provider**.

![The identity providers page](images/byo-idp-01-providers.png)

*Google, Microsoft, GitHub, GitLab, Apple, Generic OIDC, SAML and others.*

## 2. Give your provider the callback address

Every template shows the address your provider must send people back to. Register the **Login V2 Callback URL** at your provider:

```text
https://auth.<your-name>/idps/callback
```

![The callback address on the OIDC form](images/byo-idp-02-callback.png)

*The address shown here carries the test setup's port; with ports 80 and 443 there is none.*

## 3. Enter your provider's details

For **Generic OIDC** (Okta and most others): a name, the issuer address, the client ID and the client secret, then **Create**.

![The OIDC form with placeholder values](images/byo-idp-03-oidc.png)

*Placeholder values. Type the real secret into this form only, never into a file or a chat.*

For **Microsoft** (Entra ID):

![The Microsoft form](images/byo-idp-04-microsoft.png)

For **SAML**, paste the metadata or give its address:

![The SAML form](images/byo-idp-05-saml.png)

After **Create**, make the provider available to your organisation from the list.

## 4. Give new people a role

A person who signs in through your provider has **no role** and sees no data until you grant one: **Projects → pitstop-platform → Role Assignments → New**.

![The role assignments page](images/byo-idp-06-roles.png)

*`viewer`, `editor` and `admin` decide what a person may do ([who sees what](reference-roles-and-access.md)). `schema` lets a person change database tables, so grant it rarely.*

## Programs, not people

A script or an agent does not need your provider. Use a [workspace token](howto-workspace-tokens.md), or a service account in the console with a project role.

The resolver inside Pitstop can also check tokens from your provider, or from a CI job or a pod, directly ([Bring your own identity](https://littlebitlabs.github.io/agents-vs-databases/series/bring-your-own-identity/), 6 December 2026). Pitstop does not set this up and it has not been tried on a Pitstop install. Its authors mark Entra ID and GitLab CI as not yet checked with a real token.

## Verify

- The sign-in page offers your provider.
- Someone signs in through it and appears under **Users**.
- Before the grant they see no data; after it they see what the role allows.
