---
title: Configuring authentication
summary: Choose how users sign in — passwords, authenticator apps, passkeys, e-mail and SMS codes, push approval, e-mail links, social and enterprise federation, LDAP / Active Directory, Windows sign-in and biometrics — and set password, lockout, session, registration and MFA policies.
category: Server
section: Configuration
order: 1
---

# Configuring authentication

Authentication is set in three places:

| Where | What | Scope |
|---|---|---|
| `Nexid:Modules` and server settings | Which sign-in methods the installation runs, and installation-wide values (passkey relying party, breached-password check) | The installation |
| Admin → **Settings & branding** | Password policy, lockout, sessions, registration; e-mail, SMS, push and passwordless methods; routed e-mail domains | One organisation |
| Admin → **Applications** → an application → *Policy* | Which sign-in methods the application accepts, and when it requires MFA | One application |

## Sign-in methods

Each method is a module. Leave a module out of `Nexid:Modules` and its sign-in button, console pages and routes
disappear (see [Deploying only the modules you need](deployment-profiles.md)).

| Method | Module | First factor | Second factor (MFA) | Configured in |
|---|---|---|---|---|
| Password | always on | yes | — | Admin → Settings & branding → *Password policy* |
| Authenticator app (TOTP) and recovery codes | `totp` | — | yes | Users enrol it themselves: Account → Security |
| E-mail and SMS codes, push approval | `otp` | — | yes | [Configuring codes, e-mail links and push](codes-and-push.md) |
| E-mail links and e-mail sign-in codes | `otp` | yes (passwordless) | — | [Configuring codes, e-mail links and push](codes-and-push.md) |
| Passkeys and security keys (WebAuthn) | `passkey` | yes (passwordless) | yes | [`Nexid:WebAuthn`](#passkeys) |
| Social and OpenID Connect providers | `federation` | yes | — | Admin → Social & OIDC federation |
| SAML identity providers | `saml` | yes | — | Admin → SAML federation; route e-mail domains to them with [domain routing](enterprise-sso.md) |
| LDAP / Active Directory | `ldap` | yes | — | Admin → LDAP / Active Directory |
| Windows sign-in (Kerberos / SPNEGO) | `kerberos` | yes (silent) | — | [Configuring Kerberos](kerberos.md) |
| Biometrics | `biometric` and `bio-*` | yes (1:1 or identify-only) | yes | [Configuring biometrics](biometrics.md) |

MFA needs at least one of `totp`, `passkey`, `otp` (with e-mail, SMS or push turned on) or the biometric modules.
Without them, an application that requires MFA cannot be signed in to.

## Installation settings

| Key | Default | Effect |
|---|---|---|
| `Nexid:HibpFailClosed` | `false` | When the Have I Been Pwned range API cannot be reached: `false` accepts the password, `true` refuses it. |
| `Nexid:AllowPublicSignup` | `true` | Lets anyone create a new **organisation** from the sign-up page. It does not control user self-registration in an organisation (see [Registration](#registration)). |
| `Nexid:SessionCookieName` | `nexid_session` | Name of the session cookie. Change it only when two installations share a parent domain. |
| `Nexid:PublicOrigin` | `https://localhost:8443` | Public origin of the sign-in pages; see [Configuring the hostname](hostname.md). |

Every key is listed with its defaults in [Server configuration](../../configuration/server.md).

### Passkeys

| Key | Default | Set it to |
|---|---|---|
| `Nexid:WebAuthn:RelyingPartyId` | `localhost` | The registrable domain users sign in on, e.g. `id.example.com` or `example.com`. Passkeys are bound to it: changing it later invalidates every registered passkey. |
| `Nexid:WebAuthn:RelyingPartyName` | `Nexid` | The name shown by the browser and the authenticator. |
| `Nexid:WebAuthn:Origins` | `http://localhost:8080`, `http://localhost:4200` | Every origin the sign-in pages are served from (`https://id.example.com`; with tenant subdomains, each of them). An origin missing here makes registration and sign-in fail. |

```bash
Nexid__WebAuthn__RelyingPartyId=example.com
Nexid__WebAuthn__Origins__0=https://id.example.com
Nexid__WebAuthn__Origins__1=https://acme.id.example.com
```

## Organisation policies

Admin → **Settings & branding**. Each organisation, child organisations included, has its own values.

### Password policy

| Setting | Default | Notes |
|---|---|---|
| Minimum length | 12 | |
| Require upper case, lower case, digit, symbol | off | Length and the breached-password check protect better than composition rules. |
| Check breached passwords | on | k-anonymity range query to Have I Been Pwned: only the first five characters of the SHA-1 hash leave the server. |
| Minimum breach count | 1 | A password seen this many times or more is refused. |
| Failed attempts before lockout | 5 | Counted per account. |
| Lockout | 15 minutes | |

### Sessions

| Setting | Default | Notes |
|---|---|---|
| Idle timeout | 60 minutes | A session not used for this long ends. |
| Absolute lifetime | 12 hours | A session ends after this long, used or not. |
| "Remember me" | 14 days | Lifetime of a persistent session when the user ticks *Remember me*. |
| Sessions per user | 20 | The oldest session is revoked when a user exceeds it. |

Users see and end their sessions in Account → Security; administrators in Admin → Sessions.

### Registration

| Setting | Default | Notes |
|---|---|---|
| Self-registration | off | Lets people create their own account in the organisation. |
| Require e-mail confirmation | on | Needs [e-mail](email.md). |
| Allowed e-mail domains | any | Restrict self-registration to, e.g., `example.com`. |
| Privacy policy version | — | Recorded with each user's acceptance at registration (shown on the user and in data exports). |

## Application policies

Admin → **Applications** → an application → *Policy*:

| Setting | Values | Effect |
|---|---|---|
| Allowed sign-in methods | Password, Passkey, Social, LDAP, Federation, Kerberos, Biometric, E-mail link (at least one) | A session signed in with another method is asked to sign in again before it reaches the application. |
| MFA | *Optional*, *Required*, *Required for groups* | *Required for groups* asks for MFA only from members of the chosen groups. An application can also ask for MFA per sign-in: OpenID Connect `acr_values=mfa` (or `urn:nexid:mfa`, or the PAPE multi-factor URI), or a SAML `RequestedAuthnContext`. |
| Require assignment | on / off | Only users or groups assigned to the application can sign in to it. |
| Require user consent | on / off | OpenID Connect: users approve what the application asks for before it gets access (third-party applications). See [Configuring privacy and consent](privacy-and-consent.md#application-consent). |

When MFA is required and the session has none, the user is asked for a second factor (step-up). The second factor
must be of another kind than the first: no biometric after a biometric, no e-mail code after an e-mail link or code.

## Federation

Admin → **Social & OIDC federation** adds Google, GitHub, Microsoft, Apple or any OpenID Connect provider:

* Register the redirect URI the page shows at the provider, then enter its client id and secret (and, for Apple, the
  team id, key id and private key). Secrets are encrypted at rest.
* Enterprise OpenID Connect providers need an HTTPS issuer URL and are available on the Pro and Enterprise plans.
* *Auto-provision* creates a user on first sign-in; *Link by verified e-mail* attaches the sign-in to an existing user
  with the same verified e-mail; *Default group* adds new users to a group.

SAML identity providers are added in Admin → **SAML federation**. To send a company's users straight to its provider
from their e-mail address, and optionally make it their only way in, see
[Routing users to their company's identity provider](enterprise-sso.md).

## LDAP and Active Directory

Admin → **LDAP / Active Directory** adds a connector per directory:

| Setting | Default | Notes |
|---|---|---|
| Host, port, TLS | port 636, TLS on | Use LDAPS or a TLS-protected port. |
| Active Directory | on | Treats accounts disabled in Active Directory (`userAccountControl`) as disabled in Nexid. |
| Bind DN and password | — | A read-only service account. |
| Base DN, user filter | `(&(objectClass=user)(objectCategory=person))` | |
| Login attribute | `sAMAccountName` | What users type as their user name. |
| Just-in-time provisioning | on | Creates the user at first sign-in. |
| Synchronise groups | on | |
| Deprovision missing users | off | On a full synchronisation, disables users no longer found in the directory (never when the directory returned nobody). |
| Sync interval | 60 minutes | `0` turns scheduled synchronisation off; *Sync now* runs it at once. One replica synchronises at a time. |

*Test* checks the connection and the bind before you save.

## Related guides

* [Configuring authorization](authorization.md): what signed-in users may do.
* [Configuring biometrics](biometrics.md): biometric sign-in policy and modalities.
* [Managing keys and secrets](keys-and-secrets.md): signing keys and secret encryption.
* [Configuring e-mail](email.md): confirmation, password reset and notification e-mail.
* [Configuring codes, e-mail links and push](codes-and-push.md): one-time codes, magic links, push approval.
* [Routing users to their company's identity provider](enterprise-sso.md): home-realm discovery and SSO-only domains.
