---
title: REST API v1 使用文件
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 提供文件、資源下載、搜尋、統計、時間線、貢獻者、版本相容資訊、Feeds、Webhook、任務查詢與管理介面。所有回應皆為 JSON。

- Base URL：`https://mcsog.ndpreforged.com`
- OpenAPI：`GET /api/v1/openapi.json`、`GET /api/v1/openapi.yaml`
- 資源下載只提供中繼資料與外部下載連結（`policy: "links-only"`），站點不代理或儲存檔案。

## 驗證

公開唯讀介面允許匿名呼叫；攜帶 API Key 時依 Key 的 scope 驗證並享有較高限速。

1. 登入站點，開啟 **設定 → API**。
2. 點擊 **建立 API Key**，填寫名稱、權限與有效期（`30m`、`1d`、`7d`、`14d`、`30d`、`never`）。
3. 明文 Key 只在建立/重設時顯示一次（`mcsog_ak_<48 位十六進位>`），請立即保存。

建立視窗只列出目前帳號可用的權限；不可用的權限不會顯示，伺服器也會拒絕。

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

未帶 `Authorization` 的公開介面以匿名處理；帶了無效、過期、停用或格式錯誤的 Key 會直接回傳 `401`，不會退回匿名。`/api/v1/admin/*` 另接受通過站點編輯權限檢查的管理員工作階段 Cookie；其他介面不使用 Cookie 驗證。

| Scope | 用途 |
| --- | --- |
| `docs:read` | 文件列表、詳情、OpenAPI |
| `downloads:read` | 資源目錄、詳情、檔案與下載連結 |
| `search:read` | 統一搜尋 |
| `stats:read` | 公開統計 |
| `timeline:read` | Minecraft 版本時間線 |
| `contributors:read` | 貢獻者列表 |
| `meta:read` | 核心版本與相容矩陣 |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | 管理自己的 Webhook 訂閱 |
| `jobs:read` | 查詢長任務狀態 |
| `admin:docs:read` | 讀取文件與預覽 |
| `admin:docs:write` | 建立、修改、排序與刪除文件 |
| `admin:state` | 讀取編輯狀態 |
| `admin:i18n` | 讀取介面文案 |
| `admin:config` | 管理站點內容設定（導覽 / 頁尾 / 廣告 / 區塊 / 文字） |
| `admin:images` | 上傳管理圖片 |
| `admin:covers` | 管理封面 |
| `admin:timeline` | 管理版本時間線 |
| `admin:themes` | 管理主題 |
| `admin:plugins` | 管理外掛 |
| `admin:crawler` | 管理爬蟲任務 |
| `admin:jobs` | 檢視管理任務 |
| `admin:notify` | 傳送站內通知 |

## 回應信封與錯誤

成功：`{ "status": "success", "data": { } }`

失敗：`{ "status": "error", "message": "該 API Key 缺少所需權限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | 說明 |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | 參數或 JSON 無效 |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Webhook 參數無效 |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | 未提供或無法識別 Key |
| 403 | `insufficient_scope` / `permission_denied` | Key 缺少介面要求的 scope，或權限不足 |
| 404 | `not_found` | 資源不存在 |
| 405 | `method_not_allowed` | 方法不允許 |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | 訂閱達上限或管理寫入衝突 |
| 429 | `rate_limited` | 觸發限速 |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | 伺服器或上游暫時失敗 |

列表 `data` 含 `items`、`total`、`nextOffset`；`nextOffset` 為 `null` 代表沒有下一頁。

## 分頁、限速與快取

- `limit`、`offset`（從 0 起）。`docs`、`downloads`：1–100，預設 20；`search`：1–50，預設 20。
- 回應標頭 `X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-RateLimit-Reset`（Unix 秒）；固定 60 秒視窗，匿名依用戶端 IP、Key 依 Key ID 計數。

| 等級 | 次/分鐘 | 適用 |
| --- | --- | --- |
| `anonymous` | 30 | 未帶 Key 的匿名請求 |
| `read` | 120 | 僅含讀取 scope 的 Key |
| `manage` | 120 | 含 `webhooks:manage` 的 Key |
| `jobs` | 120 | 含 `jobs:read` 的 Key |
| `admin_read` | 300 | 含 `admin:*` 的 Key GET、管理員工作階段 GET |
| `admin_write` | 120 | `admin:*` Key 的非 GET、管理員工作階段非 GET |

超限回傳 `429`（`code: "rate_limited"`）並附 `Retry-After` 秒數。唯讀公開介面帶 `Cache-Control: public, max-age=…` 與 `ETag`（docs/downloads/search 300 秒、stats 60、timeline 3600、contributors 600、meta 600、feeds 300、OpenAPI 3600）；`If-None-Match` 可取得 `304`。錯誤與寫入回應為 `no-store`。

## 端點總覽

| 方法與路徑 | Scope | 說明 |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read`（可匿名） | 文件列表/搜尋 |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read`（可匿名） | 文件詳情 |
| `GET /api/v1/downloads` | `downloads:read`（可匿名） | 資源目錄（含下載連結） |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read`（可匿名） | 資源詳情（含檔案與連結） |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read`（可匿名） | 檔案、校驗值與鏡像連結 |
| `GET /api/v1/search` | `search:read`（可匿名） | 文件與資源統一搜尋 |
| `GET /api/v1/stats` | `stats:read`（可匿名） | 公開統計 |
| `GET /api/v1/timeline` | `timeline:read`（可匿名） | Java / Bedrock 時間線 |
| `GET /api/v1/contributors` | `contributors:read`（可匿名） | 貢獻者 |
| `GET /api/v1/meta/versions` | `meta:read`（可匿名） | 核心版本與相容矩陣 |
| `GET /api/v1/feeds/json` | `feeds:read`（可匿名） | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read`（可匿名） | OpenAPI 規範 |
| `GET /api/v1/webhooks` | `webhooks:manage` | Webhook 列表 |
| `POST /api/v1/webhooks` | `webhooks:manage` | 建立 Webhook |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | 查看自己的 Webhook |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | 刪除自己的 Webhook |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | 長任務狀態 |
| `POST /api/v1/notify` | `admin:notify` | 發送站內通知 |
| `ANY /api/v1/admin/*` | `admin:*` | 管理閘道 |
| `/api/v1/api-keys*` | 站點登入工作階段 | 管理自己的 API Key |

## 文件

`GET /api/v1/docs` 參數：`type`（`tutorials` 預設、`help`、`news`）、`lang`、`q`、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=zh&limit=2"
```

`data`：`type`、`lang`、`q`、`fallback`、`total`、`nextOffset`、`items[]`（`slug`、`title`、`cat`、`level`、`order`、`minutes`、`tags`、`mc`、`updated`、`lang`、`fallback`）。

`GET /api/v1/docs/{type}/{slug}` 參數：路徑 `type`、`slug`；查詢 `lang`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=zh"
```

`data`：`type`、`slug`、`requestedLang`、`lang`、`fallback`、`title`、`meta`、`markdown`、`html`、`toc`。不存在回 `404 not_found`。

## 資源下載

資料來自站點爬蟲維護的下載目錄、檔案庫與即時上游，與網頁下載頁同源；下載連結直接指向官方來源或鏡像。

- `part`：`modrinth`、`mcdr`、`bedrock`、`beaddons`、`cores`、`tools`。
- 資源項目：`id`、`slug`、`name`、`summary`、`icon`、`part`、`kind`、`edition`、`latestVersion`、`latestPublished`、`versions`、`loaders`、`platforms`、`tags`、`size`、`fileCount`、`downloads`、`updated`、`links`、`policy`。
- `links`：`page`、`source`、`repository`、`wiki`、`homepage`、`catalogue`、`downloads[]`。
- DownloadLink：`version`、`filename`、`url`、`size`、`sha1`、`sha256`、`published`、`official`、`loaders`、`game_versions`、`mirrors[]{name,url,official}`。
- DownloadFile：`version`、`filename`、`size`、`sha256`、`sha1`、`sha512`、`published`、`official`、`url`、`page`、`loaders`、`game_versions`、`platforms`、`mirrors[]`。
- `latestVersion` 取最新發布檔案的版本；`versions`、`loaders`、`platforms`、`size`、`fileCount` 由實際解析的檔案與目錄相容資訊合併計算。目錄介面的 `links.downloads` 提供最近 10 個連結；詳情與 files 介面包含完整檔案列表。

### GET /api/v1/downloads

參數：`part`、`kind`（`plugins` / `mods` / `datapacks`）、`loader`、`platform`、`version`、`edition`（`java` / `bedrock`）、`q`、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`：`policy: "links-only"`、`part`、`filters`、`total`、`nextOffset`、`items[]`（每項含 `links.downloads`）。

### GET /api/v1/downloads/{part}/{slug}

參數：`part`、`slug`；查詢 `lang`（`zh` 預設、`en`）。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=zh"
```

`data`：`{policy, part, item}`；`item` 另有 `description`、`documentation`、`license`、`filesSource`、`files[]`（完整 DownloadFile）與含完整 `downloads[]` 的 `links`。

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`：`policy`、`part`、`id`、`slug`、`source`（`store` / `cache` / `live` / `release` / `row`）、`total`、`latestVersion`、`files[]`、`links`。

## 搜尋與中繼資料

### GET /api/v1/search

參數：`q`（必填，≤100 字元）、`type`（`all` 預設、`docs`、`tutorials`、`help`、`news`、`resources`）、`lang`、`limit`（1–50）、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=zh&limit=5"
```

`data`：`q`、`type`、`lang`、`total`、`nextOffset`、`items[]`。文件結果：`source: "docs"`、`type`、`slug`、`title`、`summary`、`lang`、`fallback`、`updated`、`path`、`tags`；資源結果：`source: "resource"`、`part`、`kind`、`slug`、`title`、`summary`、`icon`、`tags`、`latestVersion`、`updated`、`path`。

### GET /api/v1/stats

`data`：`tutorials`、`resources`、`updatedLast7Days`、`catalog`、`synced`、`updated`、`crawl{state,running,updated}`。

### GET /api/v1/timeline

`data`：`source`（`/wiki/versions`）、`note`、`java[]`、`bedrock[]`、`total`。每項含 `version`、`platform`、`released`、`type`、`lts`、`cross`、`eol`、`eolKnown`、`highlights{zh,en}`。本機時間線無 EOL 欄位，`eol` 為 `null`、`eolKnown` 為 `false`。

### GET /api/v1/contributors

`data`：`items`、`total`、`source`。上游不可用回 `502 upstream_failed`。

### GET /api/v1/meta/versions

`data`：`cores[]`、`matrix{}`、`total`。`cores[]` 每項含 `id`、`name`、`edition`、`latestVersion`、`latestPublished`、`versionCount`、`versions[]`（最多 20 個）；`matrix[id]` 含 `edition`、`latestVersion`、`versions[]`。

### GET /api/v1/feeds/json

查詢 `lang`。`data`：`version`（JSON Feed 1.1）、`title`、`home_page_url`、`feed_url`、`description`、`language`、`items[]`、`total`。條目含 `id`、`url`、`title`、`content_text`、`date_modified`、`tags`，依更新時間倒序，最多 50 條。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=zh"
```

## OpenAPI

`GET /api/v1/openapi.json` 與 `GET /api/v1/openapi.yaml` 回傳完整 OpenAPI 3.0.3 規範（`data` 為規範物件 / YAML 文字），可匿名存取。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Webhook

需要 `webhooks:manage`；只能管理目前 Key 所屬帳號的訂閱，不存在或屬於他人一律 `404`。

| 方法與路徑 | 請求 | 回應 `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`（`id`、`url`、`events`、`description`、`active`、`createdAt`、`updatedAt`、`lastDeliveryAt`、`lastStatus`） |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201：`item`、`secret`（僅一次）、`events`、`signatureHeader`、`signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` 必須是可解析的公網 `http(s)` 位址；回環、內網、連結本機或無法解析回 `400 url_blocked`。
- `events`：`content.updated`、`doc.created`、`doc.updated`、`doc.deleted`、`resource.created`、`announcement.created`、`*`；預設 `["content.updated"]`；最多 50 個訂閱。
- 投遞標頭 `X-MCSOG-Signature: sha256=<hex>`，值為 `HMAC-SHA256(secret, rawBody)`。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## 任務與通知

### GET /api/v1/jobs/{id}

需要 `jobs:read` / `admin:jobs` 任一。`id` 形如 `job_<16 位十六進位>`。

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`：`id`、`type`、`status`（`queued` / `running` / `completed` / `failed`）、`createdAt`、`updatedAt`、`finishedAt`、`meta`、`result`、`error`、`pollAfterMs`（終態 `null`，否則 `1000`）。

### POST /api/v1/notify

需要 `admin:notify` Bearer Key 或管理員站點工作階段。請求體：`to`（必填，字串或陣列，uid 或 BuildDreamsAuth 使用者名稱，最多 100 個）、`title`（必填，≤120 字元）、`body`（必填，≤5000 字元）、`from`（選填，≤64 字元，預設 `MCSOG 系统`）。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"維護通知","body":"今晚 23:00 進行維護。","from":"MCSOG 系统"}'
```

`data`：`accepted`、`recipients[]{uid,target,inbox,email,push}`、`missed[]`。所有解析到的收件人都會收到站內訊息；郵件與瀏覽器推播依收件人自己的通知偏好。格式錯誤回 `400 invalid_request`。

## 管理介面

`/api/v1/admin/*` 為編輯後台 JSON 閘道：`GET` 需要對應功能區域的讀取 scope（例如 `admin:docs:read`），寫入需要對應區域的寫入 scope（例如 `admin:docs:write`）；也可使用通過編輯權限檢查的管理員站點工作階段 Cookie。寫入支援選填 `Idempotency-Key`（24 小時重放相同結果；同 Key 不同請求回 `409 idempotency_key_reused`），回應標頭含 `X-Request-Id`。

路由群組：`state`、`i18n`、`text`、`docs`（`source`、`preview`、增刪改、`flag`、`order`、`conflicts`）、`themes`、`plugins`、`nav`、`footer`、`image`、`cover`、`blocks`、`ads`、`timeline`、`crawler`（`status`、`run`、`translate`、`stream`）與 `POST /api/v1/notify`。完整請求體與回應欄位見 `/api/v1/openapi.json`。

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"zh"}'
```

## API Key 管理（站點工作階段）

僅接受已登入站點的 Cookie 工作階段，只能管理目前帳號自己的 Key；他人的 Key 與不存在的 Key 均回 `404`。

| 方法與路徑 | 請求體 | 說明 |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`、`data.isAdmin`、`data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | 建立；`data` 為 `{item, key}`，明文只回一次 |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | 修改名稱與/或權限 |
| `POST /api/v1/api-keys/{id}/reset` | — | 重置明文並解除停用/過期；舊明文立即失效 |
| `POST /api/v1/api-keys/{id}/toggle` | — | 啟用 ↔ 停用；已過期回 `409` |
| `DELETE /api/v1/api-keys/{id}` | — | 刪除 |

`status` 為 `active`、`disabled` 或 `expired`。`permissions` 只能從 `GET /api/v1/api-keys` 回傳的 `data.permissions` 中選擇，其餘 scope 會被伺服器拒絕（`403`）；權限變更立即生效。
