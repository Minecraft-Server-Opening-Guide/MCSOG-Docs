---
title: 插件開發教學
slug: dev-plugins
updated: 2026-12-24
---

# 插件開發文件

---

## 1. 目錄結構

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

`public/` 裡的檔案透過 `api.asset('public/icon.svg')` 取得位址，實際路徑是
`/assets/plugins/<Id>/public/icon.svg`。

`page.html` / `GUIDE.md` / `README.md` 三個檔案都**不需要在 meta.json 裡宣告**，放在套件根目錄即可
（`page.html` 若要換名稱，在 `settings.page` 裡寫那個名稱）。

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

### 2.1 settings：設定頁的「更多」選單

設定頁每張插件卡片的右下角有一個「更多」。它**只在插件登記了東西時出現**：登記了設定項目、
登記了插件頁面，或者套件根目錄裡有 `GUIDE.md` / `README.md`。什麼都沒登記的插件不會多出這顆按鈕。

點開「更多」是四個項目，各自按條件出現：

| 選單項目 | 出現條件 | 點了做什麼 |
|---|---|---|
| 設定 | `settings.config` 至少一項 | 彈窗，逐項渲染控制項 |
| 插件頁面 | `settings.page` 指向套件內的 HTML | 跳轉到 `/settings/plugins/pages/<套件名稱>` |
| 使用指南 | 套件根目錄有 `GUIDE.md` | 彈窗，渲染成 HTML |
| 關於 | 套件根目錄有 `README.md` | 彈窗，渲染成 HTML |

`settings` 整塊選填；四項互不依賴，只登記設定項目、不提供頁面也完全可以。

#### 插件頁面

```json
"settings": { "page": "page.html" }
```

寫 `true` 等價於 `page.html`。檔案必須真的在套件裡，否則這一項不會出現——入口點開是 404 比
入口不存在更糟。

位址是 `/settings/plugins/pages/<packagename>`，**按套件名稱走**，所以同一個連結在哪台裝置上都
指向同一個插件。頁面在站內用 iframe 開啟（同一個分頁，不新開），插件自己決定裡面怎麼排版。
插件沒啟用時這個位址會顯示「插件未啟用」，不會渲染套件裡的程式碼——否則關掉插件就等於沒關。

#### 自訂頁面版式 `page_header`

```json
"settings": { "page": "page.html", "page_header": true }
```

`page_header` 預設 `false`，只認布林值 `true`。寫法與 `page` 一樣有兩個位置：放在
`settings` 裡（推薦），或放在 `meta.json` 頂層；兩處都寫時以 `settings` 裡的為準。
`page` 與 `page_header` 是兩個獨立開關：前者決定頁面是否存在、`registerPage()` 是否生效，
後者只決定版式。同理，`page` 也可以寫在頂層（`"page": true`）。

`page_header: true` 時，`#mcsog-view` 整塊交給插件自己的頁面決定，站點不再套固有格式：

- **約定式 HTML 頁面**（`settings.page` 寫 `true` 或檔名）：不再輸出 `.mcsog-page-body`、
  `.mcsog-section-head` 標題和帶邊框的 iframe 框；檢視去掉內距，`<iframe>` 直接作為檢視的
  唯一子節點鋪滿區域。頁面文件裡需要自己處理標題與排版。
- **`registerPage()` 註冊的頁面**：`render()` 回傳的 HTML 原樣成為 `#mcsog-view` 的內容，不加
  包裹、不改寫標題；同時檢視帶上 `mcsog-view--plugin-free` 類別，站點的預設內距歸零，整塊
  區域由插件自己負責。路由離開後該類別自動移除。

沒有寫或寫 `false` 時行為完全不變。版式樣式使用站點變數（`--mcsog-bg-page`、
`--mcsog-topbar-h`、`--mcsog-bottomnav-h`、`--mcsog-sp-48` 等）；主題可在自己的
`components.css` 覆蓋 `.mcsog-view.mcsog-view--plugin-free` 與 `.mcsog-plugin-frame--free`。

#### 設定項目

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

每個設定項目三個必填：

| 欄位 | 說明 |
|---|---|
| `key` | 字母開頭，`A-Z a-z 0-9 _ -`，最長 48 字元，插件內唯一 |
| `name` | 名稱，7 語言物件 |
| `default` | 預設值，類型要對得上 |

`desc`（簡介，同樣是 7 語言物件）建議寫上：彈窗裡控制項旁邊那一行小字就是它。

`name` / `desc` 是 7 語言物件，缺的語言按 目前語言 → 語言主碼 → `en` → `zh` 回退，所以中文站
至少寫 `zh` 與 `en`。

可用的 `type`：

| type | 控制項 | 額外欄位 |
|---|---|---|
| `switch` | 開關 | — |
| `select` | 下拉選擇 | `options: [{value, label}]`，`label` 是 7 語言物件 |
| `text` | 單行文字 | `placeholder`（7 語言物件，選填） |
| `textarea` | 多行文字 | `placeholder`、`rows` |
| `number` | 數字 | `min`、`max`、`step` |
| `range` | 兩點式範圍（一條軌道兩個握把，回傳 `[低, 高]`） | `min`、`max`、`step`，`default` 寫成 `[低, 高]` |
| `color` | 取色器 | — |

`range` 的 `default` 是一對數字：

```json
{ "key": "size", "type": "range", "min": 8, "max": 64, "step": 2,
  "name": { "zh": "卡片宽度", "en": "Card width" },
  "desc": { "zh": "最小与最大之间的一个区间", "en": "A range between min and max" },
  "default": [16, 48] }
```

讀出來是 `api.config.get('size')` → `[16, 48]`，始終是 `低 ≤ 高`；寫成反的、超邊界的、或只給一個
數字，都會被夾回合法範圍，不會把畫不出來的值交到插件手上。`dual` 是 `range` 的別名，寫哪個都行。

值存在讀者瀏覽器的 `mcsog_plugin_config:<id>` 裡，**跟著瀏覽器走，不跨裝置**（和
`api.storage` 一樣）。讀者點「儲存」才寫入；「恢復預設」只改表單，不點儲存就不生效。

讀值：

```js
const badge = api.config.get('badge')      // 没有这一项时返回 undefined
const all = api.config.all()               // { badge: true, mode: 'normal' }
const off = api.config.onChange((values) => {
  // 读者在设置页改了配置，不需要重新加载插件
})
```

#### 指南與關於

套件根目錄放 `GUIDE.md`（使用指南）和 `README.md`（關於）即可，無需在 meta 裡宣告。兩份都由伺服器端
用站點的 Markdown 渲染器轉成 HTML，和文件頁面是同一套方言；開頭的 YAML front matter 會被去掉。

---

---

## 3. index.js

入口只要求匯出一個 `activate`：

```js
export async function activate(api) {
  // 在这里注册事件、页面、API
}
```

`activate` 可以是 async，站點會等它完成再繼續。它只會被呼叫一次。

---

## 4. API 參考

`activate(api)` 拿到的物件：

### 4.1 身分

| 成員 | 說明 |
|---|---|
| `api.id` | 插件 ID（資料夾名稱） |
| `api.packagename` | 套件名稱，`provide` 時用這個作命名空間 |
| `api.version` | 版本號 |
| `api.meta` | 完整的 meta 物件 |
| `api.asset(rel)` | 插件內檔案的公開位址 |

### 4.2 事件

```js
const off = api.on('page:ready', (payload) => {
  console.log('现在在', payload.path)
})

api.emit('my-event', { a: 1 })   // 只能被本插件自己的 on 收到
off()                            // 取消订阅
```

事件按 `插件ID:事件名` 隔離，兩個插件用同名事件不會互相干擾。

**站點事件**：

| 事件 | 觸發時機 | payload |
|---|---|---|
| `page:ready` | 頁面渲染完成（含路由切換） | `{ path }` |


#### 生命週期與站點事件

除了插件自己的事件，宿主還會往每個活躍插件的頻道裡送兩類事件：

| 事件 | 何時 | 承載資料 |
|---|---|---|
| `lifecycle:loaded` | 本插件啟用完成 | `{ id, ms }`，`ms` 含模組拉取與 activate |
| `lifecycle:unloaded` | 本插件註銷，清理之前 | `{ id }` |
| `lifecycle:failed` | 啟用過程中拋錯 | `{ id, error }` |
| `site:locale` | 語言切換 | `{ locale }` |
| `site:auth` | 登入狀態變化 | `{ session, user, authenticated }` |
| `site:theme` | 主題切換 | `{ mode, preference }` |
| `site:route` | 進入新路由 | `{ path, toPath, from, fromPath }` |
| `site:route-leave` | 離開目前路由 | `{ from, fromPath }` |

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

`lifecycle:loaded` 在 `activate` 回傳之後才發，所以你在 `activate` 裡註冊的監聽收得到它。
`site:` 開頭的是站級事件，由宿主從站點匯流排轉發；插件自己的事件（`api.emit`）不帶這個前綴，
兩套不會撞名。插件停掉時，宿主會連同它的全部監聽一起清掉。
### 4.3 註冊頁面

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

`path` 會覆蓋同名靜態路由——所以**不要註冊站內既有的路徑**。`render()` 回傳 HTML 字串。

`registerPage()` 受 `meta.json` 的 `page` 開關約束：沒寫、寫 `false` 時呼叫被忽略並回傳
`false`，主控台會留下 `[plugin] <套件名稱> registerPage ignored: meta.settings.page is not enabled`。
`settings.page` 寫 `true`、非空檔名，或頂層 `page` 寫 `true` 都算開啟。

在 `meta.json` 裡寫 `"page_header": true`（`settings.page_header` 或頂層均可）後，這個頁面
進入完全自訂版式：`render()` 回傳的 HTML 就是 `#mcsog-view` 的全部內容，站點不額外包裹、
不加標題，並給檢視加 `mcsog-view--plugin-free` 清掉預設內距。未設定或 `false` 時保持上面的
預設渲染方式。`mounted(rootEl)` 拿到的 `rootEl` 仍是檢視裡的第一個元素（即你回傳的根節點）。

### 4.4 儲存

```js
api.storage.set('theme', { color: 'red' })
api.storage.get('theme', {})      // 读不到时返回第二个参数
api.storage.remove('theme')
```

按插件 ID 加前綴（`mcsog_plugin_<id>_*`），不會和別的插件或站點資料衝突。
存在 localStorage，**跟著瀏覽器走，不跨裝置**。

### 4.5 其他

| 成員 | 說明 |
|---|---|
| `api.ui.toast(msg, kind)` | 站點提示，`kind` 可為 `success`/`warn`/`error` |
| `api.i18n.locale()` | 目前語言，如 `zh`、`en` |
| `api.i18n.pick(map, fallback)` | 從 7 語言物件裡挑目前語言 |
| `api.http.get(path)` | 同源 GET，回傳 JSON |
| `api.http.post(path, body)` | 同源 POST JSON |
| `api.dom.el(tag, cls, text)` | 建立元素 |
| `api.dom.on(node, evt, fn)` | 綁定事件，回傳解綁函式 |
| `api.config.get(key)` | 讀本插件登記的設定項目（見 2.1） |
| `api.dev.info/warn/error(msg)` | 帶套件名稱與時間的主控台日誌輸出（見 4.9） |

### 4.6 彈窗與提示

提示（toast）三檔，對應三種圖示與顏色：

| kind | 用在哪 |
|---|---|
| `success` | 做成了某件事（預設，不寫就是這個） |
| `warn` | 沒做成，但還能繼續 |
| `error` | 失敗了，需要讀者處理 |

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

`body` / `footer` 是 HTML 字串，和站點自己的彈窗同一套樣式（`.mcsog-btn`、
`.mcsog-modal__actions` 等）。`data-mcsog-modal-close` 是關閉按鈕的約定標記，遮罩點擊與 Esc
也都可以關閉。

需要「是 / 否」時用 `confirm`，它回傳 `Promise<boolean>`：

```js
const ok = await api.ui.confirm({
  title: '删除这个文件？',
  body: '删除后无法恢复。',
  confirmText: '删除',
  cancelText: '取消'
})
if (ok) { /* … */ }
```

關掉彈窗等同「否」——沒點確認就不算同意，不需要呼叫端再判斷一次。

### 4.7 樣式

插件要貼合站點換膚時，**不要往頁面裡注入自己的樣式表**：主題一切換它就成一塊不聽話的色塊。
改用 CSS 變數：

```js
api.style.set({
  '--mcsog-plugin-accent': '#3E7BFA',
  '--mcsog-plugin-radius': '12px'
})
```

變數名稱必須以 `--mcsog-plugin` 開頭（防止覆蓋站點的版面變數把整頁搞亂）。值寫在
`document.documentElement` 上，插件關閉時自動還原成設定前的值。

插件自己的樣式表裡這樣用：

```css
.my-badge {
  background: var(--mcsog-plugin-accent, #3E7BFA);
  border-radius: var(--mcsog-plugin-radius, 8px);
}
```

### 4.8 導覽

插件可以往站內導覽裡加三樣東西。全部按插件歸屬記帳，**關閉插件時一併撤掉**，不會留下點不動
的項目。插件只能動自己加的，站內既有分組不在此列。

#### 分組（帶項目）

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

渲染出來的就是側欄裡一個可收合的分組，和「開服教學」「資源下載」同形。

#### 無分類項目

```js
api.nav.item({
  key: 'my-entry',
  icon: 'clock',
  path: '/recent',
  label: { zh: '我的入口', en: 'My entry' },
  sub: { zh: 'ENTRY', en: '我的入口' }
})
```

不進任何分組，排在所有分組之後、設定入口之前。

#### 頂欄按鈕

```js
api.nav.topbar({
  key: 'my-bar',
  icon: 'sparkle',
  label: { zh: '快速操作', en: 'Quick action' },
  path: '/tools/regex'              // 或者 onClick: () => { … }
})
```

按鈕排在頂欄右側、主題切換之前。**視窗窄到放不下時**，插件按鈕會整組收進一個「更多」下拉
（帶文字標籤），而不是把搜尋框和頭像擠出去；裝得下就不變。

圖示名稱取自 `assets/icons/icon.svg` 裡的 symbol 名稱（`sparkle`、`clock`、`book-open`、`settings` 等）。


### 4.9 日誌輸出

```js
api.dev.log('info', '插件启动了')
api.dev.log('warn', '配置文件缺失，用默认值')
api.dev.log('error', '请求失败', { status: 500 })

// 等价写法
api.dev.info('插件启动了')
api.dev.warn('配置文件缺失，用默认值')
api.dev.error('请求失败')
```

主控台裡是這樣一行：

```
[21:24:19][cn.example.pkg][ INFO ] 插件启动了
[21:24:19][cn.example.pkg][ WARN ] 配置文件缺失，用默认值
[21:24:19][cn.example.pkg][ ERROR ] 请求失败 {status: 500}
```

三段固定內容：本地時間（時:分:秒）、插件的**套件名稱**、日誌等級。時間與套件名稱讓你在一個畫面幾十條
日誌裡一眼認出是哪條、哪個插件打的；等級決定用 `console.info` / `warn` / `error`，所以瀏覽器
自己會給它們上色，出問題的那幾條是黃的和紅的。

多給的參數按 `console` 的規矩並列輸出，物件保持可展開，不是先轉成字串。等級寫錯了（比如
`'debug'`）會按 `info` 處理，不會默默丟掉這條日誌。

### 4.10 訊息通知 `api.notify(options)`

給目前登入使用者自己的收件匣寫一則訊息，並按需再彈一則瀏覽器通知。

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

| 參數 | 類型 | 說明 |
|---|---|---|
| `title` | `string` | 必填。訊息標題，最多 200 字元；去掉前後空白後為空時回傳 `false` |
| `body` | `string` | 必填。訊息內文，最多 5000 字元；去掉前後空白後為空時回傳 `false` |
| `kind` | `string` | 選填。訊息類別，預設 `plugin`，最多 32 字元（去掉前後空白後截斷；空字串按 `plugin`） |
| `browser` | `boolean` | 選填，預設 `true`。不為 `false`、且瀏覽器支援通知並已授予通知權限（`Notification.permission === 'granted'`）時，寫入成功後同時彈出一則瀏覽器通知；點通知會跳到 `/messages` |
| `email` | `string` | 選填。目前僅作為參數佔位保留，**不會寄送電子郵件** |

**行為**

- 回傳 `Promise<boolean>`：成功寫入目前登入使用者的收件匣後回傳 `true`（滿足條件時同一條呼叫裡已彈出瀏覽器通知），否則回傳 `false`。
- 只寫入目前登入工作階段使用者自己的收件匣；**未登入時回傳 `false`**。`title` / `body` 為空也直接回傳 `false`；超過長度上限的內容會被截斷到上限，不會因此報錯。
- 瀏覽器通知需要讀者事先授權；未授權、被拒絕或瀏覽器不支援時，**訊息照常寫入**，只是不彈系統通知。`browser: false` 時只寫訊息。
- 寫入成功後，開著的頂欄訊息按鈕（未讀角標）、下拉訊息盒與 `/messages` 訊息頁會重新整理。
- 訊息通知能力由站點按插件套件識別開通；未具備該能力的插件呼叫時直接回傳 `false`，不會寫入訊息、不會彈通知，也不會出現在「插件通知」清單裡。
- 具備能力的插件第一次呼叫 `api.notify()` 後，會自動登記到「設定 → 通知 → 插件通知」框裡。該框按插件各給一個開關，**首次登記後預設關閉，可在設定頁的「插件通知」框開啟**；開關關閉時該插件的每次呼叫都回傳 `false`，訊息與瀏覽器通知都不會發出，開啟後恢復。開關狀態儲存在目前瀏覽器。
- 插件通知獨立於「設定 → 通知」裡的公告 / 資源 / 教學等訂閱項目，也獨立於該頁的通知總開關。

**訊息模組一覽**

- 讀者側：頂欄信封按鈕顯示未讀角標，點開是下拉訊息盒；完整訊息清單在 `/messages`（舊別名 `/massages` 會重新導向過去）；未登入時看到「登入後檢視訊息」。
- 傳送側：有編輯權限的讀者可在編輯模式下使用底部編輯工具列的「訊息」按鈕傳送訊息（全部使用者或指定使用者）開啟同一個傳送面板；兩者都提交到 `POST /api/messages/send`。
- 插件側：`api.notify()` 寫入的插件訊息歸入目前登入讀者自己的收件匣；讀者能否收到某個插件的訊息，由「設定 → 通知 → 插件通知」框裡該插件的開關決定。


---

## 5. 註冊自己的 API

插件可以把功能發布出來，給別的插件用。

### 5.1 發布

```js
export function activate(api) {
  api.provide('formatDate', (d) => new Date(d).toISOString().slice(0, 10))
  api.provide('config', { locale: 'zh', verbose: false })
}
```

命名空間就是 `meta.json` 的 `packagename`。同名重複註冊會保留第一次並打警告——
防止一個插件悄悄替換另一個的 API。

### 5.2 呼叫

**在別的插件裡：**

```js
export function activate(api) {
  const base = api.use('com.example.base')
  base.formatDate(Date.now())
}
```

**在瀏覽器主控台裡：**

```js
mcsogPlugins['com.example.base'].formatDate(Date.now())
```

呼叫形式就是 **`套件名稱.API名稱()`**。

`api.use()` 對未載入的套件回傳空物件 `{}`，所以呼叫前可以判斷：

```js
const base = api.use('com.example.base')
if (typeof base.formatDate !== 'function') {
  console.warn('基础插件没有加载')
  return
}
```

---

## 6. 相依

### 6.1 宣告

```json
"dependencies": {
  "com.example.base": ">=1.0.0",
  "com.example.icons": "^2.1.0"
}
```

鍵是**套件名稱**，值是版本範圍。

### 6.2 支援的範圍寫法

| 寫法 | 含義 |
|---|---|
| `>=1.0.0` / `>1.0.0` / `<=2.0.0` / `<2.0.0` | 比較 |
| `=1.2.3` 或 `1.2.3` | 精確 |
| `^1.2.3` | 主版本相同且不低於 |
| `~1.2.3` | 次版本相同且不低於 |
| `*` 或省略 | 任意版本 |

無法解析的寫法一律按「不滿足」處理——寧可不下載，也不要帶著錯的相依執行。

### 6.3 載入順序

站點按相依關係**多輪載入**：每輪啟用所有相依已滿足的插件，直到某一輪沒有新增。
所以 A 相依 B 時，B 一定先於 A 啟用。

### 6.4 相依不滿足時

在「設定 → 插件」裡開啟開關時，如果相依缺失，會彈窗說明缺什麼：

```
这个插件需要先启用

缺少依赖：
· com.example.base >=1.0.0 (0.9.0) — 版本不满足
· com.example.icons ^2.1.0 — 未安装
```

**開關不會開啟**，直到相依就緒。

---

## 7. 安全規則

安裝時會對套件內所有 `js` / `mjs` / `css` / `html` 做靜態掃描，命中即拒絕安裝並列出原因。

### 7.1 JavaScript 會被拒絕的寫法

| 模式 | 原因 |
|---|---|
| `document.cookie` | 讀取 cookie |
| `eval(` / `new Function(` / `Function("...")` | 字串求值 |
| `XMLHttpRequest` / `sendBeacon` / `Worker` / `WebSocket` / `EventSource` | 自行發起網路 |
| `document.write(` | 覆寫文件 |
| `window.open(` / `location.href =` | 跳轉或彈窗 |
| `createElement('script')` / `src="https://..."` | 注入或載入遠端腳本 |

**需要請求資料就用 `api.http`**，它走同源、可被稽核。

### 7.2 CSS / HTML 會被拒絕的寫法

| 模式 | 原因 |
|---|---|
| `url(https://...)` 指向白名單以外的主機 | 資料外洩 |
| `expression(` / `-moz-binding` / `behavior:` | 歷史執行漏洞 |
| `javascript:` | 偽協定 |
| `<script>` / `<iframe>` / `<object>` / `<embed>` | 可執行內容 |
| `onclick=` 等內聯事件 | 未宣告的事件處理常式 |
| `<meta http-equiv="refresh">` | 自動跳轉 |
| 遠端 `<link rel=stylesheet>` | 外部樣式表 |

### 7.3 其他限制

- 只接受主題/插件該有的副檔名，**PHP 等可執行檔一律丟棄**
- 單個待掃描檔案 > 4MB 直接判為不安全
- 套件內不能有 `..` 路徑（防目錄穿越）
- 壓縮檔 ≤ 32MB，解壓縮後 ≤ 96MB，項目 ≤ 4000

---

## 8. 製作一個插件

插件就是一個資料夾，最少只要兩個檔案：`meta.json` 和 `index.js`。做好後直接在瀏覽器裡匯入預覽，不用碰伺服器。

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

**關鍵規則**：

- `id` 必須等於資料夾名稱，否則插件不會出現在清單裡
- `index.js` 必須匯出 `activate(api)`，否則匯入時報錯
- `packagename` 用反向網域，是別的插件 `api.use()` 時的參照鍵

### 8.2 目錄裡還有什麼

```
My-plugin/
├── meta.json      必需。身份声明
├── index.js       必需。入口，导出 activate(api)
├── src/           可选。逻辑模块，index.js 里 import 它们
└── public/        可选。图片、图标、样式
```

`public/` 裡的檔案透過 `api.asset('public/icon.svg')` 取得相對位址；本地插件回傳的是瀏覽器內的 blob 位址，同樣能直接用作 `<img src>`。

### 8.3 匯入並預覽

**第一步：準備封裝**

把插件資料夾打包成 zip，或者直接留著資料夾——兩種都能匯入。

```
My-plugin.zip          ← 整个文件夹压成 zip
    └── My-plugin/
        ├── meta.json
        └── index.js
```

壓縮檔裡帶一層同名資料夾沒關係，匯入時會自動剝掉。

**第二步：開啟開發者選項**

頁尾的版本號（形如 `:12ab89ac16`）**連點 10 次**，會提示「已開啟開發者模式」，此時 **設定** 頁多出「開發者選項」分頁。

> 關掉後分頁會隱藏，想再開啟就再連點 10 次。

**第三步：匯入**

進入 **設定 → 開發者選項**，在「匯入本地主題包 / 插件」裡：

- 點 **「選擇資料夾」** → 選 `My-plugin/` 整個目錄
- 或點 **「選擇檔案或 zip」** → 選 `My-plugin.zip`

不區分主題和插件，匯入時讀清單自動判斷：有 `meta.json` 就是插件，有 `theme.json` 就是主題包。

**第四步：啟用**

匯入成功後會出現一行：

```
我的插件  插件
v1.0.0  你的名字
1.2 KB  2 files
[启用] [更新] [删除]
```

點 **啟用**，這一行收起為單行，插件立即開始執行。

**第五步：檢視**

進入 **設定 → 插件**，你會看到自己的插件出現在站點插件旁邊，帶橘色「本地」標記：

```
┌────────────────────────────────────────┐
│ 本地 我的插件                  [●━] 开 │
│ v1.0.0 · 你的名字 · 本机导入            │
│ 一句话说明这个插件做什么                 │
└────────────────────────────────────────┘
```

右側的滑動開關控制執行狀態，關掉即停止。

### 8.4 管理本地插件

在 **設定 → 開發者選項** 裡，每列的三個按鈕：

| 按鈕 | 作用 |
|---|---|
| **啟用 / 停用** | 啟用後才會出現在插件頁並執行 |
| **更新** | 重新選擇資料夾，用目前內容覆蓋已匯入的版本 |
| **刪除** | 從瀏覽器裡徹底移除，同時停止執行 |

改動程式碼後用「更新」重新匯入即可看到新效果，不用刪除再重新加一遍。

### 8.5 本地插件的限制

| 項目 | 說明 |
|---|---|
| 儲存位置 | 只存在目前瀏覽器，換瀏覽器或清除站點資料後消失 |
| 生效範圍 | 只影響自己，其他訪客看不到 |
| 單檔上限 | 4 MB；程式碼裡有大段資料時請注意 |
| `registerPage` | 本地插件沒有伺服器端路由，呼叫會被忽略；用 DOM 注入代替 |
| 相依檢查 | `dependencies` 只對站點插件生效，本地插件不做版本檢查 |

### 8.6 交給管理人員

本地預覽滿意後，把插件資料夾交給站點管理員。管理員會把它放進儲存庫並部署，之後所有訪客都能在插件頁看到它。

交給管理員時提供這兩樣就夠：

1. 插件資料夾（或 zip）
2. 一句話說明這個插件做什麼

本地匯入的版本只在你自己瀏覽器裡，管理員需要重新放一份到站點目錄，這一步由管理員完成。


## 9. 除錯

| 現象 | 檢查 |
|---|---|
| 管理清單裡沒有 | `meta.json` 是否在壓縮檔根目錄（或唯一子目錄裡） |
| 開啟開關沒反應 | 主控台看 `[plugin] <id> failed to activate` |
| 頁面 404 | `registerPage` 的 `path` 是否與存取位址完全一致 |
| 別的插件調不到我的 API | `packagename` 是否填了；`api.provide` 是否在 `activate` 裡同步執行 |
| 上傳被拒 `unsafe` | 彈窗會列出檔案和原因，按第 7 節改 |
| 上傳被拒 `not_newer` | 改版本號，必須高於已安裝的 |
| 上傳被拒 `no_manifest` | 壓縮檔裡沒有 `meta.json` |

主控台裡可以直接呼叫任何已載入插件的 API：

```js
Object.keys(mcsogPlugins)                  // 已注册的包名
mcsogPlugins['com.example.base']           // 该包的全部导出
```

---

## 10. 檢查清單

- [ ] `meta.json` 在壓縮檔根目錄
- [ ] `id` 與壓縮檔名稱一致
- [ ] 填了 `packagename`（要給別人呼叫的話）
- [ ] `name` 和 `description` 七種語言齊全
- [ ] 更新時 `version` 高於已安裝版本
- [ ] `dependencies` 裡的套件名稱與對方 `packagename` 完全一致
- [ ] 沒有使用第 7 節列出的寫法
- [ ] 需要網路就用 `api.http`，沒有自己發請求
- [ ] `mounted` 裡綁的監聽在 `unmounted` 裡解綁
