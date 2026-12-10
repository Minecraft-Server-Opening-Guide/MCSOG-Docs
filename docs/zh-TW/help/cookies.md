---
title: Cookie 使用情況
slug: cookies
updated: 2026-12-10
---

## 什麼是 Cookie

Cookie 是保存在用戶端的一個簡單文字檔，這個檔案與特定的 Web 文件相關聯，保存了該用戶端存取這個 Web 文件時的資訊，當用戶端再次存取這個 Web 文件時，這些資訊可供該文件使用。由於「Cookie」具有可以保存在用戶端上的特殊特性，因此它可以幫助我們實現記錄使用者個人資訊的功能，而這一切都不必使用複雜的 CGI 等程式。

### 基本 cookies

| 鍵名 | 用途 |
|---|---|
| `mcsog_consent` | cookies 偏好 |
| `mcsog_session` | 工作階段識別 |
| `mcsog_lang` | 語言偏好 |
| `mcsog_locale` | 語言設定 |
| `mcsog_theme` | 深淺色 |
| `mcsog_nav` | nav 狀態 |
| `mcsog_nav_groups` | nav 分組狀態 |
| `mcsog_news_read` | 公告已讀記錄 |
| `mcsog_search_history` | 搜尋框歷史 |
| `mcsog_tutorials_first_seen` | 新手引導狀態記錄 |

### 第三方

| 鍵名 | 用途 |
|---|---|
| `__51uvsct__…`、`__51vcke__…`、`__51vuft__…` | 51LA 流量統計 |
| `__51huid__…` | 51LA 效能分析 |
| `__vtins__…` | 51LA 訪客資訊 |
| `HMACCOUNT` | 百度統計訪客識別 |
| `Hm_lvt_…`、`Hm_lpvt_…` | 百度統計造訪時間與造訪次數 |

## 預設策略與變更方式

新訪客預設同意全部三類。任何時候都可以點頁尾的「Cookie 設定」，逐項開關後點「儲存 cookie 偏好」；**變更在下次載入頁面時生效**，目前已載入的腳本不會因為剛剛儲存就立刻卸載或注入。

## 清除 cookies

在瀏覽器設定裡找到「隱私權與安全性」→「Cookie 及其他網站資料」，可以按網站刪除本站寫入的資料，也可以直接用無痕視窗造訪。清掉之後，本站會重新提示你選擇 cookie 偏好。

:::warn
清除 `mcsog_session` 會讓登入狀態失效，需要重新授權一次；清除 `mcsog_consent` 則會讓本站再次彈出 cookie 設定。
:::

## 聯絡我們

對本頁列出的項目有疑問，或發現實際寫入的鍵名與這裡不一致，請寄信到 [mcsog@ndpreforged.com](mailto:mcsog@ndpreforged.com)，我們核實後會更新本頁。
