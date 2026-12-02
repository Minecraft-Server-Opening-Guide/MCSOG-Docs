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
    └── public/        可选
```

`public/` 里的文件通过 `api.asset('public/icon.svg')` 取地址，实际路径是
`/assets/plugins/<Id>/public/icon.svg`。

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
  }
}
```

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
| `api.ui.toast(msg, kind)` | 站点提示，`kind` 可为 `ok`/`warn` |
| `api.i18n.locale()` | 当前语言，如 `zh`、`en` |
| `api.i18n.pick(map, fallback)` | 从 7 语言对象里挑当前语言 |
| `api.http.get(path)` | 同源 GET，返回 JSON |
| `api.http.post(path, body)` | 同源 POST JSON |
| `api.dom.el(tag, cls, text)` | 建元素 |
| `api.dom.on(node, evt, fn)` | 绑事件，返回解绑函数 |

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
