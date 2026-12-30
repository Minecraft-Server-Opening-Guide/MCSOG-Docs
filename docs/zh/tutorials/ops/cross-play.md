---
title: Java 与基岩版跨端联机速查表
slug: cross-play
cat: ops
level: 2
order: 30
minutes: 8
tags: [跨端, 基岩版, Geyser, Floodgate, 联机, 端口]
updated: 2026-10-04
draft: false
---

很多玩家希望用基岩版客户端进入 Java 版服务器。下面用一页速查表汇总所需流程。

## 要点

:::step 原理
Geyser 将基岩版协议转换为 Java 版协议；Floodgate 则让基岩版玩家无需 Java 账号也能完成登录验证。
:::

:::step 装在哪里
既可安装于代理端（Velocity、BungeeCord），也可安装于单台 Paper 服务端；代理端更便于集中管理。
:::

:::step 要放行的端口
Java 版默认使用 TCP 25565，基岩版默认使用 UDP 19132；防火墙与云服务器安全组均须放行。
:::

:::danger
不要在公开服务器上关闭正版验证来处理登录问题，否则任何人都能以任意名称进服；正确做法是配置好 Floodgate。
:::

完整步骤见“手机玩家支持”。
