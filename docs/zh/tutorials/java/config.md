---
title: 配置服务端
slug: config
cat: java
level: 1
minutes: 14
order: 7
mc: [1.21.x, 1.20.4, 1.18.2, 1.16.5]
tags: [java, 配置, server.properties, 正版验证, 视距, gamerule]
draft: false
updated: 2026-11-27
---

服务器第一次启动后，根目录会生成 `server.properties`。**修改后必须重启服务端才能生效。**

## 一、常用

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `server-port` | `25565` | 服务端监听端口，改了要同步改防火墙/安全组 |
| `online-mode` | `true` | **正版验证**。保持 `true` 时非正版客户端无法进入；改 `false` 即离线模式 |
| `max-players` | `20` | 最大同时在线人数 |
| `motd` | — | 服务器列表里显示的那行字（支持颜色代码） |
| `difficulty` | `easy` | `peaceful`/`easy`/`normal`/`hard`（也接受 `0`~`3`） |
| `gamemode` | `survival` | 新玩家默认模式：`survival`/`creative`/`adventure`/`spectator` |
| `force-gamemode` | `false` | 设为 `true` 时，玩家每次进服都被强制改回默认模式 |
| `pvp` | `true` | 是否允许玩家互相攻击 |
| `allow-flight` | `false` | 生存模式是否允许飞行（使用飞行类插件时建议开启） |
| `spawn-protection` | `16` | 出生点保护半径，只有 OP 能在此范围内破坏/放置；`0` 为关闭 |
| `allow-nether` | `true` | 是否允许前往下界（`false` 时禁用下界） |
| `generate-structures` | `true` | 新区块是否生成村庄等结构 |
| `level-seed` | 空 | 世界种子，留空为随机 |
| `enable-command-block` | `false` | 是否启用命令方块，**一般不建议开启**（见下） |
| `white-list` | `false` | 是否启用白名单 |
| `view-distance` | `10` | **视距**，最影响性能的选项之一 |
| `simulation-distance` | `10` | **模拟距离**，决定多大范围内的实体和红石仍在运算 |

### 关于视距与模拟距离

这两个选项对性能影响最大，调整效果往往比更换核心更直接：

- `view-distance` 决定玩家能“看见”多远，调低可显著减少带宽与 CPU 开销，但远处会出现雾化效果。
- `simulation-distance` 决定多远的区块还在**运算**（刷怪、红石、作物生长）。调低它比调低视距省得更多，且不影响观感。

:::tip 服务器卡先排查:
若服务器卡顿，将 `simulation-distance` 从 10 降到 6 往往就能明显缓解。
:::

### 命令方块

`enable-command-block` 默认关闭，且**多数情况下不建议打开**：命令方块在服务端的实现效率较低，而它的功能几乎都能用插件更高效地实现。确实需要原版命令方块玩法时再打开。

## 二、正版验证与离线模式

- `online-mode=true`（默认）：会向 Mojang 校验账号，非正版客户端进不来。
- `online-mode=false`：任何人可进，但**任何人都能冒用任意 ID**，也无法使用正版皮肤与 UUID 绑定。

如果因特殊原因必须使用离线模式，通常还需配置 `SkinsRestorer` 等皮肤插件，以恢复皮肤显示。

:::warn 离线模式
离线模式下账号没有任何保障：封禁后换个 ID 即可绕过，管理员权限也更易被冒用。确有需要时，请安装 AuthMe 等**登录插件**。
:::

## 三、游戏规则（gamerule）

难度、出生点保护等选项在 `server.properties` 中修改；**游戏规则则需通过指令修改**：

```
/gamerule keepInventory true        死亡不掉落
/gamerule doDaylightCycle false     关闭昼夜更替
/gamerule mobGriefing false         苦力怕不破坏方块
/gamerule announceAdvancements false 不公告进度达成
```

在控制台或游戏内（需 OP）执行即可。

## 四、修改配置配置

1. **先停服**再改 `server.properties`（改世界相关配置时尤其要停，避免存档写入冲突）。
2. 改完**先备份原文件**，出问题能立刻还原。
3. 重启后看 `logs/latest.log` 确认没有配置报错。
4. 插件配置位于 `plugins/<plugin-name>/config.yml`，多数支持 `/<plugin-name> reload` 热重载，但**服务端自身的配置不支持**。

## 下一步

配置完成后，即可部署到其他玩家能够访问的环境：见 [部署到可访问环境](/tutorials/java/deploy)。

---

> 本篇部分内容参考自 [NitWikit（Cubic Wiki）](https://nitwikit.8aka.org/) 与 [其 GitHub 仓库](https://github.com/Cubic-Project/NitWikit)，已按本站结构重写；如与上游不一致以上游为准。
