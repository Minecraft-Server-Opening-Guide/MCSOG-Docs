---
title: REST API v1 guide
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 exposes documentation, downloadable resources, search, statistics, the version timeline, contributors, version compatibility data, feeds, webhooks, job polling and admin endpoints. Every response is JSON.

- Base URL: `https://mcsog.ndpreforged.com`
- OpenAPI: `GET /api/v1/openapi.json`, `GET /api/v1/openapi.yaml`
- Downloads are metadata plus external links only (`policy: "links-only"`); the site never proxies or stores files.

## Authentication

Public read endpoints accept anonymous requests; presenting an API key enforces that key's scopes and raises the rate tier.

1. Sign in and open **Settings → API**.
2. Choose **Create API key**, then set a name, permissions and TTL (`30m`, `1d`, `7d`, `14d`, `30d`, `never`).
3. The plaintext key (`mcsog_ak_<48 hex>`) is shown only once on create/reset. Store it immediately.

The create/edit dialog lists only permissions currently available to your account. Unavailable permissions are not rendered and are also rejected server-side.

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

Without `Authorization`, a public endpoint is treated as anonymous. An invalid, expired, disabled or malformed key always returns `401`; it never falls back to anonymous. `/api/v1/admin/*` additionally accepts an administrator site-session cookie that passes the existing edit-permission check; no other endpoint authenticates by cookie.

| Scope | Grants |
| --- | --- |
| `docs:read` | Documentation list/detail and OpenAPI |
| `downloads:read` | Resource catalogue, detail, files and download links |
| `search:read` | Unified search |
| `stats:read` | Public statistics |
| `timeline:read` | Minecraft version timeline |
| `contributors:read` | Contributors |
| `meta:read` | Core versions and compatibility matrix |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | Manage your own webhook subscriptions |
| `jobs:read` | Poll long-running jobs |
| `admin:docs:read` | Read docs and previews |
| `admin:docs:write` | Create, edit, reorder and delete docs |
| `admin:state` | Read editor state |
| `admin:i18n` | Read interface strings |
| `admin:config` | Manage site content config (nav / footer / ads / blocks / text) |
| `admin:images` | Upload and manage images |
| `admin:covers` | Manage covers |
| `admin:timeline` | Manage release timeline |
| `admin:themes` | Manage themes |
| `admin:plugins` | Manage plugins |
| `admin:crawler` | Manage crawler tasks |
| `admin:jobs` | View admin jobs |
| `admin:notify` | Send in-site notifications |

## Envelope and errors

Success: `{ "status": "success", "data": { } }`

Error: `{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | Meaning |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | Bad parameter or JSON |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Bad webhook input |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | Missing or unusable key |
| 403 | `insufficient_scope` / `permission_denied` | Key lacks any required scope, or permission denied |
| 404 | `not_found` | Resource does not exist |
| 405 | `method_not_allowed` | Method not allowed |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | Subscription limit or admin write conflict |
| 429 | `rate_limited` | Rate limit exceeded |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | Server or upstream failure |

List responses carry `items`, `total` and `nextOffset` in `data`; `nextOffset: null` means there is no next page. Missing resources return `404`; missing scope returns `403`.

## Pagination, rate limits and caching

- `limit` and `offset` (from 0). `docs` and `downloads` accept 1–100, default 20; `search` accepts 1–50, default 20.
- Every v1 response has `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` (Unix seconds). Limits use a fixed 60-second window: per client IP for anonymous requests and per key ID for Bearer requests.

| Tier | Requests/min | Applies to |
| --- | --- | --- |
| `anonymous` | 30 | Requests without a key |
| `read` | 120 | Keys with read scopes only |
| `manage` | 120 | Keys with `webhooks:manage` |
| `jobs` | 120 | Keys with `jobs:read` |
| `admin_read` | 300 | GET with an `admin:*` key, admin session GET |
| `admin_write` | 120 | Non-GET with `admin:*`, admin session non-GET |

Exceeding a limit returns `429` with `code: "rate_limited"` and a `Retry-After` header in seconds. Public read endpoints send `Cache-Control: public, max-age=…` and `ETag` (docs/downloads/search 300s, stats 60s, timeline 3600s, contributors 600s, meta 600s, feeds 300s, OpenAPI 3600s). Send `If-None-Match: "<etag>"` to receive `304`. Errors and writes are `Cache-Control: no-store`.

## Endpoint overview

| Method and path | Scope | Purpose |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read` (anonymous allowed) | List/search documents |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read` (anonymous allowed) | Document detail |
| `GET /api/v1/downloads` | `downloads:read` (anonymous allowed) | Resource catalogue with download links |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read` (anonymous allowed) | Resource detail with files and links |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read` (anonymous allowed) | Files, hashes and mirrors |
| `GET /api/v1/search` | `search:read` (anonymous allowed) | Unified docs + resources search |
| `GET /api/v1/stats` | `stats:read` (anonymous allowed) | Public statistics |
| `GET /api/v1/timeline` | `timeline:read` (anonymous allowed) | Java/Bedrock version timeline |
| `GET /api/v1/contributors` | `contributors:read` (anonymous allowed) | Contributors |
| `GET /api/v1/meta/versions` | `meta:read` (anonymous allowed) | Latest core versions and compatibility matrix |
| `GET /api/v1/feeds/json` | `feeds:read` (anonymous allowed) | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read` (anonymous allowed) | OpenAPI specification |
| `GET /api/v1/webhooks` | `webhooks:manage` | List the key owner's webhooks |
| `POST /api/v1/webhooks` | `webhooks:manage` | Create a webhook |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | Read an owned webhook |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | Delete an owned webhook |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | Long-running job status |
| `POST /api/v1/notify` | `admin:notify` | Send in-site notifications |
| `ANY /api/v1/admin/*` | `admin:*` | Admin gateway |
| `/api/v1/api-keys*` | Site session cookie | Manage your own API keys |

## Documentation

### GET /api/v1/docs

Query: `type` (`tutorials` default, `help`, `news`), `lang` (e.g. `zh`, `en`, `ja-JP`, `zh-TW`, `ru-RU`, `ar`, `vi`), `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=en&limit=2"
```

`data`: `type`, `lang`, `q`, `fallback`, `total`, `nextOffset`, `items[]` with `slug`, `title`, `cat`, `level`, `order`, `minutes`, `tags`, `mc`, `updated`, `lang`, `fallback`.

### GET /api/v1/docs/{type}/{slug}

Path: `type`, `slug`; query: `lang`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=en"
```

`data`: `type`, `slug`, `requestedLang`, `lang`, `fallback`, `title`, `meta`, `markdown`, `html`, `toc`. Unknown documents return `404 not_found`.

## Downloads

Download data comes from the crawler-maintained catalogue, file store and live upstream fallback — the same sources the website's download page uses. Returned links point directly to the official origin or mirrors.

- `part`: `modrinth`, `mcdr`, `bedrock`, `beaddons`, `cores`, `tools`.
- Resource item fields: `id`, `slug`, `name`, `summary`, `icon`, `part`, `kind`, `edition`, `latestVersion`, `latestPublished`, `versions`, `loaders`, `platforms`, `tags`, `size`, `fileCount`, `downloads`, `updated`, `links`, `policy`.
- `links`: `page`, `source`, `repository`, `wiki`, `homepage`, `catalogue`, `downloads[]`.
- DownloadLink: `version`, `filename`, `url`, `size`, `sha1`, `sha256`, `published`, `official`, `loaders`, `game_versions`, `mirrors[]{name,url,official}`.
- DownloadFile: `version`, `filename`, `size`, `sha256`, `sha1`, `sha512`, `published`, `official`, `url`, `page`, `loaders`, `game_versions`, `platforms`, `mirrors[]`.
- `latestVersion` is the version of the most recently published resolved file. `versions`, `loaders`, `platforms`, `size` and `fileCount` are computed from the resolved files merged with catalogue compatibility data. Catalogue items include their 10 most recent links in `links.downloads`; detail and files carry the complete file list.

### GET /api/v1/downloads

Query: `part`, `kind` (`plugins`/`mods`/`datapacks`), `loader`, `platform`, `version`, `edition` (`java`/`bedrock`), `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`: `policy: "links-only"`, `part`, `filters`, `total`, `nextOffset`, `items[]`. Every item has `links.downloads` with direct URLs and mirrors.

### GET /api/v1/downloads/{part}/{slug}

Path: `part`, `slug` (resource slug or id); query: `lang` (`zh` default, `en`).

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=en"
```

`data`: `{policy, part, item}`. Besides the catalogue fields, `item` has `description`, `documentation`, `license`, `filesSource`, `files[]` (full DownloadFile list) and `links` with the complete `downloads[]`. If the lookup resolves in another part, `data.part` names that part.

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`: `policy`, `part`, `id`, `slug`, `source` (`store`/`cache`/`live`/`release`/`row`), `total`, `latestVersion`, `files[]`, `links`. Each file carries `url`, `official`, `mirrors[]` and checksums.

## Search and metadata

### GET /api/v1/search

Query: `q` (required, ≤100 chars), `type` (`all` default, `docs`, `tutorials`, `help`, `news`, `resources`), `lang`, `limit` (1–50), `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=en&limit=5"
```

`data`: `q`, `type`, `lang`, `total`, `nextOffset`, `items[]`. Document hits have `source: "docs"`, `type`, `slug`, `title`, `summary`, `lang`, `fallback`, `updated`, `path`, `tags`; resource hits have `source: "resource"`, `part`, `kind`, `slug`, `title`, `summary`, `icon`, `tags`, `latestVersion`, `updated`, `path`.

### GET /api/v1/stats

`data`: `tutorials`, `resources`, `updatedLast7Days`, `catalog`, `synced`, `updated`, `crawl{state,running,updated}`.

### GET /api/v1/timeline

`data`: `source` (`/wiki/versions`), `note`, `java[]`, `bedrock[]`, `total`. Each entry has `version`, `platform`, `released`, `type`, `lts`, `cross`, `eol`, `eolKnown`, `highlights{zh,en}`. The local timeline has no EOL field, so `eol` is `null` and `eolKnown` is `false`.

### GET /api/v1/contributors

`data`: `items`, `total`, `source`. Returns `502 upstream_failed` if the upstream is unavailable.

### GET /api/v1/meta/versions

`data`: `cores[]`, `matrix{}`, `total`. Each core has `id`, `name`, `edition`, `latestVersion`, `latestPublished`, `versionCount`, `versions[]` (up to 20); `matrix[id]` has `edition`, `latestVersion`, `versions[]`.

### GET /api/v1/feeds/json

Query: `lang`. `data`: `version` (JSON Feed 1.1), `title`, `home_page_url`, `feed_url`, `description`, `language`, `items[]`, `total`. Items have `id`, `url`, `title`, `content_text`, `date_modified`, `tags`, newest first, at most 50.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=en"
```

## OpenAPI

`GET /api/v1/openapi.json` and `GET /api/v1/openapi.yaml` return the full OpenAPI 3.0.3 specification (`data` is the spec object or YAML text). Anonymous access is allowed.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Webhooks

Requires `webhooks:manage`. Subscriptions belong to the account owning the key; missing subscriptions and other users' subscriptions both return `404`.

| Method and path | Body | `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`; item: `id`, `url`, `events`, `description`, `active`, `createdAt`, `updatedAt`, `lastDeliveryAt`, `lastStatus` |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201: `item`, `secret` (shown once), `events`, `signatureHeader`, `signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` must be a resolvable public `http(s)` URL; loopback, private, link-local and unresolvable hosts return `400 url_blocked`.
- `events`: `content.updated`, `doc.created`, `doc.updated`, `doc.deleted`, `resource.created`, `announcement.created`, `*`. Default `["content.updated"]`; up to 50 subscriptions.
- Deliveries carry `X-MCSOG-Signature: sha256=<hex>`, where the value is `HMAC-SHA256(secret, rawBody)`.

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## Jobs and notifications

### GET /api/v1/jobs/{id}

Requires any of `jobs:read` / `admin:jobs`. `id` looks like `job_<16 hex>`; unknown ids return `404 not_found`.

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`: `id`, `type`, `status` (`queued`/`running`/`completed`/`failed`), `createdAt`, `updatedAt`, `finishedAt`, `meta`, `result`, `error`, `pollAfterMs` (`null` in terminal states, otherwise `1000`).

### POST /api/v1/notify

Requires an `admin:notify` Bearer key or an administrator site session. Body: `to` (required string or array of uids / BuildDreamsAuth usernames, max 100), `title` (required, ≤120 chars), `body` (required, ≤5000 chars), `from` (optional, ≤64 chars, default `MCSOG 系统`).

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"Maintenance","body":"Maintenance starts at 23:00 UTC.","from":"MCSOG"}'
```

`data`: `accepted`, `recipients[]{uid,target,inbox,email,push}`, `missed[]`. Every resolved recipient gets the in-site message; email and browser push follow each recipient's own notification preferences. Invalid input returns `400 invalid_request`.

## Admin gateway

`/api/v1/admin/*` is the JSON gateway over the editor backend: `GET` requires the read scope of the area (e.g. `admin:docs:read`) and writes require the write scope of the area (e.g. `admin:docs:write`); an administrator site-session cookie passing the edit-permission check is also accepted. Writes accept an optional `Idempotency-Key` (replays the same response for 24 hours; reuse with a different payload returns `409 idempotency_key_reused`) and responses include `X-Request-Id`.

Route groups: `state`, `i18n`, `text`, `docs` (`source`, `preview`, create/update/delete, `flag`, `order`, `conflicts`), `themes`, `plugins`, `nav`, `footer`, `image`, `cover`, `blocks`, `ads`, `timeline`, `crawler` (`status`, `run`, `translate`, `stream`), plus `POST /api/v1/notify`. See `/api/v1/openapi.json` for every request body and response field.

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"en"}'
```

## API key management (site session)

These endpoints accept only a signed-in site cookie session and only touch keys owned by that account. A key owned by someone else and a nonexistent key both return `404`.

| Method and path | Body | Description |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`, `data.isAdmin`, `data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | Create; `data` is `{item, key}`, plaintext returned once |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | Change name and/or permissions |
| `POST /api/v1/api-keys/{id}/reset` | — | Rotate plaintext and clear disabled/expired; old plaintext stops working immediately |
| `POST /api/v1/api-keys/{id}/toggle` | — | Enable ↔ disable; expired key returns `409` |
| `DELETE /api/v1/api-keys/{id}` | — | Delete |

`status` is `active`, `disabled` or `expired`. `permissions` may contain only scopes returned by the same caller's `GET /api/v1/api-keys` `data.permissions`; other scopes are rejected (`403`). Permission changes take effect immediately.
