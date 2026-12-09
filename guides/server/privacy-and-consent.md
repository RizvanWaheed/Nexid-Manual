---
title: Configuring privacy and consent
summary: Record per-purpose consent (GDPR art. 6 and 7) with the version, time and source of every answer, ask users after sign-in, and make third-party applications ask for the user's approval before they get access.
category: Server
section: Configuration
order: 12
---

# Configuring privacy and consent

Nexid keeps two kinds of consent:

| | What | Configured in | Needs |
|---|---|---|---|
| **Processing purposes** | What the organisation uses personal data for, on which legal basis, and each user's answer | Admin → **Privacy** | the `privacy` module |
| **Application consent** | Which data and access a third-party application may have, approved by the user | Admin → **Applications** → an application → *Policy* | the `oidc` module |

Data-subject requests (access, rectification, portability, erasure) are on the same Admin → Privacy page.

## Processing purposes

Admin → **Privacy** → *Processing purposes* → *Add purpose*:

| Field | Notes |
|---|---|
| Key | A stable identifier (`marketing-email`), used by the API and in exports. It cannot be changed. |
| Name and description | Shown to users. Say plainly what the data is used for. |
| Legal basis | *Consent*, *Contract*, *Legal obligation*, *Vital interests*, *Public task* or *Legitimate interests* (GDPR art. 6(1)). Only *Consent* purposes are asked for; the others are listed for transparency. |
| Ask users after they sign in | A consent purpose the user has not answered is asked for once they are signed in. |
| Material change: ask everyone again | Raises the purpose's version. Answers given for an older version no longer count as current, and users are asked again. |

*Retire* removes a purpose from the pages and from the questions. Its records are kept as evidence.

The table shows, per purpose, how many users currently agree and how many refused or withdrew.

## What users see

* **After sign-in**, a page lists the consent purposes they have not answered (or that changed). Nothing is pre-ticked.
  *Decide later* continues without an answer; they are asked again at the next sign-in.
* **Account → Privacy → Your choices** shows every purpose. They can agree or withdraw at any time; withdrawing is as
  easy as agreeing (GDPR art. 7(3)).
* **Account → Privacy → Download your data** includes their consent records and the organisation's data region.

Erasing a user deletes their consent records with the rest of their personal data.

## Consent records

Every answer is a new record; nothing is overwritten. A record holds the purpose key and version, the answer, when it
was given, where (`sign-in` for the page after sign-in, `account` otherwise), the IP address and the browser. Each answer is also an audit event
(`privacy.consent.granted`, `privacy.consent.withdrawn`), so it reaches SIEM webhooks.

| API | |
|---|---|
| `GET /api/admin/privacy/purposes` | Purposes (`?includeRetired=true` for all) |
| `GET /api/admin/privacy/consents?userId=…` | A user's full consent history |
| `GET /api/admin/privacy/consents/summary` | Agreed / withdrawn counts per purpose |
| `GET /api/account/privacy/consents` | The signed-in user's current answers |
| `PUT /api/account/privacy/consents` | `{"choices": [{"key": "…", "granted": true}], "source": "account"}` |

The admin endpoints need an administrator session. To act on answers in your own systems (stop a mailing list when
consent is withdrawn), subscribe a SIEM webhook to the `privacy.consent.*` events (Admin → **SIEM webhooks**).

## Application consent

Applications are your organisation's own by default: users are not asked, because the organisation already decided
the application may use their account. For an application from someone else (a partner's app, a marketplace
integration), turn on Admin → **Applications** → the application → *Policy* → **Require user consent**, and set its
*Privacy policy URL* and *Terms of service URL*.

Then, the first time a user signs in to the application, Nexid shows what it asks for (profile, e-mail address, phone
number, offline access, roles…) with links to its privacy policy and terms, and the user allows or denies it:

* **Allow** stores a grant for those scopes. The application is not asked about again unless it asks for more scopes
  or sends `prompt=consent`.
* **Deny** returns `access_denied` to the application.
* `prompt=none` without a grant returns `consent_required`.

Users see and revoke these grants in Account → Security → **Connected apps**. Revoking also ends the tokens the
application holds. Grants and denials are audit events (`oidc.consent.granted`, `oidc.consent.denied`).

## Related guides

* [Configuring data residency](data-residency.md): keep an organisation's data in its region.
* [Configuring data retention](data-retention.md): how long sign-in events, audit records and requests are kept.
