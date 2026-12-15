---
title: Hướng dẫn REST API v1
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 cung cấp tài liệu, danh mục tải xuống, tìm kiếm, thống kê, dòng thời gian phiên bản, người đóng góp, dữ liệu tương thích, feed, webhook, theo dõi tác vụ và các endpoint quản trị. Mọi phản hồi đều là JSON.

- Base URL: `https://mcsog.ndpreforged.com`
- OpenAPI: `GET /api/v1/openapi.json`, `GET /api/v1/openapi.yaml`
- Tải xuống chỉ gồm siêu dữ liệu và liên kết ngoài (`policy: "links-only"`); site không lưu trữ hay proxy tệp.

## Xác thực

Các endpoint đọc công khai cho phép gọi ẩn danh; khi gửi API key, scope của key được kiểm tra và hạn mức cao hơn được áp dụng.

1. Đăng nhập và mở **Cài đặt → API**.
2. Chọn **Tạo API key**, nhập tên, quyền và thời hạn (`30m`, `1d`, `7d`, `14d`, `30d`, `never`).
3. Key dạng văn bản (`mcsog_ak_<48 hex>`) chỉ hiện một lần khi tạo/đặt lại; hãy lưu ngay.

Hộp thoại tạo/sửa chỉ hiển thị những quyền hiện có cho tài khoản của bạn; quyền không khả dụng không được hiển thị và cũng bị máy chủ từ chối.

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

Không có `Authorization`, endpoint công khai được xử lý ẩn danh. Key sai, hết hạn, bị vô hiệu hoặc sai định dạng luôn trả `401`, không quay về ẩn danh. `/api/v1/admin/*` cũng chấp nhận cookie phiên quản trị viên đã vượt kiểm tra quyền chỉnh sửa; các endpoint khác không xác thực bằng cookie.

| Scope | Quyền |
| --- | --- |
| `docs:read` | Danh sách/chi tiết tài liệu, OpenAPI |
| `downloads:read` | Danh mục, chi tiết, tệp và liên kết tải xuống |
| `search:read` | Tìm kiếm hợp nhất |
| `stats:read` | Thống kê công khai |
| `timeline:read` | Dòng thời gian phiên bản Minecraft |
| `contributors:read` | Người đóng góp |
| `meta:read` | Phiên bản core và ma trận tương thích |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | Quản lý webhook của chính bạn |
| `jobs:read` | Theo dõi tác vụ dài |
| `admin:docs:read` | Đọc tài liệu và xem trước |
| `admin:docs:write` | Tạo, sửa, sắp xếp và xóa tài liệu |
| `admin:state` | Đọc trạng thái biên tập |
| `admin:i18n` | Đọc nội dung giao diện |
| `admin:config` | Quản lý cấu hình nội dung site (điều hướng / chân trang / quảng cáo / khối / văn bản) |
| `admin:images` | Tải lên và quản lý ảnh |
| `admin:covers` | Quản lý ảnh bìa |
| `admin:timeline` | Quản lý dòng thời gian phiên bản |
| `admin:themes` | Quản lý giao diện |
| `admin:plugins` | Quản lý plugin |
| `admin:crawler` | Quản lý tác vụ thu thập |
| `admin:jobs` | Xem tác vụ quản trị |
| `admin:notify` | Gửi thông báo trên site |

## Phong bì phản hồi và lỗi

Thành công: `{ "status": "success", "data": { } }`

Lỗi: `{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | Ý nghĩa |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | Tham số hoặc JSON không hợp lệ |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Dữ liệu webhook không hợp lệ |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | Thiếu hoặc không dùng được key |
| 403 | `insufficient_scope` / `permission_denied` | Key thiếu scope hoặc không đủ quyền |
| 404 | `not_found` | Không tìm thấy tài nguyên |
| 405 | `method_not_allowed` | Phương thức không được phép |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | Đạt giới hạn đăng ký hoặc xung đột ghi quản trị |
| 429 | `rate_limited` | Vượt giới hạn tần suất |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | Lỗi máy chủ hoặc nguồn thượng nguồn |

Phản hồi danh sách có `items`, `total`, `nextOffset` trong `data`; `nextOffset: null` nghĩa là không còn trang tiếp theo.

## Phân trang, giới hạn và bộ nhớ đệm

- `limit`, `offset` (bắt đầu từ 0). `docs` và `downloads`: 1–100, mặc định 20; `search`: 1–50, mặc định 20.
- Mọi phản hồi v1 có `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (giây Unix). Cửa sổ cố định 60 giây: ẩn danh tính theo IP, key tính theo ID key.

| Hạng | Yêu cầu/phút | Áp dụng |
| --- | --- | --- |
| `anonymous` | 30 | Yêu cầu không có key |
| `read` | 120 | Key chỉ có scope đọc |
| `manage` | 120 | Key có `webhooks:manage` |
| `jobs` | 120 | Key có `jobs:read` |
| `admin_read` | 300 | GET với key `admin:*`, GET phiên quản trị |
| `admin_write` | 120 | Non-GET với `admin:*`, non-GET phiên quản trị |

Vượt giới hạn trả `429` (`code: "rate_limited"`) kèm `Retry-After` (giây). Endpoint đọc công khai trả `Cache-Control: public, max-age=…` và `ETag` (docs/downloads/search 300 giây, stats 60, timeline 3600, contributors 600, meta 600, feeds 300, OpenAPI 3600). Gửi `If-None-Match: "<etag>"` để nhận `304`. Lỗi và ghi dùng `no-store`.

## Tổng quan endpoint

| Phương thức và đường dẫn | Scope | Mục đích |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read` (cho phép ẩn danh) | Danh sách/tìm kiếm tài liệu |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read` (cho phép ẩn danh) | Chi tiết tài liệu |
| `GET /api/v1/downloads` | `downloads:read` (cho phép ẩn danh) | Danh mục tài nguyên kèm liên kết tải |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read` (cho phép ẩn danh) | Chi tiết tài nguyên kèm tệp và liên kết |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read` (cho phép ẩn danh) | Tệp, mã băm và mirror |
| `GET /api/v1/search` | `search:read` (cho phép ẩn danh) | Tìm kiếm hợp nhất tài liệu và tài nguyên |
| `GET /api/v1/stats` | `stats:read` (cho phép ẩn danh) | Thống kê công khai |
| `GET /api/v1/timeline` | `timeline:read` (cho phép ẩn danh) | Dòng thời gian Java/Bedrock |
| `GET /api/v1/contributors` | `contributors:read` (cho phép ẩn danh) | Người đóng góp |
| `GET /api/v1/meta/versions` | `meta:read` (cho phép ẩn danh) | Phiên bản core mới nhất và ma trận tương thích |
| `GET /api/v1/feeds/json` | `feeds:read` (cho phép ẩn danh) | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read` (cho phép ẩn danh) | Đặc tả OpenAPI |
| `GET /api/v1/webhooks` | `webhooks:manage` | Danh sách webhook của bạn |
| `POST /api/v1/webhooks` | `webhooks:manage` | Tạo webhook |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | Xem webhook thuộc sở hữu |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | Xóa webhook thuộc sở hữu |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | Trạng thái tác vụ dài |
| `POST /api/v1/notify` | `admin:notify` | Gửi thông báo trong site |
| `ANY /api/v1/admin/*` | `admin:*` | Cổng quản trị |
| `/api/v1/api-keys*` | Phiên đăng nhập site | Quản lý API key của bạn |

## Tài liệu

`GET /api/v1/docs` — tham số: `type` (`tutorials` mặc định, `help`, `news`), `lang`, `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=vi&limit=2"
```

`data`: `type`, `lang`, `q`, `fallback`, `total`, `nextOffset`, `items[]` (`slug`, `title`, `cat`, `level`, `order`, `minutes`, `tags`, `mc`, `updated`, `lang`, `fallback`).

`GET /api/v1/docs/{type}/{slug}` — đường dẫn: `type`, `slug`; truy vấn: `lang`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=vi"
```

`data`: `type`, `slug`, `requestedLang`, `lang`, `fallback`, `title`, `meta`, `markdown`, `html`, `toc`. Không tìm thấy trả `404 not_found`.

## Tải xuống

Dữ liệu lấy từ danh mục, kho tệp và nguồn trực tiếp — cùng nguồn với trang tải xuống của website. Liên kết trỏ trực tiếp tới nguồn chính thức hoặc mirror.

- `part`: `modrinth`, `mcdr`, `bedrock`, `beaddons`, `cores`, `tools`.
- Trường tài nguyên: `id`, `slug`, `name`, `summary`, `icon`, `part`, `kind`, `edition`, `latestVersion`, `latestPublished`, `versions`, `loaders`, `platforms`, `tags`, `size`, `fileCount`, `downloads`, `updated`, `links`, `policy`.
- `links`: `page`, `source`, `repository`, `wiki`, `homepage`, `catalogue`, `downloads[]`.
- DownloadLink: `version`, `filename`, `url`, `size`, `sha1`, `sha256`, `published`, `official`, `loaders`, `game_versions`, `mirrors[]{name,url,official}`.
- DownloadFile: `version`, `filename`, `size`, `sha256`, `sha1`, `sha512`, `published`, `official`, `url`, `page`, `loaders`, `game_versions`, `platforms`, `mirrors[]`.
- `latestVersion` là phiên bản của tệp được phát hành mới nhất trong các tệp đã phân giải. `versions`, `loaders`, `platforms`, `size`, `fileCount` được tính từ tệp đã phân giải kết hợp dữ liệu tương thích của danh mục. Danh mục trả 10 liên kết mới nhất trong `links.downloads`; chi tiết và files trả toàn bộ danh sách tệp.

### GET /api/v1/downloads

Tham số: `part`, `kind` (`plugins`/`mods`/`datapacks`), `loader`, `platform`, `version`, `edition` (`java`/`bedrock`), `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`: `policy: "links-only"`, `part`, `filters`, `total`, `nextOffset`, `items[]`. Mỗi mục có `links.downloads` chứa URL trực tiếp và mirror.

### GET /api/v1/downloads/{part}/{slug}

Đường dẫn: `part`, `slug`; truy vấn: `lang` (`zh` mặc định, `en`).

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=en"
```

`data`: `{policy, part, item}`. Ngoài các trường danh mục, `item` có `description`, `documentation`, `license`, `filesSource`, `files[]` (danh sách DownloadFile đầy đủ) và `links` với `downloads[]` đầy đủ. Nếu tìm thấy ở part khác, `data.part` là part đó.

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`: `policy`, `part`, `id`, `slug`, `source` (`store`/`cache`/`live`/`release`/`row`), `total`, `latestVersion`, `files[]`, `links`. Mỗi tệp có `url`, `official`, `mirrors[]` và checksum.

## Tìm kiếm và siêu dữ liệu

### GET /api/v1/search

Tham số: `q` (bắt buộc, ≤100 ký tự), `type` (`all` mặc định, `docs`, `tutorials`, `help`, `news`, `resources`), `lang`, `limit` (1–50), `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=vi&limit=5"
```

`data`: `q`, `type`, `lang`, `total`, `nextOffset`, `items[]`. Kết quả tài liệu: `source: "docs"`, `type`, `slug`, `title`, `summary`, `lang`, `fallback`, `updated`, `path`, `tags`. Kết quả tài nguyên: `source: "resource"`, `part`, `kind`, `slug`, `title`, `summary`, `icon`, `tags`, `latestVersion`, `updated`, `path`.

### GET /api/v1/stats

`data`: `tutorials`, `resources`, `updatedLast7Days`, `catalog`, `synced`, `updated`, `crawl{state,running,updated}`.

### GET /api/v1/timeline

`data`: `source` (`/wiki/versions`), `note`, `java[]`, `bedrock[]`, `total`. Mỗi mục: `version`, `platform`, `released`, `type`, `lts`, `cross`, `eol`, `eolKnown`, `highlights{zh,en}`. Dữ liệu dòng thời gian cục bộ không có EOL nên `eol` là `null`, `eolKnown` là `false`.

### GET /api/v1/contributors

`data`: `items`, `total`, `source`. Nguồn không khả dụng trả `502 upstream_failed`.

### GET /api/v1/meta/versions

`data`: `cores[]`, `matrix{}`, `total`. Mỗi core: `id`, `name`, `edition`, `latestVersion`, `latestPublished`, `versionCount`, `versions[]` (tối đa 20); `matrix[id]`: `edition`, `latestVersion`, `versions[]`.

### GET /api/v1/feeds/json

Truy vấn: `lang`. `data`: `version` (JSON Feed 1.1), `title`, `home_page_url`, `feed_url`, `description`, `language`, `items[]`, `total`. Mục gồm `id`, `url`, `title`, `content_text`, `date_modified`, `tags`, mới nhất trước, tối đa 50.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=vi"
```

## OpenAPI

`GET /api/v1/openapi.json` và `GET /api/v1/openapi.yaml` trả đặc tả OpenAPI 3.0.3 đầy đủ (`data` là đối tượng đặc tả hoặc văn bản YAML). Cho phép truy cập ẩn danh.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Webhook

Yêu cầu `webhooks:manage`. Đăng ký thuộc về tài khoản sở hữu key; đăng ký không tồn tại hoặc của người khác đều trả `404`.

| Phương thức và đường dẫn | Body | `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`; mục: `id`, `url`, `events`, `description`, `active`, `createdAt`, `updatedAt`, `lastDeliveryAt`, `lastStatus` |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201: `item`, `secret` (một lần), `events`, `signatureHeader`, `signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` phải là địa chỉ `http(s)` công khai có thể phân giải; loopback, mạng riêng, link-local hoặc không phân giải được trả `400 url_blocked`.
- `events`: `content.updated`, `doc.created`, `doc.updated`, `doc.deleted`, `resource.created`, `announcement.created`, `*`. Mặc định `["content.updated"]`; tối đa 50 đăng ký.
- Lần gửi có header `X-MCSOG-Signature: sha256=<hex>`, giá trị là `HMAC-SHA256(secret, rawBody)`.

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## Tác vụ và thông báo

### GET /api/v1/jobs/{id}

Yêu cầu bất kỳ `jobs:read` / `admin:jobs`. `id` có dạng `job_<16 hex>`; id không tồn tại trả `404 not_found`.

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`: `id`, `type`, `status` (`queued`/`running`/`completed`/`failed`), `createdAt`, `updatedAt`, `finishedAt`, `meta`, `result`, `error`, `pollAfterMs` (`null` ở trạng thái kết thúc, ngược lại `1000`).

### POST /api/v1/notify

Yêu cầu key Bearer `admin:notify` hoặc phiên quản trị. Body: `to` (bắt buộc; chuỗi hoặc mảng uid / tên BuildDreamsAuth, tối đa 100), `title` (bắt buộc, ≤120), `body` (bắt buộc, ≤5000), `from` (tùy chọn, ≤64, mặc định `MCSOG 系统`).

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"Bảo trì","body":"Bảo trì bắt đầu lúc 23:00 UTC.","from":"MCSOG"}'
```

`data`: `accepted`, `recipients[]{uid,target,inbox,email,push}`, `missed[]`. Mọi người nhận phân giải được đều nhận thông báo trong site; email và push trình duyệt theo tùy chọn thông báo của từng người. Dữ liệu sai trả `400 invalid_request`.

## Cổng quản trị

`/api/v1/admin/*` là cổng JSON của trình biên tập: `GET` cần scope đọc của khu vực tương ứng (ví dụ `admin:docs:read`), ghi cần scope ghi của khu vực (ví dụ `admin:docs:write`); cũng chấp nhận cookie phiên quản trị viên vượt kiểm tra quyền chỉnh sửa. Ghi hỗ trợ `Idempotency-Key` tùy chọn (phát lại cùng phản hồi trong 24 giờ; cùng key khác body trả `409 idempotency_key_reused`), phản hồi có `X-Request-Id`.

Nhóm tuyến: `state`, `i18n`, `text`, `docs` (`source`, `preview`, tạo/sửa/xóa, `flag`, `order`, `conflicts`), `themes`, `plugins`, `nav`, `footer`, `image`, `cover`, `blocks`, `ads`, `timeline`, `crawler` (`status`, `run`, `translate`, `stream`) và `POST /api/v1/notify`. Xem `/api/v1/openapi.json` cho toàn bộ body và trường phản hồi.

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"vi"}'
```

## Quản lý API key (phiên site)

Chỉ chấp nhận cookie phiên đã đăng nhập và chỉ thao tác trên key của chính tài khoản đó; key của người khác và key không tồn tại đều trả `404`.

| Phương thức và đường dẫn | Body | Mô tả |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`, `data.isAdmin`, `data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | Tạo; `data` = `{item, key}`, key văn bản chỉ trả một lần |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | Đổi tên và/hoặc quyền |
| `POST /api/v1/api-keys/{id}/reset` | — | Tạo lại key, gỡ vô hiệu/hết hạn; key cũ mất hiệu lực ngay |
| `POST /api/v1/api-keys/{id}/toggle` | — | Bật ↔ tắt; key hết hạn trả `409` |
| `DELETE /api/v1/api-keys/{id}` | — | Xóa |

`status` là `active`, `disabled` hoặc `expired`. `permissions` chỉ được chứa các scope trong `data.permissions` do chính lời gọi `GET /api/v1/api-keys` trả về; scope khác bị từ chối (`403`). Thay đổi quyền có hiệu lực ngay.
