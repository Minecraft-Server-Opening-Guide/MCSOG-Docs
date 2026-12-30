---
title: 指令
slug: commands
cat: java
level: 1
minutes: 12
order: 9
mc: [1.21.x, 1.20.4, 1.18.2, 1.16.5]
tags: [java, 指令, 命令, op, ban, whitelist, 控制台]
draft: false
updated: 2026-11-27
---

以下为常用服务端指令。

:::tip 指令生成器
常用指令可在[指令生成器](https://mcsog.ndpreforged.com/tools/commands)生成
:::

## 一、开关与保存

| 指令 | 作用 |
| --- | --- |
| `stop` | **安全关闭**服务器（先保存再退出）。**关闭服务器时务必使用此命令，不要直接关闭窗口** |
| `save-all` | 立即保存全部世界数据 |
| `save-off` / `save-on` | 关闭 / 恢复自动保存（**备份前**先关，避免备份到写入一半的存档） |
| `reload` | 重载数据包与部分配置。**慎用**：可能造成插件状态异常；插件提供独立 `reload` 时，应优先使用插件命令 |
| `restart` | 重启服务端（部分核心支持） |

:::tip 关服的标准姿势
`save-all` → `save-off` → 备份 → `stop`。直接把窗口叉掉可能导致存档损坏或数据回滚。
:::

## 二、玩家管理

| 指令 | 作用 |
| --- | --- |
| `list` | 列出**当前在线**玩家 |
| `kick <玩家> [原因]` | 踢出玩家，**玩家仍可重新进入** |
| `ban <玩家> [原因]` | 封禁玩家，**解除封禁前无法进入** |
| `pardon <玩家>` | 解除玩家封禁（旧版本可能为 `unban`） |
| `ban-ip <IP>` | 按 IP 封禁（**该 IP 下的所有玩家都无法进入**，慎用） |
| `pardon-ip <IP>` | 解封 IP |
| `op <玩家>` | 给予 OP（管理员）权限 |
| `deop <玩家>` | 撤销 OP |

### 白名单

```
whitelist on                  开启白名单
whitelist add <玩家>          添加
whitelist remove <玩家>       移除
whitelist list                查看名单
whitelist reload              从 whitelist.json 重新读取
```

通过指令修改后，名单会写入 `whitelist.json`；若**直接编辑了该文件**，需执行 `whitelist reload` 使其生效。

## 三、插件与排查

| 指令 | 作用 |
| --- | --- |
| `plugins`（简写 `pl`） | 列出插件。**绿色 = 已加载**，**红色 = 加载失败**（去控制台看报错） |
| `version <插件>` | 查看插件版本 |
| `help` | 帮助 |

如果某个插件**连红色都没有**，说明服务端没有将其识别为插件，通常是文件未放入 `plugins/`、后缀不对，或核心类型不匹配。

### 不想让玩家看到插件列表

`plugins`、`version`、`help` 这三条指令的权限默认是放开的，所有人都能执行。想关掉，把下面这些权限节点设为 `false`：

```
bukkit.command.plugins
bukkit.command.version
bukkit.command.help
```

:::warn 关掉指令不等于藏得住
部分作弊客户端能通过 **Tab 补全**的响应反推出已安装的插件。真的在意，需要额外装隐藏类插件（如 PluginHide 一类）来处理。
:::

## 四、游戏内常用的管理指令

| 指令 | 作用 |
| --- | --- |
| `gamemode <模式> [玩家]` | 切换游戏模式 |
| `tp <玩家> <目标>` | 传送 |
| `give <玩家> <物品> [数量]` | 给予物品 |
| `time set day` / `weather clear` | 调时间 / 天气 |
| `difficulty <难度>` | 改难度 |
| `gamerule <规则> <值>` | 改游戏规则 |
| `say <内容>` | 以服务器身份广播 |
| `whitelist` / `op` 等 | 同上（游戏内需 OP） |

## 五、权限与 Tab 补全

- 原版服务器用 **OP 等级**控制权限；装了权限插件（如 LuckPerms）后，改用**权限节点 + 权限组**精细控制，比给 OP 安全得多。
- **Tab 补全**能补出指令与参数，是排查"这条指令到底存不存在"的最快方式；玩家侧也能用它发现服务器装了哪些插件（见上）。

## 下一步

指令熟练之后，就该上工具与插件了：见 [MCDR 服务端管理器](/tutorials/java/mcdr) 与 [插件入门](/tutorials/java/plugins)。

---

> 本篇部分内容参考自 [NitWikit（Cubic Wiki）](https://nitwikit.8aka.org/) 与 [其 GitHub 仓库](https://github.com/Cubic-Project/NitWikit)，已按本站结构重写；如与上游不一致以上游为准。
