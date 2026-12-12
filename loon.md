# Loon API

The Loon customer API is in beta (version `1.0.0-beta.1`), so details may change before general availability.

<!-- Source: Paddlewheel-Inc/loon-client @ 24b7ddc (docs/api/openapi.json) -->

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Authentication](#authentication)
- [Requests and responses](#requests-and-responses)
- [Account](#account)
- [API key](#api-key)
- [Services](#services)
- [Metrics](#metrics)
- [Power and operations](#power-and-operations)
- [Activity](#activity)
- [Team](#team)
- [Telemetry notes](#telemetry-notes)
- [Not yet available](#not-yet-available)

## Overview

The Loon API lets you read and manage your Loon services from your own scripts and tools. A service is either a VPS (run on Proxmox) or a game server (run on Pterodactyl).

With the API you can:

- read your account and the API key you are using
- list your services, read their details and rename them
- read live state (CPU, memory, storage, network, uptime) and metric history
- start, stop and restart a service, then track the operation
- read the activity log for your services
- share a service with another Loon customer and manage their role

**Base URL:**

```
https://portal.loon.host/api/v1
```

All paths in this reference are relative to `/api/v1`. For example, `GET /me` means `GET https://portal.loon.host/api/v1/me`.

You can also use these from the portal:

| Resource | Where |
|---|---|
| Interactive explorer | `https://portal.loon.host/developers` |
| OpenAPI 3.1 contract | `https://portal.loon.host/api/v1/openapi.json` |
| Create and revoke keys | **Settings > API keys** in the portal |

## Quick start

1. Sign in to the portal and open **Settings > API keys**.
2. Create a key with the `services:read` scope. Copy the key straight away: it is shown once only.
3. Store it in an environment variable:

   ```bash
   export LOON_API_KEY="loon_live_xxx_yyy"
   ```

4. List your services:

   ```bash
   curl https://portal.loon.host/api/v1/services \
     --header "Authorization: Bearer $LOON_API_KEY"
   ```

5. You get back a list of services:

   ```json
   {
     "data": [
       {
         "id": "svc_123",
         "name": "Production VPS",
         "type": "VPS",
         "description": "Primary application server",
         "state": "active",
         "status": "running"
       }
     ],
     "meta": {
       "requestId": "req_abc",
       "nextCursor": null
     }
   }
   ```

All IDs and values in the examples in this file are illustrative.

## Authentication

Send your key as a bearer token on every request:

```
Authorization: Bearer loon_live_xxx_yyy
```

The API accepts bearer keys only. Browser session cookies do not work against `/api/v1`.

### Key format

Keys look like `loon_live_<id>_<secret>`. The `<id>` part identifies the key. The `<secret>` part has 256 bits of entropy, and Loon stores only a SHA-256 digest of it.

### Creating keys

You create and manage keys in the portal under **Settings > API keys**, not through the API.

- To create a key you confirm your current password and, if you have it set up, your two-factor code. Accounts without a password confirm with a single-use email code that is valid for five minutes.
- The creation screen is the only time the full key is shown. Listing, inspecting and renaming a key never return the secret. If you lose it, revoke the key and create a new one.
- Each account can have up to **20 active keys**.
- Keys expire after **30, 90 or 365 days**. The default is 90 days.
- You choose which services a key can reach: either selected services, or all services your account can access (this includes services you gain access to later).
- You can restrict a key to up to 20 IPv4 or IPv6 CIDR ranges. Requests from other addresses fail with `ip_not_allowed`.

To use the API, your account must be active, have a verified email and have finished onboarding.

### Changing, rotating and revoking keys

- A key's scopes, services and expiry are fixed once it is created. To change them, create a new key.
- Rotating a key issues a new credential after you confirm your identity again. The old key keeps working until you revoke it, so you can switch over without downtime.
- Revoke a key in the portal, or call [`DELETE /auth/key`](#delete-authkey) with the key itself.
- Revoking all keys, changing or resetting your password, and closing your account all invalidate existing keys.
- Signing out of the portal in your browser does **not** invalidate API keys.

### Scopes

Each key carries a set of scopes. A request needs the scope listed for its endpoint.

| Scope | Allows | Endpoints |
|---|---|---|
| `account:read` | Read account profile | `GET /me` |
| `services:read` | Read service details | `GET /services`, `GET /services/{serviceId}`, `GET /services/{serviceId}/capabilities` |
| `services:write` | Edit service name and details | `PATCH /services/{serviceId}` |
| `metrics:read` | Read state and metrics | `GET /services/{serviceId}/state`, `GET /services/{serviceId}/metrics` |
| `services:power` | Start, stop and restart | `POST /services/{serviceId}/power`, `GET /operations/{operationId}` |
| `activity:read` | Read service activity | `GET /activity`, `GET /services/{serviceId}/activity` |
| `team:read` | View team access | `GET /services/{serviceId}/members` |
| `team:write` | Add, change and remove team access | `POST /services/{serviceId}/members`, `PATCH` and `DELETE /services/{serviceId}/members/{memberId}` |

`GET /auth/key` and `DELETE /auth/key` need no scope. Any valid key can inspect or revoke itself.

The portal offers two presets when you create a key:

| Preset | Scopes |
|---|---|
| Monitoring | `services:read`, `metrics:read`, `activity:read` |
| Server operator | `services:read`, `metrics:read`, `activity:read`, `services:power`, `services:write` |

Grant `team:write` with care: it lets the key give other customers access to your services.

### How permissions combine

A scope alone is not enough. Every request is checked against all of these at the time of the request:

- the scopes granted to the key
- the services the key is allowed to reach
- your account's current status
- your current role on the service (Owner, Admin or Read-only)
- the service's current lifecycle state
- what the service's provider supports

For example, a Read-only member can read services, metrics and activity, but cannot view team membership or run power actions, even with a key that has those scopes. If you are removed from a shared service, your keys lose access to it straight away.

## Requests and responses

### Request format

- Send request bodies as JSON with `Content-Type: application/json`. Other content types fail with `415 unsupported_media_type`.
- Request bodies can be up to 32 KB. Larger bodies fail with `413 payload_too_large`.
- Unknown fields in a request body are rejected with `422 invalid_input`.
- All dates are UTC, in ISO 8601 format.

### Success envelope

Successful responses wrap the result in `data` and add `meta`:

```json
{
  "data": { },
  "meta": {
    "requestId": "req_abc",
    "nextCursor": "svc_456"
  }
}
```

`meta.nextCursor` appears only on list endpoints. `DELETE` endpoints return `204 No Content` with no body.

Every response includes an `X-Request-Id` header with the same request ID. Authenticated responses are sent with `Cache-Control: no-store`.

### Errors

Errors use this shape:

```json
{
  "error": {
    "code": "insufficient_scope",
    "message": "This key requires the services:power permission."
  },
  "requestId": "req_abc"
}
```

Use `error.code` in your code. The `message` is for people and may change. Quote the `requestId` when you contact support.

| Status | Meaning | Common `error.code` values |
|---|---|---|
| 400 | The body is not valid JSON | `invalid_json` |
| 401 | Missing, malformed, expired or unknown key. Includes `WWW-Authenticate: Bearer` | `invalid_api_key` |
| 403 | The key or your account is not allowed to do this | `insufficient_scope`, `not_permitted`, `ip_not_allowed`, `key_revoked`, `account_unavailable`, `api_disabled`, `owner_protected` |
| 404 | The resource or endpoint does not exist, or the key cannot see it | `not_found` |
| 405 | The HTTP method is not supported on this path | `method_not_allowed` |
| 409 | The request conflicts with the current state | `capability_unavailable`, `operation_conflict`, `idempotency_conflict`, `invalid_service_state`, `already_has_access` |
| 413 | The body is larger than 32 KB | `payload_too_large` |
| 415 | The body is not sent as JSON | `unsupported_media_type` |
| 422 | A parameter or field is invalid | `invalid_input`, `invalid_limit`, `invalid_cursor`, `invalid_date`, `invalid_date_range`, `invalid_filter`, `invalid_range`, `invalid_action`, `invalid_role`, `invalid_idempotency_key`, `customer_unavailable` |
| 429 | Rate limit reached. Includes `Retry-After` | `rate_limited` |
| 500 | Unexpected error | `internal_error` |
| 503 | Temporarily unavailable. Includes `Retry-After` | `provider_unavailable`, `maintenance`, `api_disabled`, `worker_unavailable` |

A `503` with `maintenance` means Loon is undergoing maintenance. Wait for the `Retry-After` period and try again.

### Pagination

List endpoints use cursor pagination.

| Query parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | 25 | Records per page, from 1 to 100 |
| `cursor` | string | | The `meta.nextCursor` value from the previous page |

When `meta.nextCursor` is `null`, you have reached the last page.

```bash
curl "https://portal.loon.host/api/v1/services?limit=50&cursor=svc_456" \
  --header "Authorization: Bearer $LOON_API_KEY"
```

### Rate limits

These are the beta limits:

| Limit | Value |
|---|---|
| Reads per key | 120 per minute |
| Writes per key | 30 per minute |
| All requests per account | 600 per minute |
| All requests per IP address | 1,200 per minute |
| Failed authentication attempts per IP address | 30 per minute |
| New power requests per service | 6 per minute |
| Metric history requests per service | 12 per minute |

When you hit a limit, the API returns `429` with `error.code` set to `rate_limited`. The response includes these headers:

| Header | Meaning |
|---|---|
| `Retry-After` | Seconds to wait before retrying |
| `X-RateLimit-Limit` | The limit that applies |
| `X-RateLimit-Remaining` | Requests left in the current window |
| `X-RateLimit-Reset` | When the window resets, as a Unix timestamp in seconds |

### Idempotency

[`POST /services/{serviceId}/power`](#post-servicesserviceidpower) requires an `Idempotency-Key` header. Use a new unique value for each power action you want to run, for example a UUID.

- The key must be 8 to 128 characters long, using letters, numbers, dots, dashes, colons or underscores. Anything else fails with `422 invalid_idempotency_key`.
- The key is tied to your account, the API key, the service, the method and the request body.
- If you send the same `Idempotency-Key` with the same body again, you get the original operation back. No second action runs. This makes it safe to retry after a timeout.
- If you reuse an `Idempotency-Key` with a different body, the API returns `409 idempotency_conflict`.
- Idempotency keys are kept for at least 24 hours, and for as long as the operation is unresolved.

## Account

### `GET /me`

Read your account. Returns minimal profile information for the account that owns the key.

**Scope:** `account:read`

**Example request**

```bash
curl https://portal.loon.host/api/v1/me \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "id": "acc_123",
    "name": "Sam Taylor",
    "email": "sam@example.com"
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Account ID |
| `name` | string | Account name |
| `email` | string | Account email address |

## API key

These endpoints act on the key that makes the request. They need no scope.

### `GET /auth/key`

Inspect this API key. Returns the key's metadata and restrictions. The secret is never returned.

**Scope:** none (any valid key, itself only)

**Example request**

```bash
curl https://portal.loon.host/api/v1/auth/key \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "id": "key_123",
    "name": "Monitoring",
    "scopes": ["services:read", "metrics:read", "activity:read"],
    "resourceMode": "selected",
    "serviceIds": ["svc_123"],
    "allowedCidrs": ["203.0.113.0/24"],
    "createdAt": "2026-12-01T09:00:00.000Z",
    "expiresAt": "2027-03-01T09:00:00.000Z",
    "revokedAt": null,
    "lastUsedAt": "2026-12-10T14:22:05.000Z",
    "lastUsedIp": "203.0.113.10"
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Key ID |
| `name` | string | Key name |
| `scopes` | string[] | Scopes granted to the key |
| `resourceMode` | `selected` or `all` | `selected` limits the key to `serviceIds`. `all` covers every service your account can access |
| `serviceIds` | string[] | Services the key can reach when `resourceMode` is `selected` |
| `allowedCidrs` | string[] | IP ranges the key is restricted to. Empty means no restriction |
| `createdAt` | date-time | When the key was created |
| `expiresAt` | date-time | When the key expires |
| `revokedAt` | date-time or null | When the key was revoked |
| `lastUsedAt` | date-time or null | When the key was last used |
| `lastUsedIp` | string or null | IP address of the last use |

### `DELETE /auth/key`

Revoke this API key. The key stops working for new requests immediately, and any of its power operations that have not been sent to the provider yet are cancelled. Operations already accepted by the provider can still finish.

**Scope:** none (any valid key, itself only)

**Example request**

```bash
curl --request DELETE https://portal.loon.host/api/v1/auth/key \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `204 No Content`, with no body.

## Services

### Service object

`GET /services`, `GET /services/{serviceId}` and `PATCH /services/{serviceId}` return service objects with these fields. Provider credentials and billing identifiers are never included.

| Field | Type | Description |
|---|---|---|
| `id` | string | Service ID |
| `name` | string | Service name |
| `type` | string | Service type, for example `VPS` or `Game` |
| `description` | string or null | Your description of the service (optional) |
| `plan` | string | Plan name (optional) |
| `specs` | string | Plan specs summary (optional) |
| `state` | string | Lifecycle state, for example `active` or `suspended` |
| `status` | string | Last known status |
| `ip` | string | IPv4 address (optional) |
| `ipv6` | string or null | IPv6 address (optional) |
| `location` | string | Location (optional) |
| `os` | string | Operating system (optional) |
| `created` | string | When the service was created (optional) |

### `GET /services`

List accessible services. Returns only services you can currently access and that the key is allowed to reach. Listing does not contact the providers, so it is fast but does not show live state. Use [`GET /services/{serviceId}/state`](#get-servicesserviceidstate) for that.

**Scope:** `services:read`

**Query parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Records per page, 1 to 100. Default 25 |
| `cursor` | string | No | `meta.nextCursor` from the previous page |

**Example request**

```bash
curl "https://portal.loon.host/api/v1/services?limit=25" \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": [
    {
      "id": "svc_123",
      "name": "Production VPS",
      "type": "VPS",
      "description": "Primary application server",
      "plan": "VPS 4GB",
      "specs": "2 vCPU, 4 GB RAM, 80 GB disk",
      "state": "active",
      "status": "running",
      "ip": "203.0.113.10",
      "ipv6": null,
      "location": "London",
      "os": "Ubuntu 24.04",
      "created": "2026-10-04T12:00:00.000Z"
    }
  ],
  "meta": {
    "requestId": "req_abc",
    "nextCursor": null
  }
}
```

### `GET /services/{serviceId}`

Read service details for one service.

**Scope:** `services:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Example request**

```bash
curl https://portal.loon.host/api/v1/services/svc_123 \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "id": "svc_123",
    "name": "Production VPS",
    "type": "VPS",
    "description": "Primary application server",
    "state": "active",
    "status": "running",
    "ip": "203.0.113.10",
    "ipv6": null
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

### `PATCH /services/{serviceId}`

Edit service details: the name, the description or both. Your role on the service must allow configuration changes.

**Scope:** `services:write`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Body parameters** (send at least one)

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | New name, 1 to 60 characters |
| `description` | string | No | New description, up to 240 characters |

**Example request**

```bash
curl --request PATCH https://portal.loon.host/api/v1/services/svc_123 \
  --header "Authorization: Bearer $LOON_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"name": "Production VPS", "description": "Primary application server"}'
```

**Example response** `200 OK`

Returns the updated [service object](#service-object).

```json
{
  "data": {
    "id": "svc_123",
    "name": "Production VPS",
    "type": "VPS",
    "description": "Primary application server",
    "state": "active",
    "status": "running"
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

### `GET /services/{serviceId}/capabilities`

Inspect service capabilities. Shows what you can do with this service through this key, based on the provider, your current role and the key's scopes. Check this before calling an endpoint that might not apply to the service.

**Scope:** `services:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Example request**

```bash
curl https://portal.loon.host/api/v1/services/svc_123/capabilities \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "type": "VPS",
    "role": "Owner",
    "available": {
      "state": true,
      "metrics": true,
      "power": true,
      "teamRead": false,
      "teamWrite": false,
      "details": true
    },
    "grantedScopes": ["services:read", "metrics:read", "activity:read", "services:power", "services:write"],
    "metricAvailability": {
      "guestStorage": "requires_guest_agent",
      "diskIo": "rrd_when_available"
    }
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `type` | string | Service type |
| `role` | string | Your current role on the service |
| `available` | object of booleans | Which features this key can use on this service right now |
| `grantedScopes` | string[] or null | The scopes granted to the key |
| `metricAvailability.guestStorage` | string | Where guest storage figures come from. Guest storage on a VPS depends on a working guest agent |
| `metricAvailability.diskIo` | string | Whether disk I/O figures are available |

## Metrics

See [Telemetry notes](#telemetry-notes) for what the numbers mean on each provider.

### `GET /services/{serviceId}/state`

Read current VPS or game server state: CPU and RAM, allocated storage and guest filesystem usage, disk and network I/O, and uptime.

- Sizes are in bytes and rates in bytes per second, as the field names say.
- `null` means the value was not measured. `0` means a real zero.
- The response says where the data came from (`source`), when it was observed (`observedAt`) and whether it is `stale`.
- Loon polls each service at most once every 5 seconds and shares the result between all callers. If the latest snapshot is more than 60 seconds old, the request fails with `503`.

**Scope:** `metrics:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Example request**

```bash
curl https://portal.loon.host/api/v1/services/svc_123/state \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "lifecycleState": "active",
    "powerState": "online",
    "source": "proxmox",
    "observedAt": "2026-12-12T10:00:00.000Z",
    "stale": false,
    "sourceError": null,
    "uptimeSeconds": 86400,
    "cpu": {
      "usagePercent": 12.5,
      "allocatedCores": 2
    },
    "memory": {
      "usedBytes": 2147483648,
      "totalBytes": 4294967296,
      "availableBytes": null,
      "usagePercent": 50,
      "semantics": "hypervisor_accounting; guest_available_memory_not_reported"
    },
    "storage": {
      "allocatedBytes": 85899345920,
      "usedBytes": null,
      "availableBytes": null,
      "availability": "available",
      "semantics": "per_mount_free_bytes_include_reserved_blocks; do_not_sum_mounts",
      "filesystems": [
        {
          "mountpoint": "/",
          "totalBytes": 84000000000,
          "usedBytes": 21000000000,
          "availableBytes": 63000000000
        }
      ]
    },
    "diskIo": {
      "readBytesPerSecond": 10240,
      "writeBytesPerSecond": 51200,
      "observedAt": "2026-12-12T09:59:00.000Z",
      "sampleIntervalSeconds": 60,
      "availability": "available"
    },
    "network": {
      "receivedBytesPerSecond": 2048,
      "transmittedBytesPerSecond": 4096,
      "receivedBytes": null,
      "transmittedBytes": null,
      "observedAt": "2026-12-12T09:59:00.000Z"
    }
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `lifecycleState` | string | The service's lifecycle state |
| `powerState` | string | One of `online`, `offline`, `suspended`, `installing`, `unknown` |
| `source` | string | `proxmox` (VPS) or `pterodactyl` (game server) |
| `observedAt` | date-time | When this snapshot was taken |
| `stale` | boolean | `true` if the provider could not be reached and this is an older snapshot |
| `sourceError` | string or null | Why the snapshot is stale, if it is |
| `uptimeSeconds` | number or null | Uptime in seconds |
| `cpu.usagePercent` | number or null | CPU use as a percentage |
| `cpu.allocatedCores` | number or null | CPU cores allocated to the service |
| `memory.usedBytes` | number or null | Memory in use |
| `memory.totalBytes` | number or null | Memory allocated |
| `memory.availableBytes` | number or null | Memory remaining, where known |
| `memory.usagePercent` | number or null | Memory use as a percentage |
| `memory.semantics` | string | How to read the memory figures |
| `storage.allocatedBytes` | number or null | Disk space allocated |
| `storage.usedBytes` | number or null | Disk space used, where known |
| `storage.availableBytes` | number or null | Disk space remaining, where known |
| `storage.availability` | string | Whether storage figures are available, for example `available` or `guest_agent_unavailable` |
| `storage.semantics` | string | How to read the storage figures |
| `storage.filesystems` | array | Per-mount guest filesystem usage: `mountpoint`, `totalBytes`, `usedBytes`, `availableBytes` |
| `diskIo.readBytesPerSecond` | number or null | Disk read rate |
| `diskIo.writeBytesPerSecond` | number or null | Disk write rate |
| `diskIo.observedAt` | string or null | When the disk sample was taken |
| `diskIo.sampleIntervalSeconds` | number or null | Length of the disk sample |
| `diskIo.availability` | string | Whether disk I/O figures are available, for example `available` or `unsupported` |
| `network.receivedBytesPerSecond` | number or null | Inbound rate |
| `network.transmittedBytesPerSecond` | number or null | Outbound rate |
| `network.receivedBytes` | number or null | Inbound byte counter |
| `network.transmittedBytes` | number or null | Outbound byte counter |
| `network.observedAt` | string or null | When the network sample was taken |

### `GET /services/{serviceId}/metrics`

Read metric history over the last hour, day or week. Only VPS services (Proxmox) have history. Other services return `409` with `error.code` set to `capability_unavailable`. Limited to 12 requests per service per minute.

**Scope:** `metrics:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Query parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `range` | string | No | `hour`, `day` or `week`. Default `hour` |

**Example request**

```bash
curl "https://portal.loon.host/api/v1/services/svc_123/metrics?range=day" \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "range": "day",
    "units": {
      "cpu": "percent_of_allocated_cpu",
      "memory": "percent",
      "network": "bytes_per_second",
      "diskIo": "bytes_per_second"
    },
    "points": [
      {
        "observedAt": "2026-12-12T09:00:00.000Z",
        "cpuPercent": 8.2,
        "memoryPercent": 47.1,
        "receivedBytesPerSecond": 1800,
        "transmittedBytesPerSecond": 3500,
        "readBytesPerSecond": 9000,
        "writeBytesPerSecond": 42000
      }
    ]
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `range` | string | The range you asked for |
| `units` | object | The unit for each metric |
| `points` | array | Samples in time order. Each has `observedAt` and these values (each a number or null): `cpuPercent`, `memoryPercent`, `receivedBytesPerSecond`, `transmittedBytesPerSecond`, `readBytesPerSecond`, `writeBytesPerSecond` |

A missing reading is `null`, not `0`.

## Power and operations

Power actions run in the background. You send the request, get an operation back, then poll the operation until it finishes.

### `POST /services/{serviceId}/power`

Start, stop or restart a service. This queues a tracked operation and returns `202 Accepted`, with a `Location` header pointing at the operation to poll.

- `stop` and `restart` are graceful. Loon never falls back to a force kill on its own.
- The service must be active and support power control. Check `available.power` in [`GET /services/{serviceId}/capabilities`](#get-servicesserviceidcapabilities).
- Only one operation can run on a service at a time. If another is pending, you get `409 operation_conflict`.
- Limited to 6 new power requests per service per minute.
- Retrying with the same `Idempotency-Key` and body returns the original operation. See [Idempotency](#idempotency).

**Scope:** `services:power`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Headers**

| Name | Required | Description |
|---|---|---|
| `Idempotency-Key` | Yes | A unique value for this action, 8 to 128 characters: letters, numbers, dots, dashes, colons or underscores |

**Body parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `action` | string | Yes | `start`, `stop` or `restart` |

**Example request**

```bash
curl --request POST https://portal.loon.host/api/v1/services/svc_123/power \
  --header "Authorization: Bearer $LOON_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: 6f1c2d3e-restart-0001" \
  --data '{"action": "restart"}'
```

**Example response** `202 Accepted`

```
Location: /api/v1/operations/op_123
```

```json
{
  "data": {
    "id": "op_123",
    "serviceId": "svc_123",
    "action": "power.restart",
    "status": "queued",
    "createdAt": "2026-12-12T10:00:00.000Z",
    "startedAt": null,
    "completedAt": null,
    "errorCode": null
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

### Operation object

| Field | Type | Description |
|---|---|---|
| `id` | string | Operation ID |
| `serviceId` | string | The service the operation acts on |
| `action` | string | The action requested |
| `status` | string | See the status table below |
| `createdAt` | date-time | When the operation was accepted |
| `startedAt` | date-time or null | When work started |
| `completedAt` | date-time or null | When the operation finished |
| `errorCode` | string or null | Why the operation failed or was cancelled |

| Status | Meaning | Final? |
|---|---|---|
| `queued` | Accepted and waiting to be sent | No |
| `dispatching` | Being sent to the provider | No |
| `running` | The provider is carrying it out | No |
| `succeeded` | Finished successfully | Yes |
| `failed` | Did not complete | Yes |
| `cancelled` | Cancelled before it ran, for example because the key was revoked | Yes |
| `needs_reconciliation` | Loon could not confirm the outcome. It holds the operation for review instead of sending it again | Until resolved |

While an operation is `needs_reconciliation`, the service will not accept another power action.

### `GET /operations/{operationId}`

Read an operation. A key can only see operations it started itself, and only for services the account can still access. Provider job IDs and internal errors are never included.

**Scope:** `services:power`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `operationId` | string | Yes | Operation ID from the power response or `Location` header |

**Example request**

```bash
curl https://portal.loon.host/api/v1/operations/op_123 \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": {
    "id": "op_123",
    "serviceId": "svc_123",
    "action": "power.restart",
    "status": "succeeded",
    "createdAt": "2026-12-12T10:00:00.000Z",
    "startedAt": "2026-12-12T10:00:01.000Z",
    "completedAt": "2026-12-12T10:00:24.000Z",
    "errorCode": null
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

**Polling tips**

- Poll every few seconds until `status` is `succeeded`, `failed` or `cancelled`.
- Do not treat the `202` response as success. Wait for the final status.
- If the status is `needs_reconciliation`, stop polling and check the service yourself, or contact support with the operation ID.
- Completed operations are kept for 90 days.

## Activity

### Activity event object

| Field | Type | Description |
|---|---|---|
| `id` | integer | Event ID |
| `serviceId` | string | The service the event belongs to |
| `createdAt` | date-time | When it happened |
| `level` | string | Severity level |
| `category` | string or null | Event category |
| `action` | string or null | What happened |
| `source` | string | Where the change came from, for example `portal` or `api` |
| `actorKeyId` | string or null | The API key that made the change, if any |
| `actorName` | string or null | The person who made the change |
| `message` | string | Readable description |
| `requestId` | string or null | The request that caused the event, if any |

Activity shows customer-visible events only. Internal staff notes and raw provider errors are never included, and older diagnostic messages are summarized.

### Activity query parameters

Both activity endpoints accept these query parameters:

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Records per page, 1 to 100. Default 25 |
| `cursor` | string | No | `meta.nextCursor` from the previous page |
| `since` | date-time | No | Only events from this time |
| `until` | date-time | No | Only events up to this time. Must be after `since` |
| `action` | string | No | Only events with this action |
| `keyId` | string | No | Only events made by this API key |

### `GET /activity`

Read activity across all services you can access and the key is allowed to reach.

**Scope:** `activity:read`

**Query parameters:** see [Activity query parameters](#activity-query-parameters).

**Example request**

```bash
curl "https://portal.loon.host/api/v1/activity?since=2026-12-01T00:00:00Z&limit=10" \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": [
    {
      "id": 4821,
      "serviceId": "svc_123",
      "createdAt": "2026-12-12T10:00:24.000Z",
      "level": "info",
      "category": "power",
      "action": "power.restart",
      "source": "api",
      "actorKeyId": "key_123",
      "actorName": "Sam Taylor",
      "message": "Service restarted",
      "requestId": "req_abc"
    }
  ],
  "meta": {
    "requestId": "req_def",
    "nextCursor": null
  }
}
```

### `GET /services/{serviceId}/activity`

Read activity for one service, with action, source and API key attribution.

**Scope:** `activity:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Query parameters:** see [Activity query parameters](#activity-query-parameters).

**Example request**

```bash
curl "https://portal.loon.host/api/v1/services/svc_123/activity?keyId=key_123" \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

Same shape as [`GET /activity`](#get-activity).

## Team

Team endpoints manage who else can access a service. Only the Owner and Admins can view or change team access.

- Roles are `Owner`, `Admin` and `Read-only`. You can add or change members as `Admin` or `Read-only` only.
- The owner always has member ID `0`, and cannot be changed or removed (`403 owner_protected`).
- Sharing works only with an existing, active Loon customer. Access starts straight away: there is no invitation to accept.
- You cannot raise your own access.
- Members marked `pending` do not have access.

### Member object

| Field | Type | Description |
|---|---|---|
| `id` | integer | Member ID. `0` is the owner |
| `name` | string | Member name |
| `email` | string | Member email address |
| `role` | string | `Owner`, `Admin` or `Read-only` |
| `pending` | boolean | `true` if the member does not have access yet |

### `GET /services/{serviceId}/members`

List team access for a service.

**Scope:** `team:read`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Query parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Records per page, 1 to 100. Default 25 |
| `cursor` | string | No | `meta.nextCursor` from the previous page |

**Example request**

```bash
curl https://portal.loon.host/api/v1/services/svc_123/members \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `200 OK`

```json
{
  "data": [
    {
      "id": 0,
      "name": "Sam Taylor",
      "email": "sam@example.com",
      "role": "Owner",
      "pending": false
    },
    {
      "id": 17,
      "name": "Alex Reed",
      "email": "teammate@example.com",
      "role": "Read-only",
      "pending": false
    }
  ],
  "meta": {
    "requestId": "req_abc",
    "nextCursor": null
  }
}
```

### `POST /services/{serviceId}/members`

Share a service with another Loon customer. Access is granted immediately. If the email does not belong to an active Loon customer, you get `422 customer_unavailable`. If they already have access, you get `409 already_has_access`.

**Scope:** `team:write`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |

**Body parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes | Email address of an existing Loon customer |
| `role` | string | Yes | `Admin` or `Read-only` |

**Example request**

```bash
curl --request POST https://portal.loon.host/api/v1/services/svc_123/members \
  --header "Authorization: Bearer $LOON_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"email": "teammate@example.com", "role": "Read-only"}'
```

**Example response** `201 Created`

```json
{
  "data": {
    "id": 17,
    "name": "Alex Reed",
    "email": "teammate@example.com",
    "role": "Read-only",
    "pending": false
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

### `PATCH /services/{serviceId}/members/{memberId}`

Change a team member's role. Moving a member from `Admin` to `Read-only` also removes their shared SFTP access.

**Scope:** `team:write`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |
| `memberId` | string | Yes | Member ID. `0` (the owner) cannot be changed |

**Body parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `role` | string | Yes | `Admin` or `Read-only` |

**Example request**

```bash
curl --request PATCH https://portal.loon.host/api/v1/services/svc_123/members/17 \
  --header "Authorization: Bearer $LOON_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{"role": "Admin"}'
```

**Example response** `200 OK`

```json
{
  "data": {
    "id": 17,
    "name": "Alex Reed",
    "email": "teammate@example.com",
    "role": "Admin",
    "pending": false
  },
  "meta": {
    "requestId": "req_abc"
  }
}
```

### `DELETE /services/{serviceId}/members/{memberId}`

Remove a member's access to a service. Access is checked on every request, so the removed member's API keys lose access to the service straight away.

**Scope:** `team:write`

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `serviceId` | string | Yes | Service ID |
| `memberId` | string | Yes | Member ID. `0` (the owner) cannot be removed |

**Example request**

```bash
curl --request DELETE https://portal.loon.host/api/v1/services/svc_123/members/17 \
  --header "Authorization: Bearer $LOON_API_KEY"
```

**Example response** `204 No Content`, with no body.

## Telemetry notes

The two providers measure things differently. Check `source` in the state response to know which rules apply.

### VPS (Proxmox)

- **CPU:** percentage of the CPU allocated to the VPS.
- **Memory:** the hypervisor's view of memory use. The VPS operating system's own "available" memory is not reported, so `memory.availableBytes` is `null`.
- **Storage:** `storage.allocatedBytes` is the size of the virtual disk. This is not the same as free space.
- **Filesystems:** `storage.filesystems` lists usage per mount, reported by the guest agent inside the VPS. If the guest agent is not running or does not respond, the list is empty and `storage.availability` is `guest_agent_unavailable`.
- Free space per mount is `totalBytes - usedBytes`, and includes reserved blocks. Do not add mounts together, and do not treat the disk allocation as free space.
- **Disk and network:** reported as bytes per second, with their sample time.
- Missing or stale readings are `null`.

### Game servers (Pterodactyl)

- **CPU:** percentage of the server's configured CPU limit.
- **Memory and disk:** usage against the server's RAM and disk quotas.
- **Unlimited quotas:** a quota of zero means unlimited. In that case total capacity and percentages are `null`.
- **Network:** reported as byte counters (`receivedBytes`, `transmittedBytes`), not rates.
- **Disk I/O:** not supported. `diskIo.availability` is `unsupported`.
- **Metric history:** not supported. `GET /services/{serviceId}/metrics` returns `409 capability_unavailable`.

### Freshness

- Loon refreshes each service's snapshot at most once every 5 seconds and shares it between all keys.
- If the provider cannot be reached, the last snapshot is returned with `stale: true` and a `sourceError`.
- Snapshots more than 60 seconds old are not returned. You get `503` instead, with a `Retry-After` header.

Dedicated and not-yet-provisioned services return capability errors for controls they do not support.

## Not yet available

This beta covers the endpoints above only. These are not available through the API yet:

- creating, listing, renaming or rotating API keys (use the portal)
- account security settings and widening a key's permissions (use the portal)
- files, backups, startup settings, databases, schedules and SFTP
- server credential controls
- networking, including firewall and reverse DNS changes
- reinstalling, resizing or terminating a service
- bot and content deployment
- billing and ordering
- support tickets
- profile and notification settings
- console command submission
- disk I/O and metric history for game servers
