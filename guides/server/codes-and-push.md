---
title: Configuring codes, e-mail links and push
summary: Turn on e-mail and SMS codes and push approval as second factors, and e-mail links and one-time codes as passwordless sign-in. Connect an SMS gateway (Twilio, a webhook or any HTTP SMS API) and a push provider (FCM, APNs, a webhook or polling).
category: Server
section: Configuration
order: 2
---

# Configuring codes, e-mail links and push

The `otp` module adds five sign-in methods. Each is off until an organisation turns it on.

| Method | Kind | What the user does |
|---|---|---|
| E-mail codes | Second factor | Types a code sent to their confirmed e-mail address |
| SMS codes | Second factor | Types a code sent by text message to a phone number they confirmed |
| Push approval | Second factor | Approves the sign-in on a registered phone, optionally picking the number shown on screen |
| E-mail links (magic links) | Passwordless sign-in | Opens a link sent to their e-mail address |
| E-mail sign-in codes | Passwordless sign-in | Types a code sent to their e-mail address |

They are configured at three levels:

| Where | What | Scope |
|---|---|---|
| `Nexid:Modules` and `Nexid:Otp` | That the `otp` service runs; code length and lifetimes; the SMS and push providers | The installation |
| Admin → **Settings** → *Sign-in methods* | Which of the five methods the organisation uses; SMS countries; number matching; same-browser links | One organisation |
| Admin → **Applications** → an application → *Policy* | Whether *E-mail link* is an allowed sign-in method for the application | One application |

E-mail is sent with the installation's SMTP settings ([Configuring e-mail](email.md)), in the user's language.

## Turning the module on

Add `otp` to `Nexid:Modules` (Compose profile `otp`, Helm `modules: [otp]`; see
[Deploying only the modules you need](deployment-profiles.md)). The gateway then routes `/api/auth/otp/**` and
`/api/account/otp/**` to it, and Admin → Settings shows the *Sign-in methods* tab.

## Organisation settings

Admin → **Settings** → *Sign-in methods*:

| Setting | Default | Effect |
|---|---|---|
| E-mail codes | off | Second factor by e-mail. Users turn it on in Account → Security once their address is confirmed. |
| SMS codes | off | Second factor by SMS. Needs an SMS provider (below). Users add and confirm a phone number in Account → Security. |
| Allowed SMS country codes | all | Comma-separated calling codes (`92, 44, 1`). Numbers from other countries are refused, which limits toll fraud. |
| Push approval | off | Second factor on a registered phone. Needs a push provider (below). |
| Number matching | on | The phone asks the user to pick the number shown on the sign-in page, so a request they did not start cannot be approved by reflex (MFA fatigue). |
| E-mail links | off | Passwordless sign-in with a link. |
| Links only work in the browser that asked for them | on | The link is bound to a cookie of the browser that requested it. A link forwarded to, or opened by, someone else does not sign them in. Turn it off only if your users often request on a computer and open mail on a phone. |
| One-time sign-in codes by e-mail | off | Passwordless sign-in with a code. |

A user with a second factor (authenticator app, passkey, biometric, push…) is still asked for it after a passwordless
sign-in. After an e-mail first factor, e-mail codes are not offered as the second factor: it would be the same inbox.

The sign-in page offers passwordless e-mail only when the application allows *E-mail link* (Admin → Applications →
*Policy* → *Allowed sign-in methods*) and the organisation has turned on links or codes.

## Codes and lifetimes

| Key | Default | Effect |
|---|---|---|
| `Nexid:Otp:CodeLength` | `6` | Digits per code (6–10). |
| `Nexid:Otp:CodeLifetime` | `00:05:00` | How long an e-mail or SMS code is valid. |
| `Nexid:Otp:MaxAttempts` | `5` | Wrong codes before the code is burnt and a new one must be sent. |
| `Nexid:Otp:ResendAfter` | `00:00:30` | Minimum time between two codes to the same destination. |
| `Nexid:Otp:MaxSendsPerHour` | `10` | Codes and links sent to one user per hour, all channels together (then `429`). |
| `Nexid:Otp:MagicLinkLifetime` | `00:15:00` | How long an e-mail link is valid. Links work once. |

Codes and link tokens are stored only as hashes. Asking for a code or link for an address that has no account returns
the same answer as for a real one, and nothing is sent, so the form cannot be used to find out who has an account.

## SMS providers

`Nexid:Otp:Sms:Provider` picks how text messages are sent. With `None` (the default), SMS codes cannot be turned on.

| Provider | Keys | Notes |
|---|---|---|
| `Twilio` | `Sms:Twilio:AccountSid`, `Sms:Twilio:AuthToken`, and `Sms:Twilio:From` (a number) or `Sms:Twilio:MessagingServiceSid` | Twilio Programmable Messaging. |
| `Webhook` | `Sms:Webhook:Url`, `Sms:Webhook:Secret` | Nexid POSTs `{"to","text","tenant"}` to your gateway with `X-Nexid-Signature: sha256=<hex HMAC-SHA256 of the body>`. Verify it before sending. |
| `Http` | `Sms:Http:Url`, `Sms:Http:Method` (`POST`), `Sms:Http:Body`, `Sms:Http:ContentType` (`application/json`), `Sms:Http:Headers:<name>` | Any HTTP SMS API, such as a national bulk-SMS gateway. `{to}`, `{text}` and `{sender}` in the URL and body are replaced and encoded. |
| `Log` | — | Development only: the message, code included, is written to the log. The service refuses to start with it in Production. The Aspire AppHost uses it, with push `Polling`. |

`Nexid:Otp:Sms:SenderId` sets the alphanumeric sender name where the gateway and country allow it. The settings of
the chosen provider are checked at start-up; webhook and HTTP URLs must be `https` in Production.

```bash
# A bulk-SMS gateway with a GET API
Nexid__Otp__Sms__Provider=Http
Nexid__Otp__Sms__SenderId=ACME
Nexid__Otp__Sms__Http__Method=GET
Nexid__Otp__Sms__Http__Url=https://sms.example.pk/api/send?to={to}&mask={sender}&msg={text}&key=…
```

## Push providers

`Nexid:Otp:Push:Provider` picks how a phone is woken up when a sign-in waits for approval. With `None` (the default),
push approval cannot be turned on.

| Provider | Keys | Notes |
|---|---|---|
| `Fcm` | `Push:Fcm:ProjectId`, `Push:Fcm:ServiceAccount` (the service-account JSON) | Firebase Cloud Messaging HTTP v1, Android and iOS. |
| `Apns` | `Push:Apns:TeamId`, `Push:Apns:KeyId`, `Push:Apns:PrivateKey` (the `.p8` key), `Push:Apns:BundleId`, `Push:Apns:Production` (`true`) | Apple Push Notification service with a token-based key. |
| `Webhook` | `Push:Webhook:Url`, `Push:Webhook:Secret` | Nexid POSTs `{"deviceId","platform","pushToken","challengeId","tenant"}` with `X-Nexid-Signature`, for your own notification service. |
| `Polling` | — | No notification: the phone app checks for requests while it is open. Good for trials and kiosks. |

| Key | Default | Effect |
|---|---|---|
| `Nexid:Otp:Push:ApprovalLifetime` | `00:02:00` | How long a request waits on the phone. |
| `Nexid:Otp:Push:ActivationLifetime` | `00:10:00` | How long the QR code for adding a phone is valid. |
| `Nexid:Otp:Push:ClockSkew` | `00:05:00` | How far a phone's clock may be off. |

The notification only wakes the app; it carries no sign-in details. The app then fetches the request with a signed call.

## The phone app

Nexid does not ship a phone app: you publish your own, branded, or use the reference authenticator in
[examples/node](../../../examples/node/src/clients/push-authenticator.ts) to try push approval. The protocol:

1. **Activation.** Account → Security → *Add a phone* shows a QR code for
   `nexid-push://activate?origin=…&tenant=…&code=…`. The app makes a P-256 key pair on the phone and calls
   `POST {origin}/api/auth/otp/push/devices/activate` (header `X-Tenant: {tenant}`) with
   `{code, publicKey, name, platform, pushToken}`; `publicKey` is the SubjectPublicKeyInfo, DER, in base64. The answer
   holds the `deviceId`.
2. **Requests.** `GET /api/auth/otp/push/devices/{deviceId}/challenges` with headers `X-Nexid-Device-Timestamp`
   (Unix milliseconds) and `X-Nexid-Device-Signature`, the signature of `challenges\n{deviceId}\n{timestamp}`. Each
   request shows the organisation, IP address, browser and, with number matching, three numbers to pick from.
3. **Answer.** `POST /api/auth/otp/push/challenges/{challengeId}/respond` with
   `{deviceId, approve, number, timestamp, signature}`, signing
   `respond\n{challengeId}\n{deviceId}\n{approve|deny}\n{number}\n{timestamp}`.
4. **Push token.** `PUT /api/auth/otp/push/devices/{deviceId}/token` with `{pushToken, timestamp, signature}`, signing
   `token\n{deviceId}\n{pushToken}\n{timestamp}`, whenever FCM or APNs issues a new token.

Signatures are ECDSA P-256 with SHA-256, raw (64 bytes) or DER, in base64. Timestamps must be within the clock skew
and larger than the device's previous one, so a captured request cannot be replayed. The private key never leaves the
phone; keep it in the Secure Enclave or Android Keystore.

## Data residency

When an organisation restricts transfers ([Configuring data residency](data-residency.md)), Nexid sends its e-mail, SMS
and push messages only through providers listed in `Nexid:Residency:ProcessorsInRegion` (`email`, `sms`, `push`).
A provider that is not listed is refused, so the code cannot be sent rather than sent out of the region.

## Related guides

* [Configuring authentication](authentication.md): every sign-in method and the MFA policy of applications.
* [Routing users to their company's identity provider](enterprise-sso.md): SSO-only domains, where e-mail links are refused.
* [Configuring e-mail](email.md): the SMTP server.
