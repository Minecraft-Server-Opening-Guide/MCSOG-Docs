---
title: MCSOG主题开发
slug: dev-theme
updated: 2026-12-18
---

# 主题设计
---

## 1. 目录结构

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

支持增量替换：仅需提供要覆盖的 tokens.css 内容。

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

样式文件位于 `css/`，按下表顺序加载；后续文件依赖前置文件，请勿调整顺序。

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
| 12 | `ui-enhance.css` | UI 增强动效、磨砂表面与 LiquidGlass 轻提示（主题同名文件后加载，可整段覆盖） |

另有一个按需加载的文件：

| 文件 | 加载时机 |
|---|---|
| `tools-commands.css` | 只在 `/tools/commands` 页面加载 |

---

## 4. 设计令牌

`tokens.css` 定义全部 CSS 变量，共 211 个，变量名统一以 `--mcsog-` 为前缀。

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

**深色模式**：`tokens.css` 同时定义 `:root`（浅色）和 `[data-theme="dark"]`（深色）两套值。
新主题必须同时提供，否则深色模式下会出现不可读的配色。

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

字体文件置于 `fonts/`，并在 `fonts.css` 中以**相对路径**引用：

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

`url('../fonts/...')` 是约定写法：服务端会将 `fonts.css` 内联进 HTML，
并把 `../fonts/` 重写为该主题的实际地址。使用绝对路径会导致其他主题无法使用自己的字体。

字体文件名建议带内容哈希（如 `MySans-Regular.a1b2c3d4.woff2`），便于长缓存。

---

## 6. 图标

图标库采用 SVG sprite，位于 `icons/hmos.svg`，每个图标对应一个 `<symbol id="名字">`。

默认主题提供 39 个图标，常用 ID 如下：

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

**新主题无需提供全部 39 个图标**，但用到的图标必须存在，否则对应位置会显示空白。
未提供 `icons/hmos.svg` 时，将回退至站点共享的 `/assets/icons/hmos.svg`。

---

## 7. 其他资源

主题目录可存放图片、纹理等任意资源，并按相对路径引用：

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

资源仅可通过 `/assets/theme/<主题ID>/...` 访问，路径不得超出主题目录。

---

## 8. 加载与切换机制

了解以下机制可减少调试时间：

1. **主题选择保存在 Cookie `mcsog_theme` 中**，值为主题 ID，有效期一年。
2. **未知或已删除的主题 ID 会自动回退至 `Default`**，不会白屏。
3. **文件地址为 `/assets/theme/<ID>/css/...`**，由 nginx 静态提供，不经过 PHP。
   缓存策略为 `immutable` + ETag；主题文件变更后需修改文件名或等待缓存过期。
4. **页面 HTML 采用服务端缓存，缓存键包含主题 ID**，不同主题互不干扰。
   修改主题后若未生效，请清一次缓存：`rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` 会被内联**，图标 sprite 地址通过 `window.__MCSOG_BOOT__.theme.iconSprite` 下发。

---

## 9. 制作一个本地主题

主题包即一个文件夹，最少只需 `theme.json` 与 `css/tokens.css`。完成后可直接在浏览器中导入预览，无需操作服务器。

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

`css/tokens.css` 只需填写要覆盖的变量，未填写的沿用默认主题：

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**关键规则**：`id` 必须与文件夹名完全一致，否则主题不会出现在列表中。

### 9.2 能覆盖哪些文件

提供同名文件即可覆盖默认主题的对应文件：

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

要修改按钮样式，只需新建 `css/components.css` 并写入规则，无需复制其余数百条样式。**仅更换配色时只需保留 `tokens.css`**，可删除其余文件，不会被请求。

### 9.3 导入并预览

**第一步：准备包**

将主题文件夹打包为 zip，或直接保留文件夹，两种方式均可导入。

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

压缩包内可带一层同名文件夹，导入时会自动去除。

**第二步：打开开发者选项**

连续点击页脚版本号（形如 `:3989115b31`）**10 次**，会提示「已开启开发者模式」，随后 **设置** 页新增「开发者选项」标签。

**第三步：导入**

进入 **设置 → 开发者选项**，在「导入本地主题包 / 插件」里：

- 点 **「选择文件夹」** → 选 `MyTheme/` 整个目录
- 或点 **「选择文件或 zip」** → 选 `MyTheme.zip`

导入时无需区分主题与插件，系统根据清单自动判断：含 `theme.json` 为主题包，含 `meta.json` 为插件。

**第四步：启用**

导入成功后会出现一行：

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**第五步：选中**

进入 **设置 → 外观 → 主题设置**，会出现一张带橙色「本地」标记的卡片，点击后可预览。

### 9.4 管理本地主题

在 **设置 → 开发者选项** 里，每行的三个按钮：

| 按钮 | 作用 |
|---|---|
| **启用 / 停用** | 启用后才会出现在外观设置；停用时若正在使用，会一并卸载 |
| **更新** | 重新选择文件夹，用当前内容覆盖已导入的版本 |
| **删除** | 从浏览器里彻底移除，同时停止使用 |

> 通过文件夹导入时，修改主题文件后使用「更新」重新导入即可生效，无需删除后重新添加。

### 9.5 本地主题的限制

| 项 | 说明 |
|---|---|
| 存储位置 | 只存在当前浏览器，换浏览器或清除站点数据后消失 |
| 生效范围 | 只影响自己，其他访客看不到 |
| 单文件上限 | 4 MB；主题素材多时建议压缩图片 |
| `order` | 本地预览时无影响，仅影响部署后在外观列表里的排序 |

### 9.6 交给管理人员

本地预览满意后，将主题文件夹交给站点管理员。管理员会将其放入仓库并部署，部署后所有访客均可在设置中选择。

交给管理员时，提供以下两项即可：

1. 主题文件夹（或 zip）
2. 一句话说明这是什么主题

本地导入的版本仅存在于你的浏览器中，管理员需重新放置一份到站点目录，由其完成部署。


### 9.7 消息组件

消息组件（顶栏信封图标、下拉消息盒、消息页、设置页的插件通知区域、发送消息工具）的样式同样支持主题覆盖：先加载 `theme/Default/css/components.css`，再加载主题自己的 `css/components.css`。这些组件未使用固定颜色或 `!important` 压制主题令牌，换配色优先修改 `tokens.css`；如需调整形状或尺寸，在主题的 `components.css` 中用同名选择器覆盖即可，无需提高优先级。

| 位置 | 可覆盖的类名 |
|---|---|
| 顶栏入口 | `.mcsog-topbar__messages`、`.mcsog-topbar__messages-icon`、`.mcsog-topbar__messages-badge` |
| 下拉消息盒 | `.mcsog-msgbox`、`.mcsog-msgbox__list`、`.mcsog-msgbox__item`、`.mcsog-msgbox__main`、`.mcsog-msgbox__row`、`.mcsog-msgbox__item-title`、`.mcsog-msgbox__item-time`、`.mcsog-msgbox__item-body`、`.mcsog-msgbox__empty`、`.mcsog-msgbox__foot`、`.mcsog-msgbox__all`、`.mcsog-msgbox__clear` |
| 消息状态 | `.mcsog-is-unread`（未读项）、`.mcsog-is-active`（当前选中项、信封高亮）、`.mcsog-msgbox__dot` |
| 消息页 | `.mcsog-messages`、`.mcsog-messages__layout`、`.mcsog-messages__list-pane`、`.mcsog-messages__list`、`.mcsog-messages__item`、`.mcsog-messages__content-pane`、`.mcsog-messages__detail-title`、`.mcsog-messages__detail-meta`、`.mcsog-messages__detail-body`、`.mcsog-messages__state` |
| 设置页插件通知 | `.mcsog-settings__plugin-notify`、`.mcsog-settings__plugin-empty` |
| 发送消息工具 | `.mcsog-tool-messages` 及其 `__form` / `__input` / `__textarea` / `__result` |

除通用令牌（`--mcsog-bg-card`、`--mcsog-text-1`…、`--mcsog-line-1`、`--mcsog-brand-lime`、`--mcsog-tint-lime`、`--mcsog-state-danger`、字号与圆角等）外，下拉消息盒还提供局部变量：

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

展开 / 收起通过 `.mcsog-is-open`、清空通过 `.mcsog-is-clearing`、查看全部的离场通过 `.mcsog-is-leaving` 切换状态，过渡由 `--mcsog-dur-base`、`--mcsog-dur-fast`、`--mcsog-ease-out` 控制。主题修改这些动效令牌后，下拉盒、清空与查看全部的动画会同步变化；如需关闭动画，可覆盖对应状态规则或设置 `transition: none`。

## 10. 主题包注册 / 覆盖动效（motion.json）

站点的 UI 增强动效（下拉菜单、弹窗、消息盒、选择器、复选框、开关、标签页、轻提示、按钮、底部导航）**可由主题包改写**。最简便的方式是在主题根目录放置可选的 `motion.json`，按「部分 → 字段」声明参数；站点会将其转换为 `:root` 上的 CSS 变量，供增强样式表（`Default/css/ui-enhance.css`，每套主题均会加载）通过 `var(--mcsog-ue-…, 内置默认值)` 读取。**未声明的字段保持默认主题动效**，只需声明需要修改的部分。

### 10.1 文件位置

```
theme/<主题ID>/motion.json        ← 与 theme.json 同级、可选
```

本地导入的主题（开发者选项 → 本地主题包）同样支持：包含 `motion.json` 时，浏览器预览会立即应用，无需部署。

### 10.2 格式

```json
{
  "version": 1,
  "parts": {
    "下拉部分名": { "字段": "值" }
  }
}
```

`version` 仅作记录，可省略；`parts` 也可省略，此时将部分名直接写在顶层。未知部分或字段会被忽略；类型不合法时同样忽略并沿用默认值，不影响页面其余部分。

### 10.3 可覆盖的部分与字段

| 部分（`parts` 键） | 作用位置 | 可用字段（默认值） |
|---|---|---|
| `dropdown` | 下拉菜单：语言切换、用户菜单、插件菜单、顶栏「更多」菜单及菜单项错峰浮现 | `duration` `0.44s` 展开时长（顶栏更多 `0.34s`、插件菜单 `0.36s`）· `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `offset` `-8px` 收起位移（用户菜单 `-10px`）· `scale` `0.82` 收起缩放 · `itemDuration` `0.2s` 菜单项浮现时长 · `stagger` `22ms` 相邻菜单项延迟 · `enter` `mcsog-ue-menu-in` · `leave` `mcsog-ue-menu-out` · `leaveDuration` `0.2s`（用户菜单 `0.22s`、更多菜单 `0.16s`） |
| `msgbox` | 顶栏消息盒（信封）展开 / 收起、消息项错峰 | `duration` `0.44s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.22s`（离场收起 `0.16s`）· `offset` `-10px` · `scale` `0.86` · `itemDuration` `0.2s` · `stagger` `22ms` |
| `dialog` | 弹窗（模态框）入场 / 退场 | `duration` `0.44s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.24s` · `enter` `mcsog-ue-dialog-in` · `leave` `mcsog-ue-dialog-out` |
| `toast` | 回退用站点手写轻提示（UI 增强关闭 / vendor 加载失败时）的入场 / 离场。UI 增强开启后的轻提示是官方 `GlassToaster`，其到达 / 离场 / 展开由组件自己的 spring / transition 驱动，不走这些 CSS 变量 | `duration` `0.56s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.2s` · `enter` `mcsog-ue-toast-in` · `leave` `mcsog-ue-toast-out` |
| `select` | 原生 `<select>` 的可定制选择器下拉（Chrome 等支持 `appearance: base-select` 的浏览器） | `duration` `0.4s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.2s` · `offset` `-8px` · `scale` `0.92` |
| `checkbox` | 复选框按下回缩、勾选弹跳 | `duration` `0.34s`（勾选弹跳）· `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `pressDuration` `0.22s` · `pressEasing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressScale` `0.86` · `pop` `mcsog-ue-check-pop` |
| `switch` | 设置页开关滑块的 CSS 过渡（液态玻璃关闭时的原生开关）。液态玻璃开启时改用官方 `GlassSwitch`，其弹性由画布组件的 spring 驱动 | `duration` `0.42s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `tabs` | 分段标签的高亮指示条 | `duration` `0.5s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `button` | 按钮 / 图标按钮的悬停与按压反馈 | `duration` `0.32s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressDuration` `0.1s` · `hoverLift` `1px` · `hoverScale` `1.02`（图标按钮 `1.04`） · `pressScale` `0.95`（图标按钮 `0.9`） |
| `bottomNav` | 底部导航：原版窄屏进出场动画（UI 增强关闭时）；UI 增强开启且液态玻璃关闭（磨砂底栏）时的滑块 `.bar-glide`、融球 `.bar-goo` 与栏高过渡。WebGL 液态玻璃的透镜 / 融球由组件内部的渲染引擎驱动，不走 CSS 变量 | `duration`（滑块 / 原版进出场）· `easing` · `gooDuration`（融球分离 / 合体，默认 `0.5s` / `0.4s`）· `heightDuration`（栏高 `0.16s`） |

| `glass` | 液态玻璃组件（官方 `GlassToaster` / `GlassTabBar` 及主题可调的光学参数）：toast 的 `tint` / `blur` / `darkBorderAlpha`；其余为折射 / 色散 / 磨砂配比 | `tint` `0.6`（0–1 色罩）· `blur` `10.25`（px，磨砂模糊）· `refraction` `1` · `dispersion` `0.12`（toast 默认按组件用 `0`，此处为统一变量）· `bendDepth` `0.7` · `bendCurve` `12` · `saturation` `1.5` · `frostMix` `0.89` · `frostEdge` `1.15` · `darkBorderAlpha` `0.22`（深色玻璃内缘线透明度，站点把上游 `.79` 降到 `.22`，避免深色堆叠露出亮白细线） |

**取值类型**（不合法时忽略）：

| 类型 | 写法 | 示例 |
|---|---|---|
| 时长（`*Duration`、`duration`、`stagger`） | 数字 + `ms` 或 `s` | `"460ms"`、`"0.44s"` |
| 缓动（`easing`、`*Easing`） | `ease` / `ease-in` / `ease-out` / `ease-in-out` / `linear` / `cubic-bezier(x1, y1, x2, y2)` | `"cubic-bezier(.34,1.56,.64,1)"` |
| 长度（`offset`、`hoverLift`） | 数字 + `px` / `rem` / `em` / `%`，可为负 | `"-14px"`、`"8px"` |
| 缩放（`scale`、`pressScale`、`hoverScale`） | 数字（或数字字符串），绝对值 ≤ 20 | `0.9`、`1.04` |
| 关键帧名（`enter`、`leave`、`pop`） | 字母 / 下划线开头，仅 `A-Z a-z 0-9 _ -` | `"my-drop-in"` |

### 10.4 示例：给某个主题换一套下拉动画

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

效果：切换至该主题（Cookie `mcsog_theme=MyTheme`）后，语言、用户、插件与顶栏更多菜单以 560ms 过冲缓动展开，并从 -16px / 0.92 缩放进入（原为 0.44s、-8px、0.82），菜单项以 36ms 间隔依次出现；复选框按下缩至 0.78，勾选弹跳为 420ms；轻提示入场 0.72s、离场 260ms。切回 `Default` 后立即恢复默认动效，互不影响。

### 10.5 自定义关键帧（enter / leave / pop）

`enter`、`leave`、`pop` 只接受**关键帧名字**，`@keyframes` 由主题自己在任意一份样式表里定义（推荐 `css/motion.css`，它和主题其它样式一样后加载）。例如让下拉菜单用主题自己的「从左滑入 + 回弹」：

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

`enter` / `leave` 目前作用于顶栏「更多」菜单与插件菜单的 `animation`；语言切换、用户菜单与消息盒由 `transition` 驱动（无独立关键帧名），应使用 `duration` / `easing` / `offset` / `scale` 调整。若未定义相应关键帧，元素的入场动画不会播放，但内容仍正常显示；`prefers-reduced-motion` 关闭动画的设置仍优先于这些值。

### 10.6 等价的 CSS 变量（进阶）

`motion.json` 的每个字段对应一条 CSS 自定义属性，命名规则为 `--mcsog-ue-<部分>-<字段>`，其中**部分名与字段名由驼峰转为短横线**（`itemDuration` → `item-duration`，`bottomNav` → `bottom-nav`）：

```
--mcsog-ue-dropdown-duration: 560ms;
--mcsog-ue-dropdown-easing: cubic-bezier(0.22, 1.4, 0.36, 1);
--mcsog-ue-dropdown-item-duration: 260ms;
--mcsog-ue-msgbox-offset: -14px;
--mcsog-ue-checkbox-press-scale: 0.78;
--mcsog-ue-bottom-nav-goo-duration: 0.6s;
```

除 `bottomNav` 外的变量可直接写入主题的 `css/tokens.css`（`:root { … }`）；`bottomNav` 的覆盖规则仅在主题包含 `motion.json` 时生效（站点会在 `<html>` 上添加 `data-mcsog-motion="1"`），以免影响主题在 `motion.css` 中自行编写的底栏动画。声明 `motion.json` 后，站点会在 HTML 中输出：

```html
<html … data-mcsog-motion="1">
<style data-mcsog-motion="1">:root{--mcsog-ue-dropdown-duration:560ms;…}</style>
```

更新 `motion.json` 后，带 `?v=` 的页面 HTML 缓存键会随文件指纹（修改时间与大小）变化，无需手动清理 shell 缓存。主题的 CSS 文件仍采用 immutable 长缓存；修改 `@keyframes` 所在文件时，请清理一次 `var/cache/shell-*.html*` 或等待缓存过期（本地主题预览不缓存，保存后重新导入即可）。

### 10.7 主题包覆盖液态玻璃组件、下拉表面与设置控件

**默认行为（UI 增强开启）**

| 组件 | 液态玻璃开启（`html[data-mcsog-ui-glass="1"]`） | 液态玻璃关闭 |
|---|---|---|
| 顶栏下拉菜单（语言 / 主题 / 用户 / 更多 / 插件） | **实色主题卡片底** `var(--mcsog-bg-card)`，不透明、无 `backdrop-filter`；保留 UI 增强的全部展开 / 收起 / 错峰动效 | 同左（与液态玻璃开启时一致） |
| 消息盒 | **实色主题卡片底** `var(--mcsog-bg-card)`，不透明、无 `backdrop-filter`；保留 UI 增强的全部展开 / 收起 / 错峰动效 | UI 增强的磨砂底（`--mcsog-ue-frost-bg` + `blur(18px) saturate(1.5)`） |
| 轻提示（toast） | 官方 LiquidGlass-Vue `GlassToaster`（`https://www.shenduzhiyou.com/components/toast`）：每条的 `GlassLayer` 走 WebGL 折射 / 色散；前导状态图标改用站点 `icon.js` 的 `mcsog-icon` sprite（成功 `check`、失败 `x`、警告 `alert-circle`、信息 `info`；加载态用站点 `.mcsog-toast__spinner`），颜色取状态 token | 同一个官方 `GlassToaster` 的磨砂回落（`blur(10.25px) saturate(1.5)`，不建 WebGL） |
| 云同步「备份周期」（`.mcsog-cloud-cycles`） | 改为官方横向 `GlassTabs`（`SegmentedControl` + `GlassTravelLens`，同一份 vendor / 同一 `GlassEngine`）；选中项高亮 = `--mcsog-brand-lime`、文字取 `--mcsog-on-lime`（回退 `#1B1B1B`） | 保持站点原按钮组（不改 DOM） |
| 设置页开关 `.mcsog-settings__switch`（外观 / 插件 / AI / 开发者 / 历史 / 通知 / 云同步 / 插件配置弹窗） | 改为官方 `GlassSwitch`（`@ui-sdk/vue/switch` + 共享控件渲染器），强调色由 `--mcsog-ue-switch-accent` 决定。原按钮留在 DOM 中（`.mcsog-ue-control-original`，隐藏）承担站点状态与 click 入口，属性变化自动同步回玻璃控件 | 保持站点原生开关（CSS 过渡走 `motion.json` 的 `switch.*`） |
| Spark 工具页开关 `.mcsog-spark-switch`（`label > input[type=checkbox] + .mcsog-spark-switch-slider`） | 同样改为官方 `GlassSwitch`：原生轨道 `.mcsog-spark-switch-slider` 隐藏（`.mcsog-ue-control-original`），保留 React 受控 `input` 作为状态与事件入口；点击玻璃开关时触发 `input.click()`，`input.checked` 变化自动同步回玻璃控件 | 保持站点原生开关（CSS 过渡走 `motion.json` 的 `switch.*`） |
| 所有原生单滑块 `input[type="range"]`（底栏透明度 `#mcsog-ue-opacity-range`、命令生成器 `.mcsog-tool-input` 的 slider 字段等）及所有两点式 `.mcsog-preview__dual`（插件配置 `data-cfg-thumb=low/high`、投影预览工具 litematic 的 `[data-mcsog-preview-min]` / `[data-mcsog-preview-max]`、任意含两个 range 的同类容器） | 改为官方 `GlassSlider`（`@ui-sdk/vue/slider` + 透镜画布，默认光学参数 `restFrost 1` / `lensScale 1` / `refraction 37` / `dispersion 0.12` / `rimIntensity 0.55`；站点控件统一 `size:"sm"`（比原版 md 小一档：轨道 12→8px、轨道区 33.5→25px、圆头 49.5→33px）），强调色由 `--mcsog-ue-slider-accent` 决定；两点式渲染为上下两条 GlassSlider（下限 / 上限，插件配置读取原 `aria-label`，litematic 用 下限 / 上限 + 读数）。**方向：下限（low / min）那条的已填充段从滑块位置向右端铺（即从右往左、朝上限方向；GlassSlider 本地扩展 `fillFrom:"end"`），上限（high / max）保持从左端铺到滑块（`fillFrom:"start"`）；拖动态 / 聚焦态 / 无 WebGL 的 CSS 回退同样镜像。两种来源的数值与交互语义不变。**拖动回写隐藏原生 input 并派发 `input`（停手约 140ms 后补 `change`）；站点脚本程序化改 `min/max/step/value/disabled`（加载 / 清除 litematic、命令预设等）由 130ms 轮询同步回玻璃滑块；litematic 保留“拖过另一端会把另一端推着走”的原生行为，插件配置则钳在另一端 | 保持站点控件：原生 range（底栏透明度为上一轮的主题色定制 range：`appearance:none`、6px 轨道 + 主题绿填充 / 圆形滑块），两点式保持原 `.mcsog-preview__dual` |

**主题可覆盖的变量与选择器**（写入 `theme/<ID>/css/ui-enhance.css`，该文件在默认主题同名文件之后加载，也可在 `css/tokens.css` 中声明同名变量）：

| 变量 / 选择器 | 默认 | 作用 |
|---|---|---|
| `--mcsog-ue-switch-accent` | 浅色 / 深色统一 `var(--mcsog-brand-lime, #C8EB21)`（站点主题色 lime） | `GlassSwitch` 画布的开启轨道强调色、焦点环、无 WebGL 时 CSS 回退色；主题包可覆盖本变量（如 `#e83e8c`），改 `--mcsog-brand-lime` 控件也会跟随 |
| `--mcsog-ue-slider-accent` | 浅色 / 深色统一 `var(--mcsog-brand-lime, #C8EB21)`（站点主题色 lime） | `GlassSlider`（透明度 + 两点式 + 通用 range）的已填充段、焦点环、无 WebGL 回退色；主题包可覆盖本变量，改 `--mcsog-brand-lime` 控件也会跟随 |
| `--mcsog-ue-dropdown-solid-bg` | `var(--mcsog-bg-card)` | 顶栏下拉菜单（以及液态玻璃开启时的消息盒）的实色底；可换成主题自己的不透明卡片色 |
| `--mcsog-ue-glass-tint` `--mcsog-ue-glass-blur` `--mcsog-ue-glass-refraction` `--mcsog-ue-glass-dispersion` `--mcsog-ue-glass-bend-depth` `--mcsog-ue-glass-bend-curve` `--mcsog-ue-glass-saturation` `--mcsog-ue-glass-frost-mix` `--mcsog-ue-glass-frost-edge` `--mcsog-ue-glass-dark-border-alpha` | 对应 `motion.json` 的 `glass.*`（默认 0.6 / 10.25 / 1 / 0 / 0.7 / 12 / 1.5 / 0.89 / 1.15 / 0.22） | 官方 `GlassLayer` / `GlassToaster` 光学参数（toast 的 tint / blur / 深色内缘线实时读取；菜单玻璃层已撤掉） |
| `--mcsog-ue-frost-bg` `--mcsog-ue-frost-blur` `--mcsog-ue-frost-ring` | 卡片底 64%（深色 70%）/ 18px / 白 50%（深色 14%） | 液态玻璃关闭时的消息盒（以及 `select` 下拉）表面 |
| `.mcsog-ue-switch-host` / `.mcsog-ue-slider-host` / `.mcsog-ue-range-host` / `.mcsog-ue-dual-host` / `.mcsog-ue-dual-row` | — | 包裹官方控件的包装元素（`.mcsog-ue-range-host` 用于其它任意 `input[type=range]`，默认 `flex:1 1 160px; width:100%`）；主题可在这里改尺寸、间距、对齐（官方控件内部由 vendor 的 canvas + Tailwind 样式决定） |
| `.mcsog-ue-toast__icon`（及 `--success/--error/--warning/--info/--loading`） | 站点状态 token `--mcsog-state-ok/warn/danger/info`（警告与 `--mcsog-text-1` 相混提高浅色可读性） | toast 前导图标（站点 sprite）的大小 / 颜色；`loading` 内是 `.mcsog-toast__spinner` |
| `.mcsog-ue-cloud-tabs` / `.mcsog-ue-cloud-tabs__highlight` | 外壳 `--mcsog-bg-sunk` + `--mcsog-line-2` 内描边；高亮 `--mcsog-brand-lime` | 云同步备份周期的官方 `GlassTabs` 外观；选中文字 `--mcsog-on-lime`（回退 `#1B1B1B`） |
| `motion.json` `glass.*` | 见 §10.3 | 写入 `:root` 的 `--mcsog-ue-glass-*`（`tint` `blur` `refraction` `dispersion` `bendDepth` `bendCurve` `saturation` `frostMix` `frostEdge` `darkBorderAlpha`），`Theme::motionStyle()` 输出 |

示例：将开关与滑块的强调色改为品红，下拉实色卡片改为深蓝灰，并降低深色 toast 边缘线透明度：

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

说明：
- 主题切回 `Default` 后，上述变量与包装层均恢复默认。官方组件内部颜色（如滑块白色透镜、`GlassSwitch` 的玻璃轨道）来自 vendor 自带的亮 / 暗 token；`color` 由上述强调色变量注入，**仅替换主题色，不改变原版光学参数**。
- 设置页开关与滑块仅在 `html[data-mcsog-ui-enhance="1"][data-mcsog-ui-glass="1"]` 同时成立时替换；关闭液态玻璃会销毁所有 `GlassSwitch` / `GlassSlider` 并还原站点原生控件；关闭 UI 增强时不会加载 `glass-controls.js`，站点无改动。
- 旧版 `motion.json` 的 `toast.*` / `switch.*` 仍用于关闭 UI 增强时的手写回退与原生开关过渡，不再驱动官方 `GlassToaster` / `GlassSwitch`。
- 轻提示外观覆盖：原生 `#mcsog-lg-toast-host` 内现为官方组件，主题可通过 CSS 变量 `--mcsog-ue-glass-*` 或针对 `#mcsog-lg-toast-host [data-slot="toast"]` 的 CSS 覆盖外观；`ui-enhance.css` 中的 `.mcsog-ue-toast__icon*` 控制图标颜色与大小。

---

### 10.8 屏蔽内置动效并使用自己的动画（off）

如主题希望**完全不使用**某部分的 UI 增强动效并改用自定义动画，可在该部分设置 `"off": true`：

```json
{
  "version": 1,
  "parts": {
    "button": { "off": true },
    "dropdown": { "off": true }
  }
}
```

`off` 对全部动效部分生效（`dropdown` `msgbox` `dialog` `toast` `select` `checkbox` `switch` `tabs` `button` `bottomNav`）；`glass` 写 `"off": true` 表示**该主题屏蔽液态玻璃**：站点不再启用 WebGL 液态玻璃（底栏、toast、开关 / 滑块、GlassTabs 等全部回落为 CSS 磨砂样式，`<html>` 会带上 `data-mcsog-motion-off="glass"`）；不带 `off` 时 `glass.*` 仍是液态玻璃的光学参数。被标为 `off` 的部分，站点把该部分的动效变量一次性写成「无动效」值——时长 `0s`、缓动 `linear`、位移 `0px`、缩放 `1`、关键帧 `none`——内置的过渡 / 关键帧动画不再播放；同一部分里同时写了其它字段时，`off` 优先。

`button` 部分（`.mcsog-btn`、`.mcsog-icon-btn`、`.mcsog-locale-switch__toggle`、`.mcsog-user-menu__trigger` 的悬停 / 按压反馈）除上述中性值外，站点还会在 `<html>` 上输出 `data-mcsog-motion-off="button"`。增强样式表中 button 规则通过 `:not([data-mcsog-motion-off~="button"])` 门控，**不再命中**，因此主题可自由编写按钮动画，无需与增强规则比较优先级：

```css
/* theme/MyTheme/css/motion.css */
.mcsog-btn:active { transform: scale(0.86) rotate(-1deg); }
.mcsog-icon-btn:hover { transform: translateY(-2px) rotate(-3deg); }
```

其他部分（`dropdown`、`dialog` 等）的规则仍会命中，但只给出恒等值（如 `transform: scale(1)`、时长为 0）。主题在自己的样式表中覆盖时，应使用与增强规则相同或更高的优先级，例如 `html[data-mcsog-ui-enhance="1"] .mcsog-tabs__ink { transition: none }`。

本地导入的主题（开发者选项 → 本地主题包）在浏览器预览时同样支持 `off`；切回 `Default` 或删除 `off` 后，内置动效立即恢复。

## 11. 调试

| 现象 | 原因 | 处理 |
|---|---|---|
| 主题不出现在列表 | `theme.json` 缺失或 JSON 语法错误 | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| 点了没变化 | 页面缓存未清 | 清 `var/cache/shell-*.html*` |
| 样式没生效 | 文件名/路径写错，或缺了依赖的前置文件 | 看 `/assets/theme/<ID>/css/xxx.css` 是否 200 |
| 字体没变 | `fonts.css` 里写了绝对路径 | 必须用 `url('../fonts/...')` |
| 图标空白 | sprite 里没有该 `symbol id` | 补上，或删掉 `icons/hmos.svg` 用共享图标 |
| 深色模式瞎眼 | `tokens.css` 只写了 `:root` | 补 `[data-theme="dark"]` |
| 中文显示成方框 | 字体没覆盖中文字形 | 中文字体单独提供 `-subset` 文件并在 `unicode-range` 里声明 |

查看某套主题的实际输出：

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 12. 检查清单

发布主题前请逐项确认：

- [ ] 文件夹名与 `theme.json` 的 `id` 一致
- [ ] `name` 和 `description` 七种语言齐全
- [ ] `tokens.css` 同时有 `:root` 和 `[data-theme="dark"]`
- [ ] 若带 `motion.json`：字段名、取值类型合法；用到的 `enter` / `leave` / `pop` 关键帧已在主题自己的 CSS 里定义；切回 `Default` 后动效恢复默认
- [ ] `fonts.css` 用相对路径 `url('../fonts/...')`
- [ ] 用到的图标在 `icons/hmos.svg` 里都有对应 `symbol`
- [ ] 在**浅色**和**深色**两种模式下都看过：首页、文档页、下载页、设置页、工具页
- [ ] 移动端宽度（≤768px）下看过导航与卡片
- [ ] 切换回 `Default` 一切正常（证明没有污染共享资源）
- [ ] 主题打包的压缩包内无需嵌套文件夹，直接把主题文件放在压缩包根目录即可
