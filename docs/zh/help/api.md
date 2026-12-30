---
title: REST API v1 使用文档
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 提供文档、资源下载、搜索、统计、时间线、贡献者、版本兼容信息、Feeds、Webhook、任务查询与管理接口，所有响应均为 JSON。

- Base URL：`https://mcsog.ndpreforged.com`
- OpenAPI：`GET /api/v1/openapi.json`、`GET /api/v1/openapi.yaml`（也可直接访问 `/api/openapi.yaml`）
- 资源下载只提供元数据与外部下载链接（`policy: "links-only"`），站点不代理或存储文件。

## 鉴权

公开只读接口支持匿名调用；携带 API Key 时，按 Key 的 scope 校验并提供更高限速。

1. 登录站点，打开 **设置 → API**。
2. 点击 **创建 API Key**，填写名称、权限和有效期（`30m`、`1d`、`7d`、`14d`、`30d`、`never`）。
3. 明文 Key 仅在创建或重置时显示一次，形如 `mcsog_ak_<48 位十六进制>`，请立即保存。

> 创建弹窗只列出当前账号可用的权限；不可用的权限不会显示，服务端也会拒绝。

请求头：

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

缺少 `Authorization` 的公开接口按匿名处理；携带无效、过期、禁用或格式错误的 Key 时直接返回 `401`，不回退为匿名。`/api/v1/admin/*` 还接受通过站点编辑权限校验的管理员会话 Cookie；其他接口不使用 Cookie 鉴权。

### Scope

| Scope | 用途 |
| --- | --- |
| `docs:read` | 文档列表、详情、OpenAPI |
| `downloads:read` | 资源目录、详情、文件与下载链接 |
| `search:read` | 统一搜索 |
| `stats:read` | 公开统计 |
| `timeline:read` | Minecraft 版本时间线 |
| `contributors:read` | 贡献者列表 |
| `meta:read` | 核心版本与兼容矩阵 |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | 管理自己的 Webhook 订阅 |
| `jobs:read` | 查询长任务状态 |
| `admin:docs:read` | 读取文档与预览 |
| `admin:docs:write` | 创建、修改、排序与删除文档 |
| `admin:state` | 读取编辑状态 |
| `admin:i18n` | 读取界面文案 |
| `admin:config` | 管理站点内容配置（导航 / 页脚 / 广告 / 区块 / 文本） |
| `admin:images` | 上传管理图片 |
| `admin:covers` | 管理封面 |
| `admin:timeline` | 管理版本时间线 |
| `admin:themes` | 管理主题 |
| `admin:plugins` | 管理插件 |
| `admin:crawler` | 管理爬虫任务 |
| `admin:jobs` | 查看管理任务 |
| `admin:notify` | 发送站内通知 |

## 响应信封与错误

成功：

```json
{ "status": "success", "data": { } }
```

失败：

```json
{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }
```

| HTTP | `code` | 含义 |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | 参数或 JSON 无效 |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Webhook 参数无效 |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | 未提供或无法识别 Key |
| 403 | `insufficient_scope` / `permission_denied` | Key 缺少当前端点要求的任一 scope，或权限不足 |
| 404 | `not_found` | 资源不存在 |
| 405 | `method_not_allowed` | 方法不允许 |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | 订阅达到上限或管理写入冲突 |
| 429 | `rate_limited` | 触发限速 |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | 服务端或上游暂时失败 |

列表接口的 `data` 含 `items`、`total`、`nextOffset`；`nextOffset` 为 `null` 表示无下一页。资源不存在与无权限的详情请求分别返回 `404` 与 `403`。

## 分页、限速与缓存

- 分页参数：`limit`、`offset`（从 0 开始）。`docs`、`downloads` 的 `limit` 为 1–100，默认 20；`search` 为 1–50，默认 20。
- 每个 v1 响应带 `X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-RateLimit-Reset`（Unix 秒）。限速按固定的 60 秒窗口计数：匿名按客户端 IP，Key 按 Key ID。

| 档位 | 次/分钟 | 适用 |
| --- | --- | --- |
| `anonymous` | 30 | 未携带 Key 的匿名请求 |
| `read` | 120 | 仅含读取类 scope 的 Key |
| `manage` | 120 | 含 `webhooks:manage` 的 Key |
| `jobs` | 120 | 含 `jobs:read` 的 Key |
| `admin_read` | 300 | 含 `admin:*` 的 Key 的 GET 请求、管理员会话 GET |
| `admin_write` | 120 | 含 `admin:*` 的 Key 的非 GET 请求、管理员会话非 GET |

超出限制返回 `429`，响应体 `code` 为 `rate_limited`，响应头带 `Retry-After`（秒）。

只读公开接口返回 `Cache-Control: public, max-age=…` 和 `ETag`（docs/downloads/search 300 秒，stats 60，timeline 3600，contributors 600，meta 600，feeds 300，OpenAPI 3600）。发送 `If-None-Match: "<etag>"` 可获得 `304`；错误与写响应为 `Cache-Control: no-store`。

## 端点总览

| 方法与路径 | Scope | 说明 |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read`（可匿名） | 文档列表/搜索 |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read`（可匿名） | 文档详情 |
| `GET /api/v1/downloads` | `downloads:read`（可匿名） | 资源目录（含下载链接） |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read`（可匿名） | 资源详情（含文件与链接） |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read`（可匿名） | 文件、校验值与镜像链接 |
| `GET /api/v1/search` | `search:read`（可匿名） | 文档与资源统一搜索 |
| `GET /api/v1/stats` | `stats:read`（可匿名） | 公开统计 |
| `GET /api/v1/timeline` | `timeline:read`（可匿名） | Java / Bedrock 版本时间线 |
| `GET /api/v1/contributors` | `contributors:read`（可匿名） | 贡献者 |
| `GET /api/v1/meta/versions` | `meta:read`（可匿名） | 核心最新版本与兼容矩阵 |
| `GET /api/v1/feeds/json` | `feeds:read`（可匿名） | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read`（可匿名） | OpenAPI 规范 |
| `GET /api/v1/webhooks` | `webhooks:manage` | 当前账号的 Webhook 列表 |
| `POST /api/v1/webhooks` | `webhooks:manage` | 创建 Webhook |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | 查看自己的 Webhook |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | 删除自己的 Webhook |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | 长任务状态 |
| `POST /api/v1/notify` | `admin:notify` | 发送站内通知 |
| `ANY /api/v1/admin/*` | `admin:*` | 管理网关 |
| `/api/v1/api-keys*` | 站点登录会话 | 管理自己的 API Key |

## 文档

### GET /api/v1/docs

参数：`type`（`tutorials` 默认、`help`、`news`）、`lang`（如 `zh`、`en`、`ja-JP`、`zh-TW`、`ru-RU`、`ar`、`vi`；缺省按请求语言）、`q`（标题/正文过滤）、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=zh&limit=2"
```

`data` 含 `type`、`lang`、`q`、`fallback`、`total`、`nextOffset`、`items[]`。条目字段：`slug`、`title`、`cat`、`level`、`order`、`minutes`、`tags`、`mc`、`updated`、`lang`、`fallback`。

### GET /api/v1/docs/{type}/{slug}

参数：路径 `type`（`tutorials` / `help` / `news`）、`slug`；查询 `lang`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=zh"
```

`data` 含 `type`、`slug`、`requestedLang`、`lang`、`fallback`、`title`、`meta`、`markdown`、`html`、`toc`。文档不存在返回 `404 not_found`；参数非法返回 `400`。

## 资源下载

资源数据来自站点爬虫维护的下载目录、文件库与实时上游，与网页下载页使用同一数据源；下载链接直接指向官方源或镜像。

- `part`：`modrinth`、`mcdr`、`bedrock`、`beaddons`、`cores`、`tools`。
- 资源列表条目字段：`id`、`slug`、`name`、`summary`、`icon`、`part`、`kind`、`edition`、`latestVersion`、`latestPublished`、`versions`、`loaders`、`platforms`、`tags`、`size`、`fileCount`、`downloads`、`updated`、`links`、`policy`。
- `links`：`page`、`source`、`repository`、`wiki`、`homepage`、`catalogue` 与 `downloads[]`。
- 下载项（DownloadLink）：`version`、`filename`、`url`、`size`、`sha1`、`sha256`、`published`、`official`、`loaders`、`game_versions`、`mirrors[]{name,url,official}`。
- 文件项（DownloadFile）：`version`、`filename`、`size`、`sha256`、`sha1`、`sha512`、`published`、`official`、`url`、`page`、`loaders`、`game_versions`、`platforms`、`mirrors[]`。
- `latestVersion` 取最新发布文件的版本；`versions`、`loaders`、`platforms`、`size`、`fileCount` 由实际解析到的文件与目录兼容信息合并计算。目录接口的 `links.downloads` 给出最近 10 个下载链接；详情和 files 接口包含完整文件列表。

### GET /api/v1/downloads

参数：`part`、`kind`（`plugins` / `mods` / `datapacks`）、`loader`、`platform`、`version`、`edition`（`java` / `bedrock`）、`q`、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data` 含 `policy: "links-only"`、`part`、`filters`、`total`、`nextOffset`、`items[]`。每个条目都含 `links.downloads`（直接下载地址与镜像）。

### GET /api/v1/downloads/{part}/{slug}

参数：路径 `part`、`slug`（资源 slug 或 id）；查询 `lang`（`zh` 默认、`en`）。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=zh"
```

`data` 为 `{policy, part, item}`；`item` 除列表条目字段外，还含 `description`、`documentation`、`license`、`filesSource`、`files[]`（完整 DownloadFile 列表）及带完整 `downloads[]` 的 `links`。跨 `part` 查找命中时，`data.part` 为实际所在目录。

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data` 含 `policy`、`part`、`id`、`slug`、`source`（`store` / `cache` / `live` / `release` / `row`）、`total`、`latestVersion`、`files[]`、`links`。`files[]` 每项带 `url`、`official`、`mirrors[]` 与校验值。

## 搜索与元数据

### GET /api/v1/search

参数：`q`（必填，最多 100 字符）、`type`（`all` 默认、`docs`、`tutorials`、`help`、`news`、`resources`）、`lang`、`limit`（1–50）、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=zh&limit=5"
```

`data` 含 `q`、`type`、`lang`、`total`、`nextOffset`、`items[]`。文档结果有 `source: "docs"`、`type`、`slug`、`title`、`summary`、`lang`、`fallback`、`updated`、`path`、`tags`；资源结果有 `source: "resource"`、`part`、`kind`、`slug`、`title`、`summary`、`icon`、`tags`、`latestVersion`、`updated`、`path`。

### GET /api/v1/stats

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/stats"
```

`data`：`tutorials`、`resources`、`updatedLast7Days`、`catalog`、`synced`、`updated`、`crawl{state,running,updated}`。

### GET /api/v1/timeline

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/timeline"
```

`data`：`source`（`/wiki/versions`）、`note`、`java[]`、`bedrock[]`、`total`。每项含 `version`、`platform`、`released`、`type`、`lts`、`cross`、`eol`、`eolKnown`、`highlights{zh,en}`。本地时间线没有 EOL 字段，所以 `eol` 为 `null`、`eolKnown` 为 `false`。

### GET /api/v1/contributors

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/contributors"
```

`data`：`items`、`total`、`source`。上游不可用时返回 `502 upstream_failed`。

### GET /api/v1/meta/versions

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/meta/versions"
```

`data`：`cores[]`、`matrix{}`、`total`。`cores[]` 每项含 `id`、`name`、`edition`、`latestVersion`、`latestPublished`、`versionCount`、`versions[]`（最多 20 个）；`matrix[id]` 含 `edition`、`latestVersion`、`versions[]`。

### GET /api/v1/feeds/json

参数：`lang`。返回 `data`：`version`（JSON Feed 1.1）、`title`、`home_page_url`、`feed_url`、`description`、`language`、`items[]`、`total`。各条目含 `id`、`url`、`title`、`content_text`、`date_modified`、`tags`，按更新时间倒序，最多 50 条。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=zh"
```

## OpenAPI

`GET /api/v1/openapi.json` 与 `GET /api/v1/openapi.yaml` 返回完整 OpenAPI 3.0.3 规范（`data` 为规范对象 / YAML 文本），包含全部参数、请求体与响应 Schema，可匿名访问。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['data']['info'])"
```

## Webhook

需要 `webhooks:manage`。订阅属于当前 Key 的账号；不存在或属于他人的订阅统一返回 `404`。

| 方法与路径 | 请求 | 响应 `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`；条目含 `id`、`url`、`events`、`description`、`active`、`createdAt`、`updatedAt`、`lastDeliveryAt`、`lastStatus` |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201：`item`、`secret`（仅返回一次）、`events`、`signatureHeader`、`signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` 必须是可解析的公网 `http(s)` 地址；回环、内网、链路本地或无法解析的地址返回 `400 url_blocked`。
- `events` 允许：`content.updated`、`doc.created`、`doc.updated`、`doc.deleted`、`resource.created`、`announcement.created`、`*`；缺省为 `["content.updated"]`，最多 50 个订阅。
- 投递请求头 `X-MCSOG-Signature: sha256=<hex>`，值为 `HMAC-SHA256(secret, rawBody)`，请用原始请求体验签。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## 任务与通知

### GET /api/v1/jobs/{id}

需要 `jobs:read` / `admin:jobs` 任一。`id` 形如 `job_<16 位十六进制>`；不存在返回 `404 not_found`。

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`：`id`、`type`、`status`（`queued` / `running` / `completed` / `failed`）、`createdAt`、`updatedAt`、`finishedAt`、`meta`、`result`、`error`、`pollAfterMs`（终态为 `null`，否则 `1000`）。

### POST /api/v1/notify

需要具备 `admin:notify` 权限的 Bearer Key 或管理员站点会话。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["BuildDreamsAuth 用户名或 uid"],"title":"维护通知","body":"今晚 23:00 进行维护。","from":"MCSOG 系统"}'
```

请求体：`to`（必填，字符串或字符串数组，uid 或 BuildDreamsAuth 用户名，最多 100 个）、`title`（必填，≤120 字符）、`body`（必填，≤5000 字符）、`from`（可选，≤64 字符，默认 `MCSOG 系统`）。`data`：`accepted`、`recipients[]{uid,target,inbox,email,push}`、`missed[]`。所有解析到的收件人都会收到站内消息；邮件与浏览器推送遵循收件人自己的通知偏好。结构错误返回 `400 invalid_request`。

## 管理接口

`/api/v1/admin/*` 是编辑后台的 JSON 网关：`GET` 需对应功能区域的读取 scope（如 `admin:docs:read`），写请求需对应区域的写入 scope（如 `admin:docs:write`），也可使用通过编辑权限校验的管理员站点会话 Cookie。写请求支持可选的 `Idempotency-Key`（24 小时内重放相同结果；同一 Key 用于不同请求时返回 `409 idempotency_key_reused`），响应头带 `X-Request-Id`。

路由分组：`state`、`i18n`、`text`、`docs`（`source`、`preview`、增删改、`flag`、`order`、`conflicts`）、`themes`、`plugins`、`nav`、`footer`、`image`、`cover`、`blocks`、`ads`、`timeline`、`crawler`（`status`、`run`、`translate`、`stream`），以及 `POST /api/v1/notify`。各路由的请求体与响应字段以 `/api/v1/openapi.json` 为准。

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"zh"}'
```

## API Key 管理（站点会话）

以下接口仅接受已登录站点的 Cookie 会话，只能管理当前账号自己的 Key（请求体与路径均不能指定 uid）；他人的 Key 与不存在的 Key 均返回 `404`。

| 方法与路径 | 请求体 | 说明 |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | 返回 `data.items[]{id,name,permissions,status,createdAt,expiresAt}`、`data.isAdmin`、`data.permissions[]`（当前账号可用的权限列表） |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | 创建；`data` 为 `{item, key}`，`key` 明文只返回一次 |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | 修改名称与/或权限 |
| `POST /api/v1/api-keys/{id}/reset` | — | 重置明文并解除禁用/过期；旧明文立即失效；`data` 为 `{item, key}` |
| `POST /api/v1/api-keys/{id}/toggle` | — | 启用 ↔ 禁用；已过期返回 `409` |
| `DELETE /api/v1/api-keys/{id}` | — | 删除 |

`status` 为 `active`、`disabled` 或 `expired`。`permissions` 只能从 `GET /api/v1/api-keys` 返回的 `data.permissions` 中选择，越权或不可用的 scope 将被服务端拒绝（`403`）。Key 权限修改后立即生效；被收回的权限自下次请求起不再可用。
