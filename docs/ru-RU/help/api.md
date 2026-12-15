---
title: Руководство по REST API v1
slug: api
updated: 2026-12-15
---

MCSOG REST API v1 предоставляет документацию, каталог загрузок, поиск, статистику, хронологию версий, участников, сведения о совместимости, фиды, вебхуки, опрос заданий и административные эндпоинты. Все ответы — JSON.

- Base URL: `https://mcsog.ndpreforged.com`
- OpenAPI: `GET /api/v1/openapi.json`, `GET /api/v1/openapi.yaml`
- Загрузки содержат только метаданные и внешние ссылки (`policy: "links-only"`); сайт не хранит файлы и не проксирует их.

## Аутентификация

Публичные эндпоинты чтения доступны анонимно; с API-ключом проверяются его scope и действует более высокий лимит запросов.

1. Войдите на сайт и откройте **Настройки → API**.
2. Нажмите **Создать API-ключ**, укажите имя, разрешения и срок действия (`30m`, `1d`, `7d`, `14d`, `30d`, `never`).
3. Открытый ключ (`mcsog_ak_<48 hex>`) показывается один раз при создании/сбросе. Сохраните его сразу.

В диалоге создания показываются только разрешения, доступные текущему аккаунту; недоступные не отображаются и отклоняются сервером.

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

Без заголовка `Authorization` публичный запрос считается анонимным. Неверный, просроченный, отключённый или некорректный ключ всегда даёт `401`, без перехода к анонимному режиму. `/api/v1/admin/*` также принимает cookie-сессию администратора, прошедшую проверку права редактирования; остальные эндпоинты cookie-аутентификацию не используют.

| Scope | Назначение |
| --- | --- |
| `docs:read` | Список и содержимое документации, OpenAPI |
| `downloads:read` | Каталог, карточка, файлы и ссылки загрузок |
| `search:read` | Единый поиск |
| `stats:read` | Публичная статистика |
| `timeline:read` | Хронология версий Minecraft |
| `contributors:read` | Участники |
| `meta:read` | Последние версии ядер и матрица совместимости |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | Управление своими вебхуками |
| `jobs:read` | Опрос длительных заданий |
| `admin:docs:read` | Читать документы и предпросмотр |
| `admin:docs:write` | Создавать, изменять, сортировать и удалять документы |
| `admin:state` | Читать состояние редактора |
| `admin:i18n` | Читать тексты интерфейса |
| `admin:config` | Управлять настройками контента сайта (навигация / подвал / реклама / блоки / тексты) |
| `admin:images` | Загружать и управлять изображениями |
| `admin:covers` | Управлять обложками |
| `admin:timeline` | Управлять хронологией версий |
| `admin:themes` | Управлять темами |
| `admin:plugins` | Управлять плагинами |
| `admin:crawler` | Управлять задачами краулера |
| `admin:jobs` | Просматривать задачи администратора |
| `admin:notify` | Отправлять уведомления на сайте |

## Обёртка и ошибки

Успех: `{ "status": "success", "data": { } }`

Ошибка: `{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | Значение |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | Неверный параметр или JSON |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | Неверные данные вебхука |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | Ключ отсутствует или непригоден |
| 403 | `insufficient_scope` / `permission_denied` | Не хватает scope или прав |
| 404 | `not_found` | Ресурс не найден |
| 405 | `method_not_allowed` | Метод не поддерживается |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | Лимит подписок или конфликт записи |
| 429 | `rate_limited` | Превышен лимит |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | Сбой сервера или источника |

В списках `data` содержит `items`, `total`, `nextOffset`; `nextOffset: null` означает отсутствие следующей страницы.

## Пагинация, лимиты и кеширование

- `limit`, `offset` (с 0). Для `docs` и `downloads`: 1–100, по умолчанию 20; для `search`: 1–50, по умолчанию 20.
- Каждый ответ v1 содержит `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (Unix-секунды). Окно — фиксированные 60 секунд; анонимные запросы считаются по IP, запросы с ключом — по ID ключа.

| Уровень | Запросов/мин | Для чего |
| --- | --- | --- |
| `anonymous` | 30 | Без ключа |
| `read` | 120 | Ключи только с read-scope |
| `manage` | 120 | Ключи с `webhooks:manage` |
| `jobs` | 120 | Ключи с `jobs:read` |
| `admin_read` | 300 | GET с ключом `admin:*`, GET сессии администратора |
| `admin_write` | 120 | Не-GET с `admin:*`, не-GET сессии администратора |

При превышении возвращается `429` (`code: "rate_limited"`) и `Retry-After` в секундах. Публичные чтения отдают `Cache-Control: public, max-age=…` и `ETag` (docs/downloads/search 300 с, stats 60, timeline 3600, contributors 600, meta 600, feeds 300, OpenAPI 3600). С `If-None-Match: "<etag>"` можно получить `304`. Ошибки и записи — `no-store`.

## Обзор эндпоинтов

| Метод и путь | Scope | Назначение |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read` (можно анонимно) | Список/поиск документов |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read` (можно анонимно) | Документ |
| `GET /api/v1/downloads` | `downloads:read` (можно анонимно) | Каталог ресурсов со ссылками |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read` (можно анонимно) | Карточка ресурса с файлами и ссылками |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read` (можно анонимно) | Файлы, хеши и зеркала |
| `GET /api/v1/search` | `search:read` (можно анонимно) | Единый поиск по документам и ресурсам |
| `GET /api/v1/stats` | `stats:read` (можно анонимно) | Публичная статистика |
| `GET /api/v1/timeline` | `timeline:read` (можно анонимно) | Хронология Java/Bedrock |
| `GET /api/v1/contributors` | `contributors:read` (можно анонимно) | Участники |
| `GET /api/v1/meta/versions` | `meta:read` (можно анонимно) | Версии ядер и матрица совместимости |
| `GET /api/v1/feeds/json` | `feeds:read` (можно анонимно) | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read` (можно анонимно) | Спецификация OpenAPI |
| `GET /api/v1/webhooks` | `webhooks:manage` | Список своих вебхуков |
| `POST /api/v1/webhooks` | `webhooks:manage` | Создать вебхук |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | Получить свой вебхук |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | Удалить свой вебхук |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | Статус задания |
| `POST /api/v1/notify` | `admin:notify` | Внутренние уведомления |
| `ANY /api/v1/admin/*` | `admin:*` | Административный шлюз |
| `/api/v1/api-keys*` | Сессия сайта | Управление своими API-ключами |

## Документация

`GET /api/v1/docs` — параметры: `type` (`tutorials` по умолчанию, `help`, `news`), `lang`, `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=ru-RU&limit=2"
```

`data`: `type`, `lang`, `q`, `fallback`, `total`, `nextOffset`, `items[]` (`slug`, `title`, `cat`, `level`, `order`, `minutes`, `tags`, `mc`, `updated`, `lang`, `fallback`).

`GET /api/v1/docs/{type}/{slug}` — путь: `type`, `slug`; запрос: `lang`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=ru-RU"
```

`data`: `type`, `slug`, `requestedLang`, `lang`, `fallback`, `title`, `meta`, `markdown`, `html`, `toc`. Если документа нет — `404 not_found`.

## Загрузки

Данные берутся из каталога, файлового хранилища и живого источника (как на веб-странице загрузок). Ссылки ведут напрямую на официальный источник или зеркала.

- `part`: `modrinth`, `mcdr`, `bedrock`, `beaddons`, `cores`, `tools`.
- Поля ресурса: `id`, `slug`, `name`, `summary`, `icon`, `part`, `kind`, `edition`, `latestVersion`, `latestPublished`, `versions`, `loaders`, `platforms`, `tags`, `size`, `fileCount`, `downloads`, `updated`, `links`, `policy`.
- `links`: `page`, `source`, `repository`, `wiki`, `homepage`, `catalogue`, `downloads[]`.
- DownloadLink: `version`, `filename`, `url`, `size`, `sha1`, `sha256`, `published`, `official`, `loaders`, `game_versions`, `mirrors[]{name,url,official}`.
- DownloadFile: `version`, `filename`, `size`, `sha256`, `sha1`, `sha512`, `published`, `official`, `url`, `page`, `loaders`, `game_versions`, `platforms`, `mirrors[]`.
- `latestVersion` — версия самого свежего опубликованного файла из фактически полученных. `versions`, `loaders`, `platforms`, `size`, `fileCount` считаются по файлам вместе с данными совместимости каталога. В списке `links.downloads` содержит 10 последних ссылок; карточка и files возвращают полный список файлов.

### GET /api/v1/downloads

Параметры: `part`, `kind` (`plugins`/`mods`/`datapacks`), `loader`, `platform`, `version`, `edition` (`java`/`bedrock`), `q`, `limit`, `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`: `policy: "links-only"`, `part`, `filters`, `total`, `nextOffset`, `items[]`. У каждого элемента есть `links.downloads` с прямыми ссылками и зеркалами.

### GET /api/v1/downloads/{part}/{slug}

Путь: `part`, `slug` (slug или id); запрос: `lang` (`zh` по умолчанию, `en`).

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=en"
```

`data`: `{policy, part, item}`. Помимо полей списка, `item` содержит `description`, `documentation`, `license`, `filesSource`, `files[]` (полный список DownloadFile) и `links` с полным `downloads[]`. Если ресурс найден в другом `part`, он указан в `data.part`.

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`: `policy`, `part`, `id`, `slug`, `source` (`store`/`cache`/`live`/`release`/`row`), `total`, `latestVersion`, `files[]`, `links`. Каждый файл содержит `url`, `official`, `mirrors[]` и контрольные суммы.

## Поиск и метаданные

### GET /api/v1/search

Параметры: `q` (обязателен, ≤100 символов), `type` (`all` по умолчанию, `docs`, `tutorials`, `help`, `news`, `resources`), `lang`, `limit` (1–50), `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=ru-RU&limit=5"
```

`data`: `q`, `type`, `lang`, `total`, `nextOffset`, `items[]`. Документы: `source: "docs"`, `type`, `slug`, `title`, `summary`, `lang`, `fallback`, `updated`, `path`, `tags`. Ресурсы: `source: "resource"`, `part`, `kind`, `slug`, `title`, `summary`, `icon`, `tags`, `latestVersion`, `updated`, `path`.

### GET /api/v1/stats

`data`: `tutorials`, `resources`, `updatedLast7Days`, `catalog`, `synced`, `updated`, `crawl{state,running,updated}`.

### GET /api/v1/timeline

`data`: `source` (`/wiki/versions`), `note`, `java[]`, `bedrock[]`, `total`. Элементы: `version`, `platform`, `released`, `type`, `lts`, `cross`, `eol`, `eolKnown`, `highlights{zh,en}`. В локальных данных нет EOL, поэтому `eol` равен `null`, а `eolKnown` — `false`.

### GET /api/v1/contributors

`data`: `items`, `total`, `source`. При недоступности источника — `502 upstream_failed`.

### GET /api/v1/meta/versions

`data`: `cores[]`, `matrix{}`, `total`. Каждое ядро: `id`, `name`, `edition`, `latestVersion`, `latestPublished`, `versionCount`, `versions[]` (до 20); `matrix[id]`: `edition`, `latestVersion`, `versions[]`.

### GET /api/v1/feeds/json

Запрос: `lang`. `data`: `version` (JSON Feed 1.1), `title`, `home_page_url`, `feed_url`, `description`, `language`, `items[]`, `total`. Элементы: `id`, `url`, `title`, `content_text`, `date_modified`, `tags`, сначала новые, максимум 50.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=ru-RU"
```

## OpenAPI

`GET /api/v1/openapi.json` и `GET /api/v1/openapi.yaml` возвращают полную спецификацию OpenAPI 3.0.3 (`data` — объект спецификации или YAML-текст). Доступно анонимно.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Вебхуки

Требуется `webhooks:manage`. Подписки принадлежат владельцу ключа; чужие и несуществующие подписки одинаково возвращают `404`.

| Метод и путь | Тело | `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`; элемент: `id`, `url`, `events`, `description`, `active`, `createdAt`, `updatedAt`, `lastDeliveryAt`, `lastStatus` |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201: `item`, `secret` (один раз), `events`, `signatureHeader`, `signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- `url` — разрешимый публичный `http(s)` адрес; loopback, частные, link-local и неразрешимые хосты дают `400 url_blocked`.
- `events`: `content.updated`, `doc.created`, `doc.updated`, `doc.deleted`, `resource.created`, `announcement.created`, `*`. По умолчанию `["content.updated"]`; не более 50 подписок.
- Доставка содержит `X-MCSOG-Signature: sha256=<hex>`, значение — `HMAC-SHA256(secret, rawBody)`.

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## Задания и уведомления

### GET /api/v1/jobs/{id}

Нужен любой из `jobs:read` / `admin:jobs`. `id` формата `job_<16 hex>`; неизвестный id — `404 not_found`.

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`: `id`, `type`, `status` (`queued`/`running`/`completed`/`failed`), `createdAt`, `updatedAt`, `finishedAt`, `meta`, `result`, `error`, `pollAfterMs` (`null` в терминальном состоянии, иначе `1000`).

### POST /api/v1/notify

Нужен Bearer-ключ `admin:notify` или сессия администратора. Тело: `to` (обязательно; строка или массив uid / имён BuildDreamsAuth, до 100), `title` (обязательно, ≤120), `body` (обязательно, ≤5000), `from` (необязательно, ≤64, по умолчанию `MCSOG 系统`).

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"Обслуживание","body":"Обслуживание начнётся в 23:00 UTC.","from":"MCSOG"}'
```

`data`: `accepted`, `recipients[]{uid,target,inbox,email,push}`, `missed[]`. Все найденные получатели получают сообщение на сайте; email и push зависят от их собственных настроек уведомлений. Неверные данные — `400 invalid_request`.

## Административный шлюз

`/api/v1/admin/*` — JSON-шлюз к редактору: `GET` требует scope чтения соответствующей области (например, `admin:docs:read`), запись — scope записи области (например, `admin:docs:write`); также принимается cookie-сессия администратора с правом редактирования. Записи поддерживают необязательный `Idempotency-Key` (повтор того же ответа 24 часа; тот же ключ с другим телом — `409 idempotency_key_reused`), ответы содержат `X-Request-Id`.

Группы маршрутов: `state`, `i18n`, `text`, `docs` (`source`, `preview`, создание/обновление/удаление, `flag`, `order`, `conflicts`), `themes`, `plugins`, `nav`, `footer`, `image`, `cover`, `blocks`, `ads`, `timeline`, `crawler` (`status`, `run`, `translate`, `stream`) и `POST /api/v1/notify`. Полные тела запросов и ответы — в `/api/v1/openapi.json`.

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"ru-RU"}'
```

## Управление API-ключами (сессия сайта)

Принимается только cookie-сессия вошедшего пользователя; операции затрагивают только ключи этого аккаунта. Чужой и несуществующий ключи возвращают `404`.

| Метод и путь | Тело | Описание |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`, `data.isAdmin`, `data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | Создать; `data` = `{item, key}`, открытый ключ один раз |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | Изменить имя и/или разрешения |
| `POST /api/v1/api-keys/{id}/reset` | — | Перевыпустить ключ, снять отключение/просрочку; старый сразу недействителен |
| `POST /api/v1/api-keys/{id}/toggle` | — | Вкл ↔ выкл; просроченный даёт `409` |
| `DELETE /api/v1/api-keys/{id}` | — | Удалить |

`status`: `active`, `disabled`, `expired`. В `permissions` можно указать только scope из `data.permissions` того же ответа `GET /api/v1/api-keys`; остальные отклоняются (`403`). Изменения разрешений действуют немедленно.
