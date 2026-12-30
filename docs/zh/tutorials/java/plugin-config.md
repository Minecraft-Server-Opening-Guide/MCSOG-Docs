---
title: 插件配置基础
slug: plugin-config
cat: java
level: 2
order: 18
minutes: 12
mc: ["1.21.x", "1.20.4", "1.18.2"]
tags: [java, 配置, yaml, 颜色代码, 编码]
updated: 2026-10-04
draft: false
---

把插件放进 `plugins/` 只算安装完成；真正影响服务器是否顺手的是随后调整的各类 `config.yml`。配置正确时功能才能工作，哪怕错一个空格，也可能导致整段无法解析。

本文讲解 **YAML 写法、颜色代码与编码处理**，最后给出一套改配置的固定流程。

## 1. 插件配置放在哪里

绝大多数插件把自己的文件放在 `plugins/<plugin-name>/` 下，常见的几类：

| 文件 / 目录 | 作用 |
| --- | --- |
| `config.yml` | 主配置，几乎每个插件都有 |
| `messages.yml`、`lang/` | 提示文本，改这里等于换措辞或汉化 |
| `menus/`、`kits.yml` 等 | 分模块配置，由插件在启动时生成 |
| `data/`、`playerdata/`、`*.db` | 插件自己维护的运行数据 |

:::warn 不要手改数据文件
`data/`、`playerdata/`、`*.db` 这类内容是插件运行时自己写的。手动编辑轻则被覆盖，重则让玩家数据错位。要改就改配置，不要碰数据。
:::

## 2. YAML 的三条铁律

配置无法解析，通常出在下面三条规则上。

### 缩进只能用空格，不能用 Tab

YAML 明确规定缩进不得使用制表符。而 Tab 在编辑器里看起来和几个空格一模一样，肉眼很难发现：

```yaml
# 正确：用空格
options:
    enable: true

# 错误：这一行开头是 Tab
options:
	enable: true
```

VS Code 右下角可查看 `Tab Size` 与缩进方式，多数编辑器也会用箭头或虚线标示 Tab。若配置已经混入 Tab，不要逐个删除，请使用编辑器的“将缩进转换为空格”功能统一处理。

### 冒号后面必须有空格

```yaml
enabled: true      # 正确：冒号后一个空格
enabled:true       # 错误：整行被当成一个字符串
```

`key:value` 在 YAML 里会被当作普通字符串，而不是键值对。插件读不到 `enabled` 时会退回默认值，表现往往是“明明改了却没生效”。

### 同一层级的缩进必须一致

```yaml
options:
    enable: true
    check: false
    drop-block: true
    other:
        money: 10
        welcome: "欢迎你"
guide:
    show: true
```

`options` 与 `guide` 同层，`enable`、`check`、`drop-block` 与 `other` 同层，而 `other` 下面的 `money` 又低一层。同一层里**不允许出现重复的键**：

```yaml
options:
  enable: true
  enable: false     # 错误：同层重复键
  check: false
```

支持 YAML 的编辑器会标出这种写法；即使编辑器没有提示，插件读取时也会报错。

## 3. 对象、数组与嵌套

YAML 配置主要围绕两种结构组织：**键值对（对象）** 和 **列表（数组）**，其余结构都可视为二者的嵌套组合。

### 对象

```yaml
options:
  enable: true
  check: false
  money: 10
```

也可以写成行内形式，适合短配置：

```yaml
options: {enable: true, check: false}
```

### 列表

以 `-` 开头的行构成一个列表，元素按顺序排列：

```yaml
worlds:
  - world
  - world_nether
  - world_the_end
```

行内写法：

```yaml
worlds: [world, world_nether, world_the_end]
```

### 列表里放对象

这是插件配置中最常见也最易写错的结构：**每个元素的第一个键跟在 `-` 后面，同元素的其他键要与它对齐**：

```yaml
kits:
  - name: starter
    price: 0
    items:
      - STONE_SWORD
      - BREAD
  - name: vip
    price: 500
    items:
      - DIAMOND_SWORD
```

`name`、`price` 和 `items` 是同一元素的三个键，缩进必须对齐；`- STONE_SWORD` 则属于 `items` 的下一层。

### 值的类型

常见值类型及写法：

```yaml
boolean: true          # true / false，大小写不敏感
integer: 10
float: 3.14
text: "hello"          # 含特殊字符时用引号包起来
null_value: ~          # ~ 表示空值
```

:::tip 什么时候必须加引号
值中出现或以 `: `、`#`、`{`、`}`、`[`、`]`、`&`、`*`、`!`、`|`、`>` 等符号开头时，最好用单引号或双引号包裹。比如颜色代码文本 `&a你好`，写成 `"&a你好"` 就不会被误解析。
:::

## 4. 常见的 YAML 报错与原因

| 现象 | 真实原因 | 处理 |
| --- | --- | --- |
| 插件启动即报 `while parsing`、`mapping values are not allowed here` | 冒号后没空格，或值里出现了未加引号的 `: ` | 补空格，或给值加引号 |
| `found character '\t' that cannot start any token` | 缩进里混了 Tab | 把缩进统一转换为空格 |
| `duplicate key` | 同一层级写了两个相同的键 | 删掉多余的那个 |
| 改了配置却毫无效果 | 键名拼错、层级放错、或插件根本没读这个文件 | 对照插件默认配置逐项核对 |
| 只有某个列表项失效 | 列表项内各键缩进没对齐 | 让同一元素的键左对齐 |
| 整个文件读不出来，第一行就报错 | 文件带了 BOM 或编码不是 UTF-8 | 另存为 UTF-8 无 BOM |
| 报 `expected <block end>` | 某一行少缩进或多缩进 | 逐层检查缩进宽度 |

:::tip 让编辑器替你检查
在 VS Code 中安装 YAML 扩展，或使用支持 YAML 的 Notepad++ 配置，可在编辑时提示缩进与语法问题。**保存前先确认没有报错标记**，比事后翻日志快得多。
:::

## 5. 颜色与格式代码

服务端文本（MOTD、聊天、插件提示、菜单名称）靠**格式代码**上色。原版使用的是分节符号 `§`，但多数插件为了方便，允许在配置里直接写 `&`，由插件自己转换。

### 颜色

```
&0 黑色 &1 深蓝 &2 深绿 &3 深青
&4 深红 &5 深紫 &6 金色 &7 灰色
&8 深灰 &9 蓝色 &a 绿色 &b 青色
&c 红色 &d 粉红 &e 黄色 &f 白色
```

### 格式

```
&l 加粗     &o 斜体     &n 下划线   &m 删除线
&k 随机字符 &r 重置
```

组合使用即可，例如：

```yaml
prefix: "&8[&a服务器&8] &r"
message: "&a欢迎 &e%player_name% &a回到服务器"
warning: "&c&l警告&r &7请不要在此处建造"
```

`&r` 只清除它**之后**的格式，所以一段文字想恢复默认样式，就在那里写 `&r`。

### 几点限制

- **`&` 不是万能的**：它需要插件主动转换。少数地方（原版 `server.properties` 的 `motd`、部分原版指令）只认真正的 `§` 符号，写 `&` 会原样显示。
- **只有 16 种颜色**：`&` 代码是旧版机制，没有真彩色。需要渐变或精确色值，得用下面说的 MiniMessage。
- **打不出 `§` 怎么办**：正常客户端无法直接输入这个符号，可以按住 `Alt` 在小键盘依次输入 `167`，或直接复制粘贴。
- **支持的代码范围由插件决定**：同一个 `&l`，有的插件在菜单标题里生效，有的地方会被忽略。

### MiniMessage（了解即可）

基于 Adventure 库的 MiniMessage 用标签描述样式，支持真彩色、渐变以及悬停和点击事件：

```xml
<yellow>你好 <blue><bold>世界</bold></blue>!</yellow>
<gradient:#f6d365:#fda085>渐变色文字</gradient>
<rainbow>彩虹文字</rainbow>
```

需要注意的是：**平台原生支持不等于插件支持**。Paper 及其衍生端自带 Adventure，基于 Paper 开发的插件多半支持 MiniMessage；基于 Bukkit 开发的插件（如 EssentialsX）默认不支持，除非它自行引入了该库（如 PlaceholderAPI）。

:::note 不要硬套
看到别人用 MiniMessage 效果好，不代表你的插件也认。写之前先翻插件文档，确认它支持的是 `&` 代码、MiniMessage 标签，还是两者都支持。
:::

## 6. 文件编码与乱码

配置中的中文显示为 `???`、`鍑虹幇`、`æ¬¢è¿` 之类，通常都是**编码问题**，而不是插件不支持中文。

| 现象 | 原因 |
| --- | --- |
| 中文变成问号或方块 | 文件被存成了 ANSI / GBK，而服务端按 UTF-8 读 |
| 中文变成一串奇怪符号 | 文件是 UTF-8，但被当成 GBK 读（或反过来） |
| 第一行键名读不出来 | 文件开头带了 BOM，个别解析器会把 BOM 当成键名的一部分 |

处理方法：

1. 用 VS Code、Notepad++ 之类的编辑器打开文件。
2. 在保存时选择 **UTF-8**（VS Code 右下角编码处选 `Save with Encoding`）。
3. 确认不要带 BOM。旧版 Windows 记事本默认保存为“UTF-8 带 BOM”，这是常见问题。
4. 保存后重新加载插件，观察控制台与游戏内文本。

:::warn 先用记事本存一次是危险操作
用 Windows 记事本打开 `.yml` 后直接按 Ctrl+S，容易把正常的 UTF-8 文件改成 ANSI。**建议一开始就使用支持 YAML 与编码显示的编辑器**，并在修改前备份。
:::

## 7. 安全地改配置：一套固定流程

按以下顺序操作，可降低出错概率。

1. **先备份**。复制一份 `config.yml` 为 `config.yml.bak`，改坏了立刻能还原。
2. **尽量在停服或低峰期改**。部分插件会在关闭时把自己的内存状态写回文件，运行中改的内容可能被覆盖。
3. **用带 YAML 支持的编辑器**，保留原有的注释和结构，不要顺手格式化整个文件。
4. **一次只改一处**，改完立即验证。一次改很多行，出问题时就难以定位。
5. **重新加载**。优先用插件自己的指令：

| 方式 | 说明 |
| --- | --- |
| `/<plugin-name> reload` | 多数插件支持，**首选**（如 `/tab reload`、`/papi reload`） |
| 重启服务端 | 最保险，不支持热重载的插件只能这样 |
| `/reload`（原版指令） | **不推荐**，容易让插件状态错乱 |

6. **查看控制台和 `logs/latest.log`**。配置解析失败通常会在加载时打印文件名与行号，按提示定位即可。
7. **不确定就先在测试服试**。改插件配置比装插件安全，但仍然可能影响存档或玩家数据。

:::tip 报错行号怎么用
日志出现 `config.yml: 42` 这类提示时，**不要只盯着第 42 行**。YAML 解析错误常由前一行的缩进或未闭合引号引起，应再向上检查两三行。
:::

## 8. 速查

| 问题 | 先检查 |
| --- | --- |
| 配置没生效 | 键名拼写、层级位置、是否执行了 reload |
| 插件启动报解析错误 | 冒号后空格、Tab 缩进、同层重复键 |
| 中文乱码 | 文件是否为 UTF-8 无 BOM |
| 颜色代码原样显示 | 该位置是否支持 `&`，或需要 MiniMessage 标签 |
| 改了又变回去 | 插件是否在关服时重写了配置 |

## 下一步

配置里常出现的 `%player_name%` 这类变量从哪来？见 [常用前置插件](/tutorials/java/plugin-deps)。如果你还没装插件，先看 [插件入门](/tutorials/java/plugins)；服务端自身的配置则在 [配置服务端](/tutorials/java/config)。

---

> 本篇部分内容参考自 [NitWikit（Cubic Wiki）](https://nitwikit.8aka.org/) 与 [其 GitHub 仓库](https://github.com/Cubic-Project/NitWikit)，已按本站结构重写；如与上游不一致以上游为准。
