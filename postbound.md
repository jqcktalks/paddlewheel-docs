# Postbound API

Postbound is an email API for product teams: you send and receive email over HTTPS, authenticate with API keys, and manage domains, webhooks and billing from the portal or the API.

<!-- Source: Paddlewheel-Inc/postbound-docs @ c51515b -->

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Authentication](#authentication)
- [Requests and responses](#requests-and-responses)
- [Emails](#emails)
- [Domains](#domains)
- [Receiving](#receiving)
- [Webhooks](#webhooks)
- [Audiences](#audiences)
- [Workspaces](#workspaces)
- [Sending limits and enforcement](#sending-limits-and-enforcement)
- [Plans and billing](#plans-and-billing)

## Overview

Postbound is an email API with a Resend-compatible request style. You send with HTTPS, authenticate with API keys, and manage domains, webhooks and billing from the [portal](https://postbound.app) or the API. This reference is for developers and operators integrating Postbound into their product.

All paths in this document are relative to the base URL:

```
https://api.postbound.app
```

### Start here

- [Quick start](#quick-start): create a key, verify a domain and send your first email.
- [Authentication](#authentication): API keys, permissions and portal sessions.
- [Send an email](#send-an-email): request shape, recipients, HTML, tags and idempotency.
- [Domains](#domains): ownership, DKIM, SPF / MAIL FROM and verification.
- [Webhooks](#webhooks): delivery events, signing secrets and retries.
- [Plans and billing](#plans-and-billing): Stamp, Letter, Large Letter, Parcel and Postmaster.
- [Sending limits and enforcement](#sending-limits-and-enforcement): enforcement status, appeals and sending limits.

### How Postbound is organized

| Concept | Meaning |
| --- | --- |
| **Workspace** | Your billing and data tenant (also called an *account* in the API). API keys, domains and emails belong to one workspace. |
| **Domain** | A sending (and optionally receiving) hostname you verify with DNS. |
| **API key** | A Bearer token (`pb_…`) with either `sending_access` or `full_access`. |
| **Webhook** | An HTTPS endpoint that receives signed event notifications. |

**Workspace (account).** A workspace is the unit of isolation and billing. In API JSON you may see the same entity described as an account. Each workspace has:

- Its own domains, API keys, emails, audiences and webhooks
- One active plan and monthly email quota
- Members with roles (`owner`, `admin`, `member`) when you use the portal

You can belong to more than one workspace. Portal sessions switch the active workspace. API keys are always bound to a single workspace.

**Domains.** A domain is a hostname you authenticate for sending (and optionally receiving). Typical choices:

- Apex: `example.com`
- Subdomain: `mail.example.com` or `notifications.example.com`

Postbound returns the DNS records to publish. Ownership verification is required before that domain can appear in `from`.

**Emails.** You create outbound messages with `POST /emails`. Postbound queues them for delivery workers. Lifecycle progress appears as:

- `last_event` on the email object
- Detailed `events[]` on `GET /emails/:id`
- Webhook deliveries when you subscribe

Inbound messages (receiving) are a separate resource under `/emails/receiving`.

**Webhooks.** Webhooks notify your HTTPS endpoint when something happens (delivery, bounce, domain verified, inbound received and so on). HTTP webhooks use [Standard Webhooks](https://www.standardwebhooks.com) signatures. Discord and Microsoft Teams endpoints are also supported.

**Quotas and limits.** Plans set monthly send quota, domain limits, webhook endpoint limits and included inboxes. HTTP rate limits apply separately (see [Rate limits](#rate-limits)). Stamp is also limited to 150 recipients a day. See [Sending limits and enforcement](#sending-limits-and-enforcement) for every plan's limits and how to ask for more.

### Compatibility

Request and response shapes follow [Resend](https://resend.com)-style conventions where practical:

- Lists use `{ "object": "list", "has_more": boolean, "data": […] }`
- Errors use `{ "statusCode", "name", "message", "request_id" }`
- Cursor pagination uses `limit` with `after` or `before`

Where Postbound differs (billing, receiving, workspaces, permissions, appeals), this document says so.

### Getting help

Use in-product support from the portal, or contact the address listed on your plan. Include the `request_id` from any failed API response when you open a ticket.

## Quick start

This walkthrough takes you from a new workspace to a delivered message.

1. **Create a workspace.** Sign up at [postbound.app](https://postbound.app). Signing up creates your first workspace. Everything you send, store and bill against lives in that workspace. New workspaces start on the Stamp plan (see [Plans and billing](#plans-and-billing)). Before the workspace sends its first email, an owner or admin must add [business details](#business-details).

2. **Create an API key.** In the portal, open **API keys** and create a key with **Full access** while you explore. For production sending from servers, prefer a **Sending** key scoped to one domain when you can. The create response returns the secret once:

   ```json
   {
     "id": "…",
     "token": "pb_…"
   }
   ```

   Store `token` somewhere secret. Postbound cannot show it again. See [API keys](#api-keys) for permissions.

3. **Add and verify a domain.**

   ```bash
   curl -X POST https://api.postbound.app/domains \
     -H "Authorization: Bearer pb_your_api_key" \
     -H "Content-Type: application/json" \
     -d '{"name":"mail.example.com"}'
   ```

   The response includes DNS records you must publish:

   | Record | Purpose |
   | --- | --- |
   | **Ownership** (`TXT`) | Proves you control the domain |
   | **DKIM** (`TXT` at `postbound._domainkey`) | Signs outbound mail |
   | **SPF / MAIL FROM** (`MX` + `TXT` on `send`) | Bounce handling and SPF for the return path |

   After DNS propagates, verify:

   ```bash
   curl -X POST https://api.postbound.app/domains/<domain_id>/verify \
     -H "Authorization: Bearer pb_your_api_key"
   ```

   Ownership becomes `verified` when the ownership check succeeds (often automatically via webhook). Full DNS details: [Domains](#domains) and [DNS records](#dns-records).

   > **Note:** Sending requires a verified domain. The `from` address on every send must use a domain that is ownership-verified for your workspace.

4. **Send an email.**

   ```bash
   curl -X POST https://api.postbound.app/emails \
     -H "Authorization: Bearer pb_your_api_key" \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: onboard-001" \
     -d '{
       "from": "Acme <hello@mail.example.com>",
       "to": ["you@example.org"],
       "subject": "Hello from Postbound",
       "html": "<p>It works.</p>"
     }'
   ```

   Successful response:

   ```json
   {
     "id": "…"
   }
   ```

   Retrieve the message and its events with `GET /emails/:id` (see [Retrieve an email](#retrieve-an-email)).

5. **Subscribe to webhooks.** Create a webhook for delivery outcomes:

   ```bash
   curl -X POST https://api.postbound.app/webhooks \
     -H "Authorization: Bearer pb_your_api_key" \
     -H "Content-Type: application/json" \
     -d '{
       "endpoint": "https://example.com/webhooks/postbound",
       "events": ["email.delivered", "email.bounced", "email.complained"]
     }'
   ```

   Save the one-time `signing_secret` (`whsec_…`) and verify signatures as described in [Verifying signatures](#verifying-signatures).

Next steps:

- [Schedule an email](#schedule-an-email)
- [Attachments](#attachments)
- [Receive inbound mail](#receiving)
- [Upgrade your plan](#plans-and-billing)

## Authentication

Postbound accepts two customer auth mechanisms on most routes: API keys and portal sessions.

### API key (recommended for servers)

Send the key as a Bearer token:

```http
Authorization: Bearer pb_your_api_key
```

Keys start with `pb_`. You create them in the portal or with [`POST /api-keys`](#create-an-api-key) (full-access key or session required). Each key belongs to exactly one workspace.

### Permissions

| Value | Access |
| --- | --- |
| `sending_access` | Only `POST /emails` and `POST /emails/batch`. Optional `domain_id` restricts the key to that domain. |
| `full_access` | Manage domains, keys, webhooks, audiences, billing (read and checkout flows), list and retrieve emails, the receiving API and other manage routes. |

If a sending key calls a manage route, the API responds with a `restricted_api_key` error.

### Portal session

The [Postbound portal](https://postbound.app) uses an HTTP-only cookie (`pb_session`) after login, OAuth or passkey sign-in. Session requests must come from an allowed portal origin.

Sessions act like full access for the **selected workspace**, and also unlock user-scoped routes such as profile, appeals, sending limits and privacy exports. API keys cannot call those user-only routes.

To switch workspace (session only):

```http
POST /auth/workspace
Content-Type: application/json

{ "workspace_id": "…" }
```

### Choosing the right credential

| Use case | Use |
| --- | --- |
| Application servers sending mail | API key (`sending_access` when possible) |
| Backend admin tooling and sync jobs | API key (`full_access`) |
| Browser portal UI | Session cookie |
| CI scripts | API key stored as a secret |

### Missing or invalid credentials

Unauthenticated calls receive an error such as `missing_api_key` or `invalid_api_key`. See [Errors](#errors).

### API keys

#### Create an API key

`POST /api-keys`

Requires a full-access key or portal session.

| Field | Required | Notes |
| --- | --- | --- |
| `name` | Yes | Label shown in the portal |
| `permission` | Yes | `full_access` or `sending_access` |
| `domain_id` | No | Only valid with `sending_access` |

```bash
curl -X POST https://api.postbound.app/api-keys \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production sender",
    "permission": "sending_access",
    "domain_id": "…"
  }'
```

Response (the token is shown once):

```json
{
  "id": "…",
  "token": "pb_…"
}
```

> **Warning:** Store the token immediately. Postbound stores a hash of the key. If you lose the token, create a new key and revoke the old one.

#### List API keys

`GET /api-keys`

```bash
curl https://api.postbound.app/api-keys \
  -H "Authorization: Bearer pb_your_api_key"
```

Returns a list object. Secrets are never included.

#### Revoke an API key

`DELETE /api-keys/:id`

```bash
curl -X DELETE https://api.postbound.app/api-keys/<key_id> \
  -H "Authorization: Bearer pb_your_api_key"
```

Revocation is immediate. In-flight requests that already authenticated may finish. New requests with that token fail.

#### Key security practices

- Prefer `sending_access` with `domain_id` for production senders.
- Rotate keys after staff changes or suspected leakage.
- Never embed keys in mobile apps or public frontend code.
- Pass `Idempotency-Key` on sends so retries stay safe if a key is rotated mid-deploy.

## Requests and responses

### Base URL

```
https://api.postbound.app
```

### Format

Send JSON with `Content-Type: application/json` unless you are uploading multipart files (avatars, logos, appeal attachments).

### Idempotency

`POST /emails` accepts an optional header:

```http
Idempotency-Key: <string of at most 256 characters>
```

Replaying the same key for the same workspace returns the original result and may set `Idempotent-Replayed` on the response.

### Request ids

Every response includes `X-Request-Id`. Error bodies also include `request_id`. Quote it when you contact support.

### Resource map

| Area | Prefix |
| --- | --- |
| Send | `POST /emails`, `POST /emails/batch` |
| Email history | `GET /emails`, `GET /emails/:id`, cancel and reschedule |
| Receiving | `/emails/receiving…` |
| Domains | `/domains` |
| API keys | `/api-keys` |
| Webhooks | `/webhooks` |
| Audiences | `/audiences` |
| Account and billing | `/account`, `/billing` |
| Workspaces | `/workspaces`, `/auth/workspace` |
| Public plans | `GET /public/plans` |

### Errors

Errors use this envelope:

```json
{
  "statusCode": 422,
  "name": "validation_error",
  "message": "Human-readable explanation",
  "request_id": "…"
}
```

The request id is also returned as the `X-Request-Id` header.

#### HTTP status codes

| Status | Typical meaning |
| --- | --- |
| `400` / `422` | Validation or invalid parameters |
| `401` | Missing or invalid credentials |
| `403` | Authenticated but not allowed |
| `404` | Unknown id |
| `409` | Conflict, for example an appeal already open, a stale revision, or missing business details at checkout |
| `429` | Rate limited (`Retry-After` set) |
| `500` | Unexpected server error |

#### Common error names

| Name | Meaning |
| --- | --- |
| `missing_api_key` | No Bearer token |
| `invalid_api_key` | Token unknown or revoked |
| `restricted_api_key` | Sending key used on a manage route |
| `invalid_session` / `not_signed_in` | Portal session problems |
| `invalid_origin` | Cookie call from a disallowed origin |
| `validation_error` | General validation failure |
| `missing_required_field` | Required JSON field absent |
| `invalid_parameter` | Bad field value |
| `invalid_from_address` | `from` domain is missing or not verified |
| `invalid_scheduled_date` | Bad `scheduled_at` |
| `invalid_attachment` | Attachment content or size invalid |
| `invalid_json` | Body is not JSON |
| `not_found` | Resource missing |
| `domain_already_exists` | Domain already exists in the workspace |
| `domain_verification_unavailable` | Ownership provider unavailable |
| `workspace_limit_reached` | Too many workspaces for the plan |
| `sending_restricted` | Sends are blocked for the workspace (access or enforcement) |
| `business_details_required` | The workspace has not added business details (`403` on sends, `409` on checkout) |
| `account_suspended` | Your login account is suspended or banned (`403`) |
| `rate_limit_exceeded` | Too many HTTP requests |
| `forbidden` | Permission denied |
| `method_not_allowed` | Wrong HTTP method |
| `internal_server_error` | Unexpected failure |

Always rely on `name` and `message` rather than guessing from the status code alone.

### Pagination

List endpoints return:

```json
{
  "object": "list",
  "has_more": true,
  "data": [ … ]
}
```

| Param | Description |
| --- | --- |
| `limit` | Page size, typically 1 to 100 (default 20) |
| `after` | Return items after this id (newer or older depending on the endpoint's ordering) |
| `before` | Return items before this id |

Do not send `after` and `before` together.

To walk pages:

1. Request with `limit`.
2. If `has_more` is true, take the last id in `data` and pass it as `after` (or follow the endpoint's documented direction).
3. Stop when `has_more` is false or `data` is empty.

Ids are opaque UUIDs. Do not invent cursors.

### Rate limits

Postbound enforces HTTP rate limits separately from monthly email quotas.

Default limits for authenticated API traffic:

| Setting | Typical default |
| --- | --- |
| Sustained rate | 10 requests per second |
| Burst | 20 |

Responses include these headers:

- `RateLimit-Limit`
- `RateLimit-Remaining`
- `RateLimit-Reset`

When you exceed the limit you get HTTP `429`, error name `rate_limit_exceeded`, and a `Retry-After` header.

Sign-up, login and similar public auth routes use a stricter per-IP limiter (around 0.5 requests per second with a small burst).

The monthly send quota (Stamp 4,000, Letter 40,000 and so on) counts outbound email volume for the billing period. Hitting quota is a billing matter, not the HTTP `429` limiter. Turn on pay-as-you-go or upgrade when you need more volume (see [Plans and billing](#plans-and-billing)).

#### Other limits

| Area | Limit |
| --- | --- |
| Batch size | 100 messages |
| Recipients per message | 50 |
| Inbound message size | 25 MB |
| Outbound attachments | 40 MB total |
| Idempotency key length | 256 characters |

## Emails

### Send an email

`POST /emails`

Creates and queues an outbound message. Requires `sending_access` or `full_access` (or a portal session). The workspace must be allowed to send, and `from` must use an ownership-verified domain.

Headers:

```http
Authorization: Bearer pb_your_api_key
Content-Type: application/json
Idempotency-Key: optional-unique-string
```

Request body:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | Yes | Sender, for example `Acme <hello@mail.example.com>` or `hello@mail.example.com` |
| `to` | string or string[] | Yes (see note 1) | Primary recipients |
| `cc` | string or string[] | No | Carbon copy |
| `bcc` | string or string[] | No | Blind carbon copy |
| `reply_to` | string or string[] | No | Reply-To addresses |
| `subject` | string | Yes | Subject line |
| `html` | string | No (see note 2) | HTML body |
| `text` | string | No (see note 2) | Plain-text body |
| `headers` | object | No | Custom headers (string map) |
| `attachments` | array | No | See [Attachments](#attachments) |
| `tags` | array | No | `{ "name", "value" }` pairs for filtering and webhooks |
| `scheduled_at` | string | No | ISO 8601 or relative time. See [Schedule an email](#schedule-an-email) |

1. At least one recipient across `to`, `cc` and `bcc` is required.
2. Provide `html`, `text` or both.

Limits per message:

| Limit | Value |
| --- | --- |
| Recipients (`to` + `cc` + `bcc`) | 50 |
| Tags | 20 |
| Custom headers | 50 |
| Request body | 64 MB |
| Attachment payload | 40 MB total |

Example request:

```bash
curl -X POST https://api.postbound.app/emails \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "Acme <hello@mail.example.com>",
    "to": ["ada@example.org"],
    "subject": "Welcome",
    "html": "<p>Welcome to Acme.</p>",
    "text": "Welcome to Acme."
  }'
```

Example body with tags:

```json
{
  "from": "hello@mail.example.com",
  "to": ["ada@example.org"],
  "subject": "Receipt",
  "html": "<p>Thanks for your order.</p>",
  "tags": [
    { "name": "category", "value": "receipt" },
    { "name": "order_id", "value": "10042" }
  ]
}
```

Tags are included on webhook payloads for matching events.

Response: HTTP `200` with the new email id. Use `GET /emails/:id` for status and events.

```json
{ "id": "…" }
```

Idempotency: pass `Idempotency-Key` (at most 256 characters) to make retries safe. Replaying the same key for the same workspace returns the original result and may set `Idempotent-Replayed` on the response.

Common errors:

| `name` | Meaning |
| --- | --- |
| `invalid_from_address` | `from` domain is missing or not verified |
| `validation_error` / `missing_required_field` | Required fields missing or invalid |
| `sending_restricted` | Workspace cannot send right now (access or enforcement) |
| `business_details_required` | Business details not added yet (see [Business details](#business-details)) |
| `rate_limit_exceeded` | HTTP rate limit. See `Retry-After` |
| `invalid_attachment` | Attachment content or size invalid |

Full list: [Errors](#errors).

### Send a batch

`POST /emails/batch`

Sends up to 100 emails in one request. The body is a JSON **array** of email objects. Each element accepts the same fields as [Send an email](#send-an-email), with these restrictions:

- At most **100** messages per request
- **No** `attachments`
- **No** `scheduled_at`

```bash
curl -X POST https://api.postbound.app/emails/batch \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "from": "hello@mail.example.com",
      "to": ["one@example.org"],
      "subject": "Hello one",
      "html": "<p>One</p>"
    },
    {
      "from": "hello@mail.example.com",
      "to": ["two@example.org"],
      "subject": "Hello two",
      "html": "<p>Two</p>"
    }
  ]'
```

Response: a list of created ids, in the same order as the request. If the batch fails validation, the API returns an error without partially creating messages. Treat the whole call as all-or-nothing, and use single sends if you need each message to fail independently.

| Prefer batch | Prefer single `POST /emails` |
| --- | --- |
| Many small transactional messages | Attachments or scheduling |
| Fan-out with shared template variables computed client-side | You need per-message idempotency keys |

### Schedule an email

Pass `scheduled_at` on `POST /emails` to deliver later.

| Format | Example |
| --- | --- |
| Absolute ISO 8601 | `2026-12-01T15:00:00Z` |
| Relative | `in 1 hour`, `in 30 minutes` |

The furthest you can schedule is **30 days** from now (platform default).

```bash
curl -X POST https://api.postbound.app/emails \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "hello@mail.example.com",
    "to": ["ada@example.org"],
    "subject": "Reminder",
    "html": "<p>See you tomorrow.</p>",
    "scheduled_at": "in 24 hours"
  }'
```

The email's `last_event` starts as `scheduled`. Retrieve it with `GET /emails/:id`.

Notes:

- Batch send does not support `scheduled_at`.
- Once delivery has started, cancel and reschedule no longer apply.
- Invalid times return `invalid_scheduled_date`.

### Reschedule an email

`PATCH /emails/:id`

Requires full access. Only messages that are still scheduled can be updated.

```http
PATCH /emails/:id
Content-Type: application/json

{ "scheduled_at": "2026-12-02T09:00:00Z" }
```

### Cancel a scheduled email

`POST /emails/:id/cancel`

Cancels a scheduled send. Requires full access. `last_event` becomes `canceled`.

### Attachments

Attachments go on `POST /emails` only (not batch).

```json
{
  "attachments": [
    {
      "filename": "invoice.pdf",
      "content": "<base64>",
      "content_type": "application/pdf"
    }
  ]
}
```

| Field | Required | Description |
| --- | --- | --- |
| `filename` | Yes | File name shown to recipients |
| `content` | One of `content` or `path` | Base64-encoded bytes |
| `path` | One of `content` or `path` | `http` or `https` URL that Postbound fetches |
| `content_type` | No | MIME type |
| `content_id` | No | For inline images referenced as `cid:…` in HTML |

Provide **either** `content` **or** `path`, not both.

| Limit | Value |
| --- | --- |
| Combined attachment payload | 40 MB |
| Entire send request body | 64 MB |

Oversized or invalid attachments return `invalid_attachment`.

**Inline images.** Set `content_id` and reference it from HTML:

```html
<img src="cid:logo" alt="Logo" />
```

```json
{
  "filename": "logo.png",
  "content": "…",
  "content_type": "image/png",
  "content_id": "logo"
}
```

**Remote `path` attachments.** The URL must be publicly reachable over HTTPS (or HTTP). Postbound downloads the file at send time. Prefer `content` when the file is private or short-lived.

### Retrieve an email

`GET /emails/:id`

Requires full access (API key or portal session). Sending-only keys cannot list or retrieve.

Example response:

```json
{
  "object": "email",
  "id": "…",
  "from": "Acme <hello@mail.example.com>",
  "to": ["ada@example.org"],
  "created_at": "2026-11-23T18:00:00Z",
  "subject": "Welcome",
  "html": "<p>Welcome</p>",
  "text": "Welcome",
  "cc": [],
  "bcc": [],
  "reply_to": [],
  "last_event": "delivered",
  "scheduled_at": null,
  "tags": [],
  "events": [
    {
      "type": "sent",
      "occurred_at": "2026-11-23T18:00:01Z",
      "metadata": {}
    },
    {
      "type": "delivered",
      "occurred_at": "2026-11-23T18:00:02Z",
      "metadata": {}
    }
  ]
}
```

`last_event` values include webhook-related outcomes and internal states such as `queued`, `scheduled`, `canceled`, `sent`, `delivered`, `delivery_delayed`, `bounced`, `complained`, `opened`, `clicked` and `failed`.

### List emails

`GET /emails`

Requires full access.

| Query | Description |
| --- | --- |
| `limit` | 1 to 100 (default 20) |
| `after` / `before` | Cursor ids |
| `status` | Filter by lifecycle status when supported |
| `q` | Search string |

```http
GET /emails?limit=20&after=<id>
```

Response:

```json
{
  "object": "list",
  "has_more": false,
  "data": [ /* email summaries */ ]
}
```

See [Pagination](#pagination).

## Domains

A domain is a hostname you verify so Postbound can send (and optionally receive) mail as that host.

### Create a domain

`POST /domains`

| Field | Default | Notes |
| --- | --- | --- |
| `name` | None (required) | Hostname to authenticate |
| `region` | `us-east-1` | Sending region |
| `custom_return_path` | `send` | Subdomain used for the MAIL FROM / bounce MX and TXT records |

```bash
curl -X POST https://api.postbound.app/domains \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mail.example.com",
    "region": "us-east-1",
    "custom_return_path": "send"
  }'
```

The response includes `id`, `status`, `records[]`, tracking flags and capabilities. See [The domain object](#the-domain-object).

Domain statuses:

| Status | Meaning |
| --- | --- |
| `not_started` | Created but checks not running |
| `pending` | Waiting on ownership or DNS |
| `verified` | Ownership confirmed, the domain may send |
| `failed` | Ownership check expired or failed. Recreate or re-verify |

### Verify a domain

`POST /domains/:id/verify`

Publish the [DNS records](#dns-records) (or use [Domain Connect](#domain-connect)), then call verify:

```bash
curl -X POST https://api.postbound.app/domains/<id>/verify \
  -H "Authorization: Bearer pb_your_api_key"
```

Ownership can also flip to `verified` automatically when Postbound receives the ownership provider's webhook.

> **Note:** DKIM and SPF are not auto-polled. Postbound returns DKIM and SPF / MAIL FROM records for you to publish. Ownership is what the verify endpoint and webhooks actively confirm. Keep DKIM and MAIL FROM published for deliverability even after ownership verifies.

### Update a domain

`PATCH /domains/:id`

Common fields:

| Field | Values |
| --- | --- |
| `open_tracking` | Boolean |
| `click_tracking` | Boolean |
| `tls` | `opportunistic` or `enforced` |
| `capabilities.sending` | `enabled` or `disabled` |
| `capabilities.receiving` | `enabled` or `disabled` |

At least one of sending or receiving must stay enabled.

### List domains

`GET /domains`

Returns the standard list envelope.

### Delete a domain

`DELETE /domains/:id`

Removes the domain from the workspace. Mail already accepted is unaffected. New sends from that hostname fail until you add it again.

### The domain object

Abridged:

```json
{
  "object": "domain",
  "id": "…",
  "name": "mail.example.com",
  "status": "verified",
  "region": "us-east-1",
  "capabilities": {
    "sending": "enabled",
    "receiving": "disabled"
  },
  "records": [ /* DNS instructions */ ],
  "open_tracking": true,
  "click_tracking": true,
  "tls": "opportunistic"
}
```

### DNS records

When you create a domain, `records` lists every DNS change to make. The values below are the platform defaults. The API response for your domain is always authoritative.

| `record` | Type | Name | Value (defaults) | Priority |
| --- | --- | --- | --- | --- |
| Ownership | `TXT` | From the ownership provider (often `_ownership` or a relative name in the response) | Token beginning with or containing `ownership=…` | None |
| DKIM | `TXT` | `postbound._domainkey` | Public key material (`v=DKIM1; k=rsa; p=…`) | None |
| SPF (MAIL FROM) | `MX` | `send` (or your `custom_return_path`) | `mail.postbound.app` | `10` |
| SPF (MAIL FROM) | `TXT` | Same host as the MX | `v=spf1 include:spf.postbound.app ~all` | None |
| Receiving | `MX` | `@` | `inbound.postbound.app` | `10` |

The Receiving MX appears only after you [enable receiving](#enable-receiving). TTL is shown as `"Auto"` in API responses.

**Ownership** proves control of the domain. Until it is verified, the domain `status` stays `pending` (or becomes `failed`) and you cannot use the domain in `from`. After publishing the TXT, call `POST /domains/:id/verify` or wait for automatic confirmation. Subscribe to the `domain.verified` and `domain.failed` webhooks if you automate onboarding.

**DKIM** signs outbound mail. Publish the exact TXT at `postbound._domainkey.<your-domain>` (host `postbound._domainkey` relative to the domain you added).

**MAIL FROM (custom return path).** Postbound uses a subdomain (default `send`) for bounce handling:

1. `MX` pointing to `mail.postbound.app`
2. `TXT` SPF include: `include:spf.postbound.app`

This is separate from any SPF record you keep on the apex for other mail systems.

Tips:

- Prefer a dedicated subdomain (`mail.` or `notifications.`) so you don't need to change apex MX records.
- DNS propagation can take minutes to hours. Re-run verify after the records resolve.
- If you rotate DKIM keys in the future, update the TXT. Publishing an old value alongside a new one under the same selector can confuse receivers.

### Domain Connect

[Domain Connect](https://www.domainconnect.org) lets participating registrars apply Postbound's DNS template for you instead of copying records by hand. Use it when your registrar supports Domain Connect and lists Postbound Email. Manual DNS still works everywhere.

Postbound's template (`providerId` `postbound.app`, `serviceId` `email`) applies:

| Group | Records |
| --- | --- |
| DKIM | `TXT` at `<selector>._domainkey`, using the DKIM selector on your domain |
| MAIL FROM | `MX` and SPF on `send`, pointing to `mail.postbound.app` and `include:spf.postbound.app` |
| Ownership | `TXT` at `_ownership` with `ownership=…` |
| Receiving (optional) | Apex `MX` pointing to `inbound.postbound.app` (applied when you enable receiving) |

Template variables come from your domain create response: the DKIM selector, the DKIM public key material and the ownership token. If something looks wrong after sync, check the final values against `GET /domains/:id`.

After the registrar applies the template:

1. Wait for DNS to propagate.
2. Call `POST /domains/:id/verify` (or wait for the ownership webhook).
3. Confirm the domain `status` is `verified` before sending.

If receiving was included, also confirm the Receiving record shows `verified` before expecting inbound mail.

### Enable receiving

Receiving lets Postbound accept mail addressed to your domain and expose it through the [Receiving](#receiving) API and `email.received` webhooks.

1. Make sure the domain is already **ownership-verified**.
2. Enable the capability:

   ```bash
   curl -X PATCH https://api.postbound.app/domains/<id> \
     -H "Authorization: Bearer pb_your_api_key" \
     -H "Content-Type: application/json" \
     -d '{"capabilities":{"receiving":"enabled"}}'
   ```

3. Publish the Receiving MX from `records`:

   | Type | Name | Value | Priority |
   | --- | --- | --- | --- |
   | `MX` | `@` | `inbound.postbound.app` | `10` |

   It must be the preferred MX (lowest priority number) for that hostname. If the apex already receives mail elsewhere, add a separate Postbound domain on a subdomain (for example `inbound.example.com`) instead of taking over the apex MX.

4. Verify:

   ```bash
   curl -X POST https://api.postbound.app/domains/<id>/verify \
     -H "Authorization: Bearer pb_your_api_key"
   ```

Postbound also re-checks pending receiving domains from time to time. Mail arrives only after the Receiving record is `verified`.

To disable receiving, send `PATCH /domains/:id` with:

```json
{ "capabilities": { "receiving": "disabled" } }
```

Sending and receiving can be toggled independently. Keep at least one enabled.

## Receiving

Postbound can receive email for domains where receiving is enabled and the inbound MX is verified. Set this up with [Enable receiving](#enable-receiving). Until the MX verifies, senders get `550` for that domain.

What you get:

1. SMTP acceptance at `inbound.postbound.app`
2. The parsed message stored for your workspace
3. An `email.received` webhook (metadata only, no bodies)
4. A REST API under `/emails/receiving` for HTML, text, raw MIME and attachments

Receiving is separate from bounce and complaint processing. Both share infrastructure on the mail host but use different routing.

| Control | Default |
| --- | --- |
| Message size | 25 MB |
| Attachments per message | 100 |
| Retention | 30 days (rows and blobs) |
| Blocked attachment types | Executables and scripts (`.exe`, `.js`, `.bat`, …) |

Raw MIME and attachments are encrypted before storage. Download URLs are short-lived HMAC-signed links that do not need your API key.

All receiving routes require **full access**.

### List received emails

`GET /emails/receiving`

Supports the standard [pagination](#pagination) parameters.

```http
GET /emails/receiving?limit=20&after=<id>
```

```json
{
  "object": "list",
  "has_more": false,
  "data": [
    {
      "id": "…",
      "to": ["support@example.com"],
      "from": "Ada <ada@example.org>",
      "subject": "Hello",
      "created_at": "2026-11-11T10:00:00Z",
      "message_id": "<abc@example.org>",
      "attachments_count": 1
    }
  ]
}
```

### Retrieve a received email

`GET /emails/receiving/:id`

| Query | Behaviour |
| --- | --- |
| `html_format=data_uri` (default) | Inline `cid:` images as data URIs when small enough |
| `html_format=cid` | Keep `cid:` references |

```http
GET /emails/receiving/:id?html_format=data_uri
```

Notable fields:

| Field | Description |
| --- | --- |
| `received_for` | Envelope recipients on **your** domains |
| `authentication` | `spf`, `dkim` and `dmarc` results: `pass`, `fail`, `gray`, `processing_failed` or `unknown` |
| `raw.download_url` | Signed raw MIME download, valid for about 1 hour |
| `attachments[]` | Metadata only. Use the attachment endpoints for the bytes |

### List attachments of a received email

`GET /emails/receiving/:id/attachments`

Each item includes `download_url` and `expires_at`.

### Retrieve an attachment of a received email

`GET /emails/receiving/:id/attachments/:attachment_id`

The item includes `download_url` and `expires_at`. Downloads always force a file download (`Content-Disposition: attachment`) and never run content on the API origin.

The `email.received` webhook never includes bodies. Fetch content with these routes after the event (see [Event types](#event-types)).

## Webhooks

Webhooks push events to your HTTPS endpoint so you do not have to poll. Each plan caps how many webhook endpoints you can create (see [Plans and billing](#plans-and-billing)).

### Create a webhook

`POST /webhooks`

| Field | Description |
| --- | --- |
| `endpoint` | HTTPS URL (for `http` webhooks) or a Discord or Teams URL, depending on `type` |
| `events` | Array of event type strings |
| `type` | Optional: `http` (default), `discord` or `teams` |

```bash
curl -X POST https://api.postbound.app/webhooks \
  -H "Authorization: Bearer pb_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "endpoint": "https://example.com/hooks/postbound",
    "events": ["email.delivered", "email.bounced", "email.complained"]
  }'
```

For `http` webhooks, the create response includes a one-time `signing_secret` (`whsec_…`). Store it securely.

### List webhooks

`GET /webhooks`

### Retrieve a webhook

`GET /webhooks/:id`

### Update a webhook

`PATCH /webhooks/:id`

### Delete a webhook

`DELETE /webhooks/:id`

### Send a test event

`POST /webhooks/:id/test`

Sends a `webhook.test` event so you can check connectivity and signature handling.

### Delivery

HTTP deliveries include Standard Webhooks headers:

- `Webhook-Id`
- `Webhook-Timestamp`
- `Webhook-Signature` (`v1,…`)
- User-Agent `Postbound-Webhooks/1.0`

Failed deliveries are retried. Discord and Teams use their native message formats instead of the signed HTTP envelope.

### Event types

Every event uses this envelope:

```json
{
  "type": "email.delivered",
  "created_at": "2026-11-23T18:00:02Z",
  "data": { }
}
```

Email events:

| Type | When |
| --- | --- |
| `email.sent` | Accepted by the delivery pipeline |
| `email.delivered` | Downstream acceptance or delivery success |
| `email.delivery_delayed` | Temporary delay |
| `email.bounced` | Bounce |
| `email.complained` | Spam complaint |
| `email.opened` | Open tracking (when enabled) |
| `email.clicked` | Click tracking (when enabled) |
| `email.failed` | Permanent send failure |
| `email.received` | Inbound message stored |

Typical email `data` fields: `email_id`, `from`, `to`, `subject`, `tags`, `created_at` and optional `metadata`.

Example `email.received` event:

```json
{
  "type": "email.received",
  "created_at": "2026-11-11T10:00:01Z",
  "data": {
    "email_id": "…",
    "created_at": "2026-11-11T10:00:00Z",
    "from": "Ada <ada@example.org>",
    "to": ["support@example.com"],
    "cc": [],
    "bcc": [],
    "received_for": ["support@example.com"],
    "message_id": "<abc@example.org>",
    "subject": "Hello",
    "attachments": [
      {
        "id": "…",
        "filename": "invoice.pdf",
        "content_type": "application/pdf",
        "content_disposition": "attachment",
        "content_id": null
      }
    ]
  }
}
```

Bodies are never included. Fetch them with the [Receiving](#receiving) API.

Domain events:

| Type | When |
| --- | --- |
| `domain.verified` | Ownership succeeded |
| `domain.failed` | Ownership expired or failed |

Domain event `data` includes the domain `name`, `status` and `region`.

Test event:

| Type | When |
| --- | --- |
| `webhook.test` | Sent by `POST /webhooks/:id/test` |

You do not subscribe to `webhook.test`. Only the test endpoint produces it.

### Verifying signatures

HTTP webhooks are signed with your endpoint's `whsec_…` secret using the [Standard Webhooks](https://www.standardwebhooks.com) scheme.

| Header | Purpose |
| --- | --- |
| `Webhook-Id` | Unique delivery id |
| `Webhook-Timestamp` | Unix timestamp (seconds) |
| `Webhook-Signature` | One or more `v1,<base64>` signatures |

To verify a delivery:

1. Read the **raw** request body bytes (do not re-serialize the JSON first).
2. Build the signed content: `{webhook-id}.{webhook-timestamp}.{body}`.
3. Compute HMAC-SHA256 with the secret (after decoding the `whsec_` prefix as Standard Webhooks describes).
4. Compare the result to each `v1` signature with a constant-time compare.
5. Reject the delivery if the timestamp is too old (Standard Webhooks libraries typically allow a few minutes of skew).

Prefer an official Standard Webhooks SDK for your language over writing the crypto yourself.

Security checklist:

- Serve HTTPS only.
- Keep the signing secret server-side.
- Rotate by creating a new webhook, moving traffic over, then deleting the old one.
- Treat Discord and Teams endpoints as unauthenticated message sinks. They do not use `whsec_` signatures.

## Audiences

Audiences are named contact lists on your workspace. All audience routes require full access. List responses use the standard [list envelope](#pagination).

Audiences do not send mail by themselves. Your application reads contacts (or syncs them elsewhere) and calls `POST /emails` or `POST /emails/batch` when you are ready to send.

### Create an audience

`POST /audiences`

| Field | Description |
| --- | --- |
| `name` | Name of the audience |

### List audiences

`GET /audiences`

### Retrieve an audience

`GET /audiences/:id`

### Delete an audience

`DELETE /audiences/:id`

### Contact fields

| Field | Description |
| --- | --- |
| `email` | Required address |
| `first_name` | Optional |
| `last_name` | Optional |
| `unsubscribed` | Boolean suppression flag |

### Create a contact

`POST /audiences/:id/contacts`

Takes the [contact fields](#contact-fields).

### List contacts

`GET /audiences/:id/contacts`

### Retrieve a contact

`GET /audiences/:id/contacts/:contact_id`

### Update a contact

`PATCH /audiences/:id/contacts/:contact_id`

### Delete a contact

`DELETE /audiences/:id/contacts/:contact_id`

## Workspaces

A workspace is your Postbound tenant. In the API it is often exposed as the current **account**. API keys never span workspaces, so create keys per workspace.

### Retrieve the current workspace

`GET /account`

Returns plan, billing status, quotas and related summary fields for the authenticated workspace.

### Update the current workspace

`PATCH /account`

Can update the workspace `name`. Logo upload and delete use multipart endpoints under `/account/logo`.

### List workspaces

`GET /workspaces`

Lists the workspaces you belong to (portal session).

### Create a workspace

`POST /workspaces`

Creates another workspace, subject to plan limits. Too many workspaces returns `workspace_limit_reached`.

### Leave a workspace

`POST /workspaces/:id/leave`

### Switch the active workspace

`POST /auth/workspace`

Switches the portal session's active workspace (session only).

```json
{ "workspace_id": "…" }
```

### Get sending metrics

`GET /metrics/overview?range=…`

Returns high-level sending metrics, as used by the portal dashboard's range selector.

### Members and invitations

Team features are available with a portal session, and some also with a full-access API key.

| Role | Typical access |
| --- | --- |
| `owner` | Full control, including billing-sensitive actions |
| `admin` | Manage members, domains and most settings |
| `member` | Day-to-day product use without full admin rights |

#### List members

`GET /account/members`

#### Invite a member

`POST /account/members`

```http
POST /account/members
Content-Type: application/json

{ "email": "dev@example.com", "role": "member" }
```

Invitees receive an email with a token (`pbi_…`).

#### Accept an invitation

`POST /invitations/accept`

```json
{ "token": "pbi_…" }
```

#### List pending invitations

`GET /account/invitations`

#### Cancel an invitation

`DELETE /account/invitations/:id`

#### Change a member's role

`PATCH /account/members/:user_id`

Updates `role`. The API enforces ownership rules, so an owner cannot simply remove themselves without the ownership constraints being met.

#### Remove a member

`DELETE /account/members/:user_id`

## Sending limits and enforcement

These routes affect whether your API sends succeed. The routes in this section use a **portal session**, not an API key.

### Business details

Every workspace can send to real recipients once it has a verified domain and has added its business details. There is no approval step.

Before a workspace sends its first email or chooses a paid plan, an owner or admin adds who it belongs to in the portal under **Settings, General, Business details**: business or individual and legal name, website (required for businesses), phone number and address, an optional tax or VAT ID, and what you will send and roughly how much each month.

Until they are added, sending requests fail with `403 business_details_required` and checkout returns `409 business_details_required`. Workspaces created before this requirement have 14 days to add them. The portal shows the date.

### Plan sending limits

| Plan | Per day | Per month |
| --- | --- | --- |
| Stamp | 150 | 4,000 |
| Letter | No daily limit | 40,000 |
| Large Letter | No daily limit | 80,000 |
| Parcel | No daily limit | 150,000 |

Limits count recipients per UTC day and calendar month. On paid plans, turn on pay-as-you-go to keep sending past your monthly quota.

If a payment fails, your plan's limits stay in place for 7 days while the payment is retried. After that, sending drops to Stamp limits until the invoice is paid.

Postbound may lower a workspace's limits if it shows signs of abuse (see [Enforcement and appeals](#enforcement-and-appeals)).

### Check your limits

`GET /account/sending-access`

Owners and admins can call this from a portal session (API keys cannot). `null` means no limit for that period.

```json
{
  "production_access": "approved",
  "entitled_plan": "stamp",
  "limits": { "hour": null, "day": 150, "month": 4000 },
  "usage": { "hour": 3, "day": 42, "month": 610 }
}
```

### Request higher limits

`POST /account/sending-access/requests`

If you need more than your plan allows, upgrade or ask the Postbound team, who reply in the portal.

| Field | Description |
| --- | --- |
| `id` | A UUID you generate, so retries are safe |
| `kind` | `limit_increase` |
| `use_case` | What you send and to whom |
| `consent` | How recipients opt in and unsubscribe |
| `website` | Your website URL |
| `requested_daily` | Requested daily volume |

```json
{
  "id": "<a UUID you generate>",
  "kind": "limit_increase",
  "use_case": "What you send and to whom",
  "consent": "How recipients opt in and unsubscribe",
  "website": "https://example.com",
  "requested_daily": 20000
}
```

Related routes:

| Route | Purpose |
| --- | --- |
| `GET /account/sending-access/requests` | List your requests |
| `GET /account/sending-access/requests/:id/events` | Read the conversation |
| `POST /account/sending-access/requests/:id/replies` | Reply. Takes `{ "revision", "body" }` so two people replying at once cannot overwrite each other |

### Enforcement and appeals

Postbound may restrict a workspace, or a person's login account, when automated or manual trust systems detect risk. Anyone in the workspace sees a notice in the portal. Owners and admins can appeal from the notice, or with the routes below from a customer portal session (not with an API key).

If your own account is suspended or banned, you are signed out. `GET /auth/me` returns `"restricted": true`, and every other request returns `403` with `account_suspended`. Your workspaces may be suspended at the same time if you are their only owner. That also stops their API keys.

`GET /account/enforcement` returns:

| Field | Meaning |
| --- | --- |
| `status` | `active`, `restricted`, `suspended` or `banned` |
| `can_appeal` | Whether you may open a new appeal |
| `restrictions[]` | Customer-visible holds: opaque `reference`, `explanation`, optional `expires_at` |
| `account` | Your own account restriction, or `null`: `status` (`suspended` or `banned`), `explanation`, `expires_at`, `reference` |

More than one restriction can be active at once.

Appeal routes (owner or admin on the selected workspace):

| Route | Purpose |
| --- | --- |
| `POST /account/appeals` | Open an appeal with `subject` (3 to 160 characters) and `body` (3 to 10,000 bytes). Only one open appeal per workspace; a second returns `409` |
| `GET /account/appeals` | List appeals |
| `GET /account/appeals/:id` | Read an appeal |
| `GET /account/appeals/:id/messages` | Read messages |
| `POST /account/appeals/:id/messages` | Reply with `{ "expected_revision", "body" }`. A stale revision returns `409`, so refetch and retry |
| `POST /account/appeals/:id/attachments` | Upload evidence (multipart `file`, one per request, up to 5 files of 5 MiB each; PDF, PNG, JPEG, GIF, WebP and text or code) |
| `GET /account/appeals/:id/attachments/:attachment/download` | Download an attachment (session required) |
| `GET /account/appeal-notifications` | In-app feed of status updates (plain text) |

An approval or partial approval lifts the holds selected for that appeal. It does **not** change your plan, DNS, API keys or webhook secrets. Newer restrictions filed after you appealed stay until reviewed separately. If a key was revoked as part of enforcement, create a new key after access is restored.

## Plans and billing

Prices are in **CAD per month**. Quotas are emails accepted for sending per calendar month unless your contract says otherwise. New workspaces start on Stamp.

| Plan | ID | Price | Monthly emails | Domains | Webhooks | Overage |
| --- | --- | --- | --- | --- | --- | --- |
| Stamp | `stamp` | $0 | 4,000 | 5 | 1 | None |
| Letter | `letter_40k` | $22 | 40,000 | 20 | 10 | CA$1.17 per 1,000 |
| Large Letter | `letter_80k` | $40 | 80,000 | 20 | 10 | CA$1.17 per 1,000 |
| Parcel | `parcel_150k` | $159 | 150,000 | Unlimited (fair use) | 25 | CA$1.04 per 1,000 |

All self-serve plans include 5 inboxes and 15,000 automation runs a month. Stamp is also limited to 150 emails a day. Paid extras and add-ons (pay-as-you-go emails, automations, extra inboxes, domain packs, SSO) need Letter or higher. Postmaster (`postmaster`) is a custom contract covering volume, SLA, a customer success manager and SSO. It is not available through self-serve checkout: the Postbound team sets up an offer that you accept in the portal.

Older clients may send legacy plan IDs. Postbound maps them to canonical IDs. Use the canonical IDs in new integrations.

| Alias | Canonical ID |
| --- | --- |
| `free` | `stamp` |
| `pro` | `letter_40k` |
| `scale` | `parcel_150k` |
| `enterprise` | `postmaster` |

Billing routes require full access. Checkout and portal flows are designed for the Postbound portal origin, so use HTTPS success and cancel URLs on your portal host.

### List public plans

`GET /public/plans`

The public plan catalog, for marketing sites. The authenticated catalog is at `GET /billing/plans` and `GET /billing/catalog`.

### Retrieve billing

`GET /billing`

Returns the workspace plan object, `billing_status`, monthly quota and usage, domain and inbox limits, the pay-as-you-go flag, add-on quantities, and whether checkout or portal management is available. `billing_status` is one of `none`, `active`, `past_due`, `canceled` or `unpaid`.

### Start a checkout

`POST /billing/checkout`

```json
{
  "plan": "letter_40k",
  "success_url": "https://postbound.app/…",
  "cancel_url": "https://postbound.app/…"
}
```

The response includes a Stripe Checkout URL. After payment, webhooks update the workspace plan. Returns `409 business_details_required` if the workspace has no [business details](#business-details).

### Open the billing portal

`POST /billing/portal`

```json
{ "return_url": "https://postbound.app/…" }
```

Opens the Stripe Customer Portal for payment methods and invoices, when a Stripe customer already exists.

### Turn on pay-as-you-go emails

`POST /billing/extras/payg-emails`

```json
{ "enabled": true }
```

When enabled on Letter or Parcel (or higher), usage past the monthly quota bills at the plan's overage rate.

### Change add-ons

`POST /billing/addons`

```json
{
  "addon": "domains",
  "quantity": 1
}
```

`addon` is one of `inboxes`, `domains` or `sso`.

### Postmaster offers

Workspace owners can use these routes from a portal session once an offer is ready:

| Route | Purpose |
| --- | --- |
| `GET /billing/enterprise` | Your offer: status, price, monthly allowance, account manager |
| `POST /billing/enterprise/checkout` | Returns `{ "url" }` for a Stripe checkout to accept and pay |
| `POST /billing/enterprise/refresh` | Re-checks payment with Stripe after you return from checkout |

An offer stays open until you pay or it is withdrawn. Each checkout link is fresh. If your workspace already pays for Letter or Parcel by card, Postbound moves that subscription onto Postmaster directly and you do not need to check out again.
