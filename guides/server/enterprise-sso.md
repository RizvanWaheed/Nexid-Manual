---
title: Routing users to their company's identity provider
summary: Home-realm discovery — users type their e-mail address and are sent straight to their company's OpenID Connect or SAML identity provider. Prove each domain with a DNS TXT record, and make domains SSO-only.
category: Server
section: Configuration
order: 3
---

# Routing users to their company's identity provider

With domain routing, the sign-in page asks for the e-mail address first. When its domain belongs to a company with its
own identity provider (Microsoft Entra ID, Okta, Google Workspace, ADFS, any OpenID Connect or SAML 2.0 provider),
the browser goes straight there, with the address passed on as a login hint. Everyone else continues with the methods
the application allows.

It needs the `federation` module (OpenID Connect providers) or the `saml` module (SAML providers), and at least one
provider added in Admin → **Social & OIDC federation** or **SAML federation**.

## Adding a domain

Admin → **Settings** → *Domain routing*:

1. Enter the e-mail domain (`contoso.com`) and pick the identity provider. *Include subdomains* also routes
   `eu.contoso.com`, `uk.contoso.com` and so on.
2. Create the TXT record the page shows at the domain's DNS provider:

   ```text
   _nexid-verification.contoso.com.  TXT  "nexid-verification=6Jq…"
   ```

3. Select *Verify*. Nexid looks the record up; when it carries the token, the domain is verified and routing starts.
   DNS changes can take a while to appear; verify again later if the record is not found yet.

Until it is verified, a domain is not used: an organisation cannot route, or lock out, addresses of a domain it does not
control. A domain can be routed once per organisation; different organisations may each route it.

Domains are stored lower-case, internationalised names in punycode (`bücher.de` → `xn--bcher-kva.de`). Wildcards are
not accepted: use *Include subdomains*. A suffix is never a subdomain: a route for `contoso.com` does not match
`evilcontoso.com`.

## SSO only

*SSO only* makes the identity provider the only way in for the domain's users:

| Method | With *SSO only* |
|---|---|
| Password (including LDAP-backed passwords) | Refused with `sso_required` after the password is checked, so it reveals nothing to someone who does not know the password |
| E-mail links and e-mail sign-in codes | Not sent (the page answers as for an unknown address) |
| Passkeys, biometrics, Windows sign-in | Unchanged: they are bound to an account the user already set up |

Administrators of the organisation keep password sign-in, so a broken identity provider cannot lock everyone out
(break-glass). Protect those accounts with MFA.

## Installation settings

| Key | Default | Effect |
|---|---|---|
| `Nexid:DomainRouting:RequireVerification` | `true` | `false` routes a domain as soon as it is added. Only for development or installations with a single, trusted organisation. |
| `Nexid:DomainRouting:RecordName` | `_nexid-verification` | The DNS label of the TXT record, in front of the domain. |

The tenant service resolves the TXT record with the host's DNS resolvers.

## For applications

Applications can skip the e-mail step: an OpenID Connect request with `login_hint=alice@contoso.com` goes to
Nexid's sign-in page with the address filled in, and a SAML provider can be started directly with the path the
discovery API returns. `POST /api/auth/discover` with `{"email": "…"}` (header `X-Tenant`) answers
`{"startPath", "providerName", "forceSso"}`, or nulls when the domain is not routed.

## Related guides

* [Configuring authentication](authentication.md): federation with OpenID Connect and SAML providers.
* [Configuring codes, e-mail links and push](codes-and-push.md): the passwordless methods *SSO only* turns off.
