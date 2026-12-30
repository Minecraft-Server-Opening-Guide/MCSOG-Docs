---
title: BDS 服务端
slug: bds
cat: bedrock
level: 2
order: 4
minutes: 12
tags: [基岩版, bds, 目录结构, 插件加载器, levilamina, endstone, bdsx]
updated: 2026-10-04
draft: false
---

官方 **BDS** 是基岩版服务端的稳定选择，本身不支持插件。本文介绍 BDS 的目录结构及社区插件加载器的选型。

## 一、目录结构

BDS 解压后即可使用。主要文件和目录如下：

| 文件 / 目录 | 作用 | 能不能动 |
| --- | --- | --- |
| `bedrock_server.exe` | **服务端启动程序**（Linux 下无 `.exe`） | 可以改名，但**不建议**——改名后启动脚本/面板里的启动路径都要同步改，容易出错 |
| `server.properties` | 服务器配置（端口、难度、模式等） | 常改 |
| `allowlist.json` | **白名单**名单（`server.properties` 里开白名单后在此管理） | 可改 |
| `permissions.json` | **管理员（OP）**数据（UUID、名称、权限） | 可改 |
| `valid_known_packs.json` | 已知附加包列表（行为包 / 资源包），服务器据此校验 |  一般不用动 |
| `worlds/` | **世界存档**（每个世界一个子文件夹） | 只整体备份 |
| `bedrock_server.pdb` | 调试用程序数据库文件 | 别动 |
| `bedrock_server_how_to.html` | 官方使用说明 |  可读 |
| `release-notes.txt` | 版本更新日志 |  可读 |

### 世界文件夹里有什么

`worlds/<world-name>/` 下：

| 文件 / 目录 | 内容 |
| --- | --- |
| `db/` | **存档数据**（世界的数据库文件，体积最大） |
| `level.dat` | 世界基本设置与属性（游戏规则、时间、天气等） |
| `level.dat_old` | 旧版存档设定（更新或备份时使用） |
| `level_name.txt` | 世界名称 |

:::warn 备份就备 `worlds/`
请备份整个 `worlds/` 目录。只复制 `db/` 会遗漏世界设置。
:::

## 二、给 BDS 加插件：三个主流加载器

BDS 常用的社区插件加载器有三种：

### LeviLamina（别名 LLL / LLv3）——**最推荐**

- 作者：LiteLDev；项目前身为 **LiteLoaderBDS**
- 定位：轻量、模块化、多功能的 BDS 插件加载器
- **推荐度：非常推荐**，延续了 LiteLoader 的插件生态，可用插件较多
- 支持版本：1.20.61 – 1.21.3（保持更新）

### EndStone —— 有潜力

- 作者：EndStoneMC
- 定位：提供**类似 Bukkit 的友好 API**，可用 **C++ 或 Python** 写插件
- **推荐度：比较推荐**，目前可用插件较少，生态仍在发展
- 支持版本：1.20.71 – 1.21.2（保持更新）

### BDSX —— 老牌稳定

- 定位：支持 **Node.js** 的 BDS 修改版，基于官方 BDS，保留原版全部特性，并支持 Hook 函数与网络数据包
- **推荐度：较为推荐**，国内插件较少，但有一定用户基础，项目自 2019 年起持续维护
- 支持版本：1.12 – 最新（保持更新）

> 除这三个外，官方也提供**脚本加载器**（基于官方脚本 API），能力比第三方加载器弱，但胜在官方支持。

### 怎么选

| 你的情况 | 建议 |
| --- | --- |
| 想要现成插件、生态优先 | **LeviLamina** |
| 会 C++ / Python，想自己写 | **EndStone** |
| 熟悉 Node.js / 需要 Hook 底层 | **BDSX** |
| 只想用官方能力、不加第三方 | 官方脚本加载器 |

:::warn 加载器与游戏版本强绑定
安装加载器或升级游戏前，先核对支持列表。版本不匹配可能导致加载器失效，甚至使服务端无法启动。
:::

## 三、BDS 的两个已知问题

1. **单核瓶颈**：生物运算在单个线程上执行，流畅度主要取决于单核性能；地图越大，负载通常越高。
2. **内存缓慢增长**：不要强行清理内存，否则玩家下载材质包或 Addon 时可能卡在进度条，只能通过重启服务端恢复。

## 下一步

Windows 上从零搭一台 BDS：见 [Windows 搭建 BDS 服务端](/tutorials/bedrock/windows-bds)。

---

> 本篇部分内容参考自 [NitWikit（Cubic Wiki）](https://nitwikit.8aka.org/) 的基岩版板块与 [其 GitHub 仓库](https://github.com/Cubic-Project/NitWikit)，已按本站结构重写；如与上游不一致以上游为准。
