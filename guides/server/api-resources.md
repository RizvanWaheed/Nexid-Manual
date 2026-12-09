---
title: Protecting APIs, MCP servers and AI agents
summary: Define the APIs and MCP servers Nexid issues tokens for, bind every access token to one of them with resource indicators (RFC 8707), let clients discover them with protected-resource metadata (RFC 9728), exchange tokens down a chain of APIs (RFC 8693) and register themselves (RFC 7591, client ID metadata documents) and ask users for approval out of band (CIBA) — plus an open-source package for .NET APIs.
category: Server
section: Configuration
order: 5
---

# Protecting APIs, MCP servers and AI agents

MCP clients and AI agents act on behalf of users across many APIs. The OAuth standards they rely on keep each token
narrow: it is good for one API, with only the access that API needs, and it says who it is for. Nexid implements them
on its OpenID Connect server (OpenIddict, Apache-2.0):

| Standard | What it does | Status |
|---|---|---|
| Resource indicators (RFC 8707) | The client names the API it wants a token for; the token has that API as its only audience | Available |
| Protected-resource metadata (RFC 9728) | An API publishes which authorization server protects it and which scopes it accepts | Available |
| Token exchange (RFC 8693) | An API or agent swaps a token it received for one to call the next API, on behalf of the user | Available |
| Dynamic client registration (RFC 7591, RFC 7592) and client ID metadata documents | MCP clients register themselves, or identify themselves with a URL | Available |
| Client-initiated backchannel authentication (CIBA) | An agent asks the user to approve an action on their phone, by e-mail or SMS, or in My Account | Available |

## API resources

An API resource is an API that access tokens can be issued for: an MCP server, a company API, a partner service. It
has:

| Field | Example | Notes |
|---|---|---|
| Identifier | `https://mcp.contoso.com/mcp` | What clients send as `resource=` and what tokens carry as `aud`. An absolute `https` URI without query or fragment (`http` only for `localhost`), or a URN. It cannot change once created. |
| Name | Contoso MCP server | Shown on the consent screen. |
| Scopes | `mcp:tools mcp:resources` | The scopes the API accepts. A token for it carries only these (plus `openid` and `offline_access`). Nexid's own scopes (`openid`, `profile`, `authz.*`, `biometrics.*`…) are reserved. |
| Enabled | on | A disabled resource cannot be requested; tokens already issued stay valid until they expire. |

Identifiers are compared in canonical form: scheme and host lower-case, no default port, no lone trailing slash.
`HTTPS://MCP.Contoso.com:443/` and `https://mcp.contoso.com` are the same resource.

They come from three places:

| Where | Scope | Managed by |
|---|---|---|
| Admin → **API resources** | One organisation | Its administrators |
| `Nexid:OAuth:Resources` | Every organisation, or those listed in `Tenants` | The installation (read-only in the console) |
| Built into Nexid | Every organisation | Nexid (read-only): its own APIs, below |

Optional fields are published in the resource's metadata (RFC 9728): *Documentation URL*
(`resource_documentation`), *Data use policy URL* (`resource_policy_uri`), *Terms of service URL* (`resource_tos_uri`).
In configuration they are `DocumentationUrl`, `PolicyUrl` and `TermsUrl`.

```json
{
  "Nexid": {
    "OAuth": {
      "Resources": [
        {
          "Identifier": "https://mcp.example.com/mcp",
          "Name": "Example MCP server",
          "Scopes": [ "mcp:tools", "mcp:resources" ],
          "Tenants": [ ]
        }
      ]
    }
  }
}
```

## Allowing an application to request a resource

Validation is strict. An application gets a token for a resource only if it was granted that resource: Admin →
**Applications** → the application → *OpenID Connect client* (or *OAuth 2.0 client*) → *API resources this client may request*. Any other
`resource=` value is refused with `invalid_target`, including unknown or disabled resources and malformed URIs.

Granting a resource also lets the application request that resource's scopes. Changes apply to the next authorization
or token request, and to the next refresh of tokens already issued.

## Requesting tokens

**Interactive sign-in (authorization code).** Name the resources the application will need in the authorization
request; the consent screen lists them by name:

```http
GET /connect/authorize?response_type=code&client_id=…&scope=openid offline_access mcp:tools
    &resource=https%3A%2F%2Fmcp.contoso.com%2Fmcp&code_challenge=…&redirect_uri=…
```

Then ask the token endpoint for one of them:

```http
POST /connect/token
grant_type=authorization_code&code=…&code_verifier=…&resource=https%3A%2F%2Fmcp.contoso.com%2Fmcp
```

**Machine-to-machine (client credentials).**

```http
POST /connect/token
grant_type=client_credentials&scope=orders.read&resource=https%3A%2F%2Forders.contoso.com
```

The rules:

| Request | Result |
|---|---|
| One `resource` at the token endpoint | `aud` is that resource; scopes are the granted ones it accepts |
| Several `resource` at the token endpoint | `invalid_target`: one audience per token |
| No `resource`, one named at authorization | That one |
| No `resource`, several named at authorization | `invalid_target`: name one |
| A `resource` not named at authorization | `invalid_target` |
| No resource anywhere | As before: audiences come from the scopes (`nexid-authz`, `nexid-biometrics`) |

A refresh token keeps the whole grant. Each refresh can ask for a different authorized resource, so one sign-in serves
several APIs, each with its own narrow access token:

```http
POST /connect/token
grant_type=refresh_token&refresh_token=…&resource=https%3A%2F%2Forders.contoso.com
```

## Validating tokens in your API

Accept a token only if its `aud` is your identifier, exactly. In ASP.NET Core:

```csharp
builder.Services.AddAuthentication().AddJwtBearer(o =>
{
    o.Authority = "https://id.contoso.com";
    o.Audience = "https://mcp.contoso.com/mcp";
});
```

Check the scopes your endpoints need from the `scope` claim. A token with another audience was issued for another API
and must be refused, even if it is otherwise valid: this is what stops a token leaked by one MCP server from being
replayed against another.

## Discovery: protected-resource metadata (RFC 9728)

An MCP client starts from nothing but the API's URL. Discovery takes four requests:

1. It calls the API without a token. The API answers `401` with
   `WWW-Authenticate: Bearer resource_metadata="https://mcp.contoso.com/.well-known/oauth-protected-resource/mcp"`.
2. It reads that document: the `resource` identifier, `authorization_servers` (Nexid's issuer), `scopes_supported`.
3. It reads Nexid's metadata at `/.well-known/oauth-authorization-server` (RFC 8414), next to
   `/.well-known/openid-configuration`.
4. It signs the user in with `resource=` and the scopes, and calls the API again with an access token bound to it.

The metadata of an API lives at its own origin: the well-known suffix goes between host and path, so
`https://mcp.contoso.com/mcp` publishes at `https://mcp.contoso.com/.well-known/oauth-protected-resource/mcp`. The
`resource` in the document must be the API's identifier exactly.

### Your APIs: the resource-server package

`Nexid.AspNetCore.ResourceServer` (open source, in `src/Sdk`) does all of it for an ASP.NET Core API or MCP server:

```csharp
builder.Services.AddNexidResourceServer(builder.Configuration);    // section Nexid:ResourceServer
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapNexidProtectedResourceMetadata();                           // GET /.well-known/oauth-protected-resource/mcp
app.MapPost("/mcp", Handle).RequireAuthorization(p => p.RequireScope("mcp:tools"));
```

```json
{
  "Nexid": {
    "ResourceServer": {
      "Authority": "https://id.contoso.com",
      "Resource": "https://mcp.contoso.com/mcp",
      "Scopes": [ "mcp:tools" ],
      "ResourceName": "Contoso MCP server",
      "Organisation": "contoso"
    }
  }
}
```

| What it does | How |
|---|---|
| Accepts only tokens for this API | `aud` must be `Resource` exactly (RFC 8707); `typ` must be `at+jwt` (`AccessTokensOnly`) |
| Tells clients where its metadata is | every `401` carries `resource_metadata` (RFC 9728 §5.1) |
| Serves its metadata | at the well-known path derived from `Resource`, cacheable, readable cross-origin |
| Asks for missing scopes | `RequireScope(...)` answers `403` with `error="insufficient_scope"` and the scopes needed, so the client can ask the user for them |

With `Organisation` set, the package serves the copy Nexid hosts for the resource (cached `MetadataCacheDuration`, 5
minutes), so the name, scopes and links follow Admin → API resources without redeploying. Its own settings are the
fallback while Nexid cannot be reached, and a hosted copy naming another resource is ignored.

APIs in other languages publish the same document themselves. Nexid hosts a copy of every organisation's API
resource at `/api/oauth/protected-resources/{organisation}?resource={identifier}` (the *Metadata* link in Admin → API
resources), which they can serve, proxy, or name in their `resource_metadata`.

### Nexid's own APIs

Nexid's APIs are API resources too, identified by URLs on the public origin. They accept tokens bound to those URLs
as well as their historical audiences, so clients that do not use resource indicators keep working:

| API | Identifier | Metadata | Scopes | Historical audience |
|---|---|---|---|---|
| Authorization (RBAC, groups, ABAC, ReBAC, decisions) | `{origin}/v1` | `/.well-known/oauth-protected-resource/v1` | `authz.check`, `authz.read`, `authz.admin` | `nexid-authz` |
| AuthZEN access evaluation | `{origin}/access/v1` | `/.well-known/oauth-protected-resource/access/v1` | `authz.check` | `nexid-authz` |
| Biometrics | `{origin}/v1/biometrics` | `/.well-known/oauth-protected-resource/v1/biometrics` | `biometrics.*` | `nexid-biometrics` |

Their `401` answers carry `resource_metadata`. Granting one of them to an application lets it ask for tokens bound to
that API; which `authz.*` and `biometrics.*` scopes it may have is still set by the application's checkboxes.

### Authorization-server metadata

Nexid serves its metadata at both `/.well-known/openid-configuration` and `/.well-known/oauth-authorization-server`
(RFC 8414, which MCP clients try first). Both carry `protected_resources` (RFC 9728 §4): Nexid's own APIs. An
organisation's API resources are not listed there, because the document is the same for every organisation; their
metadata names Nexid instead.

### Example

`examples/dotnet/Nexid.Examples.McpServer` is an MCP server (Streamable HTTP, port 7010) built on the package. The
example seed creates its API resource (`http://localhost:7010/mcp`, scopes `mcp:tools orders.read`) and grants it to
the *Examples · Orders CLI* client. Its `exchange` tool swaps the caller's token for an Orders API token (token exchange,
below) with the server's own client (*Examples · MCP server*, `NEXID_MCP_CLIENT_ID` / `NEXID_MCP_CLIENT_SECRET`). Point an MCP client at `http://localhost:7010/mcp`, or follow the flow by hand:

```bash
curl -i http://localhost:7010/mcp -X POST -d '{}'                               # 401 + resource_metadata
curl http://localhost:7010/.well-known/oauth-protected-resource/mcp             # metadata
curl http://localhost:8080/.well-known/oauth-authorization-server               # Nexid
```

## Calling the next API: token exchange (RFC 8693)

An MCP server or API that receives a user's token sometimes needs to call another API for the same user. It must not
forward the token it received (its audience is itself, and the next API would rightly refuse it). It exchanges it at
the token endpoint for a token bound to the next API:

```http
POST /connect/token
Authorization: Basic <the MCP server's client id and secret>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<the access token the MCP server received>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&resource=https%3A%2F%2Forders.contoso.com
&scope=orders.read
```

The answer is an access token (`issued_token_type` is `urn:ietf:params:oauth:token-type:access_token`) for the Orders
API, for the same user:

```json
{ "sub": "…the user…", "aud": "https://orders.contoso.com", "scope": "orders.read",
  "client_id": "mcp-server", "act": { "sub": "mcp-server" } }
```

### Turning it on for an application

Admin → **Applications** → the API's application → *OAuth 2.0 client* (or *OpenID Connect client*) → *Token exchange*.
Only confidential clients (web back ends, machines) can exchange: the exchange is authenticated with the client's own
credentials.

| Setting | Effect |
|---|---|
| Token exchange | The client may use the token-exchange grant |
| Mode | **Delegation** (default): the new token names the client in `act`. **Impersonation**: it does not; the next API cannot tell who called. Choose it only for trusted internal services. |
| APIs it serves | Tokens issued for these API resources are the ones it may exchange |
| API resources it may request | (above) the APIs it may exchange them for |

### The rules

| Rule | Refused with |
|---|---|
| Only access tokens issued by Nexid can be exchanged (`subject_token_type` access token) | `invalid_request` / `invalid_grant` |
| The subject token's audience must be an API the client serves: an API exchanges its own callers' tokens, never a token meant for someone else | `invalid_grant` |
| The target must be named (`resource` or `audience`), exactly one, among the client's API resources | `invalid_target` |
| Scopes never exceed the subject token's, and only those the target accepts are kept | `invalid_scope` |
| The new token never outlives the subject token (and at most `MaxLifetime`) | `invalid_grant` when expired |
| If the subject token names who may act for it (`may_act`), only they can exchange it | `invalid_grant` |
| A delegation chain has at most `MaxDelegationDepth` actors (nested `act`) | `invalid_grant` |
| Impersonation cannot be applied to a token that already records actors: the chain would be lost | `invalid_grant` |

Because scopes only ever narrow, an API that calls other APIs for the user lists their scopes among its own accepted
scopes (the MCP example accepts `mcp:tools orders.read`). The user consents to them when signing in to it, so the
chain never reaches beyond what the user approved.

### Agents with their own identity

An AI agent that calls through an API can prove its own identity with an `actor_token` (its own access token,
`actor_token_type` access token). The new token's `act` then names the agent, with the client that made the exchange,
and the previous chain nested inside:

```json
"act": { "sub": "agent-7", "client_id": "orders-gateway", "act": { "sub": "mcp-server" } }
```

APIs read the chain with `ActorChain.Of(User)` from the resource-server package, the current actor first.

### Installation settings

| Key | Default | Effect |
|---|---|---|
| `Nexid:OAuth:TokenExchange:Enabled` | `true` | `false` turns token exchange off for every client |
| `Nexid:OAuth:TokenExchange:MaxDelegationDepth` | `3` | Most actors one token may record (1–10) |
| `Nexid:OAuth:TokenExchange:MaxLifetime` | `00:15:00` | Longest lifetime of an exchanged token |

Every exchange is audited, refused ones included (`oauth.token.exchanged`, `oauth.token.exchange_refused`): the user,
the client, the actor, the source and target APIs, the scopes, the mode and the whole actor chain.

## Clients that register themselves (RFC 7591, RFC 7592, client ID metadata documents)

An MCP client meets a new server and has no client ID there. MCP gives it two ways to get one, and Nexid supports both:

* **Dynamic Client Registration (RFC 7591).** The client `POST`s its metadata to the registration endpoint
  (`registration_endpoint` in the discovery documents) and gets a `client_id` back, with a registration access token
  to read, update or delete its registration later (RFC 7592).
* **Client ID metadata documents.** The client uses an https URL as its `client_id`; that URL serves a JSON document
  with its metadata. Nexid fetches it the first time the client signs a user in, registers the client from it and
  refreshes its copy every hour. Advertised as `client_id_metadata_document_supported: true`.

### What a self-registered client can do

Whatever it asks for, a self-registered client is held to these rules:

| Rule | Detail |
|---|---|
| Public client with PKCE | `token_endpoint_auth_method` must be `none`; PKCE (`S256`) is required on every authorization |
| Authorization code only | `grant_types` may hold `authorization_code` and `refresh_token`; `response_types` only `code` |
| Redirect URIs | https, or http on a loopback address (`127.0.0.1`, `[::1]`, `localhost`) for native apps; no fragment, at most 10 |
| Consent | The consent screen is always shown: the user sees the client's name, logo and links and the APIs it asks for |
| APIs | Only the API resources opened to self-registered clients (**API resources › Available to self-registered clients**), with their scopes; plus `openid`, `profile`, `email`, `offline_access` |
| Assignment | Not required: any user of the organisation can approve it for themselves |
| Expiry | Deleted after a number of days without a token being issued (30 by default) |

Self-registered clients appear under **Applications** with a badge, and under **Client registration › Self-registered
clients**, where an administrator can delete them.

### Choosing who may register

**Admin › Client registration** sets, for each organisation:

| Setting | Choices |
|---|---|
| Who may register | **No one**; **Holders of an initial access token** (default); **Anyone** (open, limited per IP address) |
| Client metadata documents | Off by default; optionally only from listed domains (`claude.ai`, `vscode.dev`, …; subdomains included) |
| Unused clients | Days without use before deletion (1–3650) |

An initial access token (RFC 7591 §3) is created on the same page, shown once, and can expire, allow a set number of
registrations and be revoked. The client sends it as `Authorization: Bearer` on the registration request.

### Registering a client

```http
POST /connect/register?tenant=contoso
Authorization: Bearer nxr_…                      # the initial access token, unless registration is open
Content-Type: application/json

{
  "client_name": "Contoso desktop agent",
  "redirect_uris": ["http://127.0.0.1:33418/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "token_endpoint_auth_method": "none",
  "scope": "openid offline_access mcp:tools",
  "software_id": "contoso-agent",
  "software_version": "2.4.0"
}
```

```http
HTTP/1.1 201 Created
Cache-Control: no-store

{
  "client_id": "dyn_…",
  "client_id_issued_at": 1765270000,
  "registration_access_token": "nxm_…",
  "registration_client_uri": "https://id.contoso.com/connect/register/dyn_…",
  "token_endpoint_auth_method": "none",
  "scope": "openid offline_access mcp:tools",
  …
}
```

`GET`, `PUT` and `DELETE` on `registration_client_uri`, with the registration access token as bearer, read, replace and
delete the registration (RFC 7592). Errors follow RFC 7591: `invalid_redirect_uri`, `invalid_client_metadata`, and
`401` with `WWW-Authenticate: Bearer error="invalid_token"` for a missing or wrong token.

### Client metadata documents

The document at the client's URL states its own URL as `client_id`:

```json
{
  "client_id": "https://app.contoso.com/oauth/client.json",
  "client_name": "Contoso agent",
  "redirect_uris": ["https://app.contoso.com/callback"],
  "grant_types": ["authorization_code"],
  "token_endpoint_auth_method": "none"
}
```

Nexid fetches it over https only, without following redirects, within 5 seconds and 5 KB, and refuses hosts that
resolve to private, loopback, link-local or other reserved addresses, so a document URL cannot reach internal services.

### Which organisation a client belongs to

Discovery documents and the issuer are the same for every organisation, so a self-registered client's organisation is
resolved in this order:

1. the organisation the request is addressed to: `?tenant=` or the organisation's own host name;
2. the organisation of the initial access token;
3. `Nexid:OAuth:Registration:DefaultTenant`.

A request that resolves to none is refused. Two consequences of one issuer per installation:

* A client metadata document URL is registered with one organisation per installation; signing in to another
  organisation with the same URL is refused.
* A client metadata document URL is at most 100 characters (the length of a client ID).

Per-organisation issuers, which lift both limits, are planned.

### Installation settings

| Key | Default | Effect |
|---|---|---|
| `Nexid:OAuth:Registration:Enabled` | `true` | `false`: no registration endpoint and no metadata documents, whatever organisations chose |
| `Nexid:OAuth:Registration:ClientMetadataDocuments` | `true` | `false`: metadata documents refused everywhere and not advertised |
| `Nexid:OAuth:Registration:DefaultTenant` | empty | Organisation (slug) of registrations that name none; empty refuses them |
| `Nexid:OAuth:Registration:MaxRegistrationsPerHour` | `20` | Open registrations per IP address per hour (per replica), on top of the gateway's sign-in rate limit |
| `Nexid:OAuth:Registration:MetadataDocumentTimeout` | `00:00:05` | Time allowed to fetch a metadata document |
| `Nexid:OAuth:Registration:MetadataDocumentMaxBytes` | `5120` | Largest metadata document (512–65536) |
| `Nexid:OAuth:Registration:MetadataDocumentRefresh` | `01:00:00` | How long a fetched document is reused |
| `Nexid:OAuth:Registration:AllowPrivateNetworks` | `false` | Development only: allow documents on private addresses |

Registrations, updates and deletions are audited (`oauth.client.registered`, `oauth.client.updated`,
`oauth.client.deleted` with `client`, `admin` or `expiry` as the actor), as are the rules and initial access tokens
(`admin.oauth.registration_policy_updated`, `admin.oauth.initial_access_token_created`, `.revoked`).

## Asking the user out of band (OpenID Connect CIBA)

An agent often works where the user is not — a scheduled job, a chat bot, a back end. Client-Initiated Backchannel
Authentication lets it ask Nexid to get the user's approval on another device, then receive tokens to act for them.

```
Agent ──POST /connect/ciba (login_hint, scope, binding_message)──▶ Nexid ──push / e-mail / SMS──▶ user's phone
Agent ◀─────────── auth_req_id, expires_in, interval ─────────────  Nexid ◀──── approve / deny ──── user
Agent ──POST /connect/token (grant_type=urn:openid:params:grant-type:ciba, auth_req_id)──▶ tokens
```

### Turning it on

1. **Admin › Agent approvals (CIBA)**: allow it for the organisation, and choose how users are asked:
   | Channel | How the user answers |
   |---|---|
   | Push | On the phones registered for push approval (the same authenticator as push MFA): approve or deny, comparing the binding message |
   | My Account | **My Account › Agent approvals**, signed in; the list refreshes on its own |
   | E-mail | A link to My Account › Agent approvals (needs My Account on), sent to the confirmed address |
   | SMS | The same link, to the phone confirmed for SMS codes |

   Also: whether a `binding_message` is required (default yes) and how long a request waits (default 300 s).
2. **The application's OAuth settings** (confidential clients — web back ends and machine clients): tick
   **Backchannel authentication**, choose **poll** or **ping** delivery (ping needs an https notification endpoint),
   and optionally require the user's own approval code (`user_code`).

### Making a request

```http
POST /connect/ciba
Authorization: Basic base64(client_id:client_secret)
Content-Type: application/x-www-form-urlencoded

scope=openid%20orders.read&login_hint=ada%40contoso.com&binding_message=Order%20%23A-1043
&resource=https%3A%2F%2Fapi.contoso.com%2Forders&requested_expiry=300
```

```json
{ "auth_req_id": "nxc_…", "expires_in": 300, "interval": 5 }
```

| Parameter | Rules |
|---|---|
| `scope` | Must contain `openid`; only scopes the client may request |
| `login_hint` / `id_token_hint` | Exactly one. `login_hint` is an e-mail address or user name; `id_token_hint` an ID token Nexid issued to this client (it may have expired). `login_hint_token` and signed requests (`request`) are not supported |
| `binding_message` | 1–64 characters of plain text, shown by the agent and on the approval screen; required unless the organisation turned that off |
| `user_code` | Required when the client is configured for it: the code the user set in My Account |
| `resource` | One API resource (RFC 8707); the tokens are for it alone |
| `requested_expiry` | Seconds; capped by the installation |
| `client_notification_token` | Ping clients: the bearer token Nexid sends to the notification endpoint |

A hint that matches nobody is answered exactly like one that matches: the request simply never gets approved and
expires, so the endpoint cannot tell who has an account. A user with several requests already pending is not asked
again until they answer (the request is accepted, and expires).

### Getting the tokens

The client polls the token endpoint no faster than `interval`:

```http
POST /connect/token
Authorization: Basic base64(client_id:client_secret)

grant_type=urn:openid:params:grant-type:ciba&auth_req_id=nxc_…
```

| Answer | Meaning |
|---|---|
| `authorization_pending` | The user has not answered yet |
| `slow_down` | Polled too soon: wait 5 seconds longer from now on |
| `access_denied` | The user denied it, or the user's access forbids it now (assignment, MFA, conditional access) |
| `expired_token` | The request expired |
| tokens | Access token (one audience), ID token, and a refresh token with `offline_access` |

In **ping** mode Nexid POSTs `{"auth_req_id": "…"}` to the client's notification endpoint, with
`Authorization: Bearer <client_notification_token>`, once the user has answered; the client then calls the token
endpoint once.

The user's access is evaluated when the tokens are issued, exactly as for a sign-in. The tokens' `amr` is `swk` for a
push approval, and the session's methods for an approval in My Account — so an application that requires MFA accepts
approvals from an MFA session in My Account, not from push alone.

### Installation settings

| Key | Default | Effect |
|---|---|---|
| `Nexid:OAuth:Ciba:Enabled` | `true` | `false`: no endpoint and nothing advertised, whatever organisations chose |
| `Nexid:OAuth:Ciba:MaxExpiry` | `00:10:00` | Longest a request can wait |
| `Nexid:OAuth:Ciba:Interval` | `5` | Seconds between polls (1–60) |
| `Nexid:OAuth:Ciba:MaxPendingPerUser` | `3` | Pending requests per user that reach them |
| `Nexid:OAuth:Ciba:NotificationTimeout` | `00:00:05` | Time allowed for a ping |
| `Nexid:OAuth:Ciba:AllowHttpLoopbackNotifications` | `false` | Development only: http notification endpoints on loopback |

The discovery documents advertise `backchannel_authentication_endpoint`, `backchannel_token_delivery_modes_supported`
(`poll`, `ping`), `backchannel_user_code_parameter_supported` and the CIBA grant type. Requests, answers and tokens are
audited (`oauth.ciba.requested`, `oauth.ciba.approved`, `oauth.ciba.denied`, `oauth.token.ciba`,
`user.ciba.push_approved`, `user.ciba.push_denied`); erasing a user deletes their requests and code.

## Audit

Authorizations record the resources named (`oidc.authorize.succeeded`), client-credentials tokens record their
audience (`oauth.token.client_credentials`), and resource changes are audited (`admin.api_resource.created`,
`.updated`, `.deleted`; `admin.app.oauth_updated` with the application's resources).

## Related guides

* [Configuring authorization](authorization.md): Nexid's own authorization APIs and their scopes.
* [Configuring privacy and consent](privacy-and-consent.md): the consent screen for third-party applications.
