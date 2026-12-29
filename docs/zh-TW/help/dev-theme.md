---
title: MCSOG 主題開發
slug: dev-theme
updated: 2026-12-24
---

# 主題設計
---

## 1. 目錄結構

```
theme/
└── 主题ID/                  ← 文件夹名就是主题 ID，只能用 A-Z a-z 0-9 _ -
    ├── theme.json           ← 必需。元信息
    ├── motion.json          ← 可选。注册 / 覆盖各部分动效（见第 10 节）
    ├── css/                 ← 必需。样式表
    │   ├── tokens.css
    │   ├── base.css
    │   └── ...
    ├── fonts/               ← 可选。字体文件
    └── icons/               ← 可选。图标库
```

支援增量替換（僅替換已定義的部分 `tokens.css`）。

---

## 2. theme.json

```json
{
  "id": "",  //主题id
  "version": "",  //版本号x.x.x
  "name": {  //主题名称
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  },
  "author": "",  //作者
  "description": {  //简介
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  }
}
```

## 3. 樣式檔案與載入順序

放在 `css/` 下，依下列順序載入。這個順序不能變，後面的檔案依賴前面的檔案。

| 順序 | 檔案 | 職責 |
|---|---|---|
| 1 | `fonts.css` | `@font-face` 宣告。會被內嵌進 HTML 的 `<style>` |
| 2 | `tokens.css` | 設計 Token（CSS 變數）。**換配色只改這個** |
| 3 | `base.css` | 元素預設樣式、重置 |
| 4 | `layout.css` | 頁面骨架、格線、側欄 |
| 5 | `components.css` | 元件：卡片、按鈕、導覽、彈窗、清單… |
| 6 | `tools.css` | 工具頁 |
| 7 | `motion.css` | 過渡與動畫 |
| 8 | `responsive.css` | 斷點與行動裝置 |
| 9 | `container.css` | 容器寬度 |
| 10 | `doc-rich.css` | 文件富文字（表格、程式碼區塊、步驟區塊…） |
| 11 | `doc-callout.css` | 文件提示區塊 |
| 12 | `ui-enhance.css` | UI 增強動效、霧面表面與 LiquidGlass 輕提示（主題同名檔案後載入，可整段覆蓋） |

另有一個按需載入的檔案：

| 檔案 | 載入時機 |
|---|---|
| `tools-commands.css` | 只在 `/tools/commands` 頁面載入 |

---

## 4. 設計 Token

`tokens.css` 裡定義全部 CSS 變數，共 211 個。變數名稱統一前綴 `--mcsog-`。

主要分組：

| 分組 | 範例 | 說明 |
|---|---|---|
| 品牌色 | `--mcsog-brand-lime` `--mcsog-brand-link` `--mcsog-brand-ink` | 強調色、連結色、深色文字 |
| 狀態色 | `--mcsog-state-ok` `--mcsog-state-warn` `--mcsog-state-danger` `--mcsog-state-info` | 成功 / 警告 / 危險 / 資訊 |
| 背景 | `--mcsog-bg-page` `--mcsog-bg-card` `--mcsog-bg-sunk` `--mcsog-bg-code` | 頁面、卡片、下沉區、程式碼 |
| 玻璃 | `--mcsog-glass-nav` `--mcsog-glass-main` + `--mcsog-blur-md` | 導覽列等半透明表面 |
| 文字 | `--mcsog-text-1` … `--mcsog-text-4` | 由主要到次要的四級文字 |
| 線條 | `--mcsog-line-1` `--mcsog-line-2` `--mcsog-line-3` | 邊框與分隔線 |
| 淡色 | `--mcsog-tint-lime` `--mcsog-tint-ok` … | 用於提示區塊、選取狀態背景 |
| 圓角 | `--mcsog-r-4` `--mcsog-r-8` `--mcsog-r-12` `--mcsog-r-full` | |
| 間距 | `--mcsog-sp-4` … `--mcsog-sp-24` | 4px 基準 |
| 字級 | `--mcsog-fs-12` … `--mcsog-fs-24` | |
| 動效 | `--mcsog-dur-fast` `--mcsog-ease-out` | 時長與緩動 |

**深色模式**：`tokens.css` 裡同時定義 `:root`（淺色）與 `[data-theme="dark"]`（深色）兩套值。
新主題必須兩套都給，否則深色模式下會出現無法閱讀的配色。

最小可用主題範例：

```css
/* theme/MyTheme/css/tokens.css */
:root {
  --mcsog-brand-lime: #4f8cff;
  --mcsog-brand-link: #4f8cff;
}
[data-theme="dark"] {
  --mcsog-brand-lime: #7aa9ff;
  --mcsog-brand-link: #7aa9ff;
}
```

---

## 5. 字型

字型檔案放 `fonts/`，`fonts.css` 裡用**相對路徑**引用：

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

`url('../fonts/...')` 這個寫法是約定：伺服器會把 `fonts.css` 內嵌進 HTML，
並把 `../fonts/` 改寫成該主題的實際位址。寫絕對路徑會讓其他主題用不了自己的字型。

字型檔名建議帶內容雜湊（例如 `MySans-Regular.a1b2c3d4.woff2`），方便長期快取。

---

## 6. 圖示

圖示庫是 SVG sprite，放 `icons/hmos.svg`，每個圖示一個 `<symbol id="名字">`。

目前預設主題提供 39 個圖示，常用 ID：

```
home  search  clock  random  book-open  server  box  download  package
map   wrench  settings  shield  cpu  terminal  layers  globe
chevron-right  chevron-down  arrow-left  menu  user  log-out
copy  check  x  plus  minus  grid  list  play
info  alert-circle  warn-triangle  sparkle  sun  moon  auto  contrast
```

頁面透過 `icon('名字')` 引用，輸出：

```html
<svg class="mcsog-icon"><use href="/assets/theme/<主题ID>/icons/hmos.svg#名字"></use></svg>
```

**新主題不必提供全部 39 個**，但用到的必須存在，否則那個位置會顯示空白。
不提供 `icons/hmos.svg` 時會退回站點共用的 `/assets/icons/hmos.svg`。

---

## 7. 其他資源

主題目錄裡可以放任意檔案（圖片、紋理等），按相對路徑引用：

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

只允許透過 `/assets/theme/<主題ID>/...` 存取，路徑不能跳出主題目錄。

---

## 8. 載入與切換機制

理解這幾條能省很多除錯時間：

1. **選擇存在 cookie `mcsog_theme`**，值是主題 ID，有效期一年。
2. **未知或已刪除的主題 ID 會自動退回 `Default`**，不會白屏。
3. **檔案位址是 `/assets/theme/<ID>/css/...`**，由 nginx 靜態直出，不走 PHP。
   快取策略是 `immutable` + ETag，主題檔案改了要改檔名或等快取過期。
4. **頁面 HTML 有伺服器端快取，快取鍵包含主題 ID**，所以不同主題互不干擾。
   改完主題若沒生效，清一次快取：`rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` 會被內嵌**，圖示 sprite 位址透過 `window.__MCSOG_BOOT__.theme.iconSprite` 下發。

---

## 9. 製作一個本地主題

主題包就是一個資料夾，最少只要兩個檔案：`theme.json` 和 `css/tokens.css`。做好後直接在瀏覽器裡匯入預覽，不用碰伺服器。

### 9.1 最小可用的主題

```
MyTheme/
├── theme.json
└── css/
    └── tokens.css
```

`theme.json`：

```json
{
  "id": "MyTheme",
  "name": {
    "zh": "我的主题",
    "en": "My Theme"
  },
  "version": "1.0.0",
  "author": "你的名字",
  "description": {
    "zh": "一句话说明这个主题的样子",
    "en": "One line about how it looks"
  }
}
```

`css/tokens.css` 只寫要改的變數，沒寫的沿用預設主題：

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**關鍵規則**：`id` 必須和資料夾名稱完全一致，否則主題不會出現在清單裡。

### 9.2 能覆蓋哪些檔案

主題只要提供同名檔案，就疊在預設主題對應檔案之上：

```
MyTheme/
├── theme.json          必需
├── css/                必需
│   ├── tokens.css      颜色、间距、圆角、字体、动效
│   ├── base.css        全局重置与排版
│   ├── layout.css      顶栏、侧栏、页脚、栅格
│   ├── components.css  按钮、卡片、输入框、弹窗……
│   ├── doc-rich.css    文档正文排版
│   ├── tools.css       工具页
│   └── ...             其余同名文件按需覆盖
├── fonts/              自定义字体文件
└── icons/
    └── icon.svg        图标
```

想改按鈕就新建 `css/components.css` 寫你的規則，不用複製另外九百條。**只換配色就只放 `tokens.css`**，其餘刪掉即可，不會被請求。

### 9.3 匯入並預覽

**第一步：準備封裝**

把主題資料夾打包成 zip，或者直接留著資料夾——兩種都能匯入。

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

壓縮檔裡帶一層同名資料夾沒關係，匯入時會自動剝掉。

**第二步：開啟開發者選項**

頁尾的版本號（形如 `:3989115b31`）**連點 10 次**，會提示「已開啟開發者模式」，此時 **設定** 頁多出「開發者選項」分頁。

**第三步：匯入**

進入 **設定 → 開發者選項**，在「匯入本地主題包 / 插件」裡：

- 點 **「選擇資料夾」** → 選 `MyTheme/` 整個目錄
- 或點 **「選擇檔案或 zip」** → 選 `MyTheme.zip`

不區分主題和插件，匯入時讀清單自動判斷：有 `theme.json` 就是主題包，有 `meta.json` 就是插件。

**第四步：啟用**

匯入成功後會出現一行：

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**第五步：選取**

進入 **設定 → 外觀 → 主題設定**，會看到多出一張帶橘色「本地」標記的卡片，點擊後可以預覽。

### 9.4 管理本地主題

在 **設定 → 開發者選項** 裡，每列的三個按鈕：

| 按鈕 | 作用 |
|---|---|
| **啟用 / 停用** | 啟用後才會出現在外觀設定；停用時若正在使用，會一併卸載 |
| **更新** | 重新選擇資料夾，用目前內容覆蓋已匯入的版本 |
| **刪除** | 從瀏覽器裡徹底移除，同時停止使用 |

> 資料夾匯入模式下，改動主題檔案後，用「更新」重新匯入即可看到新效果，不用刪除再重新加一遍。

### 9.5 本地主題的限制

| 項目 | 說明 |
|---|---|
| 儲存位置 | 只存在目前瀏覽器，換瀏覽器或清除網站資料後消失 |
| 生效範圍 | 只影響自己，其他訪客看不到 |
| 單檔上限 | 4 MB；主題素材多時建議壓縮圖片 |
| `order` | 本地預覽時無影響，僅影響部署後在外觀清單裡的排序 |

### 9.6 交給管理人員

本地預覽滿意後，把主題資料夾交給站點管理員。管理員會把它放進儲存庫並部署，之後所有訪客都能在外觀設定裡選到它。

交給管理員時提供這兩樣就夠：

1. 主題資料夾（或 zip）
2. 一句話說明這是什麼主題

本地匯入的版本只在你自己瀏覽器裡，管理員需要重新放一份到站點目錄，這一步由管理員完成。


### 9.7 訊息元件

訊息（頂欄信封圖示、下拉訊息盒、訊息頁、設定頁的插件通知區、傳送訊息工具）的樣式同樣走主題覆蓋：`theme/Default/css/components.css` 先載入，主題自己的 `css/components.css` 後載入。元件裡沒有用固定顏色或 `!important` 壓住主題 Token，換配色優先改 `tokens.css`；要改形狀或尺寸，在主題的 `components.css` 裡寫同名選擇器即可，不需要提高優先級。

| 位置 | 可覆蓋的類別名稱 |
|---|---|
| 頂欄入口 | `.mcsog-topbar__messages`、`.mcsog-topbar__messages-icon`、`.mcsog-topbar__messages-badge` |
| 下拉訊息盒 | `.mcsog-msgbox`、`.mcsog-msgbox__list`、`.mcsog-msgbox__item`、`.mcsog-msgbox__main`、`.mcsog-msgbox__row`、`.mcsog-msgbox__item-title`、`.mcsog-msgbox__item-time`、`.mcsog-msgbox__item-body`、`.mcsog-msgbox__empty`、`.mcsog-msgbox__foot`、`.mcsog-msgbox__all`、`.mcsog-msgbox__clear` |
| 訊息狀態 | `.mcsog-is-unread`（未讀項目）、`.mcsog-is-active`（目前選取項目、信封高亮）、`.mcsog-msgbox__dot` |
| 訊息頁 | `.mcsog-messages`、`.mcsog-messages__layout`、`.mcsog-messages__list-pane`、`.mcsog-messages__list`、`.mcsog-messages__item`、`.mcsog-messages__content-pane`、`.mcsog-messages__detail-title`、`.mcsog-messages__detail-meta`、`.mcsog-messages__detail-body`、`.mcsog-messages__state` |
| 設定頁插件通知 | `.mcsog-settings__plugin-notify`、`.mcsog-settings__plugin-empty` |
| 傳送訊息工具 | `.mcsog-tool-messages` 及其 `__form` / `__input` / `__textarea` / `__result` |

除通用 Token（`--mcsog-bg-card`、`--mcsog-text-1`…、`--mcsog-line-1`、`--mcsog-brand-lime`、`--mcsog-tint-lime`、`--mcsog-state-danger`、字級與圓角等）外，下拉盒還有自己的局部變數：

| 變數 | 預設 | 作用 |
|---|---|---|
| `--mcsog-msgbox-item-h` | `68px` | 單條訊息的高度；清單高度固定為 3 條（`calc(變數 × 3)`） |

```css
/* theme/MyTheme/css/components.css —— 只写要改的部分 */
.mcsog-msgbox {
  --mcsog-msgbox-item-h: 76px;
  border-radius: var(--mcsog-r-8);
}
.mcsog-topbar__messages-badge {
  background-color: var(--mcsog-brand-orange);
  color: #fff;
}
```

展開/收起用 `.mcsog-is-open`、清空用 `.mcsog-is-clearing`、查看全部的離場用 `.mcsog-is-leaving` 做狀態切換，過渡由 `--mcsog-dur-base`、`--mcsog-dur-fast`、`--mcsog-ease-out` 控制。主題若改這幾個動效 Token，下拉盒、清空與查看全部的動畫會一起變化；若要關閉動畫，可覆蓋這三個狀態規則或直接設定 `transition: none`。

## 10. 主題包註冊 / 覆蓋動效（motion.json）

站點的 UI 增強動效（下拉選單、彈窗、訊息盒、選擇器、核取方塊、開關、分頁標籤、輕提示、按鈕、底部導覽）**可以由主題包改寫**。最省事的方式是在主題根目錄放一個可選的 `motion.json`，按「部分 → 欄位」宣告動效參數；站點會把它變成 `:root` 上的一組 CSS 變數，增強樣式表（`Default/css/ui-enhance.css`，每套主題都會載入）用 `var(--mcsog-ue-…, 內建預設值)` 讀取。**沒寫的欄位保持預設主題的動效**，所以只宣告想改的部分即可。

### 10.1 檔案位置

```
theme/<主题ID>/motion.json        ← 与 theme.json 同级、可选
```

本地匯入的主題（開發者選項 → 本地主題包）同樣支援：封裝裡帶 `motion.json` 時，在瀏覽器裡預覽也會立即套用，不需要部署。

### 10.2 格式

```json
{
  "version": 1,
  "parts": {
    "下拉部分名": { "字段": "值" }
  }
}
```

`version` 僅為記錄，可省略；`parts` 也可省略，直接把部分名稱寫在頂層。未知的部分或欄位會被忽略，值不合法（類型不對）的欄位也會被忽略並沿用預設，不會影響頁面其他部分。

### 10.3 可覆蓋的部分與欄位

| 部分（`parts` 鍵） | 作用位置 | 可用欄位（預設值） |
|---|---|---|
| `dropdown` | 下拉選單：語言切換、使用者選單、插件選單、頂欄「更多」選單及選單項目錯峰浮現 | `duration` `0.44s` 展開時長（頂欄更多 `0.34s`、插件選單 `0.36s`）· `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `offset` `-8px` 收起位移（使用者選單 `-10px`）· `scale` `0.82` 收起縮放 · `itemDuration` `0.2s` 選單項目浮現時長 · `stagger` `22ms` 相鄰選單項目延遲 · `enter` `mcsog-ue-menu-in` · `leave` `mcsog-ue-menu-out` · `leaveDuration` `0.2s`（使用者選單 `0.22s`、更多選單 `0.16s`） |
| `msgbox` | 頂欄訊息盒（信封）展開 / 收起、訊息項目錯峰 | `duration` `0.44s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.22s`（離場收起 `0.16s`）· `offset` `-10px` · `scale` `0.86` · `itemDuration` `0.2s` · `stagger` `22ms` |
| `dialog` | 彈窗（模態框）入場 / 退場 | `duration` `0.44s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.24s` · `enter` `mcsog-ue-dialog-in` · `leave` `mcsog-ue-dialog-out` |
| `toast` | 回退用站點手寫輕提示（UI 增強關閉 / vendor 載入失敗時）的入場 / 離場。UI 增強開啟後的輕提示是官方 `GlassToaster`，其到達 / 離場 / 展開由元件自己的 spring / transition 驅動，不走這些 CSS 變數 | `duration` `0.56s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.2s` · `enter` `mcsog-ue-toast-in` · `leave` `mcsog-ue-toast-out` |
| `select` | 原生 `<select>` 的可自訂選擇器下拉（Chrome 等支援 `appearance: base-select` 的瀏覽器） | `duration` `0.4s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.2s` · `offset` `-8px` · `scale` `0.92` |
| `checkbox` | 核取方塊按下回縮、勾選彈跳 | `duration` `0.34s`（勾選彈跳）· `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `pressDuration` `0.22s` · `pressEasing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressScale` `0.86` · `pop` `mcsog-ue-check-pop` |
| `switch` | 設定頁開關滑塊的 CSS 過渡（液態玻璃關閉時的原生開關）。液態玻璃開啟時改用官方 `GlassSwitch`，其彈性由畫布元件的 spring 驅動 | `duration` `0.42s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `tabs` | 分段標籤的高亮指示條 | `duration` `0.5s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `button` | 按鈕 / 圖示按鈕的懸停與按下回饋 | `duration` `0.32s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressDuration` `0.1s` · `hoverLift` `1px` · `hoverScale` `1.02`（圖示按鈕 `1.04`）· `pressScale` `0.95`（圖示按鈕 `0.9`） |
| `bottomNav` | 底部導覽：原版窄螢幕進出場動畫（UI 增強關閉時）；UI 增強開啟且液態玻璃關閉（霧面底欄）時的滑塊 `.bar-glide`、融球 `.bar-goo` 與列高過渡。WebGL 液態玻璃的透鏡 / 融球由元件內部的渲染引擎驅動，不走 CSS 變數 | `duration`（滑塊 / 原版進出場）· `easing` · `gooDuration`（融球分離 / 合體，預設 `0.5s` / `0.4s`）· `heightDuration`（列高 `0.16s`） |

| `glass` | 液態玻璃元件（官方 `GlassToaster` / `GlassTabBar` 及主題可調的光學參數）：toast 的 `tint` / `blur` / `darkBorderAlpha`；其餘為折射 / 色散 / 霧面配比 | `tint` `0.6`（0–1 色罩）· `blur` `10.25`（px，霧面模糊）· `refraction` `1` · `dispersion` `0.12`（toast 預設按元件用 `0`，此處為統一變數）· `bendDepth` `0.7` · `bendCurve` `12` · `saturation` `1.5` · `frostMix` `0.89` · `frostEdge` `1.15` · `darkBorderAlpha` `0.22`（深色玻璃內緣線透明度，站點把上游 `.79` 降到 `.22`，避免深色堆疊露出亮白細線） |

**取值類型**（不合法會被忽略）：

| 類型 | 寫法 | 範例 |
|---|---|---|
| 時長（`*Duration`、`duration`、`stagger`） | 數字 + `ms` 或 `s` | `"460ms"`、`"0.44s"` |
| 緩動（`easing`、`*Easing`） | `ease` / `ease-in` / `ease-out` / `ease-in-out` / `linear` / `cubic-bezier(x1, y1, x2, y2)` | `"cubic-bezier(.34,1.56,.64,1)"` |
| 長度（`offset`、`hoverLift`） | 數字 + `px` / `rem` / `em` / `%`，可為負 | `"-14px"`、`"8px"` |
| 縮放（`scale`、`pressScale`、`hoverScale`） | 數字（或數字字串），絕對值 ≤ 20 | `0.9`、`1.04` |
| 關鍵影格名稱（`enter`、`leave`、`pop`） | 字母 / 底線開頭，僅 `A-Z a-z 0-9 _ -` | `"my-drop-in"` |

### 10.4 範例：給某個主題換一套下拉動畫

`theme/MyTheme/motion.json`：

```json
{
  "version": 1,
  "parts": {
    "dropdown": {
      "duration": "560ms",
      "easing": "cubic-bezier(0.22, 1.4, 0.36, 1)",
      "offset": "-16px",
      "scale": 0.92,
      "stagger": "36ms",
      "itemDuration": "260ms"
    },
    "checkbox": { "pressScale": 0.78, "duration": "420ms" },
    "toast": { "duration": "0.72s", "leaveDuration": "260ms" }
  }
}
```

效果：切到這個主題（cookie `mcsog_theme=MyTheme`）後，語言 / 使用者 / 插件 / 頂欄更多選單展開用 560ms 的過衝緩動、從 -16px / 0.92 縮放彈入（原先 0.44s、-8px、0.82），選單項目每項間隔 36ms 浮現；核取方塊按下縮到 0.78、勾選彈跳 420ms；輕提示入場 0.72s、離場 260ms。切回 `Default` 立即恢復預設動效，互不影響。

### 10.5 自訂關鍵影格（enter / leave / pop）

`enter`、`leave`、`pop` 只接受**關鍵影格名稱**，`@keyframes` 由主題自己在任意一份樣式表裡定義（推薦 `css/motion.css`，它和主題其他樣式一樣後載入）。例如讓下拉選單用主題自己的「從左滑入 + 回彈」：

```css
/* theme/MyTheme/css/motion.css */
@keyframes my-drop-in {
  0%   { opacity: 0; transform: translate3d(-18px, 0, 0) scale(0.94); }
  60%  { opacity: 1; transform: translate3d(4px, 0, 0) scale(1.02); }
  100% { opacity: 1; transform: translate3d(0, 0, 0) scale(1); }
}
```

```json
{
  "parts": {
    "dropdown": { "enter": "my-drop-in", "duration": "0.5s" }
  }
}
```

`enter` / `leave` 目前作用於頂欄「更多」選單與插件選單的 `animation`；語言切換、使用者選單、訊息盒是 `transition` 驅動（沒有獨立關鍵影格名稱），用 `duration` / `easing` / `offset` / `scale` 調整。關鍵影格若沒有定義，相應元素的入場動畫不會播放（內容仍會正常顯示）；用 `prefers-reduced-motion` 關閉動畫的設定照常優先於這些值。

### 10.6 等價的 CSS 變數（進階）

`motion.json` 的每個欄位就是一條 CSS 自訂屬性，命名規則：`--mcsog-ue-<部分>-<欄位>`，**部分名稱與欄位名稱由駝峰轉短橫線**（`itemDuration` → `item-duration`，`bottomNav` → `bottom-nav`）：

```
--mcsog-ue-dropdown-duration: 560ms;
--mcsog-ue-dropdown-easing: cubic-bezier(0.22, 1.4, 0.36, 1);
--mcsog-ue-dropdown-item-duration: 260ms;
--mcsog-ue-msgbox-offset: -14px;
--mcsog-ue-checkbox-press-scale: 0.78;
--mcsog-ue-bottom-nav-goo-duration: 0.6s;
```

非 `bottomNav` 的變數也可以直接寫在主題的 `css/tokens.css` 裡（`:root { … }`）；`bottomNav` 的覆蓋規則只在主題帶 `motion.json` 時啟用（站點會在 `<html>` 上加 `data-mcsog-motion="1"`），避免誤傷主題自己在 `motion.css` 裡寫的底欄動畫。主題宣告了 `motion.json` 後，站點會在 HTML 裡輸出：

```html
<html … data-mcsog-motion="1">
<style data-mcsog-motion="1">:root{--mcsog-ue-dropdown-duration:560ms;…}</style>
```

`motion.json` 更新後，帶 `?v=` 的頁面 HTML 快取鍵會隨檔案指紋（修改時間 + 大小）變化，無需手動清 shell 快取；主題自己的 CSS 檔案仍是 immutable 長快取，改 `@keyframes` 所在檔案時請清一次 `var/cache/shell-*.html*` 或等快取過期（本地主題預覽無快取，儲存後重新匯入即可）。

### 10.7 主題包覆蓋液態玻璃元件、下拉表面與設定控制項

**預設行為（UI 增強開啟）**

| 元件 | 液態玻璃開啟（`html[data-mcsog-ui-glass="1"]`） | 液態玻璃關閉 |
|---|---|---|
| 頂欄下拉選單（語言 / 主題 / 使用者 / 更多 / 插件） | **實色主題卡片底** `var(--mcsog-bg-card)`，不透明、無 `backdrop-filter`；保留 UI 增強的全部展開 / 收起 / 錯峰動效 | 同左（與液態玻璃開啟時一致） |
| 訊息盒 | **實色主題卡片底** `var(--mcsog-bg-card)`，不透明、無 `backdrop-filter`；保留 UI 增強的全部展開 / 收起 / 錯峰動效 | UI 增強的霧面底（`--mcsog-ue-frost-bg` + `blur(18px) saturate(1.5)`） |
| 輕提示（toast） | 官方 LiquidGlass-Vue `GlassToaster`（`https://www.shenduzhiyou.com/components/toast`）：每條的 `GlassLayer` 走 WebGL 折射 / 色散；前導狀態圖示改用站點 `icon.js` 的 `mcsog-icon` sprite（成功 `check`、失敗 `x`、警告 `alert-circle`、資訊 `info`；載入態用站點 `.mcsog-toast__spinner`），顏色取狀態 Token | 同一個官方 `GlassToaster` 的霧面回退（`blur(10.25px) saturate(1.5)`，不建 WebGL） |
| 雲端同步「備份週期」（`.mcsog-cloud-cycles`） | 改為官方橫向 `GlassTabs`（`SegmentedControl` + `GlassTravelLens`，同一份 vendor / 同一 `GlassEngine`）；選取項目高亮 = `--mcsog-brand-lime`、文字取 `--mcsog-on-lime`（回退 `#1B1B1B`） | 保持站點原按鈕組（不改 DOM） |
| 設定頁開關 `.mcsog-settings__switch`（外觀 / 插件 / AI / 開發者 / 歷史 / 通知 / 雲端同步 / 插件設定彈窗） | 改為官方 `GlassSwitch`（`@ui-sdk/vue/switch` + 共用控制項渲染器），強調色由 `--mcsog-ue-switch-accent` 決定。原按鈕留在 DOM 中（`.mcsog-ue-control-original`，隱藏）承擔站點狀態與 click 入口，屬性變化自動同步回玻璃控制項 | 保持站點原生開關（CSS 過渡走 `motion.json` 的 `switch.*`） |
| Spark 工具頁開關 `.mcsog-spark-switch`（`label > input[type=checkbox] + .mcsog-spark-switch-slider`） | 同樣改為官方 `GlassSwitch`：原生軌道 `.mcsog-spark-switch-slider` 隱藏（`.mcsog-ue-control-original`），保留 React 受控 `input` 作為狀態與事件入口；點擊玻璃開關時觸發 `input.click()`，`input.checked` 變化自動同步回玻璃控制項 | 保持站點原生開關（CSS 過渡走 `motion.json` 的 `switch.*`） |
| 所有原生單滑桿 `input[type="range"]`（底欄透明度 `#mcsog-ue-opacity-range`、命令產生器 `.mcsog-tool-input` 的 slider 欄位等）及所有兩點式 `.mcsog-preview__dual`（插件設定 `data-cfg-thumb=low/high`、投影預覽工具 litematic 的 `[data-mcsog-preview-min]` / `[data-mcsog-preview-max]`、任意含兩個 range 的同類容器） | 改為官方 `GlassSlider`（`@ui-sdk/vue/slider` + 透鏡畫布，預設光學參數 `restFrost 1` / `lensScale 1` / `refraction 37` / `dispersion 0.12` / `rimIntensity 0.55`；站點控制項統一 `size:"sm"`（比原版 md 小一階：軌道 12→8px、軌道區 33.5→25px、圓頭 49.5→33px）），強調色由 `--mcsog-ue-slider-accent` 決定；兩點式渲染為上下兩條 GlassSlider（下限 / 上限，插件設定讀取原 `aria-label`，litematic 用 下限 / 上限 + 讀數）。**方向：下限（low / min）那條的已填充段從滑塊位置向右端鋪（即從右往左、朝上限方向；GlassSlider 本地擴充 `fillFrom:"end"`），上限（high / max）保持從左端鋪到滑塊（`fillFrom:"start"`）；拖曳狀態 / 聚焦狀態 / 無 WebGL 的 CSS 回退同樣鏡像。兩種來源的數值與互動語意不變。** 拖曳回寫隱藏原生 input 並派送 `input`（停手約 140ms 後補 `change`）；站點腳本程式化改 `min/max/step/value/disabled`（載入 / 清除 litematic、命令預設等）由 130ms 輪詢同步回玻璃滑桿；litematic 保留「拖過另一端會把另一端推著走」的原生行為，插件設定則鉗在另一端 | 保持站點控制項：原生 range（底欄透明度為上一輪的主題色自訂 range：`appearance:none`、6px 軌道 + 主題綠填充 / 圓形滑塊），兩點式保持原 `.mcsog-preview__dual` |

**主題可覆蓋的變數與選擇器**（寫進 `theme/<ID>/css/ui-enhance.css`，它在預設主題同名檔案之後載入；也可在 `css/tokens.css` 寫同名變數）：

| 變數 / 選擇器 | 預設 | 作用 |
|---|---|---|
| `--mcsog-ue-switch-accent` | 淺色 / 深色統一 `var(--mcsog-brand-lime, #C8EB21)`（站點主題色 lime） | `GlassSwitch` 畫布的開啟軌道強調色、焦點環、無 WebGL 時 CSS 回退色；主題包可覆蓋本變數（例如 `#e83e8c`），改 `--mcsog-brand-lime` 控制項也會跟隨 |
| `--mcsog-ue-slider-accent` | 淺色 / 深色統一 `var(--mcsog-brand-lime, #C8EB21)`（站點主題色 lime） | `GlassSlider`（透明度 + 兩點式 + 通用 range）的已填充段、焦點環、無 WebGL 回退色；主題包可覆蓋本變數，改 `--mcsog-brand-lime` 控制項也會跟隨 |
| `--mcsog-ue-dropdown-solid-bg` | `var(--mcsog-bg-card)` | 頂欄下拉選單（以及液態玻璃開啟時的訊息盒）的實色底；可換成主題自己的不透明卡片色 |
| `--mcsog-ue-glass-tint` `--mcsog-ue-glass-blur` `--mcsog-ue-glass-refraction` `--mcsog-ue-glass-dispersion` `--mcsog-ue-glass-bend-depth` `--mcsog-ue-glass-bend-curve` `--mcsog-ue-glass-saturation` `--mcsog-ue-glass-frost-mix` `--mcsog-ue-glass-frost-edge` `--mcsog-ue-glass-dark-border-alpha` | 對應 `motion.json` 的 `glass.*`（預設 0.6 / 10.25 / 1 / 0 / 0.7 / 12 / 1.5 / 0.89 / 1.15 / 0.22） | 官方 `GlassLayer` / `GlassToaster` 光學參數（toast 的 tint / blur / 深色內緣線即時讀取；選單玻璃層已撤掉） |
| `--mcsog-ue-frost-bg` `--mcsog-ue-frost-blur` `--mcsog-ue-frost-ring` | 卡片底 64%（深色 70%）/ 18px / 白 50%（深色 14%） | 液態玻璃關閉時的訊息盒（以及 `select` 下拉）表面 |
| `.mcsog-ue-switch-host` / `.mcsog-ue-slider-host` / `.mcsog-ue-range-host` / `.mcsog-ue-dual-host` / `.mcsog-ue-dual-row` | — | 包裹官方控制項的包裝元素（`.mcsog-ue-range-host` 用於其他任意 `input[type=range]`，預設 `flex:1 1 160px; width:100%`）；主題可在這裡改尺寸、間距、對齊（官方控制項內部由 vendor 的 canvas + Tailwind 樣式決定） |
| `.mcsog-ue-toast__icon`（及 `--success/--error/--warning/--info/--loading`） | 站點狀態 Token `--mcsog-state-ok/warn/danger/info`（警告與 `--mcsog-text-1` 相混提高淺色可讀性） | toast 前導圖示（站點 sprite）的大小 / 顏色；`loading` 內是 `.mcsog-toast__spinner` |
| `.mcsog-ue-cloud-tabs` / `.mcsog-ue-cloud-tabs__highlight` | 外殼 `--mcsog-bg-sunk` + `--mcsog-line-2` 內描邊；高亮 `--mcsog-brand-lime` | 雲端同步備份週期的官方 `GlassTabs` 外觀；選取文字 `--mcsog-on-lime`（回退 `#1B1B1B`） |
| `motion.json` `glass.*` | 見 §10.3 | 寫入 `:root` 的 `--mcsog-ue-glass-*`（`tint` `blur` `refraction` `dispersion` `bendDepth` `bendCurve` `saturation` `frostMix` `frostEdge` `darkBorderAlpha`），`Theme::motionStyle()` 輸出 |

範例：把開關 / 滑桿的強調色換成洋紅、下拉實色卡片改深藍灰、並壓低深色 toast 邊緣線：

```css
/* theme/MyTheme/css/ui-enhance.css */
html[data-mcsog-ui-enhance="1"] {
  --mcsog-ue-switch-accent: #e83e8c;
  --mcsog-ue-slider-accent: #e83e8c;
  --mcsog-ue-dropdown-solid-bg: #1b2230;
  --mcsog-ue-glass-dark-border-alpha: 0.16;
}
/* 包装层尺寸也可按主题调整 */
html[data-mcsog-ui-enhance="1"] .mcsog-ue-switch-host { margin-inline-start: 2px; }
html[data-mcsog-ui-enhance="1"] .mcsog-ue-slider-host { max-width: 200px; }
```

說明：
- 主題切回 `Default` 後，上述變數與包裝層都恢復預設；官方元件內部顏色（例如滑桿白色透鏡、`GlassSwitch` 的玻璃軌道）來自 vendor 內建的亮 / 暗 Token，`color` 由上面的強調色變數注入，**只替換主題色、不改變原版光學參數**。
- 設定頁開關 / 滑桿只在 `html[data-mcsog-ui-enhance="1"][data-mcsog-ui-glass="1"]` 同時成立時被替換；液態玻璃關閉會銷毀所有 `GlassSwitch` / `GlassSlider` 並還原站點原生控制項；UI 增強關閉時連 `glass-controls.js` 都不會載入，站點 0 改動。
- 舊的 `motion.json` `toast.*` / `switch.*` 仍用於 UI 增強關閉時的手寫回退 / 原生開關過渡，不再驅動官方 `GlassToaster` / `GlassSwitch`。
- 輕提示外觀覆蓋：現在原生 `#mcsog-lg-toast-host` 內是官方元件，主題可用 CSS 變數 `--mcsog-ue-glass-*` 或針對 `#mcsog-lg-toast-host [data-slot="toast"]` 的 CSS 覆蓋；`ui-enhance.css` 的 `.mcsog-ue-toast__icon*` 控制圖示顏色大小。

---

### 10.8 停用內建動效並使用自己的動畫（off）

如果主題想**完全不用**某一部分的 UI 增強動效、改用自己寫的動畫，就在該部分裡寫 `"off": true`：

```json
{
  "version": 1,
  "parts": {
    "button": { "off": true },
    "dropdown": { "off": true }
  }
}
```

`off` 對全部動效部分生效（`dropdown` `msgbox` `dialog` `toast` `select` `checkbox` `switch` `tabs` `button` `bottomNav`）；`glass` 寫 `"off": true` 表示**該主題屏蔽液態玻璃**：站點不再啟用 WebGL 液態玻璃（底欄、toast、開關 / 滑桿、GlassTabs 等全部回落為 CSS 磨砂樣式，`<html>` 會帶上 `data-mcsog-motion-off="glass"`）；不帶 `off` 時 `glass.*` 仍是液態玻璃的光學參數。被標為 `off` 的部分，站點會把該部分的動效變數一次寫成「無動效」值——時長 `0s`、緩動 `linear`、位移 `0px`、縮放 `1`、關鍵影格 `none`——內建的過渡 / 關鍵影格動畫不再播放；同一部分同時寫了其它欄位時，`off` 優先。

`button` 部分（`.mcsog-btn`、`.mcsog-icon-btn`、`.mcsog-locale-switch__toggle`、`.mcsog-user-menu__trigger` 的懸停 / 按壓回饋）除了上述中性值，站點還會在 `<html>` 上輸出 `data-mcsog-motion-off="button"`，增強樣式表裡 button 的規則用 `:not([data-mcsog-motion-off~="button"])` 門控、**完全不再命中**，所以主題可以自由寫自己的按鈕動畫，不必和增強規則比優先級：

```css
/* theme/MyTheme/css/motion.css */
.mcsog-btn:active { transform: scale(0.86) rotate(-1deg); }
.mcsog-icon-btn:hover { transform: translateY(-2px) rotate(-3deg); }
```

其它部分（`dropdown` `dialog` 等）的規則仍會命中但只給出恆等值（`transform: scale(1)` 等、時長為 0），主題要在自己的樣式表裡覆蓋它們時，選擇器請寫成與增強規則相同或更高的優先級，例如 `html[data-mcsog-ui-enhance="1"] .mcsog-tabs__ink { transition: none }`。

本地匯入的主題（開發者選項 → 本地主題包）在瀏覽器裡預覽時同樣支援 `off`，切回 `Default` 或刪除 `off` 後內建動效立即恢復。

## 11. 除錯

| 現象 | 原因 | 處理 |
|---|---|---|
| 主題不出現在清單 | `theme.json` 缺失或 JSON 語法錯誤 | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| 點了沒變化 | 頁面快取未清 | 清 `var/cache/shell-*.html*` |
| 樣式沒生效 | 檔名/路徑寫錯，或缺了依賴的前置檔案 | 看 `/assets/theme/<ID>/css/xxx.css` 是否 200 |
| 字型沒變 | `fonts.css` 裡寫了絕對路徑 | 必須用 `url('../fonts/...')` |
| 圖示空白 | sprite 裡沒有該 `symbol id` | 補上，或刪掉 `icons/hmos.svg` 用共用圖示 |
| 深色模式刺眼 | `tokens.css` 只寫了 `:root` | 補 `[data-theme="dark"]` |
| 中文顯示成方框 | 字型沒覆蓋中文字形 | 中文字型單獨提供 `-subset` 檔案並在 `unicode-range` 裡宣告 |

查看某個主題的實際輸出：

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 12. 檢查清單

發布一個主題前逐條確認：

- [ ] 資料夾名稱與 `theme.json` 的 `id` 一致
- [ ] `name` 和 `description` 七種語言齊全
- [ ] `tokens.css` 同時有 `:root` 和 `[data-theme="dark"]`
- [ ] 若帶 `motion.json`：欄位名稱、取值類型合法；用到的 `enter` / `leave` / `pop` 關鍵影格已在主題自己的 CSS 裡定義；切回 `Default` 後動效恢復預設
- [ ] `fonts.css` 用相對路徑 `url('../fonts/...')`
- [ ] 用到的圖示在 `icons/hmos.svg` 裡都有對應 `symbol`
- [ ] 在**淺色**和**深色**兩種模式下都看過：首頁、文件頁、下載頁、設定頁、工具頁
- [ ] 行動裝置寬度（≤768px）下看過導覽與卡片
- [ ] 切換回 `Default` 一切正常（證明沒有污染共用資源）
- [ ] 主題打包的壓縮檔內無需巢狀資料夾，直接把主題檔案放在壓縮檔根目錄即可
