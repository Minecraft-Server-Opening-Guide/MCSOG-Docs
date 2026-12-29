---
title: MCSOG Theme Development
slug: dev-theme
updated: 2026-12-24
---

# Theme Design
---

## 1. Directory Structure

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

Incremental replacement is supported (only the defined parts of `tokens.css` are replaced).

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

## 3. Style Files and Load Order

Place them under `css/`; they are loaded in the order below. This order must not change, because later files depend on earlier ones.

| Order | File | Responsibility |
|---|---|---|
| 1 | `fonts.css` | `@font-face` declarations. Inlined into the HTML `<style>` |
| 2 | `tokens.css` | Design tokens (CSS variables). **Change only this file to change the color scheme** |
| 3 | `base.css` | Default element styles and reset |
| 4 | `layout.css` | Page skeleton, grid, sidebar |
| 5 | `components.css` | Components: cards, buttons, navigation, dialogs, lists… |
| 6 | `tools.css` | Tool pages |
| 7 | `motion.css` | Transitions and animations |
| 8 | `responsive.css` | Breakpoints and mobile |
| 9 | `container.css` | Container widths |
| 10 | `doc-rich.css` | Rich document content (tables, code blocks, step blocks…) |
| 11 | `doc-callout.css` | Document callout blocks |
| 12 | `ui-enhance.css` | UI enhancement motion, frosted surfaces and LiquidGlass toasts (a theme file with the same name loads afterwards and can be overridden as a whole) |

There is also one file loaded on demand:

| File | When it loads |
|---|---|
| `tools-commands.css` | Loaded only on the `/tools/commands` page |

---

## 4. Design Tokens

`tokens.css` defines all CSS variables, 211 in total. Variable names all use the `--mcsog-` prefix.

Main groups:

| Group | Examples | Description |
|---|---|---|
| Brand colors | `--mcsog-brand-lime` `--mcsog-brand-link` `--mcsog-brand-ink` | Accent color, link color, dark text |
| State colors | `--mcsog-state-ok` `--mcsog-state-warn` `--mcsog-state-danger` `--mcsog-state-info` | Success / warning / danger / info |
| Backgrounds | `--mcsog-bg-page` `--mcsog-bg-card` `--mcsog-bg-sunk` `--mcsog-bg-code` | Page, card, sunken area, code |
| Glass | `--mcsog-glass-nav` `--mcsog-glass-main` + `--mcsog-blur-md` | Translucent surfaces such as the navigation bar |
| Text | `--mcsog-text-1` … `--mcsog-text-4` | Four levels of text, from primary to secondary |
| Lines | `--mcsog-line-1` `--mcsog-line-2` `--mcsog-line-3` | Borders and dividers |
| Tints | `--mcsog-tint-lime` `--mcsog-tint-ok` … | Used for callout blocks and selected-state backgrounds |
| Radii | `--mcsog-r-4` `--mcsog-r-8` `--mcsog-r-12` `--mcsog-r-full` | |
| Spacing | `--mcsog-sp-4` … `--mcsog-sp-24` | Based on 4px |
| Font sizes | `--mcsog-fs-12` … `--mcsog-fs-24` | |
| Motion | `--mcsog-dur-fast` `--mcsog-ease-out` | Duration and easing |

**Dark mode**: `tokens.css` defines two sets of values, `:root` (light) and `[data-theme="dark"]` (dark).
New themes must provide both sets; otherwise colors become unreadable in dark mode.

Minimal usable theme example:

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

## 5. Fonts

Place font files under `fonts/` and reference them with **relative paths** in `fonts.css`:

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

The `url('../fonts/...')` form is a convention: the server inlines `fonts.css` into the HTML
and rewrites `../fonts/` to the actual address of that theme. Writing an absolute path prevents
other themes from using their own fonts.

Font filenames should contain a content hash (for example `MySans-Regular.a1b2c3d4.woff2`) to allow long caching.

---

## 6. Icons

The icon library is an SVG sprite at `icons/hmos.svg`, with one `<symbol id="name">` per icon.

The current default theme provides 39 icons. Commonly used IDs:

```
home  search  clock  random  book-open  server  box  download  package
map   wrench  settings  shield  cpu  terminal  layers  globe
chevron-right  chevron-down  arrow-left  menu  user  log-out
copy  check  x  plus  minus  grid  list  play
info  alert-circle  warn-triangle  sparkle  sun  moon  auto  contrast
```

Pages reference them with `icon('name')`, which outputs:

```html
<svg class="mcsog-icon"><use href="/assets/theme/<主题ID>/icons/hmos.svg#名字"></use></svg>
```

**A new theme does not have to provide all 39 icons**, but every icon it uses must exist;
otherwise that spot renders blank. If `icons/hmos.svg` is not provided, the site falls back to the shared `/assets/icons/hmos.svg`.

---

## 7. Other Assets

A theme directory may contain arbitrary files (images, textures, etc.), referenced by relative paths:

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

They can only be accessed via `/assets/theme/<themeID>/...`; paths must not escape the theme directory.

---

## 8. Loading and Switching Mechanism

Understanding these points saves a lot of debugging time:

1. **The selection is stored in the `mcsog_theme` cookie**, whose value is the theme ID and is valid for one year.
2. **An unknown or deleted theme ID automatically falls back to `Default`**; it never shows a blank page.
3. **File addresses are `/assets/theme/<ID>/css/...`**, served directly by nginx as static files without hitting PHP.
   The caching policy is `immutable` + ETag, so after changing theme files either change the filename or wait for the cache to expire.
4. **Page HTML is cached server-side, with the theme ID in the cache key**, so different themes do not interfere with each other.
   If a theme change does not take effect, clear the cache once: `rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` is inlined**, and the icon sprite address is delivered via `window.__MCSOG_BOOT__.theme.iconSprite`.

---

## 9. Making a Local Theme

A theme package is just a folder. At minimum it needs only two files: `theme.json` and `css/tokens.css`. Once ready, import it in the browser to preview, without touching the server.

### 9.1 Minimal Usable Theme

```
MyTheme/
├── theme.json
└── css/
    └── tokens.css
```

`theme.json`:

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

`css/tokens.css` only overrides the variables you want to change; anything omitted inherits from the default theme:

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**Key rule**: `id` must exactly match the folder name; otherwise the theme does not appear in the list.

### 9.2 Which Files Can Be Overridden

As long as a theme provides a file with the same name, it is layered on top of the corresponding file in the default theme:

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

To change buttons, create `css/components.css` and write your rules; you do not need to copy the other nine hundred rules. **To change only the color scheme, include only `tokens.css`** and delete the rest; they will not be requested.

### 9.3 Import and Preview

**Step 1: prepare the package**

Zip the theme folder, or keep it as a folder—both can be imported.

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

It is fine for the archive to contain one folder of the same name; it is stripped automatically on import.

**Step 2: enable developer options**

Click the version number in the footer (something like `:3989115b31`) **10 times in a row**. A message "Developer mode enabled" appears, and the **Settings** page gains a "Developer options" tab.

**Step 3: import**

Go to **Settings → Developer options**, and under "Import local theme package / plugin":

- Click **"Choose folder"** → select the whole `MyTheme/` directory
- Or click **"Choose file or zip"** → select `MyTheme.zip`

There is no separate theme/plugin choice: the manifest is inspected on import. A `theme.json` means a theme package; a `meta.json` means a plugin.

**Step 4: enable**

After a successful import, a row appears:

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**Step 5: select it**

Go to **Settings → Appearance → Theme settings**. A card with an orange "Local" badge appears; click it to preview.

### 9.4 Managing Local Themes

Under **Settings → Developer options**, each row has three buttons:

| Button | Effect |
|---|---|
| **Enable / Disable** | Only enabled themes appear in Appearance settings; disabling a theme that is in use also uninstalls it |
| **Update** | Select the folder again to overwrite the imported version with its current contents |
| **Delete** | Completely removes it from the browser and stops using it |

> In folder-import mode, after changing theme files, use "Update" to re-import and see the new result; there is no need to delete and add it again.

### 9.5 Limitations of Local Themes

| Item | Description |
|---|---|
| Storage location | Exists only in the current browser; gone after switching browsers or clearing site data |
| Scope | Only affects you; other visitors cannot see it |
| Per-file limit | 4 MB; compress images when a theme has many assets |
| `order` | Has no effect in local preview; only affects sorting in the Appearance list after deployment |

### 9.6 Handing It Over to Administrators

Once the local preview looks good, give the theme folder to the site administrator. The administrator will add it to the repository and deploy it; after that all visitors can select it in Appearance settings.

These two things are enough to hand over:

1. The theme folder (or zip)
2. One sentence describing what the theme is

A locally imported version exists only in your own browser; the administrator must put a copy into the site directory, and that step is done by the administrator.


### 9.7 Message Components

Styles for messages (the top bar envelope icon, the dropdown message box, the messages page, the plugin notifications area of the settings page, and the send-message tool) also go through theme overrides: `theme/Default/css/components.css` loads first, and the theme's own `css/components.css` loads afterwards. The components do not pin colors with hard-coded values or `!important`, so to change the color scheme, prefer editing `tokens.css`; to change shapes or sizes, write the same selector in the theme's `components.css`, without raising specificity.

| Location | Overridable class names |
|---|---|
| Top bar entry | `.mcsog-topbar__messages`, `.mcsog-topbar__messages-icon`, `.mcsog-topbar__messages-badge` |
| Dropdown message box | `.mcsog-msgbox`, `.mcsog-msgbox__list`, `.mcsog-msgbox__item`, `.mcsog-msgbox__main`, `.mcsog-msgbox__row`, `.mcsog-msgbox__item-title`, `.mcsog-msgbox__item-time`, `.mcsog-msgbox__item-body`, `.mcsog-msgbox__empty`, `.mcsog-msgbox__foot`, `.mcsog-msgbox__all`, `.mcsog-msgbox__clear` |
| Message states | `.mcsog-is-unread` (unread items), `.mcsog-is-active` (currently selected item, highlighted envelope), `.mcsog-msgbox__dot` |
| Messages page | `.mcsog-messages`, `.mcsog-messages__layout`, `.mcsog-messages__list-pane`, `.mcsog-messages__list`, `.mcsog-messages__item`, `.mcsog-messages__content-pane`, `.mcsog-messages__detail-title`, `.mcsog-messages__detail-meta`, `.mcsog-messages__detail-body`, `.mcsog-messages__state` |
| Plugin notifications in settings | `.mcsog-settings__plugin-notify`, `.mcsog-settings__plugin-empty` |
| Send-message tool | `.mcsog-tool-messages` and its `__form` / `__input` / `__textarea` / `__result` |

Besides the general tokens (`--mcsog-bg-card`, `--mcsog-text-1`…, `--mcsog-line-1`, `--mcsog-brand-lime`, `--mcsog-tint-lime`, `--mcsog-state-danger`, font sizes, radii, etc.), the dropdown box also has its own local variables:

| Variable | Default | Effect |
|---|---|---|
| `--mcsog-msgbox-item-h` | `68px` | Height of a single message; the list height is fixed to 3 items (`calc(variable × 3)`) |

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

Expand/collapse uses `.mcsog-is-open`, clearing uses `.mcsog-is-clearing`, and the leave transition of "view all" uses `.mcsog-is-leaving` to switch states; transitions are controlled by `--mcsog-dur-base`, `--mcsog-dur-fast`, and `--mcsog-ease-out`. If a theme changes these motion tokens, the dropdown box, clearing, and view-all animations change together; to disable animation, override these three state rules or set `transition: none` directly.

## 10. Theme Package Registration / Motion Overrides (motion.json)

The site's UI enhancement motion (dropdown menus, dialogs, message box, selectors, checkboxes, switches, tabs, toasts, buttons, bottom navigation) **can be overridden by a theme package**. The easiest way is to place an optional `motion.json` in the theme root directory and declare motion parameters by "part → field"; the site turns them into a set of CSS variables on `:root`, which the enhancement stylesheet (`Default/css/ui-enhance.css`, loaded for every theme) reads with `var(--mcsog-ue-…, built-in default value)`. **Fields you do not write keep the default theme's motion**, so you only need to declare the parts you want to change.

### 10.1 File Location

```
theme/<主题ID>/motion.json        ← 与 theme.json 同级、可选
```

Locally imported themes (Developer options → Local theme package) are supported too: if the package contains `motion.json`, it takes effect immediately in the browser preview without deployment.

### 10.2 Format

```json
{
  "version": 1,
  "parts": {
    "下拉部分名": { "字段": "值" }
  }
}
```

`version` is only informational and may be omitted; `parts` may also be omitted, in which case part names can be written at the top level. Unknown parts or fields are ignored, and fields with invalid values (wrong type) are also ignored with the default kept; neither affects other parts of the page.

### 10.3 Overridable Parts and Fields

| Part (`parts` key) | Where it applies | Available fields (default values) |
|---|---|---|
| `dropdown` | Dropdown menus: language switcher, user menu, plugin menu, top bar "More" menu, and staggered menu-item fade-in | `duration` `0.44s` expand duration (top bar More `0.34s`, plugin menu `0.36s`) · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `offset` `-8px` collapse offset (user menu `-10px`) · `scale` `0.82` collapse scale · `itemDuration` `0.2s` menu item fade-in duration · `stagger` `22ms` delay between adjacent menu items · `enter` `mcsog-ue-menu-in` · `leave` `mcsog-ue-menu-out` · `leaveDuration` `0.2s` (user menu `0.22s`, More menu `0.16s`) |
| `msgbox` | Top bar message box (envelope) expand / collapse, staggered message items | `duration` `0.44s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.22s` (leave collapse `0.16s`) · `offset` `-10px` · `scale` `0.86` · `itemDuration` `0.2s` · `stagger` `22ms` |
| `dialog` | Dialog (modal) enter / leave | `duration` `0.44s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.24s` · `enter` `mcsog-ue-dialog-in` · `leave` `mcsog-ue-dialog-out` |
| `toast` | Enter / leave of the site's handwritten fallback toast (when UI enhancement is off or vendor failed to load). Once UI enhancement is on, the official `GlassToaster` is used, and its arrival / leave / expand are driven by the component's own spring / transition, not these CSS variables | `duration` `0.56s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.2s` · `enter` `mcsog-ue-toast-in` · `leave` `mcsog-ue-toast-out` |
| `select` | Customizable selector dropdown for native `<select>` (browsers such as Chrome that support `appearance: base-select`) | `duration` `0.4s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.2s` · `offset` `-8px` · `scale` `0.92` |
| `checkbox` | Checkbox press-in and check bounce | `duration` `0.34s` (check bounce) · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `pressDuration` `0.22s` · `pressEasing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressScale` `0.86` · `pop` `mcsog-ue-check-pop` |
| `switch` | CSS transition of the settings switch knob (the native switch when liquid glass is off). When liquid glass is on, the official `GlassSwitch` is used instead, and its elasticity is driven by the canvas component's spring | `duration` `0.42s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `tabs` | Highlight indicator bar of segmented tabs | `duration` `0.5s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `button` | Hover and press feedback of buttons / icon buttons | `duration` `0.32s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressDuration` `0.1s` · `hoverLift` `1px` · `hoverScale` `1.02` (icon buttons `1.04`) · `pressScale` `0.95` (icon buttons `0.9`) |
| `bottomNav` | Bottom navigation: original narrow-screen enter/leave animation (when UI enhancement is off); when UI enhancement is on and liquid glass is off (frosted bar), the slider `.bar-glide`, meta-ball `.bar-goo`, and bar-height transitions. The lenses / meta-balls of WebGL liquid glass are driven by the component's internal rendering engine, not CSS variables | `duration` (slider / original enter & leave) · `easing` · `gooDuration` (meta-ball split / merge, defaults `0.5s` / `0.4s`) · `heightDuration` (bar height `0.16s`) |

| `glass` | Liquid glass components (official `GlassToaster` / `GlassTabBar` and optically tunable parameters): toast `tint` / `blur` / `darkBorderAlpha`; the rest are refraction / dispersion / frosting ratios | `tint` `0.6` (0–1 tint overlay) · `blur` `10.25` (px, frosted blur) · `refraction` `1` · `dispersion` `0.12` (toasts default to `0` in the component; this is a unified variable) · `bendDepth` `0.7` · `bendCurve` `12` · `saturation` `1.5` · `frostMix` `0.89` · `frostEdge` `1.15` · `darkBorderAlpha` `0.22` (opacity of the dark glass inner edge line; the site lowers upstream `.79` to `.22` to prevent bright white lines showing through in dark mode stacks) |

**Value types** (invalid values are ignored):

| Type | Form | Examples |
|---|---|---|
| Duration (`*Duration`, `duration`, `stagger`) | Number + `ms` or `s` | `"460ms"`, `"0.44s"` |
| Easing (`easing`, `*Easing`) | `ease` / `ease-in` / `ease-out` / `ease-in-out` / `linear` / `cubic-bezier(x1, y1, x2, y2)` | `"cubic-bezier(.34,1.56,.64,1)"` |
| Length (`offset`, `hoverLift`) | Number + `px` / `rem` / `em` / `%`, may be negative | `"-14px"`, `"8px"` |
| Scale (`scale`, `pressScale`, `hoverScale`) | Number (or numeric string), absolute value ≤ 20 | `0.9`, `1.04` |
| Keyframe name (`enter`, `leave`, `pop`) | Starts with a letter / underscore, only `A-Z a-z 0-9 _ -` | `"my-drop-in"` |

### 10.4 Example: Giving a Theme a Different Dropdown Animation

`theme/MyTheme/motion.json`:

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

Effect: after switching to this theme (cookie `mcsog_theme=MyTheme`), the language / user / plugin / top bar More menus expand with a 560ms overshoot easing, entering from -16px / 0.92 scale (previously 0.44s, -8px, 0.82), with menu items fading in every 36ms; checkboxes shrink to 0.78 on press and bounce for 420ms on check; toasts enter over 0.72s and leave over 260ms. Switching back to `Default` restores the default motion immediately; the two do not affect each other.

### 10.5 Custom Keyframes (enter / leave / pop)

`enter`, `leave`, and `pop` accept only **keyframe names**; the `@keyframes` themselves are defined by the theme in any stylesheet (preferably `css/motion.css`, which loads after the theme's other styles). For example, make the dropdown use the theme's own "slide in from the left + bounce":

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

`enter` / `leave` currently apply to the `animation` of the top bar "More" menu and the plugin menu; the language switcher, user menu, and message box are `transition`-driven (no separate keyframe names) and are tuned with `duration` / `easing` / `offset` / `scale`. If a keyframe is not defined, the corresponding element's enter animation does not play (its content still appears normally); the `prefers-reduced-motion` setting for disabling animation still takes precedence over these values as usual.

### 10.6 Equivalent CSS Variables (Advanced)

Each field in `motion.json` is a CSS custom property named `--mcsog-ue-<part>-<field>`, where **part names and field names are converted from camelCase to kebab-case** (`itemDuration` → `item-duration`, `bottomNav` → `bottom-nav`):

```
--mcsog-ue-dropdown-duration: 560ms;
--mcsog-ue-dropdown-easing: cubic-bezier(0.22, 1.4, 0.36, 1);
--mcsog-ue-dropdown-item-duration: 260ms;
--mcsog-ue-msgbox-offset: -14px;
--mcsog-ue-checkbox-press-scale: 0.78;
--mcsog-ue-bottom-nav-goo-duration: 0.6s;
```

Variables other than `bottomNav` can also be written directly in the theme's `css/tokens.css` (`:root { … }`); the `bottomNav` override rules are activated only when the theme includes `motion.json` (the site adds `data-mcsog-motion="1"` to `<html>`), to avoid accidentally breaking bottom bar animations the theme writes in its own `motion.css`. Once a theme declares `motion.json`, the site outputs the following in the HTML:

```html
<html … data-mcsog-motion="1">
<style data-mcsog-motion="1">:root{--mcsog-ue-dropdown-duration:560ms;…}</style>
```

After `motion.json` is updated, the cache key for page HTML with `?v=` changes with the file fingerprint (modification time + size), so there is no need to clear the shell cache manually; the theme's own CSS files still use immutable long caching, so when changing the file containing `@keyframes`, clear `var/cache/shell-*.html*` once or wait for the cache to expire (local theme preview has no caching; save and re-import).

### 10.7 Theme Packages Overriding Liquid Glass Components, Dropdown Surfaces, and Settings Controls

**Default behavior (with UI enhancement on)**

| Component | Liquid glass on (`html[data-mcsog-ui-glass="1"]`) | Liquid glass off |
|---|---|---|
| Top bar dropdown menus (language / theme / user / More / plugin) | **Solid theme card background** `var(--mcsog-bg-card)`, opaque, no `backdrop-filter`; keeps all of UI enhancement's expand / collapse / stagger motion | Same as left (identical with liquid glass on) |
| Message box | **Solid theme card background** `var(--mcsog-bg-card)`, opaque, no `backdrop-filter`; keeps all of UI enhancement's expand / collapse / stagger motion | UI enhancement's frosted background (`--mcsog-ue-frost-bg` + `blur(18px) saturate(1.5)`) |
| Toast | Official LiquidGlass-Vue `GlassToaster` (`https://www.shenduzhiyou.com/components/toast`): each toast's `GlassLayer` uses WebGL refraction / dispersion; the leading status icon uses the site's `icon.js` `mcsog-icon` sprite (success `check`, failure `x`, warning `alert-circle`, info `info`; loading uses the site's `.mcsog-toast__spinner`), colors come from state tokens | The same official `GlassToaster`'s frosted fallback (`blur(10.25px) saturate(1.5)`, no WebGL) |
| Cloud sync "Backup cycle" (`.mcsog-cloud-cycles`) | Replaced by the official horizontal `GlassTabs` (`SegmentedControl` + `GlassTravelLens`, same vendor / same `GlassEngine`); selected highlight = `--mcsog-brand-lime`, text = `--mcsog-on-lime` (fallback `#1B1B1B`) | Keeps the site's original button group (DOM unchanged) |
| Settings page switch `.mcsog-settings__switch` (Appearance / Plugins / AI / Developer / History / Notifications / Cloud sync / plugin config dialog) | Replaced by the official `GlassSwitch` (`@ui-sdk/vue/switch` + shared control renderer); accent color determined by `--mcsog-ue-switch-accent`. The original button stays in the DOM (`.mcsog-ue-control-original`, hidden), carries the site state and click entry point, and attribute changes sync back to the glass control automatically | Keeps the site's native switch (CSS transitions use `motion.json`'s `switch.*`) |
| Spark tool switch `.mcsog-spark-switch` (`label > input[type=checkbox] + .mcsog-spark-switch-slider`) | Also replaced by the official `GlassSwitch`: the native track `.mcsog-spark-switch-slider` is hidden (`.mcsog-ue-control-original`), while the React-controlled `input` stays as the state and event entry point; clicking the glass switch triggers `input.click()`, and changes to `input.checked` sync back to the glass control automatically | Keeps the site's native switch (CSS transitions use `motion.json`'s `switch.*`) |
| All native single sliders `input[type="range"]` (bottom bar opacity `#mcsog-ue-opacity-range`, slider fields of the command generator `.mcsog-tool-input`, etc.) and all two-point `.mcsog-preview__dual` (plugin config `data-cfg-thumb=low/high`, litematic of the projection preview tool `[data-mcsog-preview-min]` / `[data-mcsog-preview-max]`, and any similar container with two ranges) | Replaced by the official `GlassSlider` (`@ui-sdk/vue/slider` + lens canvas; default optical parameters `restFrost 1` / `lensScale 1` / `refraction 37` / `dispersion 0.12` / `rimIntensity 0.55`; site controls are uniformly `size:"sm"` (one step smaller than the original md: track 12→8px, track area 33.5→25px, round head 49.5→33px)), accent color determined by `--mcsog-ue-slider-accent`; two-point form renders as two stacked GlassSliders (lower / upper bound; plugin config reads the original `aria-label`, litematic uses lower / upper bound + readout). **Direction: the filled segment of the lower (low / min) slider extends from the thumb position to the right end (i.e. from right to left, toward the upper bound; a local GlassSlider extension `fillFrom:"end"`), while the upper (high / max) slider keeps filling from the left end to the thumb (`fillFrom:"start"`); the dragging state / focus state / no-WebGL CSS fallback mirror this as well. Numeric values and interaction semantics of both sources are unchanged.** Dragging writes back to the hidden native input and dispatches `input` (a `change` is supplemented after holding still for about 140ms); when site scripts programmatically change `min/max/step/value/disabled` (loading / clearing litematic, command presets, etc.), a 130ms poll syncs them back to the glass slider; litematic retains the native behavior where dragging past the other end pushes it along, while plugin config clamps at the other end | Keeps the site controls: native range (bottom bar opacity is the previous theme-color-customized range: `appearance:none`, 6px track + theme green fill / round thumb), and the two-point form keeps the original `.mcsog-preview__dual` |

**Theme-overridable variables and selectors** (write into `theme/<ID>/css/ui-enhance.css`, which loads after the default theme file of the same name; you can also write variables of the same name in `css/tokens.css`):

| Variable / selector | Default | Effect |
|---|---|---|
| `--mcsog-ue-switch-accent` | Light / dark both `var(--mcsog-brand-lime, #C8EB21)` (site theme color lime) | Accent color of the `GlassSwitch` canvas's on track, focus ring, and CSS fallback when WebGL is unavailable; theme packages can override this variable (for example `#e83e8c`), and changing `--mcsog-brand-lime` makes the control follow too |
| `--mcsog-ue-slider-accent` | Light / dark both `var(--mcsog-brand-lime, #C8EB21)` (site theme color lime) | Filled segment, focus ring, and no-WebGL fallback color of `GlassSlider` (opacity + two-point + generic range); theme packages can override this variable, and changing `--mcsog-brand-lime` makes the control follow too |
| `--mcsog-ue-dropdown-solid-bg` | `var(--mcsog-bg-card)` | Solid background of the top bar dropdown menus (and the message box when liquid glass is on); can be changed to the theme's own opaque card color |
| `--mcsog-ue-glass-tint` `--mcsog-ue-glass-blur` `--mcsog-ue-glass-refraction` `--mcsog-ue-glass-dispersion` `--mcsog-ue-glass-bend-depth` `--mcsog-ue-glass-bend-curve` `--mcsog-ue-glass-saturation` `--mcsog-ue-glass-frost-mix` `--mcsog-ue-glass-frost-edge` `--mcsog-ue-glass-dark-border-alpha` | Corresponding `glass.*` fields in `motion.json` (defaults 0.6 / 10.25 / 1 / 0 / 0.7 / 12 / 1.5 / 0.89 / 1.15 / 0.22) | Optical parameters of the official `GlassLayer` / `GlassToaster` (toast tint / blur / dark inner edge line read in real time; the menu glass layer has been removed) |
| `--mcsog-ue-frost-bg` `--mcsog-ue-frost-blur` `--mcsog-ue-frost-ring` | Card background 64% (dark 70%) / 18px / white 50% (dark 14%) | Surface of the message box (and `select` dropdown) when liquid glass is off |
| `.mcsog-ue-switch-host` / `.mcsog-ue-slider-host` / `.mcsog-ue-range-host` / `.mcsog-ue-dual-host` / `.mcsog-ue-dual-row` | — | Wrapper elements around official controls (`.mcsog-ue-range-host` is used for any other `input[type=range]`, default `flex:1 1 160px; width:100%`); themes can adjust size, spacing, and alignment here (the internals of official controls are determined by the vendor's canvas + Tailwind styles) |
| `.mcsog-ue-toast__icon` (and `--success/--error/--warning/--info/--loading`) | Site state tokens `--mcsog-state-ok/warn/danger/info` (warning is mixed with `--mcsog-text-1` to improve light-mode readability) | Size / color of the toast leading icon (site sprite); inside `loading` is `.mcsog-toast__spinner` |
| `.mcsog-ue-cloud-tabs` / `.mcsog-ue-cloud-tabs__highlight` | Shell `--mcsog-bg-sunk` + `--mcsog-line-2` inner stroke; highlight `--mcsog-brand-lime` | Appearance of the official `GlassTabs` for the cloud sync backup cycle; selected text `--mcsog-on-lime` (fallback `#1B1B1B`) |
| `motion.json` `glass.*` | See §10.3 | Written into `:root` as `--mcsog-ue-glass-*` (`tint` `blur` `refraction` `dispersion` `bendDepth` `bendCurve` `saturation` `frostMix` `frostEdge` `darkBorderAlpha`), output by `Theme::motionStyle()` |

Example: change the accent color of switches / sliders to magenta, change the solid dropdown card to dark blue-gray, and lower the dark toast edge line:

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

Notes:
- After switching the theme back to `Default`, the variables above and the wrapper layers all return to their defaults; the internal colors of official components (for example the slider's white lens or `GlassSwitch`'s glass track) come from the vendor's built-in light / dark tokens, while `color` is injected from the accent color variables above—**only the theme color is replaced; the original optical parameters are not changed**.
- Settings page switches / sliders are replaced only when `html[data-mcsog-ui-enhance="1"][data-mcsog-ui-glass="1"]` holds at the same time; turning liquid glass off destroys all `GlassSwitch` / `GlassSlider` and restores the site's native controls; when UI enhancement is off, even `glass-controls.js` is not loaded, and the site has 0 changes.
- The old `motion.json` `toast.*` / `switch.*` are still used for the handwritten fallback when UI enhancement is off / native switch transitions, and no longer drive the official `GlassToaster` / `GlassSwitch`.
- Toast appearance overrides: the native `#mcsog-lg-toast-host` now contains the official component; themes can override it with CSS variables `--mcsog-ue-glass-*` or CSS targeting `#mcsog-lg-toast-host [data-slot="toast"]`; `.mcsog-ue-toast__icon*` in `ui-enhance.css` controls icon color and size.

---

### 10.8 Turning off the built-in motion and using your own (off)

If a theme wants to opt out of the UI-enhance motion for a part entirely and use its own animation, set `"off": true` inside that part:

```json
{
  "version": 1,
  "parts": {
    "button": { "off": true },
    "dropdown": { "off": true }
  }
}
```

`off` works for every motion part (`dropdown`, `msgbox`, `dialog`, `toast`, `select`, `checkbox`, `switch`, `tabs`, `button`, `bottomNav`); `glass` with `"off": true` **blocks liquid glass for this theme**: the site stops enabling WebGL liquid glass (bottom bar, toasts, switches / sliders, GlassTabs all fall back to the CSS frosted styles, and `<html>` gets `data-mcsog-motion-off="glass"`); without `off`, `glass.*` are still optical parameters for liquid glass. For a part marked `off`, the site writes all of that part's motion variables as "no motion" values — durations `0s`, easing `linear`, offsets `0px`, scales `1`, keyframes `none` — so the built-in transition / keyframe animations no longer play; `off` wins over any other fields in the same part.

For the `button` part (hover / press feedback on `.mcsog-btn`, `.mcsog-icon-btn`, `.mcsog-locale-switch__toggle`, `.mcsog-user-menu__trigger`) the site additionally emits `data-mcsog-motion-off="button"` on `<html>`; the button rules in the enhance stylesheet are gated with `:not([data-mcsog-motion-off~="button"])` and no longer match at all, so a theme can write its own button animation without competing with the built-in rules:

```css
/* theme/MyTheme/css/motion.css */
.mcsog-btn:active { transform: scale(0.86) rotate(-1deg); }
.mcsog-icon-btn:hover { transform: translateY(-2px) rotate(-3deg); }
```

Rules for the other parts (`dropdown`, `dialog`, …) still match but only produce identity values (`transform: scale(1)`, durations 0); to override them from your theme stylesheet, use a selector with the same or higher specificity as the enhance rule, e.g. `html[data-mcsog-ui-enhance="1"] .mcsog-tabs__ink { transition: none }`.

Locally imported themes (Developer options → Local theme packages) support `off` in the browser preview as well; switching back to `Default` or removing `off` restores the built-in motion immediately.

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Theme does not appear in the list | `theme.json` missing or JSON syntax error | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| Clicking does nothing | Page cache not cleared | Clear `var/cache/shell-*.html*` |
| Styles do not take effect | Wrong filename/path, or a prerequisite file is missing | Check whether `/assets/theme/<ID>/css/xxx.css` returns 200 |
| Font does not change | An absolute path was written in `fonts.css` | Must use `url('../fonts/...')` |
| Icon is blank | The sprite has no such `symbol id` | Add it, or delete `icons/hmos.svg` to use shared icons |
| Dark mode is blinding | `tokens.css` only defines `:root` | Add `[data-theme="dark"]` |
| Chinese characters show as boxes | The font does not cover Chinese glyphs | Provide a separate `-subset` file for the Chinese font and declare it in `unicode-range` |

Inspect the actual output of a theme:

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 12. Checklist

Before publishing a theme, confirm each item:

- [ ] The folder name matches `id` in `theme.json`
- [ ] `name` and `description` cover all seven languages
- [ ] `tokens.css` contains both `:root` and `[data-theme="dark"]`
- [ ] If `motion.json` is included: field names and value types are valid; every used `enter` / `leave` / `pop` keyframe is defined in the theme's own CSS; motion returns to default after switching back to `Default`
- [ ] `fonts.css` uses relative paths `url('../fonts/...')`
- [ ] Every icon used has a matching `symbol` in `icons/hmos.svg`
- [ ] Reviewed in both **light** and **dark** modes: home page, document pages, download page, settings page, tool pages
- [ ] Reviewed navigation and cards at mobile width (≤768px)
- [ ] Everything is normal after switching back to `Default` (proving shared resources were not polluted)
- [ ] No nested folder is needed in the theme zip; place the theme files directly at the archive root
