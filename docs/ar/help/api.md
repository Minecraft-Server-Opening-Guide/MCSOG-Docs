---
title: دليل REST API v1
slug: api
updated: 2026-12-15
---

يوفّر MCSOG REST API v1 الوثائق، وكتالوج التنزيلات، والبحث، والإحصاءات، والخط الزمني لإصدارات Minecraft، والمساهمين، وبيانات التوافق، والخلاصات، وWebhooks، ومتابعة المهام، ونقاط الإدارة. جميع الاستجابات بصيغة JSON.

- Base URL: `https://mcsog.ndpreforged.com`
- OpenAPI: `GET /api/v1/openapi.json` و`GET /api/v1/openapi.yaml`
- التنزيلات بيانات وصفية وروابط خارجية فقط (`policy: "links-only"`)؛ الموقع لا يخزّن الملفات ولا يمرّرها.

## المصادقة

نقاط القراءة العامة تقبل الطلبات المجهولة؛ وعند إرسال مفتاح API تُفحص صلاحيات scope الخاصة به ويُطبَّق حدّ طلبات أعلى.

1. سجّل الدخول وافتح **الإعدادات → API**.
2. اختر **إنشاء مفتاح API**، وحدّد الاسم والصلاحيات ومدة الصلاحية (`30m`، `1d`، `7d`، `14d`، `30d`، `never`).
3. المفتاح النصي (`mcsog_ak_<48 hex>`) يُعرض مرة واحدة فقط عند الإنشاء أو إعادة التعيين؛ احفظه فورًا.

نافذة الإنشاء والتعديل تعرض فقط الصلاحيات المتاحة لحسابك حاليًا؛ غير المتاح لا يظهر ويُرفض من الخادم أيضًا.

```http
Authorization: Bearer mcsog_ak_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json
```

بدون `Authorization` يُعامل الطلب على النقاط العامة كمجهول. المفتاح غير الصالح أو المنتهي أو المعطّل أو سيئ الصيغة يعيد `401` دائمًا دون الرجوع إلى الوضع المجهول. تقبل `/api/v1/admin/*` أيضًا ملف تعريف جلسة مشرف يجتاز فحص صلاحية التحرير؛ ولا تستخدم بقية النقاط مصادقة الكوكيز.

| Scope | الغرض |
| --- | --- |
| `docs:read` | قائمة الوثائق وتفاصيلها وOpenAPI |
| `downloads:read` | الكتالوج والتفاصيل والملفات وروابط التنزيل |
| `search:read` | البحث الموحّد |
| `stats:read` | الإحصاءات العامة |
| `timeline:read` | الخط الزمني لإصدارات Minecraft |
| `contributors:read` | المساهمون |
| `meta:read` | أحدث إصدارات الأنوية ومصفوفة التوافق |
| `feeds:read` | JSON Feed |
| `webhooks:manage` | إدارة اشتراكات Webhook الخاصة بك |
| `jobs:read` | متابعة المهام الطويلة |
| `admin:docs:read` | قراءة المستندات والمعاينة |
| `admin:docs:write` | إنشاء المستندات وتعديلها وترتيبها وحذفها |
| `admin:state` | قراءة حالة المحرر |
| `admin:i18n` | قراءة نصوص الواجهة |
| `admin:config` | إدارة إعدادات محتوى الموقع (التنقل / التذييل / الإعلانات / الكتل / النصوص) |
| `admin:images` | رفع الصور وإدارتها |
| `admin:covers` | إدارة الأغلفة |
| `admin:timeline` | إدارة المخطط الزمني للإصدارات |
| `admin:themes` | إدارة القوالب |
| `admin:plugins` | إدارة الإضافات |
| `admin:crawler` | إدارة مهام الزاحف |
| `admin:jobs` | عرض مهام الإدارة |
| `admin:notify` | إرسال إشعارات الموقع |

## الغلاف والأخطاء

النجاح: `{ "status": "success", "data": { } }`

الخطأ: `{ "status": "error", "message": "该 API Key 缺少所需权限：downloads:read", "code": "insufficient_scope" }`

| HTTP | `code` | المعنى |
| --- | --- | --- |
| 400 | `invalid_request` / `invalid_query` / `invalid_type` / `invalid_part` / `invalid_slug` / `invalid_kind` / `invalid_edition` / `missing_q` / `invalid_json` | معامل أو JSON غير صالح |
| 400 | `url_blocked` / `events_invalid` / `events_required` / `description_too_long` | مدخلات Webhook غير صالحة |
| 401 | `authentication_required` / `invalid_api_key` / `key_expired` / `key_disabled` | المفتاح مفقود أو غير قابل للاستخدام |
| 403 | `insufficient_scope` / `permission_denied` | نقص scope أو الصلاحية |
| 404 | `not_found` | المورد غير موجود |
| 405 | `method_not_allowed` | الطريقة غير مسموحة |
| 409 | `too_many_webhooks` / `conflict` / `request_in_progress` | حد الاشتراكات أو تعارض كتابة إدارية |
| 429 | `rate_limited` | تجاوز حد الطلبات |
| 500 / 502 | `server_error` / `upstream_failed` / `storage_unavailable` | فشل الخادم أو المصدر |

تحتوي استجابات القوائم في `data` على `items` و`total` و`nextOffset`؛ القيمة `null` لـ `nextOffset` تعني عدم وجود صفحة تالية.

## الترقيم والحدود والتخزين المؤقت

- `limit` و`offset` (بدءًا من 0). `docs` و`downloads`: من 1 إلى 100، الافتراضي 20؛ `search`: من 1 إلى 50، الافتراضي 20.
- كل استجابة v1 تحمل `X-RateLimit-Limit` و`X-RateLimit-Remaining` و`X-RateLimit-Reset` (ثواني Unix). النافذة ثابتة 60 ثانية: تُحسب الطلبات المجهولة لكل IP، والمصادَقة لكل معرّف مفتاح.

| الفئة | طلب/دقيقة | تنطبق على |
| --- | --- | --- |
| `anonymous` | 30 | طلبات بلا مفتاح |
| `read` | 120 | مفاتيح بصلاحيات قراءة فقط |
| `manage` | 120 | مفاتيح تحمل `webhooks:manage` |
| `jobs` | 120 | مفاتيح تحمل `jobs:read` |
| `admin_read` | 300 | GET بمفتاح `admin:*` وGET جلسة المشرف |
| `admin_write` | 120 | الطلبات غير GET بمفتاح `admin:*` أو جلسة المشرف |

عند التجاوز يعيد `429` (`code: "rate_limited"`) مع ترويسة `Retry-After` بالثواني. ترسل نقاط القراءة العامة `Cache-Control: public, max-age=…` و`ETag` (docs/downloads/search 300 ثانية، stats 60، timeline 3600، contributors 600، meta 600، feeds 300، OpenAPI 3600). أرسل `If-None-Match: "<etag>"` للحصول على `304`. الأخطاء والكتابة تستخدم `no-store`.

## نظرة عامة على النقاط

| الطريقة والمسار | Scope | الوصف |
| --- | --- | --- |
| `GET /api/v1/docs` | `docs:read` (يُسمح بالمجهول) | قائمة/بحث الوثائق |
| `GET /api/v1/docs/{type}/{slug}` | `docs:read` (يُسمح بالمجهول) | تفاصيل وثيقة |
| `GET /api/v1/downloads` | `downloads:read` (يُسمح بالمجهول) | كتالوج الموارد مع روابط التنزيل |
| `GET /api/v1/downloads/{part}/{slug}` | `downloads:read` (يُسمح بالمجهول) | تفاصيل مورد مع الملفات والروابط |
| `GET /api/v1/downloads/{part}/{slug}/files` | `downloads:read` (يُسمح بالمجهول) | الملفات والتجزئات والمرايا |
| `GET /api/v1/search` | `search:read` (يُسمح بالمجهول) | بحث موحّد في الوثائق والموارد |
| `GET /api/v1/stats` | `stats:read` (يُسمح بالمجهول) | إحصاءات عامة |
| `GET /api/v1/timeline` | `timeline:read` (يُسمح بالمجهول) | الخط الزمني Java/Bedrock |
| `GET /api/v1/contributors` | `contributors:read` (يُسمح بالمجهول) | المساهمون |
| `GET /api/v1/meta/versions` | `meta:read` (يُسمح بالمجهول) | أحدث إصدارات الأنوية والتوافق |
| `GET /api/v1/feeds/json` | `feeds:read` (يُسمح بالمجهول) | JSON Feed |
| `GET /api/v1/openapi.json` / `.yaml` | `docs:read` (يُسمح بالمجهول) | مواصفة OpenAPI |
| `GET /api/v1/webhooks` | `webhooks:manage` | قائمة Webhooks الخاصة بك |
| `POST /api/v1/webhooks` | `webhooks:manage` | إنشاء Webhook |
| `GET /api/v1/webhooks/{id}` | `webhooks:manage` | قراءة Webhook تملكه |
| `DELETE /api/v1/webhooks/{id}` | `webhooks:manage` | حذف Webhook تملكه |
| `GET /api/v1/jobs/{id}` | `jobs:read` / `admin:jobs` | حالة مهمة طويلة |
| `POST /api/v1/notify` | `admin:notify` | إرسال إشعار داخل الموقع |
| `ANY /api/v1/admin/*` | `admin:*` | بوابة الإدارة |
| `/api/v1/api-keys*` | جلسة الموقع | إدارة مفاتيح API الخاصة بك |

## الوثائق

`GET /api/v1/docs` — المعاملات: `type` (`tutorials` افتراضي، `help`، `news`)، `lang`، `q`، `limit`، `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs?type=help&lang=ar&limit=2"
```

`data`: `type`، `lang`، `q`، `fallback`، `total`، `nextOffset`، `items[]` (فيها `slug`، `title`، `cat`، `level`، `order`، `minutes`، `tags`، `mc`، `updated`، `lang`، `fallback`).

`GET /api/v1/docs/{type}/{slug}` — المسار: `type`، `slug`؛ الاستعلام: `lang`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/docs/help/edit-mode?lang=ar"
```

`data`: `type`، `slug`، `requestedLang`، `lang`، `fallback`، `title`، `meta`، `markdown`، `html`، `toc`. الوثيقة غير الموجودة تعيد `404 not_found`.

## التنزيلات

تأتي البيانات من الكتالوج ومخزن الملفات والمصدر المباشر، وهي نفس مصادر صفحة التنزيل في الموقع. الروابط تشير مباشرة إلى المصدر الرسمي أو المرايا.

- `part`: `modrinth`، `mcdr`، `bedrock`، `beaddons`، `cores`، `tools`.
- حقول المورد: `id`، `slug`، `name`، `summary`، `icon`، `part`، `kind`، `edition`، `latestVersion`، `latestPublished`، `versions`، `loaders`، `platforms`، `tags`، `size`، `fileCount`، `downloads`، `updated`، `links`، `policy`.
- `links`: `page`، `source`، `repository`، `wiki`، `homepage`، `catalogue`، `downloads[]`.
- DownloadLink: `version`، `filename`، `url`، `size`، `sha1`، `sha256`، `published`، `official`، `loaders`، `game_versions`، `mirrors[]{name,url,official}`.
- DownloadFile: `version`، `filename`، `size`، `sha256`، `sha1`، `sha512`، `published`، `official`، `url`، `page`، `loaders`، `game_versions`، `platforms`، `mirrors[]`.
- `latestVersion` هو إصدار أحدث ملف منشور من الملفات المحلولة فعليًا. تُحسب `versions` و`loaders` و`platforms` و`size` و`fileCount` بدمج الملفات المحلولة مع بيانات توافق الكتالوج. تعرض القوائم أحدث 10 روابط في `links.downloads`؛ أما التفاصيل وfiles فتعيدان قائمة الملفات الكاملة.

### GET /api/v1/downloads

المعاملات: `part`، `kind` (`plugins`/`mods`/`datapacks`)، `loader`، `platform`، `version`، `edition` (`java`/`bedrock`)، `q`، `limit`، `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads?part=modrinth&kind=plugins&limit=2"
```

`data`: `policy: "links-only"`، `part`، `filters`، `total`، `nextOffset`، `items[]`. كل عنصر يحمل `links.downloads` بروابط مباشرة ومرايا.

### GET /api/v1/downloads/{part}/{slug}

المسار: `part`، `slug` (المعرّف أو slug)؛ الاستعلام: `lang` (`zh` افتراضي، `en`).

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer?lang=en"
```

`data`: `{policy, part, item}`. إضافة إلى حقول القائمة، يحتوي `item` على `description` و`documentation` و`license` و`filesSource` و`files[]` (قائمة DownloadFile كاملة) و`links` مع `downloads[]` الكاملة. إن وُجد المورد في part آخر يكون `data.part` هو ذلك القسم.

### GET /api/v1/downloads/{part}/{slug}/files

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/downloads/modrinth/veinminer/files"
```

`data`: `policy`، `part`، `id`، `slug`، `source` (`store`/`cache`/`live`/`release`/`row`)، `total`، `latestVersion`، `files[]`، `links`. كل ملف يحمل `url` و`official` و`mirrors[]` ومجاميع التحقق.

## البحث والبيانات الوصفية

### GET /api/v1/search

المعاملات: `q` (مطلوب، ≤100 حرف)، `type` (`all` افتراضي، `docs`، `tutorials`، `help`، `news`، `resources`)، `lang`، `limit` (1–50)، `offset`.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/search?q=server&type=all&lang=ar&limit=5"
```

`data`: `q`، `type`، `lang`، `total`، `nextOffset`، `items[]`. نتائج الوثائق: `source: "docs"`، `type`، `slug`، `title`، `summary`، `lang`، `fallback`، `updated`، `path`، `tags`. نتائج الموارد: `source: "resource"`، `part`، `kind`، `slug`، `title`، `summary`، `icon`، `tags`، `latestVersion`، `updated`، `path`.

### GET /api/v1/stats

`data`: `tutorials`، `resources`، `updatedLast7Days`، `catalog`، `synced`، `updated`، `crawl{state,running,updated}`.

### GET /api/v1/timeline

`data`: `source` (`/wiki/versions`)، `note`، `java[]`، `bedrock[]`، `total`. كل عنصر: `version`، `platform`، `released`، `type`، `lts`، `cross`، `eol`، `eolKnown`، `highlights{zh,en}`. لا تحتوي بيانات الخط الزمني المحلية حقل EOL، لذا `eol` تساوي `null` و`eolKnown` تساوي `false`.

### GET /api/v1/contributors

`data`: `items`، `total`، `source`. عند تعذّر المصدر يعيد `502 upstream_failed`.

### GET /api/v1/meta/versions

`data`: `cores[]`، `matrix{}`، `total`. كل نواة: `id`، `name`، `edition`، `latestVersion`، `latestPublished`، `versionCount`، `versions[]` (حتى 20)؛ و`matrix[id]`: `edition`، `latestVersion`، `versions[]`.

### GET /api/v1/feeds/json

الاستعلام: `lang`. `data`: `version` (JSON Feed 1.1)، `title`، `home_page_url`، `feed_url`، `description`، `language`، `items[]`، `total`. العناصر: `id`، `url`، `title`، `content_text`، `date_modified`، `tags`، الأحدث أولًا وبحد أقصى 50.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/feeds/json?lang=ar"
```

## OpenAPI

يعيد `GET /api/v1/openapi.json` و`GET /api/v1/openapi.yaml` مواصفة OpenAPI 3.0.3 كاملة (`data` كائن المواصفة أو نص YAML). متاح للوصول المجهول.

```bash
curl -s "https://mcsog.ndpreforged.com/api/v1/openapi.json" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['info'])"
```

## Webhooks

يتطلب `webhooks:manage`. الاشتراكات تابعة لحساب مالك المفتاح؛ الاشتراك غير الموجود أو التابع لغيرك يعيد `404`.

| الطريقة والمسار | الجسم | `data` |
| --- | --- | --- |
| `GET /api/v1/webhooks` | — | `{items[], total}`؛ العنصر: `id`، `url`، `events`، `description`، `active`، `createdAt`، `updatedAt`، `lastDeliveryAt`، `lastStatus` |
| `POST /api/v1/webhooks` | `{url, events?, description?}` | 201: `item`، `secret` (مرة واحدة)، `events`، `signatureHeader`، `signatureAlgorithm` |
| `GET /api/v1/webhooks/{id}` | — | `{item}` |
| `DELETE /api/v1/webhooks/{id}` | — | `{id, deleted: true}` |

- يجب أن يكون `url` عنوان `http(s)` عامًا قابلًا للحل؛ عناوين loopback والشبكات الخاصة وlink-local وغير القابلة للحل تعيد `400 url_blocked`.
- `events`: `content.updated`، `doc.created`، `doc.updated`، `doc.deleted`، `resource.created`، `announcement.created`، `*`. الافتراضي `["content.updated"]`؛ بحد أقصى 50 اشتراكًا.
- ترسل التسليمات `X-MCSOG-Signature: sha256=<hex>` وقيمته `HMAC-SHA256(secret, rawBody)`.

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/webhooks" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/mcsog","events":["content.updated","doc.updated"],"description":"site updates"}'
```

## المهام والإشعارات

### GET /api/v1/jobs/{id}

يتطلب أيًا من `jobs:read` / `admin:jobs`. صيغة `id` هي `job_<16 hex>`؛ والمعرّف غير الموجود يعيد `404 not_found`.

```bash
curl -s -H "Authorization: Bearer $MCSOG_API_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/jobs/job_0123456789abcdef"
```

`data`: `id`، `type`، `status` (`queued`/`running`/`completed`/`failed`)، `createdAt`، `updatedAt`، `finishedAt`، `meta`، `result`، `error`، `pollAfterMs` (`null` في الحالة النهائية وإلا `1000`).

### POST /api/v1/notify

يتطلب مفتاح Bearer بصلاحية `admin:notify` أو جلسة مشرف. الجسم: `to` (مطلوب؛ نص أو مصفوفة من uid أو أسماء BuildDreamsAuth، حتى 100)، `title` (مطلوب، ≤120)، `body` (مطلوب، ≤5000)، `from` (اختياري، ≤64، الافتراضي `MCSOG 系统`).

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/notify" \
  -H "Authorization: Bearer $MCSOG_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":["uid-or-username"],"title":"إشعار صيانة","body":"تبدأ الصيانة الساعة 23:00 UTC.","from":"MCSOG"}'
```

`data`: `accepted`، `recipients[]{uid,target,inbox,email,push}`، `missed[]`. كل مستقبل تم العثور عليه يصله إشعار داخل الموقع؛ أما البريد وإشعارات المتصفح فتتبع تفضيلات كل مستقبل. المدخلات غير الصالحة تعيد `400 invalid_request`.

## بوابة الإدارة

`/api/v1/admin/*` بوابة JSON لواجهة التحرير: `GET` يتطلب scope القراءة للمنطقة المعنية (مثل `admin:docs:read`)، والكتابة تتطلب scope الكتابة للمنطقة (مثل `admin:docs:write`))، والكتابة تحتاج `admin:notify`؛ كما تُقبل جلسة مشرف بكوكيز تجتاز فحص صلاحية التحرير. تدعم الكتابات `Idempotency-Key` اختياريًا (إعادة نفس الاستجابة 24 ساعة؛ إعادة استخدام المفتاح بجسم مختلف تعيد `409 idempotency_key_reused`)، وتحتوي الاستجابات على `X-Request-Id`.

مجموعات المسارات: `state`، `i18n`، `text`، `docs` (`source`، `preview`، إنشاء/تحديث/حذف، `flag`، `order`، `conflicts`)، `themes`، `plugins`، `nav`، `footer`، `image`، `cover`، `blocks`، `ads`، `timeline`، `crawler` (`status`، `run`، `translate`، `stream`)، إضافة إلى `POST /api/v1/notify`. راجع `/api/v1/openapi.json` لكل أجسام الطلبات والحقول.

```bash
curl -s -H "Authorization: Bearer $MCSOG_ADMIN_KEY" \
  "https://mcsog.ndpreforged.com/api/v1/admin/state"
```

```bash
curl -s -X POST "https://mcsog.ndpreforged.com/api/v1/admin/docs/preview" \
  -H "Authorization: Bearer $MCSOG_ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"markdown":"# Hello","lang":"ar"}'
```

## إدارة مفاتيح API (جلسة الموقع)

تقبل هذه النقاط جلسة كوكيز مسجّلة الدخول فقط، وتتعامل مع مفاتيح صاحب الحساب وحده؛ مفتاح شخص آخر والمفتاح غير الموجود كلاهما يعيد `404`.

| الطريقة والمسار | الجسم | الوصف |
| --- | --- | --- |
| `GET /api/v1/api-keys` | — | `data.items[]{id,name,permissions,status,createdAt,expiresAt}`، `data.isAdmin`، `data.permissions[]` |
| `POST /api/v1/api-keys` | `{name, permissions[], ttl}` | إنشاء؛ `data` = `{item, key}` والمفتاح النصي يُعرض مرة واحدة |
| `PUT /api/v1/api-keys/{id}` | `{name?, permissions[]?}` | تعديل الاسم و/أو الصلاحيات |
| `POST /api/v1/api-keys/{id}/reset` | — | إعادة توليد المفتاح ورفع التعطيل/الانتهاء؛ القديم يتوقف فورًا |
| `POST /api/v1/api-keys/{id}/toggle` | — | تفعيل ↔ تعطيل؛ المنتهي يعيد `409` |
| `DELETE /api/v1/api-keys/{id}` | — | حذف |

`status` هي `active` أو `disabled` أو `expired`. لا يجوز أن يحتوي `permissions` إلا على scope من `data.permissions` التي يعيدها `GET /api/v1/api-keys` لنفس المستدعي؛ غيرها يُرفض (`403`). تسري تغييرات الصلاحيات فورًا.
