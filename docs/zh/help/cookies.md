---
title: Cookie 使用情况
slug: cookies
updated: 2026-12-10
---

## 什么是 Cookie

Cookie 是保存在客户端的小型文本文件，与特定 Web 文档关联，用于在该客户端再次访问时保存和读取信息，因此可记录用户偏好或个人信息，无需借助复杂的 CGI 等程序。

### 基本 cookies

| 键名 | 用途 |
|---|---|
| `mcsog_consent` | Cookie 偏好 |
| `mcsog_session` | 会话标识 |
| `mcsog_lang` | 语言偏好 |
| `mcsog_locale` | 语言设置 |
| `mcsog_theme` | 深浅色主题 |
| `mcsog_nav` | 导航状态 |
| `mcsog_nav_groups` | 导航分组状态 |
| `mcsog_news_read` | 公告已读记录 |
| `mcsog_search_history` | 搜索历史 |
| `mcsog_tutorials_first_seen` | 新手引导状态 |

### 第三方

| 键名 | 用途 |
|---|---|---|
| `__51uvsct__…`、`__51vcke__…`、`__51vuft__…` | 51LA 访问统计 |
| `__51huid__…` | 51LA 性能分析 |
| `__vtins__…` | 51LA 访客信息 |
| `HMACCOUNT` | 百度统计访客标识 |
| `Hm_lvt_…`、`Hm_lpvt_…` | 百度统计访问时间与访问次数 |

## 默认策略与更改方式

新访客默认同意全部三类 Cookie。可随时点击页脚「Cookie 设置」，逐项开关后点击「保存 cookie 首选项」。**更改将在下次加载页面时生效**，当前已加载的脚本不会因保存而立即卸载或注入。

## 清除cookies

在浏览器设置中找到「隐私与安全」→「Cookie 和其他网站数据」，可按站点删除本站写入的数据，也可直接使用无痕窗口访问。清除后，本站会重新提示选择 Cookie 首选项。

:::warn
清除 `mcsog_session` 会使登录状态失效，需重新授权；清除 `mcsog_consent` 会使本站再次弹出 Cookie 设置。
:::

## 联系我们

如对本页条目有疑问，或发现实际写入的键名与所列不符，请发送邮件至 [mcsog@ndpreforged.com](mailto:mcsog@ndpreforged.com)，我们核实后会更新本页。
