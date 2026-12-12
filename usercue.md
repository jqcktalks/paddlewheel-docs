# UserCue API

The UserCue REST API lets you read and manage feedback posts, boards, tags, tasks, settings, changelog entries and integrations in a UserCue workspace from your own code.

<!-- Source: Paddlewheel-Inc/usercue-docs @ 061f55b -->

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Authentication](#authentication)
- [Requests and responses](#requests-and-responses)
- [Me](#me)
- [Workflow](#workflow)
- [Boards](#boards)
- [Feedback posts](#feedback-posts)
- [Triage](#triage)
- [Tasks](#tasks)
- [Tags](#tags)
- [Workspace settings](#workspace-settings)
- [API keys](#api-keys)
- [Users, roles, and staff](#users-roles-and-staff)
- [Sign-in providers](#sign-in-providers)
- [Changelog](#changelog)
- [Integrations](#integrations)
- [Webhooks](#webhooks)
- [Embeds](#embeds)
- [Recipes](#recipes)
- [Versioning and compatibility](#versioning-and-compatibility)

## Overview

The API is served by your UserCue workspace under the `/api/v1` prefix. Every route needs an API key, including routes whose data is otherwise public. A key acts as the account that owns it, and can only do what both the key and its owner are allowed to do. See [Authentication](#authentication).

Each endpoint below lists what it needs:

- **API key**: any valid key, with no extra permission.
- A permission ID such as **`manage_posts`**: the key needs at least one of the listed permissions. See [Permissions](#permissions).

Public board actions such as reading posts, posting feedback, commenting, voting and reacting need no staff permission, but still need a valid key.

### Endpoint summary

| Area | Methods and paths | Permission |
| --- | --- | --- |
| Boards | `GET /boards`, `POST /boards`, `PATCH /boards/:slug`, `POST /boards/:slug/wipe`, `DELETE /boards/:slug` | Read: API key. Write: `manage_boards` |
| Me | `GET /me` | API key |
| Posts | `GET /posts`, `GET /posts/counts`, `GET /posts/similar`, `GET /posts/budget`, `POST /posts`, `GET /posts/:id`, `POST /posts/:id/vote`, `GET /posts/:id/voters`, `POST /posts/:id/comments`, `DELETE /posts/:id/comments/:commentId`, `PATCH /posts/:id`, `POST /posts/:id/merge`, `DELETE /posts/:id` | Read and public actions: API key. Comment deletion: `dashboard`. Post updates, merging and deletion: `manage_posts` |
| Triage | `GET /posts/:id/triage`, `POST /posts/:id/notes`, `DELETE /posts/:id/notes/:noteId` | `dashboard` |
| Tasks | `GET /tasks`, `GET /tasks/staff`, `GET /tasks/:id`, `POST /tasks`, `PATCH /tasks/:id`, `DELETE /tasks/:id`, `PUT/DELETE /tasks/:id/blockers/:blockerId`, `PUT/DELETE /tasks/:id/posts/:postId`, `PUT/DELETE /tasks/:id/members/:userId`, `POST /tasks/:id/activity`, `DELETE /tasks/:id/activity/:activityId` | `dashboard` |
| Workflow | `GET /workflow`, `POST /workflow`, `PATCH /workflow/:id` | Read: API key. Write: `manage_settings` |
| Tags | `GET /tags`, `POST /tags`, `PATCH /tags/:id`, `DELETE /tags/:id` | Read: API key. Write: `manage_posts` or `manage_settings` |
| Settings | `GET /settings`, `PATCH /settings`, `PATCH /settings/branding` | `dashboard`, `manage_settings` and `manage_branding` respectively |
| API keys | `GET /settings/api-keys`, `POST /settings/api-keys`, `PATCH /settings/api-keys/:id`, `DELETE /settings/api-keys/:id` | Staff (`dashboard`). Keys are scoped to their owner. Owners can list and revoke all keys |
| Users | `GET /settings/users`, `PATCH /settings/users/:id`, `DELETE /settings/users/:id` | `manage_users`. Changing a role also needs `manage_roles` |
| Roles | `GET /settings/roles`, `POST /settings/roles`, `PATCH /settings/roles/order`, `PATCH /settings/roles/:id`, `DELETE /settings/roles/:id` | Read: `manage_roles` or `manage_users`. Write: `manage_roles` |
| Staff | `POST /settings/invites`, `DELETE /settings/invites/:id`, `DELETE /settings/staff/:id` | `manage_staff` |
| Sign-in providers | `GET /auth/providers`, `PUT /auth/providers/:provider`, `DELETE /auth/providers/:provider` | `manage_settings` |
| Integrations | `GET/POST /integrations/webhooks`, `PATCH/DELETE /integrations/webhooks/:id`, `POST /integrations/webhooks/:id/test`, `POST /integrations/import/posts`, `POST /integrations/import/done`, `GET /integrations/audit` | `manage_settings` |
| Changelog | `GET /changelog`, `GET /changelog/rss`, `GET /changelog/people`, `POST /changelog`, `GET /changelog/:id`, `PATCH /changelog/:id`, `DELETE /changelog/:id`, `POST /changelog/:id/comments`, `DELETE /changelog/:id/comments/:commentId`, `POST /changelog/:id/reactions` | Read: API key. Staff actions: `dashboard`. Comment and reaction: the key owner |

Interactive sign-in, OAuth callbacks, notifications, uploads and other browser-only endpoints are not part of `/api/v1`.

## Quick start

1. **Create a key.** In Settings, open API keys and create one. Copy it now, because it is shown once.
2. **Check that it works.** `GET /me` returns the account the key acts as and the permissions it holds.
3. **Make a request.** List posts, create one, or call any endpoint below.

curl:

```bash
export USERCUE_URL="https://feedback.example.com"
export USERCUE_KEY="uc_your_api_key"

curl "$USERCUE_URL/api/v1/me" \
  --header "Authorization: Bearer $USERCUE_KEY"

curl --get "$USERCUE_URL/api/v1/posts" \
  --header "Authorization: Bearer $USERCUE_KEY" \
  --data-urlencode "status=planned" \
  --data-urlencode "limit=10"
```

Node.js:

```js
const base = `${process.env.USERCUE_URL}/api/v1`;
const headers = {
  Authorization: `Bearer ${process.env.USERCUE_KEY}`,
  "Content-Type": "application/json",
};

async function usercue(path, init = {}) {
  const response = await fetch(`${base}${path}`, { ...init, headers });
  const body = await response.json();
  if (!response.ok) throw new Error(`${response.status}: ${body.error}`);
  return body;
}

const me = await usercue("/me");
console.log(me.name, me.permissions);

const post = await usercue("/posts", {
  method: "POST",
  body: JSON.stringify({ board: "ideas", title: "Add keyboard shortcuts" }),
});
console.log(post.id);
```

Python:

```python
import os

import requests

BASE = f"{os.environ['USERCUE_URL']}/api/v1"
session = requests.Session()
session.headers["Authorization"] = f"Bearer {os.environ['USERCUE_KEY']}"


def usercue(method, path, **kwargs):
    response = session.request(method, f"{BASE}{path}", timeout=15, **kwargs)
    data = response.json()
    if not response.ok:
        raise RuntimeError(f"{response.status_code}: {data.get('error')}")
    return data


print(usercue("GET", "/me")["permissions"])

post = usercue("POST", "/posts", json={"board": "ideas", "title": "Add keyboard shortcuts"})
print(post["id"])
```

The [Recipes](#recipes) section reuses the `usercue` helper from the Node.js example.

## Authentication

Create a key in **Settings, then API keys**. UserCue shows the full key only once, right after you create it. Store it somewhere secure, because it cannot be recovered later. You can edit its permissions or revoke it from Settings, or through the [API keys](#api-keys) endpoints.

UserCue stores a hash of each key, not the key itself. Keys do not expire on their own. A key stops working when it is revoked, when its owner is suspended or deleted, or when the workspace is unavailable.

Send the key as a bearer token on every request:

```http
Authorization: Bearer uc_your_api_key
Content-Type: application/json
```

Do not put a key in a URL, query string, browser bundle, source repository or client-side app. Use it from a trusted server and keep it in a secret manager or environment variable. Revoke a key straight away if it may have leaked.

Keys belong to one workspace and act as their owner. Feedback, comments, votes and reactions created with a key are attributed to the owner. A `name` sent in a request does not override the key owner.

### Permissions

A key can only use the permissions selected for it that its owner also holds right now. The server works out the effective permissions on every request:

```text
effective permissions = key permissions ∩ owner's current role permissions
```

A change to the owner's role takes effect immediately. A key cannot add privileges, including by creating keys or updating key permissions. Any staff member with `dashboard` access can manage API keys. Keys created through the API can only grant permissions within the calling key's effective scope. Owners can see and revoke every key in the workspace. Other staff can see and revoke only their own.

| ID | Grants access to |
| --- | --- |
| `dashboard` | Staff workspace, changelog management, and staff-only deletion of post comments |
| `manage_posts` | Edit or delete posts and manage tags |
| `manage_boards` | Create, rename and delete boards |
| `manage_tasks` | Delete tasks and task comments that other people wrote |
| `manage_settings` | Change general settings and configure sign-in providers |
| `manage_branding` | Change workspace branding |
| `manage_users` | View, change and delete accounts. Also read roles |
| `manage_roles` | Create, change, reorder and delete roles. Also read roles |
| `manage_staff` | Invite people and remove staff access |

Role administration is limited by the caller's effective permissions:

- Creating a role or changing a role's permissions cannot grant a permission the caller lacks.
- Assigning a role to a user needs both `manage_users` and `manage_roles`, and the role must stay within the caller's effective permissions.
- Only an Owner whose effective permissions include the full permission catalog can assign the Owner role.

These checks apply to API keys and browser sessions alike.

## Requests and responses

### Base URL

Use your workspace's origin followed by `/api/v1`:

```text
https://your-usercue-host.example/api/v1
```

For a self-hosted workspace, use the URL where your UserCue server is reachable. All paths in this reference are relative to `/api/v1`.

### Format

- Send JSON request bodies with `Content-Type: application/json`.
- Successful responses are JSON, except [`GET /changelog/rss`](#rss-feed), which returns XML.
- Timestamps such as `createdAt` and `updatedAt` are Unix timestamps in seconds.
- IDs are positive integers unless stated otherwise.

### Errors

Validation errors and malformed JSON return `400`. Error responses generally include an `error` string. Validation responses may include structured issue details.

| Status | Meaning |
| --- | --- |
| `400` | Validation failed or the JSON is malformed |
| `401` | Missing or invalid API key |
| `403` | The key lacks a required permission, the owner is suspended, a role change exceeds the caller's authority, or a workspace feature is turned off |
| `404` | The resource does not exist or is unavailable |
| `409` | The request conflicts with an existing value, such as a duplicate board or tag name, or a vote is refused because the owner is out of votes (`code` is `vote_limit`) |
| `429` | The endpoint rate limit was exceeded |
| `500` | Unexpected server error |

### Pagination

There is no separate pagination envelope. List endpoints return arrays. Endpoints that support paging document their parameters:

- [`GET /posts`](#list-posts) takes `limit` (up to 100) and `offset`. See [Read every post](#read-every-post).
- [`GET /integrations/audit`](#read-the-audit-log) takes `limit` and `before`, and returns `nextBefore`.

### Rate limits

Limits apply per API key, HTTP method and route template, per running server process. Each resets after a 60-second window. Different spellings of the same route share one bucket, so `/posts/01/comments` and `/posts/1/comments` count together. Counters live in process memory and are not shared between server processes.

| Operation | Limit |
| --- | --- |
| `POST /posts` | 10 requests per minute |
| `POST /posts/:id/comments` | 20 requests per minute |
| `POST /posts/:id/vote` | 60 requests per minute |
| `GET /posts/:id/voters` | 120 requests per minute |
| `GET /posts/similar` | 30 requests per minute |
| `POST /posts/:id/notes` | 30 requests per minute |
| `POST /changelog` | 20 requests per minute |
| `POST /changelog/:id/comments` | 20 requests per minute |
| `POST /changelog/:id/reactions` | 60 requests per minute |

The [Tasks](#tasks) endpoints also have limits: 60 creates and 120 changes per minute, and 60 task comments per minute.

When you exceed a limit, the API returns `429`:

```json
{ "error": "Too many requests" }
```

## Me

### Who am I

`GET /me`: **API key**

Returns the account the key acts as. Use it to check that a key works and to see its owner's role.

Example request:

```bash
curl "$USERCUE_URL/api/v1/me" \
  --header "Authorization: Bearer $USERCUE_KEY"
```

Example response:

```json
{
  "id": 3,
  "email": "sam@example.com",
  "name": "Sam",
  "avatarUrl": null,
  "roleId": 2,
  "roleName": "Staff",
  "roleIcon": null,
  "permissions": ["dashboard", "manage_posts"],
  "staff": true,
  "suspended": false,
  "hasPassword": true,
  "emailUpdates": true,
  "emailDigest": true
}
```

`permissions` lists the owner's role permissions. The key can use only the subset selected for it.

## Workflow

Statuses are workspace data and can be customized. Read them instead of hard-coding the five built-in IDs.

### List statuses

`GET /workflow`: **API key**

Example response:

```json
[
  { "id": "open", "name": "Open", "icon": "default", "color": "#a8a29e", "category": "open" },
  { "id": "custom_8f1c…", "name": "Under review", "icon": "review", "color": "#7c3aed", "category": "open" }
]
```

`category` is one of `open`, `planned`, `in_progress`, `complete` or `closed`. The category decides how UserCue treats a status.

### Create a status

`POST /workflow`: **`manage_settings`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 40 characters |
| `icon` | string | Yes | One of the icon names the Workflow settings tab offers, for example `default`, `circle`, `rocket`, `star`, `review` |
| `color` | string | Yes | `#RRGGBB` |
| `category` | string | Yes | `open`, `planned`, `in_progress`, `complete` or `closed` |

Returns the status with `201`. The server generates the ID, which starts with `custom_`.

### Update a status

`PATCH /workflow/:id`: **`manage_settings`**

Takes `name`, `icon` and `color`, all required, with the same rules as create. Returns the updated status. You cannot change a status's category after creating it. Unknown IDs return `404`.

## Boards

### List boards

`GET /boards`: **API key**

Returns an array ordered by board ID.

Example response:

```json
[
  { "id": 1, "slug": "ideas", "name": "Ideas" }
]
```

### Create a board

`POST /boards`: **`manage_boards`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 40 characters |

Example request:

```json
{ "name": "Ideas" }
```

The server builds a lowercase slug by replacing runs of non-alphanumeric characters with hyphens and trimming hyphens from both ends. Names that produce an empty slug are rejected. Duplicate slugs return `409`.

Returns the new board object with `201`.

### Rename a board

`PATCH /boards/:slug`: **`manage_boards`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 40 characters |

Example request:

```json
{ "name": "Product ideas" }
```

Renaming changes the display name only. It does not regenerate the slug. Returns the updated board, or `404` if the slug is unknown.

### Delete a board

`DELETE /boards/:slug`: **`manage_boards`**

Deletes the board and every post on it. Returns `404` if the board does not exist.

Example response:

```json
{ "ok": true }
```

### Wipe a board

`POST /boards/:slug/wipe`: **`manage_boards`**

Deletes every post on the board, with its votes, comments, notes and tags, but keeps the board. Changelog entries linked to those posts are kept. The action is recorded in the audit log.

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `confirm` | string | Yes | Must match the board slug exactly, otherwise `400` |

Example request:

```json
{ "confirm": "product-ideas" }
```

Example response:

```json
{ "ok": true, "removed": 42 }
```

Returns `404` if the board does not exist.

## Feedback posts

### List posts

`GET /posts`: **API key**

| Query parameter | Type and allowed values | Default |
| --- | --- | --- |
| `board` | Board slug | All boards |
| `status` | A status ID from [`GET /workflow`](#list-statuses). The built-in IDs are `open`, `planned`, `in_progress`, `complete`, `closed` | All statuses |
| `category` | `open`, `planned`, `in_progress`, `complete`, `closed`. Matches every status in that category, including custom ones | All categories |
| `tag` | Tag ID | Any tag |
| `assignee` | A staff user ID, or `none` for unassigned posts | Anyone |
| `minVotes` | Integer from 0 to 1000000 | `0` |
| `sort` | `top`, `new`, `priority` | `top` |
| `q` | Search text, up to 100 characters. Matches the title and body | No search |
| `limit` | Integer from 1 to 100 | `50` |
| `offset` | Integer from 0 to 100000 | `0` |

Sort orders:

- `top`: vote count, then newest first.
- `new`: newest first.
- `priority`: [priority score](#read-triage-data), highest first. Posts without a score come last. Needs a `dashboard` key. For other keys it behaves like `top`.

Returns an array of post objects:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | integer | Post ID |
| `title`, `body` | string | Post title and sanitized HTML body |
| `status` | string | A status ID |
| `authorName` | string | Author's display name |
| `authorAvatar` | string or `null` | Author avatar URL |
| `authorRole` | object or `null` | Staff role `{ "name", "iconUrl" }` |
| `voteCount`, `commentCount` | integer | Current totals |
| `createdAt` | integer | Unix timestamp in seconds |
| `board` | string | Board slug |
| `boardName` | string | Board display name |
| `voted` | boolean | Whether this API key has voted for the post |
| `tags` | array | `{ "id", "name", "color" }` objects |
| `assignee` | object or `null` | `{ "id", "name", "avatarUrl" }` |

Example request:

```bash
curl --get "$USERCUE_URL/api/v1/posts" \
  --header "Authorization: Bearer $USERCUE_KEY" \
  --data-urlencode "status=planned" \
  --data-urlencode "limit=10"
```

Example response:

```json
[
  {
    "id": 42,
    "title": "Add keyboard shortcuts",
    "body": "<p>Speed up common actions.</p>",
    "status": "open",
    "authorName": "Alex",
    "authorAvatar": null,
    "authorRole": null,
    "voteCount": 7,
    "commentCount": 2,
    "createdAt": 1793556000,
    "board": "ideas",
    "boardName": "Ideas",
    "voted": false,
    "tags": [{ "id": 3, "name": "Accessibility", "color": "blue" }],
    "assignee": null
  }
]
```

### Get status counts

`GET /posts/counts`: **API key**

| Query parameter | Type | Default |
| --- | --- | --- |
| `board` | Board slug | All boards |

Returns counts keyed by every status. A status with no posts is `0`.

Example response:

```json
{
  "open": 12,
  "planned": 3,
  "in_progress": 2,
  "complete": 8,
  "closed": 1
}
```

### Find similar posts

`GET /posts/similar?q=<text>`: **API key**

| Query parameter | Type | Required | Constraints |
| --- | --- | --- | --- |
| `q` | string | Yes | Trimmed. Up to 300 characters |

Returns up to five existing posts that match the words in `q`. Use it to catch duplicates before you create a post. A short or generic `q` returns an empty array. Limited to 30 requests per minute.

Example response:

```json
{
  "posts": [
    { "id": 42, "title": "Add keyboard shortcuts", "status": "open", "voteCount": 7, "board": "ideas" }
  ]
}
```

### Get the vote budget

`GET /posts/budget`: **API key**

Returns how many active votes the key's owner has used against the workspace vote limit. `limit` is `0` when there is no limit.

Example response:

```json
{ "limit": 10, "used": 4 }
```

When the owner is at the limit, [`POST /posts/:id/vote`](#vote-for-a-post) returns `409` with `{ "error": "...", "code": "vote_limit" }`. Removing a vote is always allowed.

### Create a post

`POST /posts`: **API key**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `board` | string | Yes | Existing board slug |
| `title` | string | Yes | Trimmed. 1 to 140 characters |
| `body` | string | No | Trimmed. Up to 8000 characters. Defaults to empty |
| `name` | string | No | Trimmed. 1 to 60 characters. Ignored for API keys, because the key owner is the author |
| `tagIds` | integer array | No | Positive tag IDs. Up to 8 distinct tags. Tags must exist and customer tags must be turned on |

Example request:

```json
{
  "board": "ideas",
  "title": "Add keyboard shortcuts",
  "body": "<p>Speed up common actions.</p>",
  "tagIds": [3]
}
```

The server sanitizes HTML in `body`. A new post starts with status `open` and gets a vote from the API key. Returns the [post object](#list-posts) with `201`. If customer tags are required, include at least one valid tag ID. Limited to 10 requests per minute.

### Get a post

`GET /posts/:id`: **API key**

Returns the [post object](#list-posts) with two extra arrays:

- `comments`: objects with `id`, `parentId`, `authorName`, `authorAvatar`, `authorRole`, `body`, `isTeam` and `createdAt`.
- `history`: status changes with `id`, `status`, `actorName`, `actorAvatar` and `createdAt`.

Returns `404` when the post does not exist.

### Vote for a post

`POST /posts/:id/vote`: **API key**

No request body. Toggles the vote for this API key.

Example response:

```json
{ "voteCount": 8, "voted": true }
```

This call is not idempotent: a second call with the same key removes the vote. If the workspace has a vote limit and the owner has no votes left, adding a vote returns `409` with `code` set to `vote_limit`. See [Get the vote budget](#get-the-vote-budget). Limited to 60 requests per minute.

### List voters

`GET /posts/:id/voters`: **API key**

Returns vote totals and up to 12 named voters. Limited to 120 requests per minute.

Example response:

```json
{
  "total": 8,
  "anonymous": 1,
  "people": [{ "name": "Alex", "avatarUrl": null }]
}
```

### Add a comment

`POST /posts/:id/comments`: **API key**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed. 1 to 2000 characters |
| `name` | string | No | Trimmed. 1 to 60 characters. Ignored for API keys |
| `parentId` | integer | No | Positive ID of a comment on this post |

Example request:

```json
{ "body": "This would help our team.", "parentId": 15 }
```

The server sanitizes the body and attributes the comment to the key owner. A parent comment from another post is rejected. Returns the comment object with `201`. Limited to 20 requests per minute.

### Delete a comment

`DELETE /posts/:id/comments/:commentId`: **`dashboard`**

No request body. A `dashboard` key can delete any comment on the post. Returns `404` if the comment is not on that post.

Example response:

```json
{ "ok": true }
```

### Update a post

`PATCH /posts/:id`: **`manage_posts`**

Send one or more fields:

| Field | Type | Constraints and behavior |
| --- | --- | --- |
| `board` | string | Trimmed. 1 to 80 characters. Must be an existing slug |
| `status` | string | A status ID from [`GET /workflow`](#list-statuses), such as `planned` or a custom `custom_...` ID |
| `title` | string | Trimmed. 1 to 140 characters |
| `body` | string | Trimmed. Up to 8000 characters. Sanitized by the server |
| `assigneeId` | integer or `null` | Positive ID of an active staff user. `null` clears the assignment. Assignment mode must not be Off |
| `tagIds` | integer array | Positive IDs. Up to 8 distinct tags. All must exist |
| `impact` | integer or `null` | 1 to 5, or `null` to clear. Returns `400` when triage is off for the post's board |
| `effort` | integer or `null` | 1 to 5, or `null` to clear. Same rule as `impact` |

Example request:

```json
{ "status": "complete" }
```

What a status change does:

- It is recorded in the post's history.
- It can send chat notifications and the [`post.status_changed`](#events) webhook.
- It tells voters when the post reaches a Complete status.
- When assignment mode is Automatic, moving to `planned` can assign the next eligible staff member.

The server validates every field before applying any. If validation fails, none of the changes are saved. Returns the updated [post object](#list-posts).

### Merge a post

`POST /posts/:id/merge`: **`manage_posts`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `targetId` | integer | Yes | ID of the post to merge into |

Example request:

```json
{ "targetId": 42 }
```

Example response:

```json
{ "targetId": 42 }
```

Merges the post in the path into `targetId`. Votes, comments, tags, internal notes and changelog links move to the target, and the merged post is deleted. Requests for the old ID now resolve to the target, so existing links keep working.

`400` means the two IDs are the same. `404` means either post does not exist. A merge sends the [`post.merged`](#events) webhook and is written to the audit log.

### Delete a post

`DELETE /posts/:id`: **`manage_posts`**

Example response:

```json
{ "ok": true }
```

## Triage

These endpoints need `dashboard`. They return `404` for a post whose board has triage turned off. To set scores, call [`PATCH /posts/:id`](#update-a-post) with `impact` and `effort`.

### Read triage data

`GET /posts/:id/triage`: **`dashboard`**

Example response:

```json
{
  "impact": 4,
  "effort": 2,
  "score": 26,
  "notes": [
    { "id": 9, "authorName": "Sam", "body": "Asked for by Acme.", "createdAt": 1793556000, "canDelete": true }
  ]
}
```

`score` is `(votes + 1) × impact ÷ effort`, rounded to one decimal place, or `null` when either value is missing.

### Add a note

`POST /posts/:id/notes`: **`dashboard`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed. 1 to 2000 characters |

Example request:

```json
{ "body": "Asked for by Acme." }
```

Returns the note with `201`. Limited to 30 requests per minute.

### Delete a note

`DELETE /posts/:id/notes/:noteId`: **`dashboard`**

A key can delete notes its owner wrote. A key with `manage_posts` can delete anyone's. Returns `403` if the note belongs to someone else, or `404` if it does not exist.

Example response:

```json
{ "ok": true }
```

## Tasks

Tasks are staff only and need `dashboard`. Dates are `YYYY-MM-DD` strings, or an empty string to clear one.

### List tasks

`GET /tasks`: **`dashboard`**

| Query parameter | Allowed values | Default |
| --- | --- | --- |
| `person` | `me`, `none`, or a staff user ID. A person matches tasks they manage or belong to. `none` matches tasks with no manager and no members | Everyone |
| `status` | `todo`, `in_progress`, `blocked`, `done`, `cancelled`, or `open` (to do, in progress and blocked) | All |

Returns up to 200 tasks, finished ones last, then ordered by due date and priority.

Example task object:

```json
{
  "id": 14,
  "title": "Write the migration guide",
  "description": "",
  "status": "in_progress",
  "priority": "high",
  "health": "on_track",
  "blockedReason": "",
  "openBlockers": 0,
  "dueDate": "2026-11-20",
  "overdue": false,
  "manager": { "id": 4, "name": "Riley", "avatarUrl": null },
  "members": [{ "id": 2, "name": "Sam", "avatarUrl": null }],
  "creatorName": "Alex",
  "createdAt": 1793000000,
  "updatedAt": 1793556000,
  "completedAt": null
}
```

`openBlockers` counts the tasks this one is waiting on that are not done or cancelled.

### List assignable staff

`GET /tasks/staff`: **`dashboard`**

Lists the staff who can be a task manager or member.

### Get a task

`GET /tasks/:id`: **`dashboard`**

Returns the task object plus:

- `canDelete`
- `blockedBy` and `blocking`: tasks with `id`, `title`, `status` and `members`
- `posts`: linked requests
- `activity`: an array of `comment`, `status`, `member` and `blocker` entries

### Create a task

`POST /tasks`: **`dashboard`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `title` | string | Yes | 1 to 140 characters |
| `description` | string | No | Task description |
| `status` | string | No | A task status such as `todo`, `in_progress`, `blocked`, `done` or `cancelled` |
| `priority` | string | No | `none`, `low`, `medium`, `high` or `urgent` |
| `managerId` | integer or `null` | No | A staff member, or `null` |
| `memberIds` | integer array | No | Up to 50 staff user IDs. Only read on create |
| `health` | string | No | `on_track`, `at_risk`, `delayed`, or an empty string to clear |
| `dueDate` | string | No | `YYYY-MM-DD`, or an empty string to clear |
| `blockedReason` | string | No | Up to 500 characters. Only kept while the status is `blocked` |

Example request:

```json
{
  "title": "Write the migration guide",
  "description": "",
  "status": "todo",
  "priority": "high",
  "managerId": 4,
  "memberIds": [2, 3],
  "health": "on_track",
  "dueDate": "2026-11-20",
  "blockedReason": "Waiting on legal sign-off"
}
```

Status rules, shared with [Update a task](#update-a-task) and [Comment on a task](#comment-on-a-task):

- Moving to `done` records `completedAt`.
- Finishing or cancelling a task clears its health.
- Moving a task out of `blocked` clears its reason and its blockers.
- Finishing a task notifies the manager and members of blocked tasks that were waiting on it.

Adding someone as a member, or making them the manager, notifies them. Limited to 60 creates per minute.

### Update a task

`PATCH /tasks/:id`: **`dashboard`**

Takes the same fields as [Create a task](#create-a-task), all optional, except `memberIds`, which is ignored. Change members with the [member endpoints](#add-or-remove-a-member). Limited to 120 changes per minute.

### Delete a task

`DELETE /tasks/:id`: **`dashboard`**

Only the task's creator, or a key with `manage_tasks`, can delete a task.

### Add or remove a member

`PUT /tasks/:id/members/:userId` and `DELETE /tasks/:id/members/:userId`: **`dashboard`**

Adding is idempotent, notifies the new member, and records an entry in the activity timeline. Removing records one too. `userId` must be a staff member, otherwise `400`. Returns `404` when the task does not exist.

Example response:

```json
{ "ok": true }
```

### Add or remove a blocker

`PUT /tasks/:id/blockers/:blockerId` and `DELETE /tasks/:id/blockers/:blockerId`: **`dashboard`**

Marks the task as waiting on another task. A task in `todo` or `in_progress` moves to `blocked` automatically. A task cannot block itself. A link that would make tasks wait on each other, directly or through a chain, returns `400`. Adding the same blocker twice is harmless. Returns `404` when either task does not exist.

Example response:

```json
{ "ok": true }
```

### Link or unlink a request

`PUT /tasks/:id/posts/:postId` and `DELETE /tasks/:id/posts/:postId`: **`dashboard`**

Links or unlinks a feedback post. A task can link to any number of posts. Returns `404` if the task or post does not exist.

Example response:

```json
{ "ok": true }
```

### Comment on a task

`POST /tasks/:id/activity`: **`dashboard`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed. 1 to 2000 characters |
| `status` | string | No | Applied with the comment, using the same rules as [Update a task](#update-a-task) |
| `health` | string | No | Applied with the comment, using the same rules as [Update a task](#update-a-task) |

Example request:

```json
{ "body": "Draft is ready for review.", "status": "in_progress", "health": "on_track" }
```

A status change is recorded in the timeline, leaving `blocked` clears the blockers, and finishing a task notifies the people waiting on it. Without `status` or `health`, the comment changes nothing else. The manager, members and creator are notified. Returns the entry with `201`. Limited to 60 requests per minute.

### Delete a task comment

`DELETE /tasks/:id/activity/:activityId`: **`dashboard`**

Removes a comment the key owner wrote, or any comment with `manage_tasks`.

## Tags

Tag colors are `pink`, `rose`, `coral`, `amber`, `lime`, `green`, `teal`, `sky`, `blue`, `violet` and `stone`.

### List tags

`GET /tags`: **API key**

Returns an array of `{ "id", "name", "color" }` objects.

### Create a tag

`POST /tags`: **`manage_posts` or `manage_settings`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 24 characters |
| `color` | string | Yes | One of the tag colors above |

Example request:

```json
{ "name": "Needs review", "color": "amber" }
```

Duplicate names return `409`. Returns the tag with `201`.

### Update a tag

`PATCH /tags/:id`: **`manage_posts` or `manage_settings`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | No | Trimmed. 1 to 24 characters |
| `color` | string | No | One of the tag colors above |

Returns the updated tag, or `404`.

### Delete a tag

`DELETE /tags/:id`: **`manage_posts` or `manage_settings`**

If tags are required for feedback, you cannot delete the last tag until that setting is turned off.

Example response:

```json
{ "ok": true }
```

## Workspace settings

### Read workspace settings

`GET /settings`: **`dashboard`**

Returns a settings snapshot with these fields:

- **Workspace behavior:** `allowGuestFeedback`, `changelogEnabled`, `changelogComments`, `changelogReactions`, `changelogRssUrl`, `assignmentMode`, `oauthOnly`, `customerTags` and `customerTagsRequired`.
- **Branding:** `accent`, `logoUrl`, `logoDarkUrl`, `siteName`, `siteDescription`, `faviconUrl` and `shareImageUrl`.
- **Email:** `resend` (`configured`, `enabled`, `from`, `keyHash`, `fromEnv`) and `smtp` (`configured`, `enabled`, `host`, `port`, `user`, `from`, `secure`, `passConfigured`, `fromEnv`).
- **Chat notifications:** `slack`, `discord` and `teams`, each with `configured`, `enabled` and `keyHash`.
- **Engagement:** `notifyVoters`, `voteLimit` and `digest` (`enabled`, `day`, `hour`, `ready`).
- **Triage:** `triage` with `enabled` and a `boards` array of `{ "slug", "name", "enabled" }`.
- **Integrations:** `inbound` (`enabled`, `configured`, `keyHash`, `url`, `resendReady`) and `ai` (`enabled`, `configured`, `baseUrl`, `model`, `keyHash`).
- **Staff:** `staff` and `invites` arrays. These hold staff email addresses and invite URLs, so they are only filled in for keys that also have `manage_staff`. Otherwise they are empty.

Secret values are never returned. `keyHash` is a short fingerprint, not a credential.

### Update general settings

`PATCH /settings`: **`manage_settings`**

All fields are optional. Send only the values you want to change.

| Field | Type | Allowed values and constraints |
| --- | --- | --- |
| `allowGuestFeedback` | boolean | Turn guest feedback on or off |
| `changelogEnabled` | boolean | Turn the changelog on or off |
| `changelogComments` | boolean | Turn changelog comments on or off |
| `changelogReactions` | boolean | Turn changelog reactions on or off |
| `assignmentMode` | string | `off`, `manual`, `auto` |
| `resendEnabled` | boolean | Needs a configured Resend key and from address |
| `resendFrom` | string | Up to 200 characters |
| `resendApiKey` | string | Up to 200 characters. Never returned |
| `smtpHost` | string | Up to 200 characters. Must be set together with `smtpFrom` |
| `smtpEnabled` | boolean | Needs an SMTP host and from address |
| `smtpPort` | integer | 1 to 65535 |
| `smtpUser` | string | Up to 200 characters |
| `smtpPass` | string | Up to 200 characters. Never returned |
| `smtpFrom` | string | Up to 200 characters. Must be set together with `smtpHost` |
| `smtpSecure` | boolean | Use a secure SMTP connection |
| `discordEnabled` | boolean | Needs a configured Discord webhook |
| `discordWebhookUrl` | string | Up to 200 characters. Must be a valid Discord webhook URL |
| `teamsEnabled` | boolean | Needs a configured Teams webhook |
| `teamsWebhookUrl` | string | Up to 2000 characters. Must be a valid Teams webhook URL |
| `slackEnabled` | boolean | Needs a configured Slack webhook |
| `slackWebhookUrl` | string | Up to 2000 characters. Must be a valid Slack webhook URL |
| `notifyVoters` | boolean | Tell voters when a post they backed ships |
| `voteLimit` | integer | 0 to 100. `0` means unlimited |
| `triageEnabled` | boolean | Main switch for triage tools |
| `triageBoards` | string array | Slugs of boards that use triage tools |
| `digestEnabled` | boolean | Needs outgoing email and `PUBLIC_URL` |
| `digestDay` | integer | 1 (Monday) to 7 (Sunday) |
| `digestHour` | integer | 0 to 23, in UTC |
| `inboundEnabled` | boolean | Turns on email in. Needs a Resend API key and a saved signing secret |
| `inboundSecret` | string | Up to 200 characters. The Resend webhook signing secret. Never returned |
| `aiEnabled` | boolean | Needs `aiBaseUrl` and `aiModel` |
| `aiBaseUrl` | string | Up to 300 characters. An `http` or `https` URL |
| `aiModel` | string | Up to 100 characters |
| `aiApiKey` | string | Up to 300 characters. Never returned |
| `oauthOnly` | boolean | Needs at least one enabled sign-in provider |
| `customerTags` | boolean | Turn on tags for customer feedback |
| `customerTagsRequired` | boolean | Require at least one tag |

Invalid combinations return `400` with an explanation. Returns the updated settings snapshot.

### Update branding

`PATCH /settings/branding`: **`manage_branding`**

All fields are optional.

| Field | Type | Allowed values and constraints |
| --- | --- | --- |
| `accent` | string | `pink`, `rose`, `coral`, `amber`, `green`, `teal`, `blue`, `violet`, or a six-digit `#RRGGBB` color |
| `logoUrl`, `logoDarkUrl`, `faviconUrl`, `shareImageUrl` | string | Up to 200 characters. An empty string clears the value. Otherwise use a UserCue upload path matching `/api/uploads/<filename>` |
| `siteName` | string | Up to 60 characters |
| `siteDescription` | string | Up to 200 characters |

Returns the updated settings snapshot.

## API keys

Any staff member with `dashboard` access can manage API keys. Non-Owners can list, edit and revoke only their own keys. Owners can list every key in the workspace and revoke any of them, but can edit permissions only on keys they own. Only key creation returns the full token.

### List keys

`GET /settings/api-keys`: **Staff (`dashboard`)**

Returns an array of keys. Each has `id`, `ownerId`, `canRevoke`, `name`, `prefix`, `permissions`, `createdAt`, `lastModifiedAt`, `lastUsedAt` and `createdBy` (`name`, `avatarUrl`).

Non-Owners get their own keys. Owners get every key in the workspace. `canRevoke` says whether the caller can revoke the key. `lastUsedAt` is `null` until the key is first used. Full key values are never returned.

### Create a key

`POST /settings/api-keys`: **Staff (`dashboard`)**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 60 characters |
| `permissions` | string array | No | Defaults to `[]`. Each entry must be a [permission ID](#permissions) the key owner holds. Duplicates are removed |

Example request:

```json
{ "name": "Website integration", "permissions": ["manage_posts"] }
```

Returns the key metadata plus `key`, with `201`. This is the only time the token is returned, so save it before you leave the response.

### Change key permissions

`PATCH /settings/api-keys/:id`: **Staff key owner**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `permissions` | string array | Yes | Each value must be a valid permission the owner holds |

Example request:

```json
{ "permissions": ["manage_posts", "manage_boards"] }
```

Changes the key's effective access immediately and updates `lastModifiedAt`. Returns the updated key metadata, never the token.

### Revoke a key

`DELETE /settings/api-keys/:id`: **Staff key owner or workspace Owner**

Requests made with the key afterwards are rejected.

Example response:

```json
{ "ok": true }
```

## Users, roles, and staff

These endpoints are meant for trusted workspace automation. They can change account access, roles and staff membership.

### List users

`GET /settings/users`: **`manage_users`**

Returns `{ "users": [...] }`. Each user has `id`, `email`, `name`, `avatarUrl`, `createdAt`, `suspended`, `roleId`, `roleName` and `staff`.

### Update a user

`PATCH /settings/users/:id`: **`manage_users`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `suspended` | boolean | No | Suspend or restore the account |
| `roleId` | integer | No | Needs `manage_roles` as well. The role may contain only permissions in the caller's effective scope |

Only an Owner whose effective scope includes every permission can assign the Owner role. You cannot change your own account here. The last owner cannot be suspended or given another role.

### Delete a user

`DELETE /settings/users/:id`: **`manage_users`**

You cannot delete yourself or the last owner.

Example response:

```json
{ "ok": true }
```

### List roles

`GET /settings/roles`: **`manage_roles` or `manage_users`**

Returns `{ "roles": [...], "catalog": [...] }`. A role has `id`, `name`, `locked`, `permissions`, `iconUrl` and `userCount`. Catalog entries have `id`, `label` and `description`.

### Create a role

`POST /settings/roles`: **`manage_roles`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 40 characters |
| `permissions` | string array | No | [Permission IDs](#permissions). Defaults to empty. Only permissions in the caller's effective scope |
| `iconUrl` | string | No | Up to 500 characters |

Duplicate role names return `409`. Returns the updated roles payload with `201`.

### Reorder roles

`PATCH /settings/roles/order`: **`manage_roles`**

Include every role ID exactly once. The array must hold 1 to 100 IDs.

Example request:

```json
{ "ids": [1, 2] }
```

### Update a role

`PATCH /settings/roles/:id`: **`manage_roles`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | No | Trimmed. 1 to 40 characters |
| `permissions` | string array | No | [Permission IDs](#permissions). Only permissions in the caller's effective scope |
| `iconUrl` | string | No | Up to 500 characters |

You cannot change the permissions of a locked role. Returns the updated roles payload.

### Delete a role

`DELETE /settings/roles/:id`: **`manage_roles`**

Locked roles and roles assigned to users cannot be deleted. Returns the updated roles payload.

### Invite staff

`POST /settings/invites`: **`manage_staff`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `email` | string | Yes | A valid email address. Converted to lowercase |

Example request:

```json
{ "email": "person@example.com" }
```

A new invite returns `id`, `email`, `url`, `expiresAt` and `emailSent`. If the email already belongs to a non-staff account, that account is promoted and the response is `{ "promoted": true, "email", "name" }`. Addresses that already belong to staff return `409`.

> **Note:** Treat invite `url` values as credentials. Anyone with an unused invite URL can complete that invite.

### Revoke an invite

`DELETE /settings/invites/:id`: **`manage_staff`**

Revokes a pending invite and returns an updated settings snapshot.

### Remove staff access

`DELETE /settings/staff/:id`: **`manage_staff`**

Removes dashboard access by moving the person to the Member role. You cannot remove yourself, the last owner or the last dashboard user. Returns an updated settings snapshot.

## Sign-in providers

Provider IDs are `github`, `discord`, `google`, `roblox` and `azure`. Unknown provider IDs return `400`. These endpoints configure sign-in. They do not start an OAuth flow.

### List providers

`GET /auth/providers`: **`manage_settings`**

Returns an array of providers with `id`, `label`, `console`, `redirectField`, `hint`, `redirectUrl`, `configured`, `enabled`, `allowSignup`, `clientId` and `secretHash`. Secret values are never returned. `secretHash` is a short fingerprint.

### Configure a provider

`PUT /auth/providers/:provider`: **`manage_settings`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `clientId` | string | Yes | 1 to 200 characters |
| `secret` | string | On first setup | Up to 400 characters. Leave it out to keep the saved secret |
| `enabled` | boolean | No | Defaults to `false` |
| `allowSignup` | boolean | No | Defaults to `false` |

Example response:

```json
{ "ok": true, "secretHash": "..." }
```

### Remove a provider

`DELETE /auth/providers/:provider`: **`manage_settings`**

Example response:

```json
{ "ok": true }
```

## Changelog

Changelog visibility and interactions follow the workspace's `changelogEnabled`, `changelogComments` and `changelogReactions` settings.

### List entries

`GET /changelog`: **API key**

When the changelog is on, returns `enabled`, `commentsEnabled`, `reactionsEnabled`, `rssUrl` and an `entries` array. `rssUrl` is only filled in for a staff key. If the changelog is off, a non-staff key gets an empty `entries` array and the feature flags set to off.

Each entry has:

| Field | Meaning |
| --- | --- |
| `id`, `title` | Entry ID and title |
| `body` | Sanitized HTML |
| `markdown` | The source text when the entry was written in markdown, otherwise an empty string |
| `authorName`, `authorAvatar`, `authorRole` | The author |
| `commentCount` | Number of comments |
| `reactions` | Each has `id`, `count`, `mine`, and up to 12 `{ "name", "avatarUrl" }` people |
| `contributors` | `{ "id", "name", "avatarUrl" }` objects |
| `linkedPost` | `null` or `{ "id", "title" }` |
| `imageUrl` | Image path |
| `publicationStatus`, `publishedAt` | Publication state and time |
| `createdAt`, `updatedAt` | Unix timestamps in seconds |

### RSS feed

`GET /changelog/rss`: **API key**

Returns RSS 2.0 XML when the changelog is on. Otherwise returns `404`.

### List contributors

`GET /changelog/people`: **`dashboard`**

Returns `{ "people": [...] }`. Each person has `id`, `name` and `avatarUrl`. Suspended accounts are left out.

### Create an entry

`POST /changelog`: **`dashboard`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `title` | string | Yes | Trimmed. 1 to 140 characters |
| `body` | string | No | Up to 8000 characters of HTML. Defaults to empty |
| `markdown` | string | No | Up to 8000 characters. Rendered with the changelog markdown dialect. Used instead of `body` |
| `publicationStatus` | string | No | `draft`, `scheduled` or `published`. Defaults to `published` |
| `publishAt` | integer | When `scheduled` | Unix timestamp in seconds, in the future. Only valid with `scheduled` |
| `postId` | positive integer or `null` | No | Links an existing feedback post |
| `imageUrl` | string | No | Up to 200 characters. Empty, or a UserCue upload path |
| `contributorIds` | integer array | No | Positive user IDs. Up to 20. Defaults to empty |

Example request:

```json
{
  "title": "v1.4.0",
  "markdown": "## New\n- Dark mode for the embed widget\n\n## Fixed\n- Search ignored accents",
  "postId": 42,
  "publicationStatus": "scheduled",
  "publishAt": 1793559600
}
```

The key owner is recorded as the author. Returns the created entry with `201`. Limited to 20 requests per minute.

Entries created through the API are published straight away unless you set `publicationStatus`. Publishing sends the [`changelog.published`](#events) webhook and, when `postId` is set, tells the post's voters. Drafts are visible only to staff.

### Get an entry

`GET /changelog/:id`: **API key**

Returns the [entry fields](#list-entries) plus `enabled`, `commentsEnabled`, `reactionsEnabled`, `rssUrl` and `comments`. `comments` is empty when comments are off. Otherwise each comment has `id`, `authorName`, `authorAvatar`, `authorRole`, `body`, `isTeam`, `createdAt` and `canDelete`.

### Update an entry

`PATCH /changelog/:id`: **`dashboard`**

Send any of these fields. An empty patch is rejected.

| Field | Type | Constraints |
| --- | --- | --- |
| `title` | string | Trimmed. 1 to 140 characters |
| `body` | string | Up to 8000 characters. Sending `body` clears the stored markdown |
| `markdown` | string | Up to 8000 characters |
| `publicationStatus` | string | As for create |
| `publishAt` | integer | As for create. An entry that is already published keeps its date |
| `postId` | positive integer or `null` | Linked feedback post |
| `imageUrl` | string | Up to 200 characters. Empty, or an upload path |
| `contributorIds` | integer array | Up to 20 positive user IDs |

Returns the updated entry.

### Delete an entry

`DELETE /changelog/:id`: **`dashboard`**

Example response:

```json
{ "ok": true }
```

### Comment on an entry

`POST /changelog/:id/comments`: **Key owner**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed. 1 to 2000 characters |

Example request:

```json
{ "body": "..." }
```

Changelog comments must be turned on. Returns the comment with `201`. Limited to 20 requests per minute.

### Delete a changelog comment

`DELETE /changelog/:id/comments/:commentId`: **Key owner**

Deletes your own comment. A key with `dashboard` can delete any comment.

Example response:

```json
{ "ok": true }
```

### React to an entry

`POST /changelog/:id/reactions`: **Key owner**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `reaction` | string | Yes | `up`, `party`, `heart` or `rocket` |

Example request:

```json
{ "reaction": "heart" }
```

Toggles that reaction for the key owner and returns `{ "reactions": [...] }`. Reactions must be turned on in workspace settings. Limited to 60 requests per minute.

## Integrations

All integration endpoints need `manage_settings`.

### List webhooks

`GET /integrations/webhooks`: **`manage_settings`**

Example response:

```json
[
  {
    "id": 1,
    "name": "Ticketing",
    "urlPreview": "https://hooks.example.com/…",
    "events": ["post.created", "post.status_changed"],
    "enabled": true,
    "lastStatus": 200,
    "lastError": null,
    "lastDeliveryAt": 1793556000,
    "createdAt": 1793550000
  }
]
```

The full URL and the secret are never returned after creation.

### Create a webhook

`POST /integrations/webhooks`: **`manage_settings`**

| Field | Type | Required | Constraints |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed. 1 to 60 characters |
| `url` | string | Yes | `http` or `https` URL with no username or password. Up to 2000 characters |
| `events` | string array | Yes | At least one of `post.created`, `post.status_changed`, `post.merged`, `comment.created`, `changelog.published` |

Returns the webhook with `201`, plus a `secret` that starts with `whsec_`.

> **Note:** This is the only time the secret is returned. If you lose it, delete the webhook and create a new one.

You can have up to 20 webhooks. Creating more returns `400`. For events, payloads and signatures, see [Webhooks](#webhooks).

### Update a webhook

`PATCH /integrations/webhooks/:id`: **`manage_settings`**

Accepts any of `name`, `url`, `events` and `enabled`. Returns the updated webhook. Unknown IDs return `404`.

### Delete a webhook

`DELETE /integrations/webhooks/:id`: **`manage_settings`**

Unknown IDs return `404`.

Example response:

```json
{ "ok": true }
```

### Test a webhook

`POST /integrations/webhooks/:id/test`: **`manage_settings`**

Sends a [`ping`](#events) event and returns what your server answered.

Example response:

```json
{ "ok": true, "status": 200, "message": "" }
```

When the endpoint fails or times out, `ok` is `false` and `message` explains why.

### Import posts

`POST /integrations/import/posts`: **`manage_settings`**

Imports up to 200 rows per request. Send a larger file as several requests. The Import feedback page in Settings calls this endpoint, and you can call it from your own script.

Example request:

```json
{
  "rows": [
    {
      "title": "Dark mode",
      "body": "Please add a dark theme.",
      "status": "Planned",
      "board": "Ideas",
      "authorName": "Alex",
      "authorEmail": "alex@example.com",
      "votes": 14,
      "createdAt": 1790000000,
      "tags": ["UI", "Accessibility"]
    }
  ]
}
```

Example response:

```json
{ "created": 1, "skipped": 0 }
```

Every field in a row is required. Use empty strings, `0`, an empty array, or `null` for `createdAt` when you have no value. Titles are trimmed and must be 1 to 1000 characters. A batch whose rows hold more than 100,000 votes in total returns `400`.

How rows are matched:

| Field | What happens |
| --- | --- |
| `status` | Matched to your workflow by ID or name. An unknown label such as `Under Review` or `Shipped` is mapped to the nearest category |
| `board` | Matched by name, using the same slug rules as [Create a board](#create-a-board). A board that does not exist is created. A blank board uses your first board |
| `tags` | Matched by name, ignoring case. Missing tags are created. A post keeps up to 8 |
| `authorEmail` | If it matches a UserCue account, the post is attributed to that person. Otherwise the post shows `authorName`, or `Imported` |
| `votes` | Added as that many anonymous votes. Up to 100,000 on one post |
| `createdAt` | Kept as the post's date |

Imports are safe to repeat when rows have a `createdAt`: a row is skipped when a post on the same board already has the same title and date. Rows without a date cannot be checked, so importing them twice creates duplicates.

Imports do not send chat messages, emails or webhooks, do not bring across attachments, comments or changelog entries, and leave posts unassigned.

### Finish an import

`POST /integrations/import/done`: **`manage_settings`**

Call this once your whole import is done. Pass the total number of posts created. It writes one `import.posts` entry to the audit log.

Example request:

```json
{ "count": 1 }
```

### Read the audit log

`GET /integrations/audit`: **`manage_settings`**

| Query parameter | Type | Default |
| --- | --- | --- |
| `limit` | Integer from 1 to 100 | `50` |
| `before` | Entry ID. Returns entries older than this one | Newest entries |

Example response:

```json
{
  "entries": [
    {
      "id": 120,
      "action": "webhook.created",
      "summary": "Added webhook “Ticketing”",
      "actorName": "Sam",
      "createdAt": 1793556000
    }
  ],
  "nextBefore": 101
}
```

To read the next page, pass `nextBefore` as `before`. It is `null` on the last page.

## Webhooks

A webhook is an HTTP `POST` that UserCue sends to a URL you control when something happens. Use it to open a ticket, post in a channel, update a CRM or start a deploy. Create webhooks in Settings, then Integrations, then Webhooks, or through the [Integrations](#create-a-webhook) endpoints. Both need `manage_settings`.

Each webhook listens to its own set of events and can be paused without deleting it. Use an `https` URL. `http` works for local testing.

### Events

| Event | Sent when |
| --- | --- |
| `post.created` | Someone posts a suggestion from the board, the API, an embed, or email in |
| `post.status_changed` | Staff change a suggestion's status |
| `post.merged` | A duplicate is merged into another suggestion |
| `comment.created` | Someone comments on a suggestion |
| `changelog.published` | A changelog entry goes public, including when a scheduled entry's time arrives |
| `ping` | You send a test. Always delivered to that webhook, whatever events it listens to |

### Request format

Every delivery has the same envelope:

```json
{
  "id": "0b6f6f0e-8d0a-4a72-9d8b-2a6f6c1d6c33",
  "event": "post.created",
  "createdAt": "2026-11-09T15:04:05.000Z",
  "data": {}
}
```

| Field | Meaning |
| --- | --- |
| `id` | A unique ID for this delivery. A retry of the same delivery has the same ID, so you can use it to ignore repeats |
| `event` | The event name |
| `createdAt` | When UserCue created the event, in ISO 8601 |
| `data` | The event payload, described below |

Headers on every request:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |
| `User-Agent` | `UserCue-Webhooks` |
| `X-UserCue-Event` | The event name, for routing without parsing the body |
| `X-UserCue-Timestamp` | Unix time in seconds when the request was signed |
| `X-UserCue-Signature` | `sha256=` followed by the hex HMAC of the request. See [Verifying signatures](#verifying-signatures) |

### Payloads

`post.created`:

```json
{
  "id": 42,
  "title": "Add keyboard shortcuts",
  "body": "Speed up common actions.",
  "status": "open",
  "board": "ideas",
  "boardName": "Ideas",
  "authorName": "Alex",
  "voteCount": 1,
  "commentCount": 0,
  "createdAt": 1793556000,
  "url": "https://feedback.example.com/post/42"
}
```

`body` is plain text with the HTML removed. `createdAt` is a Unix timestamp in seconds.

`post.status_changed` has the same fields as `post.created`, plus:

```json
{
  "previousStatus": "planned",
  "changedBy": "Sam"
}
```

`status` is the new status. Status values are IDs from your [workflow](#list-statuses), so they can be custom.

`post.merged`:

```json
{
  "sourceId": 41,
  "sourceTitle": "Keyboard shortcuts please",
  "targetId": 42,
  "targetTitle": "Add keyboard shortcuts",
  "url": "https://feedback.example.com/post/42"
}
```

The source post no longer exists. `url` points at the target.

`comment.created`:

```json
{
  "id": 108,
  "postId": 42,
  "postTitle": "Add keyboard shortcuts",
  "authorName": "Sam",
  "isTeam": true,
  "body": "We are starting on this next week.",
  "url": "https://feedback.example.com/post/42#comment-108"
}
```

`isTeam` is `true` when a staff member wrote the comment.

`changelog.published`:

```json
{
  "id": 7,
  "title": "v1.4.0",
  "body": "New Dark mode for the embed widget",
  "postId": 42,
  "publishedAt": 1793559600,
  "url": "https://feedback.example.com/changelog/7"
}
```

`postId` is `null` when the entry is not linked to a suggestion. `url` is `null` if `PUBLIC_URL` is not set on the server.

`ping`:

```json
{ "message": "UserCue webhook test" }
```

### Verifying signatures

Always verify the signature before you trust a request. Otherwise anyone who finds your URL can send you fake events.

The signature is an HMAC-SHA256 of `{timestamp}.{rawBody}`, keyed with your webhook secret. Use the full secret string, including the `whsec_` prefix.

1. Read the raw request body as text. Do not parse and re-serialize the JSON, because that can change the bytes.
2. Reject the request if `X-UserCue-Timestamp` is more than five minutes from now. This stops replays.
3. Compute `HMAC_SHA256(secret, timestamp + "." + rawBody)` as a hex string.
4. Compare it to the value after `sha256=` with a constant-time comparison.

Node.js:

```js
import { createHmac, timingSafeEqual } from "node:crypto";

const TOLERANCE_SECONDS = 300;

export function verifyUserCue(secret, headers, rawBody) {
  const timestamp = headers["x-usercue-timestamp"];
  const signature = headers["x-usercue-signature"] ?? "";
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > TOLERANCE_SECONDS) return false;

  const expected = createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");
  const given = signature.replace(/^sha256=/, "");

  const a = Buffer.from(expected);
  const b = Buffer.from(given);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

Node.js with Express, keeping the raw body for the route:

```js
import express from "express";

const app = express();

app.post("/usercue", express.text({ type: "application/json" }), (req, res) => {
  if (!verifyUserCue(process.env.USERCUE_WEBHOOK_SECRET, req.headers, req.body)) {
    return res.sendStatus(401);
  }
  const event = JSON.parse(req.body);
  console.log(event.event, event.data.title);
  res.sendStatus(200);
});
```

Python:

```python
import hashlib
import hmac
import time

TOLERANCE_SECONDS = 300


def verify_usercue(secret: str, headers: dict, raw_body: bytes) -> bool:
    timestamp = headers.get("X-UserCue-Timestamp", "")
    signature = headers.get("X-UserCue-Signature", "")
    try:
        if abs(time.time() - int(timestamp)) > TOLERANCE_SECONDS:
            return False
    except ValueError:
        return False

    signed = timestamp.encode() + b"." + raw_body
    expected = hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
    given = signature.removeprefix("sha256=")
    return hmac.compare_digest(expected, given)
```

Python with Flask:

```python
import os

from flask import Flask, request

app = Flask(__name__)


@app.post("/usercue")
def usercue():
    if not verify_usercue(os.environ["USERCUE_WEBHOOK_SECRET"], request.headers, request.get_data()):
        return "", 401
    event = request.get_json()
    print(event["event"], event["data"].get("title"))
    return "", 200
```

Go:

```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"io"
	"math"
	"net/http"
	"os"
	"strconv"
	"strings"
	"time"
)

const toleranceSeconds = 300

func verifyUserCue(secret, timestamp, signature string, body []byte) bool {
	sent, err := strconv.ParseInt(timestamp, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-sent)) > toleranceSeconds {
		return false
	}

	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(timestamp + "."))
	mac.Write(body)
	expected := hex.EncodeToString(mac.Sum(nil))

	given := strings.TrimPrefix(signature, "sha256=")
	return hmac.Equal([]byte(expected), []byte(given))
}

func handler(w http.ResponseWriter, r *http.Request) {
	body, _ := io.ReadAll(r.Body)
	ok := verifyUserCue(
		os.Getenv("USERCUE_WEBHOOK_SECRET"),
		r.Header.Get("X-UserCue-Timestamp"),
		r.Header.Get("X-UserCue-Signature"),
		body,
	)
	if !ok {
		w.WriteHeader(http.StatusUnauthorized)
		return
	}
	w.WriteHeader(http.StatusOK)
}
```

### Delivery and retries

- Respond with any `2xx` status within 8 seconds. Do slow work after you respond.
- If your server times out, cannot be reached, or returns a `5xx`, UserCue retries once after about 1.5 seconds. Other failures, such as a `4xx`, are not retried.
- Redirects are not followed. Give UserCue the final URL.
- Deliveries are sent as events happen, with no queue behind them. If your endpoint is down for longer than one retry, that event is not replayed. Use the `id` field to ignore the occasional repeat, and use the API to catch up after downtime.
- Each webhook is delivered on its own. A slow endpoint does not hold up the others.

### Zapier, Make and n8n

Create a "Catch Hook" or webhook trigger in your tool and use its URL as the webhook URL. These tools do not verify HMAC signatures for you, so treat the URL as a secret. Send a test from UserCue so the tool learns the shape of the data, then map the fields from a real `post.created` event.

### Testing locally

Expose a local server with a tunnel such as `cloudflared tunnel --url http://localhost:3000`, then add the tunnel URL as the webhook. Send a test to confirm your verification code before you subscribe to real events.

## Embeds

The embed script puts a UserCue board, roadmap or changelog on your own site. It is served by your workspace at `/api/embed.js` and does not need an API key. Settings, then Integrations, then Embed shows the exact line for your server.

### Feedback button

Add the script before `</body>`. A round button appears in the bottom corner and opens a panel with your feedback board, where visitors can search, vote and post.

```html
<script src="https://feedback.example.com/api/embed.js" defer></script>
```

Set options as `data-` attributes on the script tag:

| Attribute | Default | What it does |
| --- | --- | --- |
| `data-board` | First board | Slug of the board the button opens, for example `ideas` |
| `data-label` | `Feedback` | Text on the button |
| `data-position` | `right` | `left` or `right` |
| `data-color` | UserCue pink | Button color as `#RRGGBB`. An invalid value falls back to the default |
| `data-widget` | On | Set to `off` to hide the button and use inline blocks only |

```html
<script
  src="https://feedback.example.com/api/embed.js"
  data-board="ideas"
  data-label="Suggest a feature"
  data-position="left"
  data-color="#2563eb"
  defer
></script>
```

### Inline blocks

Put a `div` where you want the content. The script finds it and fills it with an iframe that grows to fit. The script loads once per page and handles every block on it.

```html
<div data-usercue-embed="feedback" data-board="ideas"></div>
<div data-usercue-embed="roadmap"></div>
<div data-usercue-embed="changelog"></div>
```

To use only inline blocks, hide the button:

```html
<script src="https://feedback.example.com/api/embed.js" data-widget="off" defer></script>
```

In a single-page app, make sure the script loads after the `div` is in the page. If client code adds a block later, reload the script or use a plain iframe.

### Iframe

The script is optional. Any page can embed a view with an iframe:

```html
<iframe
  src="https://feedback.example.com/embed/roadmap"
  title="Roadmap"
  style="border:0;width:100%;height:640px"
></iframe>
```

The paths are `/embed/feedback`, `/embed/roadmap` and `/embed/changelog`. Add `?board=ideas` to choose a board. The page posts its height to the parent window so you can size the frame yourself:

```json
{ "type": "usercue:height", "height": 720 }
```

### How embeds behave

- The embed is your real board. Votes and posts show up in the workspace like any others.
- Guests are identified by a random visitor ID kept in local storage and sent with each request, because browsers block third-party cookies. One visitor gets one vote per suggestion, and vote limits apply to that ID.
- Your guest setting applies. If guest posting is off, visitors need to sign in to post.
- Links open in a new tab, so the embed never navigates away from your page.
- The `/embed/` pages allow framing from any site. Every other UserCue page refuses to be framed.

## Recipes

These examples use the `usercue` helper from the [Quick start](#quick-start). Replace the host, key and slugs with values from your workspace.

### Create feedback from another system

```bash
curl --request POST \
  --url 'https://feedback.example.com/api/v1/posts' \
  --header 'Authorization: Bearer uc_your_api_key' \
  --header 'Content-Type: application/json' \
  --data '{
    "board": "ideas",
    "title": "Add keyboard shortcuts",
    "body": "<p>Speed up common actions.</p>"
  }'
```

### Check for duplicates first

```js
const params = new URLSearchParams({ q: "keyboard shortcuts" });
const { posts } = await usercue(`/posts/similar?${params}`);

if (posts.length > 0) {
  await usercue(`/posts/${posts[0].id}/vote`, { method: "POST" });
} else {
  await usercue("/posts", {
    method: "POST",
    body: JSON.stringify({ board: "ideas", title: "Add keyboard shortcuts" }),
  });
}
```

### Read every post

`GET /posts` returns at most 100 posts per call. Page with `limit` and `offset` until a page comes back short:

```js
async function* allPosts(filter = {}) {
  const limit = 100;
  for (let offset = 0; ; offset += limit) {
    const params = new URLSearchParams({ ...filter, limit, offset });
    const page = await usercue(`/posts?${params}`);
    yield* page;
    if (page.length < limit) return;
  }
}

for await (const post of allPosts({ category: "planned", sort: "new" })) {
  console.log(post.id, post.title, post.voteCount);
}
```

### Ship a release from CI

Create the entry as markdown and link it to the suggestion you shipped. Publishing it tells the people who voted.

```bash
curl --request POST \
  --url "$USERCUE_URL/api/v1/changelog" \
  --header "Authorization: Bearer $USERCUE_KEY" \
  --header 'Content-Type: application/json' \
  --data "$(jq -n --arg markdown "$(cat RELEASE_NOTES.md)" '{title: "v1.4.0", markdown: $markdown, postId: 42}')"
```

### Move a post when a ticket closes

Pair a webhook from your ticketing tool with a status change:

```js
await usercue(`/posts/${postId}`, {
  method: "PATCH",
  body: JSON.stringify({ status: "complete" }),
});
```

The key needs `manage_posts`. If you use custom statuses, look up their IDs with [`GET /workflow`](#list-statuses).

### Handle errors and limits

Every error has an `error` string. On `429`, wait and retry. On `409` from a vote, read `code`:

```js
const response = await fetch(`${base}/posts/42/vote`, { method: "POST", headers });
if (response.status === 409) {
  const { code } = await response.json();
  if (code === "vote_limit") console.log("Out of votes");
}
```

## Versioning and compatibility

The `/api/v1` prefix marks the current API version. This reference covers the endpoints currently mounted under that prefix. The API uses the same handlers as the UserCue web app, so workspace feature settings, role changes, validation and business rules apply to API requests in the same way as browser requests.
