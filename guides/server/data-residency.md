---
title: Configuring data residency
summary: Keep each organisation's personal data in its region — one installation per region, a region chosen at sign-up, requests for another region's organisations redirected there, and outbound transfers (SIEM webhooks, e-mail, SMS and push providers) limited to allowed destinations.
category: Server
section: Configuration
order: 14
---

# Configuring data residency

Nexid keeps data in a region by running **one installation per region**, each with its own database, cache and
backups (for example `eu.id.example.com` in Frankfurt and `us.id.example.com` in Virginia). Nothing is replicated
between them. Data residency then adds:

| | What it does |
|---|---|
| Region of an organisation | Stamped when the organisation is created, from the installation that created it. It cannot be changed. |
| Region choice at sign-up | The sign-up page lists the regions; choosing another one moves the browser to that region's installation before anything is stored. |
| Misplaced requests | An organisation of another region is not served: its requests answer `421` with the region's address, and the web console moves there. |
| Transfer restrictions | Per organisation: SIEM webhooks only to allowed hosts; e-mail, SMS and push only through providers declared in the region. |

Data residency is off while `Nexid:Residency:Region` is empty (a single-region installation).

## Installation settings

Set the same `Regions` list on every installation, and its own `Region` on each:

| Key | Example | Effect |
|---|---|---|
| `Nexid:Residency:Region` | `eu` | This installation's region. New organisations get it. |
| `Nexid:Residency:Regions:<code>:Name` | `Europe (Frankfurt)` | Shown on the sign-up page and in Admin → Settings. |
| `Nexid:Residency:Regions:<code>:PublicOrigin` | `https://eu.id.example.com` | Where that region's installation is served. Must be `https` for the browser to be sent there. |
| `Nexid:Residency:ProcessorsInRegion` | `email`, `sms` | The external processors this installation uses that keep data in the region: `email` (the SMTP relay), `sms` (the SMS gateway), `push` (the push provider). |

```bash
# eu installation
Nexid__Residency__Region=eu
Nexid__Residency__Regions__eu__Name=Europe (Frankfurt)
Nexid__Residency__Regions__eu__PublicOrigin=https://eu.id.example.com
Nexid__Residency__Regions__us__Name=United States (Virginia)
Nexid__Residency__Regions__us__PublicOrigin=https://us.id.example.com
Nexid__Residency__ProcessorsInRegion__0=email
Nexid__Residency__ProcessorsInRegion__1=sms
```

Point a global host name (`id.example.com`) at any region, or use regional names only. A user who reaches the wrong
region is moved to the right one on their first request.

Organisations created before residency was configured have no region; they are served by the installation that holds
them.

## Organisation settings

Admin → **Settings** → *Privacy & residency* shows the organisation's region and:

| Setting | Default | Effect |
|---|---|---|
| Restrict transfers outside the region | off | Turns the two limits below on. |
| Allowed destinations for webhooks and SIEM exports | — | Host names (one per line). A host also allows its subdomains: `logs.example.eu` allows `siem.logs.example.eu`. A SIEM webhook to another host cannot be saved, and an existing one stops delivering. |

With transfers restricted, Nexid sends the organisation's messages only through the processors in
`Nexid:Residency:ProcessorsInRegion`:

| Processor not listed | Effect |
|---|---|
| `email` | No e-mail is sent for the organisation (confirmations, password resets, invitations, codes, links); each one is logged as a warning. E-mail codes and links answer `transfer_restricted`. |
| `sms` | SMS codes answer `transfer_restricted` and phones cannot be added. |
| `push` | Push approval is not offered. |

Messages are refused rather than sent out of the region. Use in-region providers, or turn those methods off.

## Moving an organisation

The region of an organisation is fixed: Nexid does not move data between installations. To move one, create it in the
other region and bring users in through SCIM or a directory synchronisation, then delete it from the first region.
Passkeys stay valid when both installations use the same relying party ID (see
[Configuring authentication](authentication.md#passkeys)); passwords and other factors are set up again.

## What residency does not cover

* The browser and the user's own devices are wherever the user is.
* Identity providers the organisation federates with, and the applications it signs users in to, receive the data the
  organisation configured them to receive.
* Operators of an installation (database administrators, backups) are in that installation's region; keep their access
  there too.

The privacy export (Account → Privacy → *Download your data*) names the organisation's data region.

## Related guides

* [Configuring privacy and consent](privacy-and-consent.md): processing purposes and consent records.
* [Configuring codes, e-mail links and push](codes-and-push.md): the SMS and push providers.
* [Production checklist](production.md).
