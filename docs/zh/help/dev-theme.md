---
title: MCSOG主题开发
slug: dev-theme
updated: 2026-12-02
---

# 主题设计
---

## 1. 目录结构

```
theme/
└── 主题ID/                  ← 文件夹名就是主题 ID，只能用 A-Z a-z 0-9 _ -
    ├── theme.json           ← 必需。元信息
    ├── css/                 ← 必需。样式表
    │   ├── tokens.css
    │   ├── base.css
    │   └── ...
    ├── fonts/               ← 可选。字体文件
    └── icons/               ← 可选。图标库
```

支持增量替换（仅替换定义的部分[token.css]）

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

## 3. 样式文件与加载顺序

放在 `css/` 下，按下面的顺序加载。这个顺序不能变，后面的文件依赖前面的。

| 顺序 | 文件 | 职责 |
|---|---|---|
| 1 | `fonts.css` | `@font-face` 声明。会被内联进 HTML 的 `<style>` |
| 2 | `tokens.css` | 设计令牌（CSS 变量）。**换配色只改这个** |
| 3 | `base.css` | 元素默认样式、重置 |
| 4 | `layout.css` | 页面骨架、栅格、侧边栏 |
| 5 | `components.css` | 组件：卡片、按钮、导航、弹窗、列表… |
| 6 | `tools.css` | 工具页 |
| 7 | `motion.css` | 过渡与动画 |
| 8 | `responsive.css` | 断点与移动端 |
| 9 | `container.css` | 容器宽度 |
| 10 | `doc-rich.css` | 文档富文本（表格、代码块、步骤块…） |
| 11 | `doc-callout.css` | 文档提示块 |

另有一个按需加载的文件：

| 文件 | 加载时机 |
|---|---|
| `tools-commands.css` | 只在 `/tools/commands` 页面加载 |

---

## 4. 设计令牌

`tokens.css` 里定义全部 CSS 变量，共 211 个。变量名统一前缀 `--mcsog-`。

主要分组：

| 分组 | 示例 | 说明 |
|---|---|---|
| 品牌色 | `--mcsog-brand-lime` `--mcsog-brand-link` `--mcsog-brand-ink` | 强调色、链接色、深色文字 |
| 状态色 | `--mcsog-state-ok` `--mcsog-state-warn` `--mcsog-state-danger` `--mcsog-state-info` | 成功 / 警告 / 危险 / 信息 |
| 背景 | `--mcsog-bg-page` `--mcsog-bg-card` `--mcsog-bg-sunk` `--mcsog-bg-code` | 页面、卡片、下沉区、代码 |
| 玻璃 | `--mcsog-glass-nav` `--mcsog-glass-main` + `--mcsog-blur-md` | 导航栏等半透明表面 |
| 文字 | `--mcsog-text-1` … `--mcsog-text-4` | 由主到次的四级文字 |
| 线条 | `--mcsog-line-1` `--mcsog-line-2` `--mcsog-line-3` | 边框与分隔 |
| 淡色 | `--mcsog-tint-lime` `--mcsog-tint-ok` … | 用于提示块、选中态背景 |
| 圆角 | `--mcsog-r-4` `--mcsog-r-8` `--mcsog-r-12` `--mcsog-r-full` | |
| 间距 | `--mcsog-sp-4` … `--mcsog-sp-24` | 4px 基准 |
| 字号 | `--mcsog-fs-12` … `--mcsog-fs-24` | |
| 动效 | `--mcsog-dur-fast` `--mcsog-ease-out` | 时长与缓动 |

**深色模式**：`tokens.css` 里同时定义 `:root`（浅色）和 `[data-theme="dark"]`（深色）两套值。
新主题必须两套都给，否则深色模式下会出现不可读的配色。

最小可用主题示例：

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

## 5. 字体

字体文件放 `fonts/`，`fonts.css` 里用**相对路径**引用：

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

`url('../fonts/...')` 这个写法是约定：服务端会把 `fonts.css` 内联进 HTML，
并把 `../fonts/` 重写成该主题的实际地址。写绝对路径会让别的主题用不了自己的字体。

字体文件名建议带内容哈希（如 `MySans-Regular.a1b2c3d4.woff2`），便于长缓存。

---

## 6. 图标

图标库是 SVG sprite，放 `icons/hmos.svg`，每个图标一个 `<symbol id="名字">`。

当前默认主题提供 39 个图标，常用 ID：

```
home  search  clock  random  book-open  server  box  download  package
map   wrench  settings  shield  cpu  terminal  layers  globe
chevron-right  chevron-down  arrow-left  menu  user  log-out
copy  check  x  plus  minus  grid  list  play
info  alert-circle  warn-triangle  sparkle  sun  moon  auto  contrast
```

页面通过 `icon('名字')` 引用，输出：

```html
<svg class="mcsog-icon"><use href="/assets/theme/<主题ID>/icons/hmos.svg#名字"></use></svg>
```

**新主题不必提供全部 39 个**，但用到的必须存在，否则那个位置会显示空白。
不提供 `icons/hmos.svg` 时会退回站点共享的 `/assets/icons/hmos.svg`。

---

## 7. 其他资源

主题目录里可以放任意文件（图片、纹理等），按相对路径引用：

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

只允许通过 `/assets/theme/<主题ID>/...` 访问，路径不能跳出主题目录。

---

## 8. 加载与切换机制

理解这几条能省很多调试时间：

1. **选择存在 cookie `mcsog_theme`**，值是主题 ID，有效期一年。
2. **未知或已删除的主题 ID 会自动退回 `Default`**，不会白屏。
3. **文件地址是 `/assets/theme/<ID>/css/...`**，由 nginx 静态直出，不走 PHP。
   缓存策略是 `immutable` + ETag，主题文件改了要改文件名或等缓存过期。
4. **页面 HTML 有服务端缓存，缓存键包含主题 ID**，所以不同主题互不干扰。
   改完主题若没生效，清一次缓存：`rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` 会被内联**，图标 sprite 地址通过 `window.__MCSOG_BOOT__.theme.iconSprite` 下发。

---

## 9. 制作一个本地主题

主题包就是一个文件夹，最少只要两个文件：`theme.json` 和 `css/tokens.css`。做好后直接在浏览器里导入预览，不用碰服务器。

### 9.1 最小可用的主题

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

`css/tokens.css` 只写要改的变量，没写的沿用默认主题：

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**关键规则**：`id` 必须和文件夹名完全一致，否则主题不会出现在列表里。

### 9.2 能覆盖哪些文件

主题只要提供同名文件，就叠在默认主题对应文件之上：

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

想改按钮就新建 `css/components.css` 写你的规则，不用复制另外九百条。**只换配色就只放 `tokens.css`**，其余删掉即可，不会被请求。

### 9.3 导入并预览

**第一步：准备包**

把主题文件夹打包成 zip，或者直接留着文件夹——两种都能导入。

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

压缩包里带一层同名文件夹没关系，导入时会自动剥掉。

**第二步：打开开发者选项**

页脚的版本号（形如 `:3989115b31`）**连点 10 次**，会提示「已开启开发者模式」，此时 **设置** 页多出「开发者选项」标签。

**第三步：导入**

进入 **设置 → 开发者选项**，在「导入本地主题包 / 插件」里：

- 点 **「选择文件夹」** → 选 `MyTheme/` 整个目录
- 或点 **「选择文件或 zip」** → 选 `MyTheme.zip`

不区分主题和插件，导入时读清单自动判断：有 `theme.json` 就是主题包，有 `meta.json` 就是插件。

**第四步：启用**

导入成功后会出现一行：

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**第五步：选中**

进入 **设置 → 外观 → 主题设置**，会看到多出一张带橙色「本地」标记的卡片，点击后可以预览

### 9.4 管理本地主题

在 **设置 → 开发者选项** 里，每行的三个按钮：

| 按钮 | 作用 |
|---|---|
| **启用 / 停用** | 启用后才会出现在外观设置；停用时若正在使用，会一并卸载 |
| **更新** | 重新选择文件夹，用当前内容覆盖已导入的版本 |
| **删除** | 从浏览器里彻底移除，同时停止使用 |

> 文件夹导入模式下，改动主题文件后，用「更新」重新导入即可看到新效果，不用删除再重新加一遍。

### 9.5 本地主题的限制

| 项 | 说明 |
|---|---|
| 存储位置 | 只存在当前浏览器，换浏览器或清除站点数据后消失 |
| 生效范围 | 只影响自己，其他访客看不到 |
| 单文件上限 | 4 MB；主题素材多时建议压缩图片 |
| `order` | 本地预览时无影响，仅影响部署后在外观列表里的排序 |

### 9.6 交给管理人员

本地预览满意后，把主题文件夹交给站点管理员。管理员会把它放进仓库并部署，之后所有访客都能在外观设置里选到它。

交给管理员时提供这两样就够：

1. 主题文件夹（或 zip）
2. 一句话说明这是什么主题

本地导入的版本只在你自己浏览器里，管理员需要重新放一份到站点目录，这一步由管理员完成。


### 9.7 站内信组件

站内信（顶栏信封图标、下拉消息盒、消息页、设置页的插件通知区、发送消息工具）的样式同样走主题覆盖：`theme/Default/css/components.css` 先加载，主题自己的 `css/components.css` 后加载。组件里没有用固定颜色或 `!important` 压住主题令牌，换配色优先改 `tokens.css`；要改形状或尺寸，在主题的 `components.css` 里写同名选择器即可，不需要提高优先级。

| 位置 | 可覆盖的类名 |
|---|---|
| 顶栏入口 | `.mcsog-topbar__messages`、`.mcsog-topbar__messages-icon`、`.mcsog-topbar__messages-badge` |
| 下拉消息盒 | `.mcsog-msgbox`、`.mcsog-msgbox__list`、`.mcsog-msgbox__item`、`.mcsog-msgbox__main`、`.mcsog-msgbox__row`、`.mcsog-msgbox__item-title`、`.mcsog-msgbox__item-time`、`.mcsog-msgbox__item-body`、`.mcsog-msgbox__empty`、`.mcsog-msgbox__foot`、`.mcsog-msgbox__all`、`.mcsog-msgbox__clear` |
| 消息状态 | `.mcsog-is-unread`（未读项）、`.mcsog-is-active`（当前选中项、信封高亮）、`.mcsog-msgbox__dot` |
| 消息页 | `.mcsog-messages`、`.mcsog-messages__layout`、`.mcsog-messages__list-pane`、`.mcsog-messages__list`、`.mcsog-messages__item`、`.mcsog-messages__content-pane`、`.mcsog-messages__detail-title`、`.mcsog-messages__detail-meta`、`.mcsog-messages__detail-body`、`.mcsog-messages__state` |
| 设置页插件通知 | `.mcsog-settings__plugin-notify`、`.mcsog-settings__plugin-empty` |
| 发送消息工具 | `.mcsog-tool-messages` 及其 `__form` / `__input` / `__textarea` / `__result` |

除通用令牌（`--mcsog-bg-card`、`--mcsog-text-1`…、`--mcsog-line-1`、`--mcsog-brand-lime`、`--mcsog-tint-lime`、`--mcsog-state-danger`、字号与圆角等）外，下拉盒还有自己的局部变量：

| 变量 | 默认 | 作用 |
|---|---|---|
| `--mcsog-msgbox-item-h` | `68px` | 单条消息的高度；列表高度固定为 3 条（`calc(变量 × 3)`） |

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

展开/收起用 `.mcsog-is-open`、清空用 `.mcsog-is-clearing`、查看全部的离场用 `.mcsog-is-leaving` 做状态切换，过渡由 `--mcsog-dur-base`、`--mcsog-dur-fast`、`--mcsog-ease-out` 控制。主题若改这几个动效令牌，下拉盒、清空与查看全部的动画会一起变化；若要关闭动画，可覆盖这三个状态规则或直接设置 `transition: none`。

## 10. 调试

| 现象 | 原因 | 处理 |
|---|---|---|
| 主题不出现在列表 | `theme.json` 缺失或 JSON 语法错误 | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| 点了没变化 | 页面缓存未清 | 清 `var/cache/shell-*.html*` |
| 样式没生效 | 文件名/路径写错，或缺了依赖的前置文件 | 看 `/assets/theme/<ID>/css/xxx.css` 是否 200 |
| 字体没变 | `fonts.css` 里写了绝对路径 | 必须用 `url('../fonts/...')` |
| 图标空白 | sprite 里没有该 `symbol id` | 补上，或删掉 `icons/hmos.svg` 用共享图标 |
| 深色模式瞎眼 | `tokens.css` 只写了 `:root` | 补 `[data-theme="dark"]` |
| 中文显示成方框 | 字体没覆盖中文字形 | 中文字体单独提供 `-subset` 文件并在 `unicode-range` 里声明 |

查看某个主题的实际输出：

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 11. 检查清单

发布一个主题前逐条确认：

- [ ] 文件夹名与 `theme.json` 的 `id` 一致
- [ ] `name` 和 `description` 七种语言齐全
- [ ] `tokens.css` 同时有 `:root` 和 `[data-theme="dark"]`
- [ ] `fonts.css` 用相对路径 `url('../fonts/...')`
- [ ] 用到的图标在 `icons/hmos.svg` 里都有对应 `symbol`
- [ ] 在**浅色**和**深色**两种模式下都看过：首页、文档页、下载页、设置页、工具页
- [ ] 移动端宽度（≤768px）下看过导航与卡片
- [ ] 切换回 `Default` 一切正常（证明没有污染共享资源）
- [ ] 主题打包的压缩包内无需嵌套文件夹，直接把主题文件放在压缩包根目录即可
