---
title: Cookie 使用情况
slug: cookies
updated: 2026-12-10
---

## 什么是 Cookie

Cookie 是一个保存在客户机中的简单的文本文件, 这个文件与特定的 Web 文档关联在一起, 保存了该客户机访问这个Web 文档时的信息, 当客户机再次访问这个 Web 文档时这些信息可供该文档使用。由于“Cookie”具有可以保存在客户机上的神奇特性, 因此它可以帮助我们实现记录用户个人信息的功能, 而这一切都不必使用复杂的CGI等程序。

### 基本 cookies

| 键名 | 用途 |
|---|---|
| `mcsog_consent` | cookies偏好 |
| `mcsog_session` | 会话标识 |
| `mcsog_lang` | 语言偏好 |
| `mcsog_locale` | 语言设置 |
| `mcsog_theme` | 深浅色 |
| `mcsog_nav` | nav状态 |
| `mcsog_nav_groups` | nav分组状态 |
| `mcsog_news_read` | 公告已读记录 |
| `mcsog_search_history` | 搜索框历史 |
| `mcsog_tutorials_first_seen` | 新手引导状态记录 |

### 第三方

| 键名 | 用途 |
|---|---|---|
| `__51uvsct__…`、`__51vcke__…`、`__51vuft__…` | 51LA 访问统计 |
| `__51huid__…` | 51LA 性能分析 |
| `__vtins__…` | 51LA 访客信息 |
| `HMACCOUNT` | 百度统计访客标识 |
| `Hm_lvt_…`、`Hm_lpvt_…` | 百度统计访问时间与访问次数 |

## 默认策略与更改方式

新访客默认同意全部三类。任何时候都可以点页脚的「Cookie 设置」，逐项开关后点「保存 cookie 首选项」；**改动在下次加载页面时生效**，当前已加载的脚本不会因为刚刚保存就立刻卸载或注入。

## 清除cookies

在浏览器设置里找到「隐私与安全」→「Cookie 和其他网站数据」，可以按站点删除本站写入的数据，也可以直接用无痕窗口访问。清掉之后，本站会重新提示你选择 cookie 首选项。

:::warn
清除 `mcsog_session` 会让登录状态失效，需要重新授权一次；清除 `mcsog_consent` 则会让本站再次弹出 cookie 设置。
:::

## 联系我们

对本页列出的条目有疑问，或发现实际写入的键名与这里不一致，请发邮件到 [mcsog@ndpreforged.com](mailto:mcsog@ndpreforged.com)，我们核实后会更新本页。
