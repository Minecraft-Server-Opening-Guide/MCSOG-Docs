---
title: Plugin Development Tutorial
slug: dev-plugins
updated: 2026-12-24
---

# Plugin Development Documentation

---

## 1. Directory Structure

```
plugins/
└── My-plugin/
    ├── meta.json      元文件（必须）
    ├── index.js       入口点（必须）
    ├── src/           可选
    ├── public/        可选
    ├── page.html      可选，设置页「插件页面」打开的就是它（见 2.1）
    ├── GUIDE.md       可选，设置页「更多 → 使用指南」
    └── README.md      可选，设置页「更多 → 关于」
```

Files in `public/` are addressed with `api.asset('public/icon.svg')`; the actual path is
`/assets/plugins/<Id>/public/icon.svg`.

The three files `page.html` / `GUIDE.md` / `README.md` **do not need to be declared in meta.json**; just put them at the package root
(if `page.html` needs a different name, write that name in `settings.page`).

---

## 2. meta.json

```json
{
  "id": "",  //id
  "packagename": "",  //包名
  "version": "",  //版本号x.x.x
  "name": {  //插件名
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  },
  "description": {  //简介
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  },
  "author": "",  //作者
  "link": "",  //链接（可选）
  "dependencies": { //依赖，可选如"com.example.base": ">=1.0.0"（可选）
  },
  "settings": { //设置页「更多」菜单，可选，见 2.1
    "page": "page.html",
    "page_header": false, //页面版式开关：true 时插件页整块自定义，见 2.1 / 4.3
    "config": []
  }
}
```

### 2.1 settings: the "More" Menu on the Settings Page

Each plugin card on the settings page has a "More" button in its bottom-right corner. It **appears only when the plugin has registered something**: config items, a plugin page, or a `GUIDE.md` / `README.md` at the package root. A plugin that registers none of these gets no such button.

"More" opens four items, each shown according to its condition:

| Menu item | Condition to appear | What it does |
|---|---|---|
| Config | `settings.config` has at least one item | Opens a dialog, rendering controls item by item |
| Plugin page | `settings.page` points to HTML inside the package | Navigates to `/settings/plugins/pages/<package name>` |
| User guide | A `GUIDE.md` exists at the package root | Opens a dialog, rendered as HTML |
| About | A `README.md` exists at the package root | Opens a dialog, rendered as HTML |

The whole `settings` block is optional; the four items are independent—registering only config items without providing a page is perfectly fine.

#### Plugin Page

```json
"settings": { "page": "page.html" }
```

Writing `true` is equivalent to `page.html`. The file must actually exist in the package, or this item will not appear—an entry that opens to a 404 is worse than no entry at all.

The address is `/settings/plugins/pages/<packagename>`, **keyed by package name**, so the same link points to the same plugin on any device. The page opens inside the site in an iframe (in the same tab, not a new one), and the plugin itself decides how to lay out its contents.
When the plugin is not enabled, this address shows "Plugin not enabled" and does not render code from the package—otherwise disabling a plugin would amount to not disabling it at all.

#### Custom Page Layout `page_header`

```json
"settings": { "page": "page.html", "page_header": true }
```

`page_header` defaults to `false` and only accepts the boolean value `true`. Like `page`, it can be written in two places: inside `settings` (recommended), or at the top level of `meta.json`; if both are written, the one inside `settings` wins.
`page` and `page_header` are two independent switches: the former determines whether the page exists and whether `registerPage()` takes effect, while the latter only determines the layout. Likewise, `page` can also be written at the top level (`"page": true`).

When `page_header: true`, the entire `#mcsog-view` is handed over to the plugin's own page, and the site no longer applies its fixed format:

- **Convention-based HTML page** (`settings.page` is `true` or a filename): the site no longer outputs `.mcsog-page-body`, the `.mcsog-section-head` heading, or the bordered iframe frame; the view loses its padding, and `<iframe>` becomes the direct and only child of the view, filling the area. The page document must handle its own headings and layout.
- **A page registered with `registerPage()`**: the HTML returned by `render()` becomes the content of `#mcsog-view` verbatim, with no wrapper and no title rewriting; the view also gets the `mcsog-view--plugin-free` class, the site's default padding is zeroed, and the plugin is responsible for the entire area. The class is removed automatically after leaving the route.

If not written or written as `false`, behavior is completely unchanged. Layout styles use site variables (`--mcsog-bg-page`, `--mcsog-topbar-h`, `--mcsog-bottomnav-h`, `--mcsog-sp-48`, etc.); themes can override `.mcsog-view.mcsog-view--plugin-free` and `.mcsog-plugin-frame--free` in their own `components.css`.

#### Config Items

```json
"settings": {
  "config": [
    {
      "key": "badge",
      "type": "switch",
      "name": { "zh": "显示角标", "en": "Show badge", "zh-TW": "…", "ja-JP": "…", "ru-RU": "…", "ar": "…", "vi": "…" },
      "desc": { "zh": "在页脚加一个小标记", "en": "Adds a small mark in the footer" },
      "default": true
    }
  ]
}
```

Each config item has three required fields:

| Field | Description |
|---|---|
| `key` | Starts with a letter, `A-Z a-z 0-9 _ -`, up to 48 characters, unique within the plugin |
| `name` | Display name, a 7-language object |
| `default` | Default value; the type must match |

`desc` (description, also a 7-language object) is recommended: it is the small line of text beside the control in the dialog.

`name` / `desc` are 7-language objects. Missing languages fall back in the order current language → language primary code → `en` → `zh`, so a Chinese site should provide at least `zh` and `en`.

Available `type` values:

| type | Control | Extra fields |
|---|---|---|
| `switch` | Switch | — |
| `select` | Dropdown select | `options: [{value, label}]`, where `label` is a 7-language object |
| `text` | Single-line text | `placeholder` (7-language object, optional) |
| `textarea` | Multi-line text | `placeholder`, `rows` |
| `number` | Number | `min`, `max`, `step` |
| `range` | Two-point range (one track with two handles, returns `[low, high]`) | `min`, `max`, `step`; `default` is written as `[low, high]` |
| `color` | Color picker | — |

For `range`, `default` is a pair of numbers:

```json
{ "key": "size", "type": "range", "min": 8, "max": 64, "step": 2,
  "name": { "zh": "卡片宽度", "en": "Card width" },
  "desc": { "zh": "最小与最大之间的一个区间", "en": "A range between min and max" },
  "default": [16, 48] }
```

Reading it with `api.config.get('size')` returns `[16, 48]`, always with `low ≤ high`; reversed values, out-of-bounds values, or a single number are all clamped back into the valid range, so the plugin never receives values it cannot render. `dual` is an alias of `range`; either name works.

Values live in the reader's browser under `mcsog_plugin_config:<id>`, **following the browser and not synced across devices** (same as `api.storage`). They are written only when the reader clicks "Save"; "Restore defaults" only changes the form and does not take effect unless Save is clicked.

Reading values:

```js
const badge = api.config.get('badge')      // 没有这一项时返回 undefined
const all = api.config.all()               // { badge: true, mode: 'normal' }
const off = api.config.onChange((values) => {
  // 读者在设置页改了配置，不需要重新加载插件
})
```

#### Guide and About

Place `GUIDE.md` (user guide) and `README.md` (about) at the package root; no declaration in meta is needed. Both are converted to HTML
by the server using the site's Markdown renderer, with the same dialect as documentation pages; leading YAML front matter is stripped.

---

---

## 3. index.js

The entry point only needs to export an `activate`:

```js
export async function activate(api) {
  // 在这里注册事件、页面、API
}
```

`activate` may be async; the site waits for it to finish before continuing. It is called only once.

---

## 4. API Reference

The object received by `activate(api)`:

### 4.1 Identity

| Member | Description |
|---|---|
| `api.id` | Plugin ID (folder name) |
| `api.packagename` | Package name; used as the namespace by `provide` |
| `api.version` | Version number |
| `api.meta` | The complete meta object |
| `api.asset(rel)` | Public address of a file inside the plugin |

### 4.2 Events

```js
const off = api.on('page:ready', (payload) => {
  console.log('现在在', payload.path)
})

api.emit('my-event', { a: 1 })   // 只能被本插件自己的 on 收到
off()                            // 取消订阅
```

Events are isolated by `pluginID:eventName`; two plugins using the same event name do not interfere with each other.

**Site events**:

| Event | When it fires | payload |
|---|---|---|
| `page:ready` | Page rendering completed (including route changes) | `{ path }` |


#### Lifecycle and Site Events

In addition to a plugin's own events, the host sends two kinds of events into every active plugin's channel:

| Event | When | Payload |
|---|---|---|
| `lifecycle:loaded` | This plugin finished activating | `{ id, ms }`; `ms` includes module fetching and activate |
| `lifecycle:unloaded` | This plugin is being unregistered, before cleanup | `{ id }` |
| `lifecycle:failed` | An error was thrown during activation | `{ id, error }` |
| `site:locale` | Language switched | `{ locale }` |
| `site:auth` | Login state changed | `{ session, user, authenticated }` |
| `site:theme` | Theme switched | `{ mode, preference }` |
| `site:route` | Entered a new route | `{ path, toPath, from, fromPath }` |
| `site:route-leave` | Left the current route | `{ from, fromPath }` |

```js
export function activate(api) {
  api.on('lifecycle:loaded', ({ ms }) => api.dev.log('info', 'Done！(' + (ms / 1000).toFixed(3) + 's)'))
  api.on('lifecycle:unloaded', () => api.dev.log('info', 'Unloading...'))
  api.on('site:locale', ({ locale }) => api.dev.log('info', '语言切换 → ' + locale))
  api.on('site:auth', ({ authenticated, user }) => {
    api.dev.log('info', '登录状态 → ' + (authenticated ? (user && user.name) || '已登录' : '未登录'))
  })
}
```

`lifecycle:loaded` is emitted only after `activate` returns, so listeners registered inside `activate` will receive it.
Events starting with `site:` are site-level events forwarded by the host from the site bus; a plugin's own events (`api.emit`) do not carry that prefix, so the two sets never collide. When a plugin is stopped, the host clears all of its listeners along with it.
### 4.3 Registering Pages

```js
api.registerPage({
  path: '/tools/my-page',
  title: '我的页面',
  render() {
    return '<div class="mcsog-page-body"><h1>你好</h1></div>'
  },
  mounted(rootEl) {
    // 页面插入 DOM 后调用，可以在这里绑事件
  },
  unmounted() {
    // 页面被替换前调用，清理定时器/监听
  }
})
```

`path` overrides a static route with the same name—so **do not register paths that already exist on the site**. `render()` returns an HTML string.

`registerPage()` is constrained by the `page` switch in `meta.json`: if it is omitted or `false`, the call is ignored and returns
`false`, and the console logs `[plugin] <package name> registerPage ignored: meta.settings.page is not enabled`.
`settings.page` set to `true`, a non-empty filename, or top-level `page` set to `true` all count as enabled.

With `"page_header": true` in `meta.json` (either `settings.page_header` or top level), this page enters fully custom
layout: the HTML returned by `render()` is the entire content of `#mcsog-view`, with no extra wrapper or title from the site, and the view gets `mcsog-view--plugin-free` to zero the default padding. When unset or `false`, the default rendering described above is kept. The `rootEl` received by `mounted(rootEl)` is still the first element inside the view (that is, the root node you returned).

### 4.4 Storage

```js
api.storage.set('theme', { color: 'red' })
api.storage.get('theme', {})      // 读不到时返回第二个参数
api.storage.remove('theme')
```

Prefixed by plugin ID (`mcsog_plugin_<id>_*`), so it never conflicts with other plugins or site data.
Stored in localStorage, **following the browser and not synced across devices**.

### 4.5 Other

| Member | Description |
|---|---|
| `api.ui.toast(msg, kind)` | Site toast; `kind` can be `success`/`warn`/`error` |
| `api.i18n.locale()` | Current language, such as `zh`, `en` |
| `api.i18n.pick(map, fallback)` | Pick the current language from a 7-language object |
| `api.http.get(path)` | Same-origin GET, returns JSON |
| `api.http.post(path, body)` | Same-origin POST JSON |
| `api.dom.el(tag, cls, text)` | Create an element |
| `api.dom.on(node, evt, fn)` | Bind an event, returns an unbind function |
| `api.config.get(key)` | Read a config item registered by this plugin (see 2.1) |
| `api.dev.info/warn/error(msg)` | Console log output with package name and time (see 4.9) |

### 4.6 Dialogs and Toasts

Toasts have three levels, corresponding to three icons and colors:

| kind | When to use |
|---|---|
| `success` | Something was accomplished (the default when omitted) |
| `warn` | It did not succeed, but the reader can continue |
| `error` | It failed and the reader needs to handle it |

```js
api.ui.toast('已复制')                    // 不写就是 success
api.ui.toast('已复制', 'success')
api.ui.toast('部分文件没同步成功', 'warn')
api.ui.toast('请求失败', 'error')

api.ui.modal({
  title: '标题',
  body: '<p class="mcsog-modal__lead">正文可以是 HTML</p>',
  footer: '<div class="mcsog-modal__actions">'
    + '<button class="mcsog-btn mcsog-btn--primary" type="button" data-mcsog-modal-close>好</button>'
    + '</div>'
})

api.ui.closeModal()
```

`body` / `footer` are HTML strings using the same styles as the site's own dialogs (`.mcsog-btn`, `.mcsog-modal__actions`, etc.). `data-mcsog-modal-close` is the convention marking a close button; clicking the backdrop or pressing Esc also closes the dialog.

When you need a "yes / no" answer, use `confirm`, which returns `Promise<boolean>`:

```js
const ok = await api.ui.confirm({
  title: '删除这个文件？',
  body: '删除后无法恢复。',
  confirmText: '删除',
  cancelText: '取消'
})
if (ok) { /* … */ }
```

Closing the dialog counts as "no"—without clicking confirm there is no consent, so the caller does not need to check again.

### 4.7 Styles

When a plugin should blend in with the site's theming, **do not inject your own stylesheet into the page**: once the theme switches it becomes a disobedient color block.
Use CSS variables instead:

```js
api.style.set({
  '--mcsog-plugin-accent': '#3E7BFA',
  '--mcsog-plugin-radius': '12px'
})
```

Variable names must start with `--mcsog-plugin` (to prevent overriding the site's layout variables and breaking the whole page). Values are written on
`document.documentElement`, and are automatically restored to their previous values when the plugin is disabled.

Use them in the plugin's own stylesheet like this:

```css
.my-badge {
  background: var(--mcsog-plugin-accent, #3E7BFA);
  border-radius: var(--mcsog-plugin-radius, 8px);
}
```

### 4.8 Navigation

A plugin can add three kinds of things to the site navigation. All are accounted for by plugin ownership and **removed together when the plugin is disabled**, so no unclickable entries are left behind. A plugin can only modify what it added itself; existing site groups are out of scope.

#### Group (with items)

```js
api.nav.group({
  key: 'my-group',                       // 分组唯一标识，别和站内的重名
  label: { zh: '我的工具', en: 'My tools' },
  items: [
    {
      key: 'my-page',                    // 条目唯一标识
      icon: 'sparkle',                   // 图标名，见 assets/icons/icon.svg
      path: '/settings/plugins/pages/cn.example.pkg',  // 站内路径，不带语言前缀
      label: { zh: '打开面板', en: 'Open panel' },
      sub: { zh: 'PANEL', en: '打开面板' }              // 第二行小字，可选
    }
  ]
})
```

This renders as a collapsible group in the sidebar, the same shape as "Server setup tutorials" and "Resource downloads".

#### Uncategorized Item

```js
api.nav.item({
  key: 'my-entry',
  icon: 'clock',
  path: '/recent',
  label: { zh: '我的入口', en: 'My entry' },
  sub: { zh: 'ENTRY', en: '我的入口' }
})
```

It is not placed in any group; it is ordered after all groups and before the settings entry.

#### Top Bar Button

```js
api.nav.topbar({
  key: 'my-bar',
  icon: 'sparkle',
  label: { zh: '快速操作', en: 'Quick action' },
  path: '/tools/regex'              // 或者 onClick: () => { … }
})
```

The button is ordered on the right side of the top bar, before the theme switcher. **When the window is too narrow to fit it**, plugin buttons are collected as a whole into a "More" dropdown (with text labels), instead of squeezing out the search box and avatar; when they fit, nothing changes.

Icon names come from the symbol names in `assets/icons/icon.svg` (`sparkle`, `clock`, `book-open`, `settings`, etc.).


### 4.9 Log Output

```js
api.dev.log('info', '插件启动了')
api.dev.log('warn', '配置文件缺失，用默认值')
api.dev.log('error', '请求失败', { status: 500 })

// 等价写法
api.dev.info('插件启动了')
api.dev.warn('配置文件缺失，用默认值')
api.dev.error('请求失败')
```

A line in the console looks like this:

```
[21:24:19][cn.example.pkg][ INFO ] 插件启动了
[21:24:19][cn.example.pkg][ WARN ] 配置文件缺失，用默认值
[21:24:19][cn.example.pkg][ ERROR ] 请求失败 {status: 500}
```

Three fixed parts: local time (hour:minute:second), the plugin's **package name**, and the log level. Time and package name let you recognize at a glance which line and which plugin
produced it among dozens on a screen; the level determines `console.info` / `warn` / `error`, so the browser colors them itself, and problematic lines are yellow and red.

Extra arguments are printed side by side following the `console` convention; objects remain expandable instead of being stringified first. A misspelled level (such as
`'debug'`) is treated as `info` rather than silently dropping the log entry.

### 4.10 Message Notifications `api.notify(options)`

Writes a message to the currently logged-in user's own inbox, and optionally shows a browser notification too.

```js
const sent = await api.notify({
  title: '构建完成',
  body: '你的数据包已经打包好了。',
  kind: 'plugin',       // 可选，默认 'plugin'
  browser: true,        // 可选，默认 true；false 表示只写消息、不弹浏览器通知
  email: ''             // 可选，目前仅占位
})
if (!sent) console.warn('消息未发出')
```

| Parameter | Type | Description |
|---|---|---|
| `title` | `string` | Required. Message title, up to 200 characters; returns `false` if empty after trimming whitespace |
| `body` | `string` | Required. Message body, up to 5000 characters; returns `false` if empty after trimming whitespace |
| `kind` | `string` | Optional. Message category, default `plugin`, up to 32 characters (truncated after trimming; an empty string counts as `plugin`) |
| `browser` | `boolean` | Optional, default `true`. When not `false` and the browser supports notifications and permission has been granted (`Notification.permission === 'granted'`), a browser notification is shown after a successful write; clicking it navigates to `/messages` |
| `email` | `string` | Optional. Currently only a placeholder parameter; **no email is sent** |

**Behavior**

- Returns `Promise<boolean>`: `true` after successfully writing to the current logged-in user's inbox (when conditions are met, the browser notification has already been shown in the same call); otherwise `false`.
- Writes only to the current session user's own inbox; **returns `false` when not logged in**. Empty `title` / `body` also return `false` directly; content exceeding the length limit is truncated to the limit without raising an error.
- Browser notifications require the reader's prior permission; when not granted, denied, or unsupported by the browser, **the message is still written normally**, just without a system notification. With `browser: false`, only the message is written.
- After a successful write, an open top bar message button (unread badge), the dropdown message box, and the `/messages` page all refresh.
- The message notification capability is enabled for plugins by the site according to the plugin package identity; a plugin without this capability receives `false` directly on call, writes no message, shows no notification, and does not appear in the "Plugin notifications" list.
- After a capable plugin calls `api.notify()` for the first time, it is automatically registered in the "Settings → Notifications → Plugin notifications" box. That box gives each plugin its own switch, **off by default after first registration and can be turned on in the "Plugin notifications" box on the settings page**; while the switch is off, every call by that plugin returns `false` and neither the message nor the browser notification is sent; turning it on restores both. The switch state is saved in the current browser.
- Plugin notifications are independent of the announcement / resources / tutorials subscription items under "Settings → Notifications", and independent of the notification master switch on that page.

**Message Module Overview**

- Reader side: the top bar envelope button shows an unread badge, and clicking it opens the dropdown message box; the full message list is at `/messages` (the old alias `/massages` redirects there); when not logged in it shows "Log in to view messages".
- Sender side: readers with edit permission can use the "Message" button in the bottom editing toolbar in edit mode to send a message (to all users or specified users), opening the same send panel; both submit to `POST /api/messages/send`.
- Plugin side: plugin messages written by `api.notify()` go to the currently logged-in reader's own inbox; whether a reader can receive a given plugin's messages is determined by that plugin's switch in the "Settings → Notifications → Plugin notifications" box.


---

## 5. Publishing Your Own API

A plugin can expose functionality for other plugins to use.

### 5.1 Publish

```js
export function activate(api) {
  api.provide('formatDate', (d) => new Date(d).toISOString().slice(0, 10))
  api.provide('config', { locale: 'zh', verbose: false })
}
```

The namespace is the `packagename` in `meta.json`. Duplicate registration of the same name keeps the first and logs a warning—
preventing one plugin from silently replacing another plugin's API.

### 5.2 Call

**In another plugin:**

```js
export function activate(api) {
  const base = api.use('com.example.base')
  base.formatDate(Date.now())
}
```

**In the browser console:**

```js
mcsogPlugins['com.example.base'].formatDate(Date.now())
```

The call form is simply **`packageName.APIName()`**.

`api.use()` returns an empty object `{}` for a package that is not loaded, so you can check before calling:

```js
const base = api.use('com.example.base')
if (typeof base.formatDate !== 'function') {
  console.warn('基础插件没有加载')
  return
}
```

---

## 6. Dependencies

### 6.1 Declaration

```json
"dependencies": {
  "com.example.base": ">=1.0.0",
  "com.example.icons": "^2.1.0"
}
```

Keys are **package names**; values are version ranges.

### 6.2 Supported Range Syntax

| Syntax | Meaning |
|---|---|
| `>=1.0.0` / `>1.0.0` / `<=2.0.0` / `<2.0.0` | Comparison |
| `=1.2.3` or `1.2.3` | Exact |
| `^1.2.3` | Same major version and not lower |
| `~1.2.3` | Same minor version and not lower |
| `*` or omitted | Any version |

Unparseable expressions are treated as "not satisfied"—better not to enable than to run with a wrong dependency.

### 6.3 Load Order

The site loads in **multiple rounds** according to dependencies: each round activates all plugins whose dependencies are satisfied, until a round adds nothing new.
So when A depends on B, B is always activated before A.

### 6.4 When Dependencies Are Not Satisfied

When turning on the switch in "Settings → Plugins", if a dependency is missing, a dialog explains what is missing:

```
这个插件需要先启用

缺少依赖：
· com.example.base >=1.0.0 (0.9.0) — 版本不满足
· com.example.icons ^2.1.0 — 未安装
```

**The switch will not turn on** until the dependencies are ready.

---

## 7. Security Rules

At install time, all `js` / `mjs` / `css` / `html` in the package is statically scanned; a match rejects the installation and lists the reasons.

### 7.1 JavaScript Patterns That Are Rejected

| Pattern | Reason |
|---|---|
| `document.cookie` | Reading cookies |
| `eval(` / `new Function(` / `Function("...")` | String evaluation |
| `XMLHttpRequest` / `sendBeacon` / `Worker` / `WebSocket` / `EventSource` | Making network requests on your own |
| `document.write(` | Overwriting the document |
| `window.open(` / `location.href =` | Navigation or popups |
| `createElement('script')` / `src="https://..."` | Injecting or loading remote scripts |

**When you need to request data, use `api.http`**; it is same-origin and auditable.

### 7.2 CSS / HTML Patterns That Are Rejected

| Pattern | Reason |
|---|---|
| `url(https://...)` pointing to a host outside the whitelist | Data exfiltration |
| `expression(` / `-moz-binding` / `behavior:` | Historical execution vulnerabilities |
| `javascript:` | Pseudo-protocol |
| `<script>` / `<iframe>` / `<object>` / `<embed>` | Executable content |
| Inline events such as `onclick=` | Undeclared event handlers |
| `<meta http-equiv="refresh">` | Automatic navigation |
| Remote `<link rel=stylesheet>` | External stylesheets |

### 7.3 Other Restrictions

- Only extensions appropriate to themes / plugins are accepted; **executable files such as PHP are always discarded**
- A single file to scan > 4MB is directly judged unsafe
- The package must not contain `..` paths (to prevent directory traversal)
- Archive ≤ 32MB, ≤ 96MB after extraction, ≤ 4000 entries

---

## 8. Making a Plugin

A plugin is just a folder. At minimum it needs only two files: `meta.json` and `index.js`. Once ready, import it in the browser to preview, without touching the server.

### 8.1 Minimal Usable Plugin

```
My-plugin/
├── meta.json
└── index.js
```

`meta.json`:

```json
{
  "id": "My-plugin",
  "packagename": "com.example.myplugin",
  "version": "1.0.0",
  "name": {
    "zh": "我的插件",
    "en": "My Plugin"
  },
  "author": "你的名字",
  "description": {
    "zh": "一句话说明这个插件做什么",
    "en": "One line about what it does"
  }
}
```

`index.js`:

```js
export function activate(api) {
  /* 每次页面渲染完发一条提示 */
  api.on('page:ready', (payload) => {
    api.ui.toast('当前页面：' + payload.path)
  })

  /* 记一个自己的计数，命名空间由系统按插件隔离 */
  const visits = api.storage.get('visits', 0) + 1
  api.storage.set('visits', visits)
}
```

**Key rules**:

- `id` must equal the folder name, or the plugin does not appear in the list
- `index.js` must export `activate(api)`, or import reports an error
- `packagename` uses reverse-domain notation and is the reference key when other plugins call `api.use()`

### 8.2 What Else Is in the Directory

```
My-plugin/
├── meta.json      必需。身份声明
├── index.js       必需。入口，导出 activate(api)
├── src/           可选。逻辑模块，index.js 里 import 它们
└── public/        可选。图片、图标、样式
```

Files in `public/` are addressed relatively via `api.asset('public/icon.svg')`; for local plugins this returns an in-browser blob address, which can likewise be used directly as `<img src>`.

### 8.3 Import and Preview

**Step 1: prepare the package**

Zip the plugin folder, or keep it as a folder—both can be imported.

```
My-plugin.zip          ← 整个文件夹压成 zip
    └── My-plugin/
        ├── meta.json
        └── index.js
```

It is fine for the archive to contain one folder of the same name; it is stripped automatically on import.

**Step 2: enable developer options**

Click the version number in the footer (something like `:12ab89ac16`) **10 times in a row**. A message "Developer mode enabled" appears, and the **Settings** page gains a "Developer options" tab.

> Turning it off hides the tab; to enable it again, click 10 more times.

**Step 3: import**

Go to **Settings → Developer options**, and under "Import local theme package / plugin":

- Click **"Choose folder"** → select the whole `My-plugin/` directory
- Or click **"Choose file or zip"** → select `My-plugin.zip`

There is no separate theme/plugin choice: the manifest is inspected on import. A `meta.json` means a plugin; a `theme.json` means a theme package.

**Step 4: enable**

After a successful import, a row appears:

```
我的插件  插件
v1.0.0  你的名字
1.2 KB  2 files
[启用] [更新] [删除]
```

Click **Enable**; the row collapses to a single line and the plugin starts running immediately.

**Step 5: view**

Go to **Settings → Plugins**. You will see your plugin appear next to the site plugins, with an orange "Local" badge:

```
┌────────────────────────────────────────┐
│ 本地 我的插件                  [●━] 开 │
│ v1.0.0 · 你的名字 · 本机导入            │
│ 一句话说明这个插件做什么                 │
└────────────────────────────────────────┘
```

The toggle on the right controls the running state; turn it off to stop.

### 8.4 Managing Local Plugins

Under **Settings → Developer options**, each row has three buttons:

| Button | Effect |
|---|---|
| **Enable / Disable** | Only enabled plugins appear on the Plugins page and run |
| **Update** | Select the folder again to overwrite the imported version with its current contents |
| **Delete** | Completely removes it from the browser and stops it running |

After changing code, use "Update" to re-import and see the new result; there is no need to delete and add it again.

### 8.5 Limitations of Local Plugins

| Item | Description |
|---|---|
| Storage location | Exists only in the current browser; gone after switching browsers or clearing site data |
| Scope | Only affects you; other visitors cannot see it |
| Per-file limit | 4 MB; be careful when code contains large blocks of data |
| `registerPage` | Local plugins have no server-side route, so the call is ignored; inject into the DOM instead |
| Dependency check | `dependencies` only takes effect for site plugins; local plugins are not version-checked |

### 8.6 Handing It Over to Administrators

Once the local preview looks good, give the plugin folder to the site administrator. The administrator will add it to the repository and deploy it; after that all visitors can see it on the Plugins page.

These two things are enough to hand over:

1. The plugin folder (or zip)
2. One sentence describing what the plugin does

A locally imported version exists only in your own browser; the administrator must put a copy into the site directory, and that step is done by the administrator.


## 9. Troubleshooting

| Symptom | Check |
|---|---|
| Not in the management list | Whether `meta.json` is at the archive root (or in the single subdirectory) |
| Turning on the switch does nothing | Look for `[plugin] <id> failed to activate` in the console |
| Page returns 404 | Whether the `path` given to `registerPage` exactly matches the visited address |
| Other plugins cannot call my API | Whether `packagename` is filled in; whether `api.provide` runs synchronously inside `activate` |
| Upload rejected with `unsafe` | The dialog lists files and reasons; fix them according to Section 7 |
| Upload rejected with `not_newer` | Change the version number; it must be higher than the installed one |
| Upload rejected with `no_manifest` | The archive has no `meta.json` |

In the console you can call any loaded plugin's API directly:

```js
Object.keys(mcsogPlugins)                  // 已注册的包名
mcsogPlugins['com.example.base']           // 该包的全部导出
```

---

## 10. Checklist

- [ ] `meta.json` is at the archive root
- [ ] `id` matches the archive name
- [ ] `packagename` is filled in (if others are to call it)
- [ ] `name` and `description` cover all seven languages
- [ ] On update, `version` is higher than the installed version
- [ ] Package names in `dependencies` exactly match the other party's `packagename`
- [ ] None of the patterns listed in Section 7 are used
- [ ] Use `api.http` when network access is needed; do not make requests on your own
- [ ] Listeners bound in `mounted` are unbound in `unmounted`
