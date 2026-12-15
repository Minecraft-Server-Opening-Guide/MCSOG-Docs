---
title: REST API v1 利用ガイド
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 は、ドキュメント、リソースのダウンロード、検索、統計、バージョンタイムライン、コントリビューター、バージョン互換情報、フィード、Webhook、ジョブ照会、管理エンドポイントを提供します。すべてのレスポンスは JSON です。

- Base URL：`https://mcsog.ndpreforged.com`
- OpenAPI：`GET /api/v1/openapi.json`、`GET /api/v1/openapi.yaml`
- ダウンロードはメタデータと外部リンクのみ（`policy: "links-only"`）。サイトはファイルを保存・プロキシしません。

## 認証

公開の読み取りエンドポイントは匿名で利用できます。API キーを付けると、そのキーの scope が検査され、より高いレート枠が適用されます。

1. サイトにログインし、**設定 → API** を開きます。
2. **API キーを作成** を選び、名前・権限・有効期限（`30m`、`1d`、`7d`、`14d`、`30d`、`never`）を設定します。
3. 平文キー（`mcsog_ak_<48 桁の 16 進数>`）は作成/リセット時に一度だけ表示されます。すぐに保存してください。

作成・編集ダイアログには、現在のアカウントで利用できる権限だけが表示されます。利用できない権限は表示されず、サーバー側でも拒否されます。

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

`Authorization` がなければ公開エンドポイントは匿名として扱われます。無効・期限切れ・無効化済み・形式不正のキーを付けた場合は `401` を返し、匿名へフォールバックしません。`/api/v1/admin/*` は編集権限チェックを通過した管理者のサイトセッション Cookie も受け付けます。他のエンドポイントは Cookie 認証を使いません。

| Scope | 用途 |
| --- | --- |
| `docs:read` | ドキュメント一覧・詳細・OpenAPI |
| `downloads:read` | リソース一覧・詳細・ファイル・ダウンロードリンク |
| `search:read` | 統合検索 |
| `stats:read` | 公開統計 |
| `timeline:read` | Minecraft バージョンタイムライン |
| `contributors:read` | コントリビューター |
| `meta:read` | コアの最新バージョンと互換マトリクス |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | 自分の Webhook 購読を管理 |
| `jobs:read` | 長時間ジョブの状態照会 |
| `admin:docs:read` | ドキュメントとプレビューを読み取る |
| `admin:docs:write` | ドキュメントの作成・編集・並べ替え・削除 |
| `admin:state` | 編集状態を読み取る |
| `admin:i18n` | 表示テキストを読み取る |
| `admin:config` | サイトコンテンツ設定を管理（ナビ / フッター / 広告 / ブロック / テキスト） |
| `admin:images` | 画像のアップロードと管理 |
| `admin:covers` | カバーを管理 |
| `admin:timeline` | バージョンタイムラインを管理 |
| `admin:themes` | テーマを管理 |
| `admin:plugins` | プラグインを管理 |
| `admin:crawler` | クローラータスクを管理 |
| `admin:jobs` | 管理ジョブを表示 |
| `admin:notify` | サイト内通知を送信 |

## エンベロープとエラー

成功：`{ "status": "success", "data": { } }`

失敗：`{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | 意味 |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | パラメータまたは JSON が不正 |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Webhook の入力が不正 |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | キー未指定または使用不可 |
| 403 | `insufficient_scope` / `permission_denied` | 必要な scope が不足、または権限なし |
| 404 | `not_found` | リソースが存在しない |
| 405 | `method_not_allowed` | メソッド不可 |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | 購読上限または管理書き込みの競合 |
| 429 | `rate_limited` | レート制限超過 |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | サーバーまたは上流の一時障害 |

一覧の `data` は `items`、`total`、`nextOffset` を持ちます。`nextOffset` が `null` なら次ページはありません。

## ページング・レート制限・キャッシュ

- `limit`、`offset`（0 始まり）。`docs` と `downloads` は 1–100（既定 20）、`search` は 1–50（既定 20）。
- 各 v1 レスポンスに `X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-RateLimit-Reset`（Unix 秒）。固定 60 秒ウィンドウで、匿名はクライアント IP、キーはキー ID ごとに計数します。

| 枠 | 回/分 | 対象 |
| --- | --- | --- |
| `anonymous` | 30 | キーなしのリクエスト |
| `read` | 120 | 読み取り scope のみのキー |
| `manage` | 120 | `webhooks:manage` を含むキー |
| `jobs` | 120 | `jobs:read` を含むキー |
| `admin_read` | 300 | `admin:*` キーの GET、管理者セッションの GET |
| `admin_write` | 120 | `admin:*` キーの非 GET、管理者セッションの非 GET |

超過時は `429`（`code: "rate_limited"`）と `Retry-After`（秒）を返します。公開の読み取り API は `Cache-Control: public, max-age=…` と `ETag` を返します（docs/downloads/search 300 秒、stats 60、timeline 3600、contributors 600、meta 600、feeds 300、OpenAPI 3600）。`If-None-Match` で `304` を得られます。エラーと書き込みは `no-store` です。

## エンドポイント一覧

| メソッドとパス | Scope | 説明 |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read`（匿名可） | ドキュメント一覧・検索 |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read`（匿名可） | ドキュメント詳細 |
| `GET /api/v1/downloads` | `downloads:read`（匿名可） | リソース一覧（ダウンロードリンク付き） |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read`（匿名可） | リソース詳細（ファイルとリンク付き） |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read`（匿名可） | ファイル・ハッシュ・ミラー |
| `GET /api/v1/search` | `search:read`（匿名可） | ドキュメントとリソースの統合検索 |
| `GET /api/v1/stats` | `stats:read`（匿名可） | 公開統計 |
| `GET /api/v1/timeline` | `timeline:read`（匿名可） | Java / Bedrock タイムライン |
| `GET /api/v1/contributors` | `contributors:read`（匿名可） | コントリビューター |
| `GET /api/v1/meta/versions` | `meta:read`（匿名可） | コアの最新バージョンと互換マトリクス |
| `GET /api/v1/feeds/json` | `feeds:read`（匿名可） | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read`（匿名可） | OpenAPI 仕様 |
| `GET /api/v1/webhooks` | `webhooks:manage` | 自分の Webhook 一覧 |
| `POST /api/v1/webhooks` | `webhooks:manage` | Webhook 作成 |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | 自分の Webhook を取得 |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | 自分の Webhook を削除 |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | 長時間ジョブの状態 |
| `POST /api/v1/notify` | `admin:notify` | サイト内通知を送信 |
| `ANY /api/v1/admin/*` | `admin:*` | 管理ゲートウェイ |
| `/api/v1/api-keys*` | サイトのログインセッション | 自分の API キーを管理 |

## ドキュメント

`GET /api/v1/docs` のクエリ：`type`（`tutorials` 既定、`help`、`news`）、`lang`、`q`、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=ja-JP&limit=2"
```

`data`：`type`、`lang`、`q`、`fallback`、`total`、`nextOffset`、`items[]`（`slug`、`title`、`cat`、`level`、`order`、`minutes`、`tags`、`mc`、`updated`、`lang`、`fallback`）。

`GET /api/v1/docs/{type}/{slug}` のパス：`type`、`slug`。クエリ：`lang`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=ja-JP"
```

`data`：`type`、`slug`、`requestedLang`、`lang`、`fallback`、`title`、`meta`、`markdown`、`html`、`toc`。存在しない文書は `404 not_found`。

## ダウンロード

データはサイトのクローラーが管理するカタログ、ファイルストア、ライブ上流フォールバックから取得し、Web のダウンロードページと同じ情報源を使います。リンクは公式配布元またはミラーを直接指します。

- `part`：`modrinth`、`mcdr`、`bedrock`、`beaddons`、`cores`、`tools`。
- リソース項目：`id`、`slug`、`name`、`summary`、`icon`、`part`、`kind`、`edition`、`latestVersion`、`latestPublished`、`versions`、`loaders`、`platforms`、`tags`、`size`、`fileCount`、`downloads`、`updated`、`links`、`policy`。
- `links`：`page`、`source`、`repository`、`wiki`、`homepage`、`catalogue`、`downloads[]`。
- DownloadLink：`version`、`filename`、`url`、`size`、`sha1`、`sha256`、`published`、`official`、`loaders`、`game_versions`、`mirrors[]{name,url,official}`。
- DownloadFile：`version`、`filename`、`size`、`sha256`、`sha1`、`sha512`、`published`、`official`、`url`、`page`、`loaders`、`game_versions`、`platforms`、`mirrors[]`。
- `latestVersion` は実際に解決されたファイルのうち最も新しく公開されたもののバージョンです。`versions`、`loaders`、`platforms`、`size`、`fileCount` は解決済みファイルとカタログの互換情報を統合して計算します。一覧の `links.downloads` は直近 10 件、詳細と files は全ファイルを返します。

### GET /api/v1/downloads

クエリ：`part`、`kind`（`plugins`/`mods`/`datapacks`）、`loader`、`platform`、`version`、`edition`（`java`/`bedrock`）、`q`、`limit`、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`：`policy: "links-only"`、`part`、`filters`、`total`、`nextOffset`、`items[]`。各項目は `links.downloads` に直接 URL とミラーを含みます。

### GET /api/v1/downloads/{part}/{slug}

パス：`part`、`slug`（slug または id）。クエリ：`lang`（`zh` 既定、`en`）。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=en"
```

`data`：`{policy, part, item}`。`item` は一覧項目に加えて `description`、`documentation`、`license`、`filesSource`、`files[]`（DownloadFile 全件）、完全な `downloads[]` を含む `links` を持ちます。別の part で見つかった場合、`data.part` はその part です。

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`：`policy`、`part`、`id`、`slug`、`source`（`store`/`cache`/`live`/`release`/`row`）、`total`、`latestVersion`、`files[]`、`links`。各ファイルは `url`、`official`、`mirrors[]`、チェックサムを持ちます。

## 検索とメタデータ

### GET /api/v1/search

クエリ：`q`（必須、100 文字以内）、`type`（`all` 既定、`docs`、`tutorials`、`help`、`news`、`resources`）、`lang`、`limit`（1–50）、`offset`。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=ja-JP&limit=5"
```

`data`：`q`、`type`、`lang`、`total`、`nextOffset`、`items[]`。ドキュメント結果は `source: "docs"`、`type`、`slug`、`title`、`summary`、`lang`、`fallback`、`updated`、`path`、`tags`。リソース結果は `source: "resource"`、`part`、`kind`、`slug`、`title`、`summary`、`icon`、`tags`、`latestVersion`、`updated`、`path`。

### GET /api/v1/stats

`data`：`tutorials`、`resources`、`updatedLast7Days`、`catalog`、`synced`、`updated`、`crawl{state,running,updated}`。

### GET /api/v1/timeline

`data`：`source`（`/wiki/versions`）、`note`、`java[]`、`bedrock[]`、`total`。各項目は `version`、`platform`、`released`、`type`、`lts`、`cross`、`eol`、`eolKnown`、`highlights{zh,en}`。ローカルのタイムラインデータには EOL がないため `eol` は `null`、`eolKnown` は `false` です。

### GET /api/v1/contributors

`data`：`items`、`total`、`source`。上流障害時は `502 upstream_failed`。

### GET /api/v1/meta/versions

`data`：`cores[]`、`matrix{}`、`total`。各 core は `id`、`name`、`edition`、`latestVersion`、`latestPublished`、`versionCount`、`versions[]`（最大 20）。`matrix[id]` は `edition`、`latestVersion`、`versions[]`。

### GET /api/v1/feeds/json

クエリ：`lang`。`data`：`version`（JSON Feed 1.1）、`title`、`home_page_url`、`feed_url`、`description`、`language`、`items[]`、`total`。項目は `id`、`url`、`title`、`content_text`、`date_modified`、`tags` を持ち、更新日時の新しい順に最大 50 件です。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=ja-JP"
```

## OpenAPI

`GET /api/v1/openapi.json` と `GET /api/v1/openapi.yaml` は完全な OpenAPI 3.0.3 仕様を返します（`data` は仕様オブジェクト / YAML テキスト）。匿名で利用できます。

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Webhook

`webhooks:manage` が必要です。購読はキーの所有アカウントに属し、存在しない購読と他人の購読はどちらも `404` です。

| メソッドとパス | ボディ | `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`（`id`、`url`、`events`、`description`、`active`、`createdAt`、`updatedAt`、`lastDeliveryAt`、`lastStatus`） |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201：`item`、`secret`（一度だけ）、`events`、`signatureHeader`、`signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` は解決可能な公開 `http(s)` URL である必要があります。ループバック、プライベート、リンクローカル、解決不能なホストは `400 url_blocked`。
- `events`：`content.updated`、`doc.created`、`doc.updated`、`doc.deleted`、`resource.created`、`announcement.created`、`*`。既定は `["content.updated"]`、購読は最大 50 件。
- 配信ヘッダー `X-MCSOG-Signature: sha256=<hex>`、値は `HMAC-SHA256(secret, rawBody)`。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## ジョブと通知

### GET /api/v1/jobs/{id}

`jobs:read` / `admin:jobs` のいずれかが必要です。`id` は `job_<16 桁の 16 進数>` 形式です。

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`：`id`、`type`、`status`（`queued`/`running`/`completed`/`failed`）、`createdAt`、`updatedAt`、`finishedAt`、`meta`、`result`、`error`、`pollAfterMs`（終了状態は `null`、それ以外は `1000`）。

### POST /api/v1/notify

`admin:notify` の Bearer キーまたは管理者サイトセッションが必要です。ボディ：`to`（必須、uid または BuildDreamsAuth ユーザー名の文字列/配列、最大 100）、`title`（必須、120 文字以内）、`body`（必須、5000 文字以内）、`from`（任意、64 文字以内、既定 `MCSOG 系统`）。

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"メンテナンス","body":"23:00 UTC にメンテナンスを開始します。","from":"MCSOG"}'
```

`data`：`accepted`、`recipients[]{uid,target,inbox,email,push}`、`missed[]`。解決できた全受信者にサイト内メッセージが届きます。メールとブラウザー通知は受信者自身の通知設定に従います。形式不正は `400 invalid_request`。

## 管理ゲートウェイ

`/api/v1/admin/*` は編集バックエンドへの JSON ゲートウェイです。`GET` には対象エリアの読み取り scope（例：`admin:docs:read`）、書き込みには対象エリアの書き込み scope（例：`admin:docs:write`）が必要です）、書き込みは `admin:notify` が必要で、編集権限チェックを通る管理者サイトセッション Cookie も利用できます。書き込みは任意の `Idempotency-Key` に対応し（24 時間同じ結果を再生、同じキーで異なる内容は `409 idempotency_key_reused`）、レスポンスに `X-Request-Id` を含みます。

ルートグループ：`state`、`i18n`、`text`、`docs`（`source`、`preview`、作成・更新・削除、`flag`、`order`、`conflicts`）、`themes`、`plugins`、`nav`、`footer`、`image`、`cover`、`blocks`、`ads`、`timeline`、`crawler`（`status`、`run`、`translate`、`stream`）、および `POST /api/v1/notify`。各リクエストボディとレスポンスは `/api/v1/openapi.json` を参照してください。

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"ja-JP"}'
```

## API キー管理（サイトセッション）

ログイン済みのサイト Cookie セッションのみを受け付け、そのアカウント自身のキーだけを操作できます。他人のキーと存在しないキーはどちらも `404` です。

| メソッドとパス | ボディ | 説明 |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`、`data.isAdmin`、`data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | 作成。`data` は `{item, key}`、平文は一度だけ |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | 名前・権限の変更 |
| `POST /api/v1/api-keys/{id}/reset` | — | 平文を再発行し無効化・期限切れを解除。旧平文は即時無効 |
| `POST /api/v1/api-keys/{id}/toggle` | — | 有効 ↔ 無効。期限切れは `409` |
| `DELETE /api/v1/api-keys/{id}` | — | 削除 |

`status` は `active`、`disabled`、`expired`。`permissions` は同じ呼び出し元の `GET /api/v1/api-keys` が返す `data.permissions` の scope だけを指定でき、それ以外は `403` で拒否されます。権限変更は即時反映されます。
