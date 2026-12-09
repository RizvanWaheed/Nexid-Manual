---
title: Configuring e-mail
summary: Send e-mail confirmations, password resets and invitations through your SMTP server or a relay service.
category: Server
section: Configuration
order: 10
---

# Configuring e-mail

Nexid sends e-mail for address confirmation, password reset and invitations (for example, the administrator of a new
child organisation). Every identity service reads the same `Nexid:Smtp` settings.

| Key | Default | Notes |
|---|---|---|
| `Nexid:Smtp:Host` | — | SMTP server or relay (`smtp.office365.com`, `email-smtp.eu-west-1.amazonaws.com`, `smtp.sendgrid.net`…). |
| `Nexid:Smtp:Port` | `587` | Submission port with STARTTLS. |
| `Nexid:Smtp:EnableSsl` | `true` | Keep it on outside a closed test network. |
| `Nexid:Smtp:Username` | — | Leave empty for a relay that does not authenticate. |
| `Nexid:Smtp:Password` | — | Provide it as a secret, not in `appsettings.json` (see [Managing keys and secrets](keys-and-secrets.md)). |
| `Nexid:Smtp:From` | `no-reply@localhost` | Sender address; use one your domain's SPF and DKIM records cover. |

```bash
Nexid__Smtp__Host=smtp.example.com
Nexid__Smtp__Username=nexid
Nexid__Smtp__Password=…
Nexid__Smtp__From="Example ID <no-reply@example.com>"
```

> [!WARNING]
> Without `Nexid:Smtp:Host`, nothing is sent: each message, **including password-reset links**, is written to the
> log at warning level instead. That is convenient in development and unacceptable in production: set a host, or
> keep such logs away from anyone who must not reset other people's passwords.

Messages are HTML and use the organisation's branding and language (Admin → Settings & branding). Whether e-mail
confirmation is required at registration is an organisation setting; see
[Configuring authentication](authentication.md#registration).
