---
title: 插件开发教程
slug: dev-plugins
updated: 2026-12-02
---

# 插件开发文档

---

## 1. 目录结构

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

`public/` 里的文件通过 `api.asset('public/icon.svg')` 取地址，实际路径是
`/assets/plugins/<Id>/public/icon.svg`。

`page.html` / `GUIDE.md` / `README.md` 三个文件都**不需要在 meta.json 里声明**，放在包根即可
（`page.html` 若要换名字，在 `settings.page` 里写那个名字）。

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

### 2.1 settings：设置页的「更多」菜单

设置页每张插件卡片的右下角有一个「更多」。它**只在插件登记了东西时出现**：登记了配置项、
登记了插件页面，或者包根目录里有 `GUIDE.md` / `README.md`。什么都没登记的插件不会多出这颗按钮。

点开「更多」是四项，各自按条件出现：

| 菜单项 | 出现条件 | 点了做什么 |
|---|---|---|
| 配置 | `settings.config` 至少一项 | 弹窗，逐项渲染控件 |
| 插件页面 | `settings.page` 指向包内的 HTML | 跳到 `/settings/plugins/pages/<包名>` |
| 使用指南 | 包根有 `GUIDE.md` | 弹窗，渲染成 HTML |
| 关于 | 包根有 `README.md` | 弹窗，渲染成 HTML |

`settings` 整块可选；四项互不依赖，只登记配置项、不提供页面也完全可以。

#### 插件页面

```json
"settings": { "page": "page.html" }
```

写 `true` 等价于 `page.html`。文件必须真的在包里，否则这一项不会出现——入口点开是 404 比
入口不存在更糟。

地址是 `/settings/plugins/pages/<packagename>`，**按包名走**，所以同一个链接在哪台设备上都
指向同一个插件。页面在站内用 iframe 打开（同一个标签页，不新开），插件自己决定里面怎么排。
插件没启用时这个地址会显示「插件未启用」，不会渲染包里的代码——否则关掉插件就等于没关。

#### 自定义页面版式 `page_header`

```json
"settings": { "page": "page.html", "page_header": true }
```

`page_header` 默认 `false`，只认布尔值 `true`。写法与 `page` 一样有两个位置：放在
`settings` 里（推荐），或放在 `meta.json` 顶层；两处都写时以 `settings` 里的为准。
`page` 与 `page_header` 是两个独立开关：前者决定页面是否存在、`registerPage()` 是否生效，
后者只决定版式。同理，`page` 也可以写在顶层（`"page": true`）。

`page_header: true` 时，`#mcsog-view` 整块交给插件自己的页面决定，站点不再套固有格式：

- **约定式 HTML 页面**（`settings.page` 写 `true` 或文件名）：不再输出 `.mcsog-page-body`、
  `.mcsog-section-head` 标题和带边框的 iframe 框；视图去掉内边距，`<iframe>` 直接作为视图的
  唯一子节点铺满区域。页面文档里需要自己处理标题与排版。
- **`registerPage()` 注册的页面**：`render()` 返回的 HTML 原样成为 `#mcsog-view` 的内容，不加
  包裹、不改写标题；同时视图带上 `mcsog-view--plugin-free` 类，站点的默认内边距清零，整块
  区域由插件自己负责。路由离开后该类自动移除。

没有写或写 `false` 时行为完全不变。版式样式使用站点变量（`--mcsog-bg-page`、
`--mcsog-topbar-h`、`--mcsog-bottomnav-h`、`--mcsog-sp-48` 等）；主题可在自己的
`components.css` 覆盖 `.mcsog-view.mcsog-view--plugin-free` 与 `.mcsog-plugin-frame--free`。

#### 配置项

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

每个配置项三个必填：

| 字段 | 说明 |
|---|---|
| `key` | 字母开头，`A-Z a-z 0-9 _ -`，最长 48 字符，插件内唯一 |
| `name` | 名称，7 语言对象 |
| `default` | 默认值，类型要和对得上 |

`desc`（简介，同样是 7 语言对象）建议写上：弹窗里控件旁边那一行小字就是它。

`name` / `desc` 是 7 语言对象，缺的语言按 当前语言 → 语言主码 → `en` → `zh` 回退，所以中文站
至少写 `zh` 与 `en`。

可用的 `type`：

| type | 控件 | 额外字段 |
|---|---|---|
| `switch` | 开关 | — |
| `select` | 下拉选择 | `options: [{value, label}]`，`label` 是 7 语言对象 |
| `text` | 单行文本 | `placeholder`（7 语言对象，可选） |
| `textarea` | 多行文本 | `placeholder`、`rows` |
| `number` | 数字 | `min`、`max`、`step` |
| `range` | 两点式范围（一条轨道两个把手，返回 `[低, 高]`） | `min`、`max`、`step`，`default` 写成 `[低, 高]` |
| `color` | 取色器 | — |

`range` 的 `default` 是一对数：

```json
{ "key": "size", "type": "range", "min": 8, "max": 64, "step": 2,
  "name": { "zh": "卡片宽度", "en": "Card width" },
  "desc": { "zh": "最小与最大之间的一个区间", "en": "A range between min and max" },
  "default": [16, 48] }
```

读出来是 `api.config.get('size')` → `[16, 48]`，始终是 `低 ≤ 高`；写成反的、超边界的、或只给一个
数字，都会被夹回合法范围，不会把画不出来的值交到插件手上。`dual` 是 `range` 的别名，写哪个都行。

值存在读者浏览器的 `mcsog_plugin_config:<id>` 里，**跟着浏览器走，不跨设备**（和
`api.storage` 一样）。读者点「保存」才写入；「恢复默认」只改表单，不点保存就不生效。

读值：

```js
const badge = api.config.get('badge')      // 没有这一项时返回 undefined
const all = api.config.all()               // { badge: true, mode: 'normal' }
const off = api.config.onChange((values) => {
  // 读者在设置页改了配置，不需要重新加载插件
})
```

#### 指南与关于

包根放 `GUIDE.md`（使用指南）和 `README.md`（关于）即可，无需在 meta 里声明。两份都由服务端
用站点的 Markdown 渲染器转成 HTML，和文档页面是同一套方言；开头的 YAML front matter 会被去掉。

---

---

## 3. index.js

入口只要求导出一个 `activate`：

```js
export async function activate(api) {
  // 在这里注册事件、页面、API
}
```

`activate` 可以是 async，站点会等它完成再继续。它只被调用一次。

---

## 4. API 参考

`activate(api)` 拿到的对象：

### 4.1 身份

| 成员 | 说明 |
|---|---|
| `api.id` | 插件 ID（文件夹名） |
| `api.packagename` | 包名，`provide` 时用这个作命名空间 |
| `api.version` | 版本号 |
| `api.meta` | 完整的 meta 对象 |
| `api.asset(rel)` | 插件内文件的公开地址 |

### 4.2 事件

```js
const off = api.on('page:ready', (payload) => {
  console.log('现在在', payload.path)
})

api.emit('my-event', { a: 1 })   // 只能被本插件自己的 on 收到
off()                            // 取消订阅
```

事件按 `插件ID:事件名` 隔离，两个插件用同名事件不会互相干扰。

**站点事件**：

| 事件 | 触发时机 | payload |
|---|---|---|
| `page:ready` | 页面渲染完成（含路由切换） | `{ path }` |


#### 生命周期与站点事件

除了插件自己的事件，宿主还会往每个活跃插件的频道里送两类事件：

| 事件 | 何时 | 载荷 |
|---|---|---|
| `lifecycle:loaded` | 本插件激活完成 | `{ id, ms }`，`ms` 含模块拉取与 activate |
| `lifecycle:unloaded` | 本插件注销，清理之前 | `{ id }` |
| `lifecycle:failed` | 激活过程中抛错 | `{ id, error }` |
| `site:locale` | 语言切换 | `{ locale }` |
| `site:auth` | 登录状态变化 | `{ session, user, authenticated }` |
| `site:theme` | 主题切换 | `{ mode, preference }` |
| `site:route` | 进入新路由 | `{ path, toPath, from, fromPath }` |
| `site:route-leave` | 离开当前路由 | `{ from, fromPath }` |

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

`lifecycle:loaded` 在 `activate` 返回之后才发，所以你在 `activate` 里注册的监听收得到它。
`site:` 开头的是站级事件，由宿主从站点总线转发；插件自己的事件（`api.emit`）不带这个前缀，
两套不会撞名。插件停掉时，宿主会连同它的全部监听一起清掉。
### 4.3 注册页面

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

`path` 会覆盖同名静态路由——所以**不要注册站内已有的路径**。`render()` 返回 HTML 字符串。

`registerPage()` 受 `meta.json` 的 `page` 开关约束：没写、写 `false` 时调用被忽略并返回
`false`，控制台会留下 `[plugin] <包名> registerPage ignored: meta.settings.page is not enabled`。
`settings.page` 写 `true`、非空文件名，或顶层 `page` 写 `true` 都算开启。

在 `meta.json` 里写 `"page_header": true`（`settings.page_header` 或顶层均可）后，这个页面
进入完全自定义版式：`render()` 返回的 HTML 就是 `#mcsog-view` 的全部内容，站点不额外包裹、
不加标题，并给视图加 `mcsog-view--plugin-free` 清掉默认内边距。未设置或 `false` 时保持上面的
默认渲染方式。`mounted(rootEl)` 拿到的 `rootEl` 仍是视图里的第一个元素（即你返回的根节点）。

### 4.4 存储

```js
api.storage.set('theme', { color: 'red' })
api.storage.get('theme', {})      // 读不到时返回第二个参数
api.storage.remove('theme')
```

按插件 ID 加前缀（`mcsog_plugin_<id>_*`），不会和别的插件或站点数据冲突。
存在 localStorage，**跟着浏览器走，不跨设备**。

### 4.5 其他

| 成员 | 说明 |
|---|---|
| `api.ui.toast(msg, kind)` | 站点提示，`kind` 可为 `success`/`warn`/`error` |
| `api.i18n.locale()` | 当前语言，如 `zh`、`en` |
| `api.i18n.pick(map, fallback)` | 从 7 语言对象里挑当前语言 |
| `api.http.get(path)` | 同源 GET，返回 JSON |
| `api.http.post(path, body)` | 同源 POST JSON |
| `api.dom.el(tag, cls, text)` | 建元素 |
| `api.dom.on(node, evt, fn)` | 绑事件，返回解绑函数 |
| `api.config.get(key)` | 读本插件登记的配置项（见 2.1） |
| `api.dev.info/warn/error(msg)` | 带包名与时间的控制台日志输出（见 4.9） |

### 4.6 弹窗与提示

提示（toast）三档，对应三种图标与颜色：

| kind | 用在哪 |
|---|---|
| `success` | 做成了某件事（默认，不写就是这个） |
| `warn` | 没做成，但还能继续 |
| `error` | 失败了，需要读者处理 |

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

`body` / `footer` 是 HTML 字符串，和站点自己的弹窗同一套样式（`.mcsog-btn`、
`.mcsog-modal__actions` 等）。`data-mcsog-modal-close` 是关闭按钮的约定标记，遮罩点击与 Esc
也都会关闭。

需要「是 / 否」时用 `confirm`，它返回 `Promise<boolean>`：

```js
const ok = await api.ui.confirm({
  title: '删除这个文件？',
  body: '删除后无法恢复。',
  confirmText: '删除',
  cancelText: '取消'
})
if (ok) { /* … */ }
```

关掉弹窗等同「否」——没点确认就不算同意，不需要调用方再判断一次。

### 4.7 样式

插件要贴合站点换肤时，**不要往页面里注自己的样式表**：主题一切换它就成一块不听话的色块。
改用 CSS 变量：

```js
api.style.set({
  '--mcsog-plugin-accent': '#3E7BFA',
  '--mcsog-plugin-radius': '12px'
})
```

变量名必须以 `--mcsog-plugin` 开头（防止覆盖站点的排版变量把整页搞乱）。值写在
`document.documentElement` 上，插件关闭时自动还原成设置前的值。

插件自己的样式表里这样用：

```css
.my-badge {
  background: var(--mcsog-plugin-accent, #3E7BFA);
  border-radius: var(--mcsog-plugin-radius, 8px);
}
```

### 4.8 导航

插件可以往站内导航里加三样东西。全部按插件归属记账，**关闭插件时一并撤掉**，不会留下点不动
的条目。插件只能动自己加的，站内既有分组不在此列。

#### 分组（带条目）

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

渲染出来的就是侧栏里一个可折叠的分组，和「开服教程」「资源下载」同形。

#### 无分类条目

```js
api.nav.item({
  key: 'my-entry',
  icon: 'clock',
  path: '/recent',
  label: { zh: '我的入口', en: 'My entry' },
  sub: { zh: 'ENTRY', en: '我的入口' }
})
```

不进任何分组，排在所有分组之后、设置入口之前。

#### 顶栏按钮

```js
api.nav.topbar({
  key: 'my-bar',
  icon: 'sparkle',
  label: { zh: '快速操作', en: 'Quick action' },
  path: '/tools/regex'              // 或者 onClick: () => { … }
})
```

按钮排在顶栏右侧、主题切换之前。**窗口窄到放不下时**，插件按钮会整组收进一个「更多」下拉
（带文字标签），而不是把搜索框和头像挤出去；装得下就不变。

图标名取自 `assets/icons/icon.svg` 里的 symbol 名（`sparkle`、`clock`、`book-open`、`settings` 等）。


### 4.9 日志输出

```js
api.dev.log('info', '插件启动了')
api.dev.log('warn', '配置文件缺失，用默认值')
api.dev.log('error', '请求失败', { status: 500 })

// 等价写法
api.dev.info('插件启动了')
api.dev.warn('配置文件缺失，用默认值')
api.dev.error('请求失败')
```

控制台里是这样一行：

```
[21:24:19][cn.example.pkg][ INFO ] 插件启动了
[21:24:19][cn.example.pkg][ WARN ] 配置文件缺失，用默认值
[21:24:19][cn.example.pkg][ ERROR ] 请求失败 {status: 500}
```

三段固定内容：本地时间（时:分:秒）、插件的**包名**、日志等级。时间与包名让你在一屏几十条
日志里一眼认出是哪条、哪个插件打的；等级决定用 `console.info` / `warn` / `error`，所以浏览器
自己会给它们上色，出问题的那几条是黄的和红的。

多给的参数按 `console` 的规矩并列打印，对象保持可展开，不是先转成字符串。等级写错了（比如
`'debug'`）会按 `info` 处理，不会静默丢掉这条日志。

### 4.10 消息通知 `api.notify(options)`

给当前登录用户自己的收件箱写一条消息，并按需再弹一条浏览器通知。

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

| 参数 | 类型 | 说明 |
|---|---|---|
| `title` | `string` | 必填。消息标题，最多 200 字符；去掉首尾空白后为空时返回 `false` |
| `body` | `string` | 必填。消息正文，最多 5000 字符；去掉首尾空白后为空时返回 `false` |
| `kind` | `string` | 可选。消息类别，默认 `plugin`，最多 32 字符（去掉首尾空白后截断；空字符串按 `plugin`） |
| `browser` | `boolean` | 可选，默认 `true`。不为 `false`、且浏览器支持通知并已授予通知权限（`Notification.permission === 'granted'`）时，写入成功后同时弹出一条浏览器通知；点通知会跳到 `/messages` |
| `email` | `string` | 可选。当前仅作为参数占位保留，**不会发送邮件** |

**行为**

- 返回 `Promise<boolean>`：成功写入当前登录用户的收件箱后返回 `true`（满足条件时同一条调用里已弹出浏览器通知），否则返回 `false`。
- 只写入当前登录会话用户自己的收件箱；**未登录时返回 `false`**。`title` / `body` 为空也直接返回 `false`；超过长度上限的内容会被截断到上限，不会因此报错。
- 浏览器通知需要读者事先授权；未授权、被拒绝或浏览器不支持时，**消息照常写入**，只是不弹系统通知。`browser: false` 时只写消息。
- 写入成功后，打开着的顶栏消息按钮（未读角标）、下拉消息盒与 `/messages` 消息页会刷新。
- 消息通知能力由站点按插件包标识开通；未具备该能力的插件调用时直接返回 `false`，不会写入消息、不会弹通知，也不会出现在「插件通知」列表里。
- 具备能力的插件第一次调用 `api.notify()` 后，会自动登记到「设置 → 通知 → 插件通知」框里。该框按插件各给一个开关，**首次登记后默认关闭，可在设置页的「插件通知」框开启**；开关关闭时该插件的每次调用都返回 `false`，消息与浏览器通知都不会发出，开启后恢复。开关状态保存在当前浏览器。
- 插件通知独立于「设置 → 通知」里的公告 / 资源 / 教程等订阅项，也独立于该页的通知总开关。

**消息模块一览**

- 读者侧：顶栏信封按钮显示未读角标，点开是下拉消息盒；完整消息列表在 `/messages`（旧别名 `/massages` 会跳转过去）；未登录时看到「登录后查看消息」。
- 发送侧：有编辑权限的读者可在 `/tools/messages` 发送消息（全部用户或指定用户），或在编辑模式下使用底部编辑工具条的「消息」按钮打开同一个发送面板；两者都提交到 `POST /api/messages/send`。
- 插件侧：`api.notify()` 写入的插件消息归入当前登录读者自己的收件箱；读者能否收到某个插件的消息，由「设置 → 通知 → 插件通知」框里该插件的开关决定。


---

## 5. 注册自己的 API

插件可以把功能发布出来，给别的插件用。

### 5.1 发布

```js
export function activate(api) {
  api.provide('formatDate', (d) => new Date(d).toISOString().slice(0, 10))
  api.provide('config', { locale: 'zh', verbose: false })
}
```

命名空间就是 `meta.json` 的 `packagename`。同名重复注册会保留第一次并打警告——
防止一个插件悄悄替换另一个的 API。

### 5.2 调用

**在别的插件里：**

```js
export function activate(api) {
  const base = api.use('com.example.base')
  base.formatDate(Date.now())
}
```

**在浏览器控制台里：**

```js
mcsogPlugins['com.example.base'].formatDate(Date.now())
```

调用形式就是 **`包名.API名()`**。

`api.use()` 对未加载的包返回空对象 `{}`，所以调用前可以判断：

```js
const base = api.use('com.example.base')
if (typeof base.formatDate !== 'function') {
  console.warn('基础插件没有加载')
  return
}
```

---

## 6. 依赖

### 6.1 声明

```json
"dependencies": {
  "com.example.base": ">=1.0.0",
  "com.example.icons": "^2.1.0"
}
```

键是**包名**，值是版本范围。

### 6.2 支持的范围写法

| 写法 | 含义 |
|---|---|
| `>=1.0.0` / `>1.0.0` / `<=2.0.0` / `<2.0.0` | 比较 |
| `=1.2.3` 或 `1.2.3` | 精确 |
| `^1.2.3` | 主版本相同且不低于 |
| `~1.2.3` | 次版本相同且不低于 |
| `*` 或省略 | 任意版本 |

无法解析的写法一律按「不满足」处理——宁可不开，也不要带着错的依赖运行。

### 6.3 加载顺序

站点按依赖关系**多轮加载**：每轮激活所有依赖已满足的插件，直到某一轮没有新增。
所以 A 依赖 B 时，B 一定先于 A 激活。

### 6.4 依赖不满足时

在「设置 → 插件」里打开开关时，如果依赖缺失，会弹窗说明缺什么：

```
这个插件需要先启用

缺少依赖：
· com.example.base >=1.0.0 (0.9.0) — 版本不满足
· com.example.icons ^2.1.0 — 未安装
```

**开关不会打开**，直到依赖就绪。

---

## 7. 安全规则

安装时会对包内所有 `js` / `mjs` / `css` / `html` 做静态扫描，命中即拒绝安装并列出原因。

### 7.1 JavaScript 会被拒绝的写法

| 模式 | 原因 |
|---|---|
| `document.cookie` | 读取 cookie |
| `eval(` / `new Function(` / `Function("...")` | 字符串求值 |
| `XMLHttpRequest` / `sendBeacon` / `Worker` / `WebSocket` / `EventSource` | 自行发起网络 |
| `document.write(` | 覆写文档 |
| `window.open(` / `location.href =` | 跳转或弹窗 |
| `createElement('script')` / `src="https://..."` | 注入或加载远程脚本 |

**需要请求数据就用 `api.http`**，它走同源、可被审计。

### 7.2 CSS / HTML 会被拒绝的写法

| 模式 | 原因 |
|---|---|
| `url(https://...)` 指向白名单外的主机 | 数据外泄 |
| `expression(` / `-moz-binding` / `behavior:` | 历史执行漏洞 |
| `javascript:` | 伪协议 |
| `<script>` / `<iframe>` / `<object>` / `<embed>` | 可执行内容 |
| `onclick=` 等内联事件 | 未声明的事件处理 |
| `<meta http-equiv="refresh">` | 自动跳转 |
| 远程 `<link rel=stylesheet>` | 外部样式 |

### 7.3 其他限制

- 只接受主题/插件该有的扩展名，**PHP 等可执行文件一律丢弃**
- 单个待扫描文件 > 4MB 直接判为不安全
- 包内不能有 `..` 路径（防目录穿越）
- 压缩包 ≤ 32MB，解压后 ≤ 96MB，条目 ≤ 4000

---

## 8. 制作一个插件

插件就是一个文件夹，最少只要两个文件：`meta.json` 和 `index.js`。做好后直接在浏览器里导入预览，不用碰服务器。

### 8.1 最小可用的插件

```
My-plugin/
├── meta.json
└── index.js
```

`meta.json`：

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

`index.js`：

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

**关键规则**：

- `id` 必须等于文件夹名，否则插件不会出现在列表里
- `index.js` 必须导出 `activate(api)`，否则导入时报错
- `packagename` 用反向域名，是别的插件 `api.use()` 时的引用键

### 8.2 目录里还有什么

```
My-plugin/
├── meta.json      必需。身份声明
├── index.js       必需。入口，导出 activate(api)
├── src/           可选。逻辑模块，index.js 里 import 它们
└── public/        可选。图片、图标、样式
```

`public/` 里的文件通过 `api.asset('public/icon.svg')` 取相对地址；本地插件返回的是浏览器内的 blob 地址，同样能直接用作 `<img src>`。

### 8.3 导入并预览

**第一步：准备包**

把插件文件夹打包成 zip，或者直接留着文件夹——两种都能导入。

```
My-plugin.zip          ← 整个文件夹压成 zip
    └── My-plugin/
        ├── meta.json
        └── index.js
```

压缩包里带一层同名文件夹没关系，导入时会自动剥掉。

**第二步：打开开发者选项**

页脚的版本号（形如 `:12ab89ac16`）**连点 10 次**，会提示「已开启开发者模式」，此时 **设置** 页多出「开发者选项」标签。

> 关掉后标签会隐藏，想再打开就再连点 10 次。

**第三步：导入**

进入 **设置 → 开发者选项**，在「导入本地主题包 / 插件」里：

- 点 **「选择文件夹」** → 选 `My-plugin/` 整个目录
- 或点 **「选择文件或 zip」** → 选 `My-plugin.zip`

不区分主题和插件，导入时读清单自动判断：有 `meta.json` 就是插件，有 `theme.json` 就是主题包。

**第四步：启用**

导入成功后会出现一行：

```
我的插件  插件
v1.0.0  你的名字
1.2 KB  2 files
[启用] [更新] [删除]
```

点 **启用**，这一行收起为单行，插件立即开始运行。

**第五步：查看**

进入 **设置 → 插件**，你会看到自己的插件出现在站点插件旁边，带橙色「本地」标记：

```
┌────────────────────────────────────────┐
│ 本地 我的插件                  [●━] 开 │
│ v1.0.0 · 你的名字 · 本机导入            │
│ 一句话说明这个插件做什么                 │
└────────────────────────────────────────┘
```

右侧的滑动开关控制运行状态，关掉即停止。

### 8.4 管理本地插件

在 **设置 → 开发者选项** 里，每行的三个按钮：

| 按钮 | 作用 |
|---|---|
| **启用 / 停用** | 启用后才会出现在插件页并运行 |
| **更新** | 重新选择文件夹，用当前内容覆盖已导入的版本 |
| **删除** | 从浏览器里彻底移除，同时停止运行 |

改动代码后用「更新」重新导入即可看到新效果，不用删除再重新加一遍。

### 8.5 本地插件的限制

| 项 | 说明 |
|---|---|
| 存储位置 | 只存在当前浏览器，换浏览器或清除站点数据后消失 |
| 生效范围 | 只影响自己，其他访客看不到 |
| 单文件上限 | 4 MB；代码里有大段数据时注意 |
| `registerPage` | 本地插件没有服务端路由，调用会被忽略；用 DOM 注入代替 |
| 依赖检查 | `dependencies` 只对站点插件生效，本地插件不做版本校验 |

### 8.6 交给管理人员

本地预览满意后，把插件文件夹交给站点管理员。管理员会把它放进仓库并部署，之后所有访客都能在插件页看到它。

交给管理员时提供这两样就够：

1. 插件文件夹（或 zip）
2. 一句话说明这个插件做什么

本地导入的版本只在你自己浏览器里，管理员需要重新放一份到站点目录，这一步由管理员完成。


## 9. 调试

| 现象 | 检查 |
|---|---|
| 管理列表里没有 | `meta.json` 是否在压缩包根目录（或唯一子目录里） |
| 打开开关没反应 | 控制台看 `[plugin] <id> failed to activate` |
| 页面 404 | `registerPage` 的 `path` 是否与访问地址完全一致 |
| 别的插件调不到我的 API | `packagename` 是否填了；`api.provide` 是否在 `activate` 里同步执行 |
| 上传被拒 `unsafe` | 弹窗会列出文件和原因，按第 7 节改 |
| 上传被拒 `not_newer` | 改版本号，必须高于已安装的 |
| 上传被拒 `no_manifest` | 压缩包里没有 `meta.json` |

控制台里可以直接调用任何已加载插件的 API：

```js
Object.keys(mcsogPlugins)                  // 已注册的包名
mcsogPlugins['com.example.base']           // 该包的全部导出
```

---

## 10. 检查清单

- [ ] `meta.json` 在压缩包根目录
- [ ] `id` 与压缩包名一致
- [ ] 填了 `packagename`（要给别人调用的话）
- [ ] `name` 和 `description` 七种语言齐全
- [ ] 更新时 `version` 高于已安装版本
- [ ] `dependencies` 里的包名与对方 `packagename` 完全一致
- [ ] 没有使用第 7 节列出的写法
- [ ] 需要网络就用 `api.http`，没有自己发请求
- [ ] `mounted` 里绑的监听在 `unmounted` 里解绑
