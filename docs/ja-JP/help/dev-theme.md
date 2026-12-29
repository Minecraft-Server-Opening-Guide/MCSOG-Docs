---
title: MCSOGテーマ開発
slug: dev-theme
updated: 2026-12-18
---

# テーマ設計
---

## 1. ディレクトリ構成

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

定義した部分 [token.css] のみを置き換える増分置換に対応しています。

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

## 3. スタイルファイルと読み込み順

`css/` に配置し、以下の順序で読み込みます。この順序は変更できません。後続のファイルは先行ファイルに依存します。

| 順序 | ファイル | 役割 |
|---|---|---|
| 1 | `fonts.css` | `@font-face` 宣言。HTML の `<style>` にインライン化されます |
| 2 | `tokens.css` | デザイントークン（CSS 変数）。**色の変更はここだけ** |
| 3 | `base.css` | 要素のデフォルトスタイル、リセット |
| 4 | `layout.css` | ページ骨格、グリッド、サイドバー |
| 5 | `components.css` | コンポーネント：カード、ボタン、ナビ、モーダル、リスト… |
| 6 | `tools.css` | ツールページ |
| 7 | `motion.css` | トランジションとアニメーション |
| 8 | `responsive.css` | ブレークポイントとモバイル |
| 9 | `container.css` | コンテナ幅 |
| 10 | `doc-rich.css` | ドキュメントリッチテキスト（テーブル、コードブロック、ステップブロック…） |
| 11 | `doc-callout.css` | ドキュメントのコールアウト |
| 12 | `ui-enhance.css` | UI 強化モーション、フロステッドサーフェス、LiquidGlass の軽い通知（同名のテーマファイルが後から読み込まれ、ブロック全体の上書きが可能） |

オンデマンドで読み込まれるファイルがもう1つあります：

| ファイル | 読み込みタイミング |
|---|---|
| `tools-commands.css` | `/tools/commands` ページでのみ読み込み |

---

## 4. デザイントークン

`tokens.css` で全 CSS 変数を定義します。合計 211 個です。変数名はすべて `--mcsog-` を接頭辞とします。

主なグループ：

| グループ | 例 | 説明 |
|---|---|---|
| ブランドカラー | `--mcsog-brand-lime` `--mcsog-brand-link` `--mcsog-brand-ink` | アクセントカラー、リンク色、濃色テキスト |
| ステータスカラー | `--mcsog-state-ok` `--mcsog-state-warn` `--mcsog-state-danger` `--mcsog-state-info` | 成功 / 警告 / 危険 / 情報 |
| 背景 | `--mcsog-bg-page` `--mcsog-bg-card` `--mcsog-bg-sunk` `--mcsog-bg-code` | ページ、カード、くぼみ領域、コード |
| ガラス | `--mcsog-glass-nav` `--mcsog-glass-main` + `--mcsog-blur-md` | ナビバーなどの半透明サーフェス |
| テキスト | `--mcsog-text-1` … `--mcsog-text-4` | 主から副までの4段階の文字 |
| ライン | `--mcsog-line-1` `--mcsog-line-2` `--mcsog-line-3` | 枠線と区切り |
| 淡色 | `--mcsog-tint-lime` `--mcsog-tint-ok` … | コールアウトや選択状態の背景 |
| 角丸 | `--mcsog-r-4` `--mcsog-r-8` `--mcsog-r-12` `--mcsog-r-full` | |
| 間隔 | `--mcsog-sp-4` … `--mcsog-sp-24` | 4px 基準 |
| フォントサイズ | `--mcsog-fs-12` … `--mcsog-fs-24` | |
| モーション | `--mcsog-dur-fast` `--mcsog-ease-out` | 時間とイージング |

**ダークモード**：`tokens.css` では `:root`（ライト）と `[data-theme="dark"]`（ダーク）の2セットの値を同時に定義します。
新しいテーマは両方を提供する必要があります。そうしないとダークモードで読めない配色になります。

最小構成のテーマ例：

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

## 5. フォント

フォントファイルは `fonts/` に置き、`fonts.css` から**相対パス**で参照します：

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

`url('../fonts/...')` という書き方は規約です。サーバーは `fonts.css` を HTML にインライン化し、
`../fonts/` をそのテーマの実際のアドレスに書き換えます。絶対パスで書くと、他のテーマが独自のフォントを使えなくなります。

フォントファイル名には内容ハッシュを含めることを推奨します（例 `MySans-Regular.a1b2c3d4.woff2`）。長期キャッシュしやすくなります。

---

## 6. アイコン

アイコンライブラリは SVG スプライトで、`icons/hmos.svg` に配置し、各アイコンに `<symbol id="名前">` を1つずつ用意します。

現在のデフォルトテーマは 39 個のアイコンを提供しています。よく使う ID：

```
home  search  clock  random  book-open  server  box  download  package
map   wrench  settings  shield  cpu  terminal  layers  globe
chevron-right  chevron-down  arrow-left  menu  user  log-out
copy  check  x  plus  minus  grid  list  play
info  alert-circle  warn-triangle  sparkle  sun  moon  auto  contrast
```

ページからは `icon('名前')` で参照し、次のように出力されます：

```html
<svg class="mcsog-icon"><use href="/assets/theme/<主题ID>/icons/hmos.svg#名字"></use></svg>
```

**新しいテーマは 39 個すべてを提供する必要はありません**。ただし使うアイコンは存在しなければならず、存在しないとその箇所は空白になります。
`icons/hmos.svg` を提供しない場合は、サイト共有の `/assets/icons/hmos.svg` にフォールバックします。

---

## 7. その他のリソース

テーマディレクトリには任意のファイル（画像、テクスチャなど）を置き、相対パスで参照できます：

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

アクセスは `/assets/theme/<テーマID>/...` 経由のみに限られ、パスがテーマディレクトリの外へ出ることはできません。

---

## 8. 読み込みと切り替えの仕組み

次の点を理解しておくと、デバッグ時間を大幅に節約できます：

1. **選択内容は cookie `mcsog_theme` に保存**されます。値はテーマ ID、有効期間は1年です。
2. **未知または削除済みのテーマ ID は自動的に `Default` へフォールバック**し、白画面にはなりません。
3. **ファイルのアドレスは `/assets/theme/<ID>/css/...`** で、nginx が直接静的配信し、PHP を通しません。
   キャッシュ戦略は `immutable` + ETag です。テーマファイルを変更した場合は、ファイル名を変えるかキャッシュの期限切れを待ちます。
4. **ページ HTML にはサーバーキャッシュがあり、キャッシュキーにテーマ ID が含まれる**ため、別のテーマ同士は干渉しません。
   テーマ変更後に反映されない場合は、キャッシュを1回クリアします：`rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` はインライン化**され、アイコンスプライトのアドレスは `window.__MCSOG_BOOT__.theme.iconSprite` で配布されます。

---

## 9. ローカルテーマを作る

テーマパッケージは1つのフォルダです。最低限必要なのは `theme.json` と `css/tokens.css` の2ファイルだけです。作成後はブラウザから直接インポートしてプレビューでき、サーバーに触る必要はありません。

### 9.1 最小構成のテーマ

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

`css/tokens.css` には変更したい変数だけを書き、書かないものはデフォルトテーマを引き継ぎます：

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**重要なルール**：`id` はフォルダ名と完全に一致しなければなりません。一致しない場合、テーマは一覧に表示されません。

### 9.2 上書きできるファイル

テーマが同名ファイルを提供すると、デフォルトテーマの対応するファイルの上に重ねて読み込まれます：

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

ボタンを変えたい場合は `css/components.css` を新規作成して自分のルールを書くだけで、残りの900件をコピーする必要はありません。**色だけを変えるなら `tokens.css` だけを置けばよく**、他は削除して構いません（リクエストされません）。

### 9.3 インポートしてプレビューする

**ステップ1：パッケージを用意する**

テーマフォルダを zip にまとめるか、フォルダのままにします。どちらでもインポートできます。

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

圧縮ファイルに同名フォルダが1階層含まれていても問題ありません。インポート時に自動で取り除かれます。

**ステップ2：開発者オプションを開く**

フッターのバージョン番号（`:3989115b31` のような形式）を**10回連続でクリック**すると「開発者モードを有効にしました」と通知されます。このとき **設定** ページに「開発者オプション」タブが追加されます。

**ステップ3：インポートする**

**設定 → 開発者オプション** に移動し、「ローカルテーマパッケージ / プラグインをインポート」で：

- **「フォルダを選択」** をクリック → `MyTheme/` ディレクトリ全体を選択
- または **「ファイルまたは zip を選択」** をクリック → `MyTheme.zip` を選択

テーマとプラグインは区別されず、インポート時にマニフェストを読んで自動判定されます：`theme.json` があればテーマパッケージ、`meta.json` があればプラグインです。

**ステップ4：有効化する**

インポートに成功すると、次のような行が表示されます：

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**ステップ5：選択する**

**設定 → 外観 → テーマ設定** に移動すると、オレンジ色の「ローカル」マークが付いたカードが追加されています。クリックするとプレビューできます。

### 9.4 ローカルテーマを管理する

**設定 → 開発者オプション** では、各行に3つのボタンがあります：

| ボタン | 動作 |
|---|---|
| **有効 / 無効** | 有効にすると外観設定に表示される。無効にすると、使用中であれば同時にアンロードされる |
| **更新** | フォルダを再選択し、現在の内容でインポート済みのバージョンを上書きする |
| **削除** | ブラウザから完全に削除し、使用も停止する |

> フォルダインポートモードでは、テーマファイルを変更した後に「更新」で再インポートすれば新しい効果を確認できます。削除してから再度追加する必要はありません。

### 9.5 ローカルテーマの制限

| 項目 | 説明 |
|---|---|
| 保存場所 | 現在のブラウザにのみ保存される。ブラウザを変更するかサイトデータを消去すると消える |
| 反映範囲 | 自分にのみ影響し、他の訪問者には見えない |
| 単一ファイル上限 | 4 MB。テーマ素材が多い場合は画像を圧縮することを推奨 |
| `order` | ローカルプレビューでは影響しない。デプロイ後の外観一覧での並び順にのみ影響する |

### 9.6 管理者に引き渡す

ローカルプレビューに満足したら、テーマフォルダをサイト管理者に渡します。管理者がリポジトリに入れてデプロイすると、以降はすべての訪問者が外観設定で選択できるようになります。

管理者に渡すときは、次の2つで十分です：

1. テーマフォルダ（または zip）
2. このテーマがどんなものかを説明する一文

ローカルでインポートしたバージョンは自分のブラウザにしか存在しないため、管理者がサイトディレクトリにもう一度配置する必要があります。この手順は管理者が行います。


### 9.7 メッセージコンポーネント

メッセージ（トップバーの封筒アイコン、ドロップダウンメッセージボックス、メッセージページ、設定ページのプラグイン通知領域、メッセージ送信ツール）のスタイルも同様にテーマで上書きできます：`theme/Default/css/components.css` が先に読み込まれ、テーマ独自の `css/components.css` が後に読み込まれます。コンポーネントは固定色や `!important` でテーマトークンを押さえ込んでいないため、色の変更は `tokens.css` を優先的に編集してください。形状やサイズを変えたい場合は、テーマの `components.css` に同名セレクタを書けばよく、優先度を上げる必要はありません。

| 位置 | 上書き可能なクラス名 |
|---|---|
| トップバー入口 | `.mcsog-topbar__messages`、`.mcsog-topbar__messages-icon`、`.mcsog-topbar__messages-badge` |
| ドロップダウンメッセージボックス | `.mcsog-msgbox`、`.mcsog-msgbox__list`、`.mcsog-msgbox__item`、`.mcsog-msgbox__main`、`.mcsog-msgbox__row`、`.mcsog-msgbox__item-title`、`.mcsog-msgbox__item-time`、`.mcsog-msgbox__item-body`、`.mcsog-msgbox__empty`、`.mcsog-msgbox__foot`、`.mcsog-msgbox__all`、`.mcsog-msgbox__clear` |
| メッセージ状態 | `.mcsog-is-unread`（未読項目）、`.mcsog-is-active`（現在選択中の項目、封筒のハイライト）、`.mcsog-msgbox__dot` |
| メッセージページ | `.mcsog-messages`、`.mcsog-messages__layout`、`.mcsog-messages__list-pane`、`.mcsog-messages__list`、`.mcsog-messages__item`、`.mcsog-messages__content-pane`、`.mcsog-messages__detail-title`、`.mcsog-messages__detail-meta`、`.mcsog-messages__detail-body`、`.mcsog-messages__state` |
| 設定ページのプラグイン通知 | `.mcsog-settings__plugin-notify`、`.mcsog-settings__plugin-empty` |
| メッセージ送信ツール | `.mcsog-tool-messages` およびその `__form` / `__input` / `__textarea` / `__result` |

共通トークン（`--mcsog-bg-card`、`--mcsog-text-1`…、`--mcsog-line-1`、`--mcsog-brand-lime`、`--mcsog-tint-lime`、`--mcsog-state-danger`、フォントサイズと角丸など）に加えて、ドロップダウンボックスには独自のローカル変数もあります：

| 変数 | デフォルト | 役割 |
|---|---|---|
| `--mcsog-msgbox-item-h` | `68px` | 1件のメッセージの高さ。リストの高さは3件分に固定（`calc(変数 × 3)`） |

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

展開 / 折りたたみには `.mcsog-is-open`、クリアには `.mcsog-is-clearing`、すべて表示の退出には `.mcsog-is-leaving` を使って状態を切り替え、遷移は `--mcsog-dur-base`、`--mcsog-dur-fast`、`--mcsog-ease-out` で制御されます。テーマがこれらのモーショントークンを変更すると、ドロップダウンボックス、クリア、すべて表示のアニメーションも一緒に変わります。アニメーションを無効にしたい場合は、これら3つの状態ルールを上書きするか、`transition: none` を直接設定してください。

## 10. テーマパッケージによるモーションの登録 / 上書き（motion.json）

サイトの UI 強化モーション（ドロップダウンメニュー、モーダル、メッセージボックス、セレクタ、チェックボックス、スイッチ、タブ、軽い通知、ボタン、ボトムナビ）は**テーマパッケージで書き換えられます**。最も簡単な方法は、テーマのルートにオプションの `motion.json` を置き、「パーツ → フィールド」の形式でモーションパラメータを宣言することです。サイトはそれを `:root` 上の一連の CSS 変数に変換し、強化スタイルシート（`Default/css/ui-enhance.css`、すべてのテーマで読み込まれる）が `var(--mcsog-ue-…, 組み込みデフォルト値)` で読み取ります。**書かなかったフィールドはデフォルトテーマのモーションを維持する**ため、変更したい部分だけを宣言すれば十分です。

### 10.1 ファイルの場所

```
theme/<主题ID>/motion.json        ← 与 theme.json 同级、可选
```

ローカルでインポートしたテーマ（開発者オプション → ローカルテーマパッケージ）も同様に対応します：パッケージに `motion.json` が含まれていれば、ブラウザでのプレビューでも即座に適用され、デプロイは不要です。

### 10.2 形式

```json
{
  "version": 1,
  "parts": {
    "下拉部分名": { "字段": "值" }
  }
}
```

`version` は記録用のみで省略可能です。`parts` も省略可能で、その場合はパーツ名をトップレベルに直接書きます。未知のパーツやフィールドは無視され、値が不正（型が違う）なフィールドも無視されてデフォルトを引き継ぎます。ページの他の部分には影響しません。

### 10.3 上書き可能なパーツとフィールド

| パーツ（`parts` キー） | 適用箇所 | 利用可能なフィールド（デフォルト値） |
|---|---|---|
| `dropdown` | ドロップダウンメニュー：言語切り替え、ユーザーメニュー、プラグインメニュー、トップバー「その他」メニュー、およびメニュー項目のスタッガー表示 | `duration` `0.44s` 展開時間（トップバーその他は `0.34s`、プラグインメニューは `0.36s`）· `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `offset` `-8px` 収納時の移動量（ユーザーメニューは `-10px`）· `scale` `0.82` 収納時のスケール · `itemDuration` `0.2s` メニュー項目の表示時間 · `stagger` `22ms` 隣接メニュー項目の遅延 · `enter` `mcsog-ue-menu-in` · `leave` `mcsog-ue-menu-out` · `leaveDuration` `0.2s`（ユーザーメニュー `0.22s`、その他メニュー `0.16s`） |
| `msgbox` | トップバーのメッセージボックス（封筒）の展開 / 収納、メッセージ項目のスタッガー | `duration` `0.44s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.22s`（退出時の収納 `0.16s`）· `offset` `-10px` · `scale` `0.86` · `itemDuration` `0.2s` · `stagger` `22ms` |
| `dialog` | モーダル（ダイアログ）の表示 / 非表示 | `duration` `0.44s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.24s` · `enter` `mcsog-ue-dialog-in` · `leave` `mcsog-ue-dialog-out` |
| `toast` | フォールバック用のサイト手書きトースト（UI 強化オフ / vendor 読み込み失敗時）の表示 / 非表示。UI 強化有効時のトーストは公式 `GlassToaster` で、その到達 / 退出 / 展開はコンポーネント自身の spring / transition で駆動され、これらの CSS 変数は使用しません | `duration` `0.56s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.2s` · `enter` `mcsog-ue-toast-in` · `leave` `mcsog-ue-toast-out` |
| `select` | ネイティブ `<select>` のカスタマイズ可能なセレクタ ドロップダウン（Chrome など `appearance: base-select` 対応ブラウザ） | `duration` `0.4s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.2s` · `offset` `-8px` · `scale` `0.92` |
| `checkbox` | チェックボックスの押下時の収縮、チェック時のバウンス | `duration` `0.34s`（チェック時のバウンス）· `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `pressDuration` `0.22s` · `pressEasing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressScale` `0.86` · `pop` `mcsog-ue-check-pop` |
| `switch` | 設定ページのスイッチスライダーの CSS 遷移（Liquid Glass オフ時のネイティブスイッチ）。Liquid Glass 有効時は公式 `GlassSwitch` に切り替わり、その弾性はキャンバスコンポーネントの spring で駆動されます | `duration` `0.42s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `tabs` | セグメントタブのハイライトインジケーターバー | `duration` `0.5s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `button` | ボタン / アイコンボタンのホバーと押下フィードバック | `duration` `0.32s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressDuration` `0.1s` · `hoverLift` `1px` · `hoverScale` `1.02`（アイコンボタンは `1.04`）· `pressScale` `0.95`（アイコンボタンは `0.9`） |
| `bottomNav` | ボトムナビ：オリジナル版の狭い画面での出入りアニメーション（UI 強化オフ時）；UI 強化有効かつ Liquid Glass オフ（フロステッドボトムバー）時のスライダー `.bar-glide`、メタボール `.bar-goo`、バー高さの遷移。WebGL Liquid Glass のレンズ / メタボールはコンポーネント内部のレンダリングエンジンで駆動され、CSS 変数は使用しません | `duration`（スライダー / オリジナル版の出入り）· `easing` · `gooDuration`（メタボールの分離 / 結合、デフォルト `0.5s` / `0.4s`）· `heightDuration`（バー高さ `0.16s`） |

| `glass` | Liquid Glass コンポーネント（公式 `GlassToaster` / `GlassTabBar` およびテーマで調整可能な光学パラメータ）：toast の `tint` / `blur` / `darkBorderAlpha`、その他は屈折 / 分散 / フロスト混合比 | `tint` `0.6`（0–1 の色被せ）· `blur` `10.25`（px、フロストぼかし）· `refraction` `1` · `dispersion` `0.12`（toast のデフォルトはコンポーネントにより `0`、ここでは統一変数）· `bendDepth` `0.7` · `bendCurve` `12` · `saturation` `1.5` · `frostMix` `0.89` · `frostEdge` `1.15` · `darkBorderAlpha` `0.22`（ダークガラスの内縁線の不透明度。サイトは上流の `.79` を `.22` に下げ、暗色の重なりで明るい白い細線が露出するのを防ぎます） |

**値の型**（不正な値は無視されます）：

| 型 | 記法 | 例 |
|---|---|---|
| 期間（`*Duration`、`duration`、`stagger`） | 数値 + `ms` または `s` | `"460ms"`、`"0.44s"` |
| イージング（`easing`、`*Easing`） | `ease` / `ease-in` / `ease-out` / `ease-in-out` / `linear` / `cubic-bezier(x1, y1, x2, y2)` | `"cubic-bezier(.34,1.56,.64,1)"` |
| 長さ（`offset`、`hoverLift`） | 数値 + `px` / `rem` / `em` / `%`、負数可 | `"-14px"`、`"8px"` |
| スケール（`scale`、`pressScale`、`hoverScale`） | 数値（または数値文字列）、絶対値 ≤ 20 | `0.9`、`1.04` |
| キーフレーム名（`enter`、`leave`、`pop`） | 英字 / アンダースコアで始まり、`A-Z a-z 0-9 _ -` のみ使用可能 | `"my-drop-in"` |

### 10.4 例：あるテーマのドロップダウンアニメーションを差し替える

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

効果：このテーマに切り替える（cookie `mcsog_theme=MyTheme`）と、言語 / ユーザー / プラグイン / トップバーその他のメニューが 560ms のオーバーシュートイージングで、-16px / 0.92 スケールから弾むように展開します（従来は 0.44s、-8px、0.82）。メニュー項目は 36ms 間隔で現れ、チェックボックスは押下で 0.78 に縮み、チェック時のバウンスは 420ms。トーストは登場が 0.72s、退出が 260ms です。`Default` に戻すと即座にデフォルトのモーションに復帰し、互いに影響しません。

### 10.5 カスタムキーフレーム（enter / leave / pop）

`enter`、`leave`、`pop` は**キーフレーム名**のみを受け付け、`@keyframes` はテーマ自身が任意のスタイルシートで定義します（推奨は `css/motion.css`。テーマの他のスタイルと同様に後から読み込まれます）。例えば、ドロップダウンメニューにテーマ独自の「左からスライドイン + バウンス」を使う場合：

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

`enter` / `leave` は現在、トップバー「その他」メニューとプラグインメニューの `animation` に作用します。言語切り替え、ユーザーメニュー、メッセージボックスは `transition` で駆動されるため（独立したキーフレーム名はありません）、`duration` / `easing` / `offset` / `scale` で調整します。キーフレームが定義されていない場合、該当要素の登場アニメーションは再生されません（内容は正常に表示されます）。`prefers-reduced-motion` でアニメーションを無効にする設定は、常にこれらの値より優先されます。

### 10.6 等価な CSS 変数（上級）

`motion.json` の各フィールドは1つの CSS カスタムプロパティに対応します。命名規則は `--mcsog-ue-<パーツ>-<フィールド>` で、**パーツ名とフィールド名はキャメルケースからハイフン区切りに変換**されます（`itemDuration` → `item-duration`、`bottomNav` → `bottom-nav`）：

```
--mcsog-ue-dropdown-duration: 560ms;
--mcsog-ue-dropdown-easing: cubic-bezier(0.22, 1.4, 0.36, 1);
--mcsog-ue-dropdown-item-duration: 260ms;
--mcsog-ue-msgbox-offset: -14px;
--mcsog-ue-checkbox-press-scale: 0.78;
--mcsog-ue-bottom-nav-goo-duration: 0.6s;
```

`bottomNav` 以外の変数は、テーマの `css/tokens.css`（`:root { … }`）に直接書くこともできます。`bottomNav` の上書きルールは、テーマが `motion.json` を持つ場合にのみ有効になります（サイトが `<html>` に `data-mcsog-motion="1"` を付与します）。これにより、テーマが `motion.css` に書いたボトムバーのアニメーションを誤って上書きするのを防ぎます。テーマが `motion.json` を宣言すると、サイトは HTML に次を出力します：

```html
<html … data-mcsog-motion="1">
<style data-mcsog-motion="1">:root{--mcsog-ue-dropdown-duration:560ms;…}</style>
```

`motion.json` を更新すると、`?v=` 付きのページ HTML のキャッシュキーはファイルのフィンガープリント（更新時刻 + サイズ）に応じて変化するため、shell キャッシュを手動でクリアする必要はありません。テーマ独自の CSS ファイルは依然として immutable の長期キャッシュなので、`@keyframes` を含むファイルを変更した場合は `var/cache/shell-*.html*` を1回クリアするか、キャッシュの期限切れを待ってください（ローカルテーマのプレビューはキャッシュなしで、保存後に再インポートすれば反映されます）。

### 10.7 テーマパッケージによる Liquid Glass コンポーネント、ドロップダウンサーフェス、設定コントロールの上書き

**デフォルトの動作（UI 強化オン）**

| コンポーネント | Liquid Glass 有効（`html[data-mcsog-ui-glass="1"]`） | Liquid Glass 無効 |
|---|---|---|
| トップバーのドロップダウンメニュー（言語 / テーマ / ユーザー / その他 / プラグイン） | **実色のテーマカード背景** `var(--mcsog-bg-card)`。不透明で `backdrop-filter` なし。UI 強化の展開 / 収納 / スタッガーモーションはすべて維持 | 左と同じ（Liquid Glass 有効時と一致） |
| メッセージボックス | **実色のテーマカード背景** `var(--mcsog-bg-card)`。不透明で `backdrop-filter` なし。UI 強化の展開 / 収納 / スタッガーモーションはすべて維持 | UI 強化のフロステッド背景（`--mcsog-ue-frost-bg` + `blur(18px) saturate(1.5)`） |
| 軽い通知（toast） | 公式 LiquidGlass-Vue `GlassToaster`（`https://www.shenduzhiyou.com/components/toast`）：各 `GlassLayer` は WebGL の屈折 / 分散を使用。先頭のステータスアイコンはサイトの `icon.js` の `mcsog-icon` スプライトに変更（成功 `check`、失敗 `x`、警告 `alert-circle`、情報 `info`；ロード状態はサイトの `.mcsog-toast__spinner`）、色はステータストークンを使用 | 同じ公式 `GlassToaster` のフロストフォールバック（`blur(10.25px) saturate(1.5)`、WebGL を構築しない） |
| クラウド同期「バックアップ周期」（`.mcsog-cloud-cycles`） | 公式の横型 `GlassTabs` に変更（`SegmentedControl` + `GlassTravelLens`、同一 vendor / 同一 `GlassEngine`）；選択項目のハイライト = `--mcsog-brand-lime`、文字は `--mcsog-on-lime`（フォールバック `#1B1B1B`） | サイト元のボタングループを維持（DOM は変更しない） |
| 設定ページのスイッチ `.mcsog-settings__switch`（外観 / プラグイン / AI / 開発者 / 履歴 / 通知 / クラウド同期 / プラグイン設定モーダル） | 公式 `GlassSwitch` に変更（`@ui-sdk/vue/switch` + 共有コントロールレンダラー）。強調色は `--mcsog-ue-switch-accent` で決まります。元のボタンは DOM に残り（`.mcsog-ue-control-original`、非表示）、サイトの状態と click 入口を担い、属性の変化は Glass コントロールへ自動同期されます | サイトのネイティブスイッチを維持（CSS 遷移は `motion.json` の `switch.*` を使用） |
| Spark ツールのスイッチ `.mcsog-spark-switch`（`label > input[type=checkbox] + .mcsog-spark-switch-slider`） | 同様に公式 `GlassSwitch` に変更：ネイティブのトラック `.mcsog-spark-switch-slider` を非表示にし（`.mcsog-ue-control-original`）、React 制御の `input` を状態とイベントの入口として残します。ガラススイッチをクリックすると `input.click()` を実行し、`input.checked` の変化は自動的にガラスコントロールへ同期されます | サイトのネイティブスイッチを維持（CSS 遷移は `motion.json` の `switch.*` を使用） |
| すべてのネイティブ単一スライダー `input[type="range"]`（ボトムバー透明度 `#mcsog-ue-opacity-range`、コマンドジェネレーター `.mcsog-tool-input` の slider フィールドなど）およびすべての2点式 `.mcsog-preview__dual`（プラグイン設定 `data-cfg-thumb=low/high`、投影プレビューツール litematic の `[data-mcsog-preview-min]` / `[data-mcsog-preview-max]`、2つの range を含む任意の同種コンテナ） | 公式 `GlassSlider` に変更（`@ui-sdk/vue/slider` + レンズキャンバス、デフォルト光学パラメータ `restFrost 1` / `lensScale 1` / `refraction 37` / `dispersion 0.12` / `rimIntensity 0.55`；サイトのコントロールは統一して `size:"sm"`（元の md より1段小さい：トラック 12→8px、トラック領域 33.5→25px、つまみ 49.5→33px））、強調色は `--mcsog-ue-slider-accent` で決まります。2点式は上下2本の GlassSlider としてレンダリング（下限 / 上限、プラグイン設定は元の `aria-label` を読み取り、litematic は 下限 / 上限 + 読取値）。**方向：下限（low / min）側の塗りつぶし区間はスライダー位置から右端へ広がり（右から左、上限方向へ；GlassSlider のローカル拡張 `fillFrom:"end"`）、上限（high / max）は左端からスライダー位置まで塗りつぶし（`fillFrom:"start"`）；ドラッグ状態 / フォーカス状態 / WebGL なしの CSS フォールバックも同様にミラーリング。2つのソースの数値と操作セマンティクスは不変。** ドラッグで隠しネイティブ input に書き戻し `input` を発火（離して約 140ms 後に `change` を補完）；サイトスクリプトがプログラム的に `min/max/step/value/disabled` を変更（読み込み / litematic クリア、コマンドプリセットなど）すると 130ms ポーリングで Glass スライダーへ同期；litematic は「反対側を越えてドラッグすると反対側も押し出される」ネイティブ挙動を維持し、プラグイン設定は反対側でクランプ | サイトコントロールを維持：ネイティブ range（ボトムバー透明度は前ラウンドのテーマ色カスタム range：`appearance:none`、6px トラック + テーマグリーン塗り / 円形つまみ）、2点式は元の `.mcsog-preview__dual` を維持 |

**テーマで上書き可能な変数とセレクター**（`theme/<ID>/css/ui-enhance.css` に書き込み。デフォルトテーマの同名ファイルより後に読み込まれます。`css/tokens.css` に同名変数を書くことも可能）：

| 変数 / セレクター | デフォルト | 役割 |
|---|---|---|
| `--mcsog-ue-switch-accent` | ライト / ダーク共通 `var(--mcsog-brand-lime, #C8EB21)`（サイトのテーマカラー lime） | `GlassSwitch` キャンバスのオン時トラック強調色、フォーカスリング、WebGL なし時の CSS フォールバック色。テーマパッケージで本変数を上書き可能（例 `#e83e8c`）。`--mcsog-brand-lime` を変更するとコントロールも追従します |
| `--mcsog-ue-slider-accent` | ライト / ダーク共通 `var(--mcsog-brand-lime, #C8EB21)`（サイトのテーマカラー lime） | `GlassSlider`（透明度 + 2点式 + 汎用 range）の塗りつぶし区間、フォーカスリング、WebGL なし時のフォールバック色。テーマパッケージで本変数を上書き可能。`--mcsog-brand-lime` を変更するとコントロールも追従します |
| `--mcsog-ue-dropdown-solid-bg` | `var(--mcsog-bg-card)` | トップバーのドロップダウンメニュー（および Liquid Glass 有効時のメッセージボックス）の実色背景。テーマ独自の不透明カード色に変更可能 |
| `--mcsog-ue-glass-tint` `--mcsog-ue-glass-blur` `--mcsog-ue-glass-refraction` `--mcsog-ue-glass-dispersion` `--mcsog-ue-glass-bend-depth` `--mcsog-ue-glass-bend-curve` `--mcsog-ue-glass-saturation` `--mcsog-ue-glass-frost-mix` `--mcsog-ue-glass-frost-edge` `--mcsog-ue-glass-dark-border-alpha` | `motion.json` の `glass.*` に対応（デフォルト 0.6 / 10.25 / 1 / 0 / 0.7 / 12 / 1.5 / 0.89 / 1.15 / 0.22） | 公式 `GlassLayer` / `GlassToaster` の光学パラメータ（toast の tint / blur / ダーク内縁線はリアルタイムに読み取り；メニューのガラスレイヤーは撤去済み） |
| `--mcsog-ue-frost-bg` `--mcsog-ue-frost-blur` `--mcsog-ue-frost-ring` | カード背景 64%（ダーク 70%）/ 18px / 白 50%（ダーク 14%） | Liquid Glass 無効時のメッセージボックス（および `select` ドロップダウン）の表面 |
| `.mcsog-ue-switch-host` / `.mcsog-ue-slider-host` / `.mcsog-ue-range-host` / `.mcsog-ue-dual-host` / `.mcsog-ue-dual-row` | — | 公式コントロールを包むラッパー要素（`.mcsog-ue-range-host` はその他の任意の `input[type=range]` に使用、デフォルト `flex:1 1 160px; width:100%`）。テーマはここでサイズ、間隔、配置を変更可能（公式コントロール内部は vendor のキャンバス + Tailwind スタイルで決まります） |
| `.mcsog-ue-toast__icon`（および `--success/--error/--warning/--info/--loading`） | サイトのステータストークン `--mcsog-state-ok/warn/danger/info`（警告は `--mcsog-text-1` と混ぜてライトでの可読性を向上） | toast 先頭アイコン（サイトスプライト）のサイズ / 色。`loading` 内は `.mcsog-toast__spinner` |
| `.mcsog-ue-cloud-tabs` / `.mcsog-ue-cloud-tabs__highlight` | 外殻 `--mcsog-bg-sunk` + `--mcsog-line-2` の内側ストローク；ハイライト `--mcsog-brand-lime` | クラウド同期バックアップ周期の公式 `GlassTabs` 外観。選択文字 `--mcsog-on-lime`（フォールバック `#1B1B1B`） |
| `motion.json` `glass.*` | 見出し §10.3 | `:root` に書き込まれる `--mcsog-ue-glass-*`（`tint` `blur` `refraction` `dispersion` `bendDepth` `bendCurve` `saturation` `frostMix` `frostEdge` `darkBorderAlpha`）、`Theme::motionStyle()` が出力 |

例：スイッチ / スライダーの強調色をマゼンタに、ドロップダウンの実色カードを濃い青灰に変更し、ダーク toast のエッジ線を抑える：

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

説明：
- テーマを `Default` に戻すと、上記の変数とラッパーはすべてデフォルトに戻ります。公式コンポーネント内部の色（例：スライダーの白いレンズ、`GlassSwitch` のガラストラック）は vendor 内蔵のライト / ダークトークンに由来し、`color` は上記の強調色変数で注入されます。**テーマ色だけを置き換え、元の光学パラメータは変更しません**。
- 設定ページのスイッチ / スライダーは、`html[data-mcsog-ui-enhance="1"][data-mcsog-ui-glass="1"]` が同時に成立する場合のみ置き換えられます。Liquid Glass をオフにするとすべての `GlassSwitch` / `GlassSlider` が破棄され、サイトのネイティブコントロールに戻ります。UI 強化をオフにすると `glass-controls.js` すら読み込まれず、サイトへの変更は 0 です。
- 旧 `motion.json` の `toast.*` / `switch.*` は、UI 強化オフ時の手書きフォールバック / ネイティブスイッチの遷移に引き続き使用され、公式 `GlassToaster` / `GlassSwitch` は駆動しません。
- トースト外観の上書き：現在はネイティブ `#mcsog-lg-toast-host` 内が公式コンポーネントです。テーマは CSS 変数 `--mcsog-ue-glass-*` または `#mcsog-lg-toast-host [data-slot="toast"]` 向けの CSS で上書きできます。`ui-enhance.css` の `.mcsog-ue-toast__icon*` でアイコンの色とサイズを制御します。

---

### 10.8 組み込みの動きを止めて自前のアニメーションを使う（off）

テーマが UI エンハンスの動きを部分的に**まったく使わず**、独自のアニメーションに差し替えたい場合は、その部分に `"off": true` を書きます：

```json
{
  "version": 1,
  "parts": {
    "button": { "off": true },
    "dropdown": { "off": true }
  }
}
```

`off` はすべてのモーション部分に効きます（`dropdown` `msgbox` `dialog` `toast` `select` `checkbox` `switch` `tabs` `button` `bottomNav`）。`glass` に `"off": true` を書くと**そのテーマではリキッドグラスを無効化**します（WebGL のリキッドグラスを有効にせず、ボトムバー・toast・スイッチ / スライダー・GlassTabs はすべて CSS の磨りガラス表示にフォールバックし、`<html>` に `data-mcsog-motion-off="glass"` が付きます）。`off` がなければ `glass.*` は従来どおりリキッドグラスの光学パラメータです。`off` を付けた部分では、サイトがその部分のモーション変数をすべて「動きなし」の値（時間 `0s`、イージング `linear`、移動量 `0px`、スケール `1`、キーフレーム `none`）に書き換えるので、組み込みのトランジション / キーフレームアニメーションは再生されません。同じ部分に他のフィールドを書いても `off` が優先されます。

`button` 部分（`.mcsog-btn`、`.mcsog-icon-btn`、`.mcsog-locale-switch__toggle`、`.mcsog-user-menu__trigger` のホバー / 押下フィードバック）では、上記の無効値に加えて `<html>` に `data-mcsog-motion-off="button"` を出力し、エンハンス用スタイルシートの button ルールを `:not([data-mcsog-motion-off~="button"])` で門付けして**完全に一致しなく**します。テーマは組み込みルールと優先順位を争わずに、自前のボタンアニメーションを書けます：

```css
/* theme/MyTheme/css/motion.css */
.mcsog-btn:active { transform: scale(0.86) rotate(-1deg); }
.mcsog-icon-btn:hover { transform: translateY(-2px) rotate(-3deg); }
```

その他の部分（`dropdown` `dialog` など）のルールは一致しますが、恒等値（`transform: scale(1)`、時間 0）になるだけです。テーマ側で上書きする場合は、エンハンスのルールと同じかより高い優先順位のセレクタを使ってください。例：`html[data-mcsog-ui-enhance="1"] .mcsog-tabs__ink { transition: none }`。

ローカルにインポートしたテーマ（開発者オプション → ローカルテーマパッケージ）のブラウザプレビューでも `off` は有効です。`Default` に戻すか `off` を消すと、組み込みの動きがすぐ復元されます。

## 11. デバッグ

| 現象 | 原因 | 対処 |
|---|---|---|
| テーマが一覧に表示されない | `theme.json` が存在しない、または JSON 構文エラー | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| クリックしても変化しない | ページキャッシュが未クリア | `var/cache/shell-*.html*` を削除 |
| スタイルが反映されない | ファイル名 / パスの誤り、または依存する先行ファイルの欠落 | `/assets/theme/<ID>/css/xxx.css` が 200 を返すか確認 |
| フォントが変わらない | `fonts.css` に絶対パスを書いている | 必ず `url('../fonts/...')` を使う |
| アイコンが空白 | スプライトに該当する `symbol id` がない | 追加する、または `icons/hmos.svg` を削除して共有アイコンを使う |
| ダークモードで目が眩しい | `tokens.css` に `:root` しか書いていない | `[data-theme="dark"]` を追加 |
| 中国語が四角い枠になる | フォントが中国語字形をカバーしていない | 中国語フォント用に別途 `-subset` ファイルを用意し、`unicode-range` で宣言 |

テーマの実際の出力を確認：

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 12. チェックリスト

テーマを公開する前に、1つずつ確認してください：

- [ ] フォルダ名と `theme.json` の `id` が一致している
- [ ] `name` と `description` の7言語がすべて揃っている
- [ ] `tokens.css` に `:root` と `[data-theme="dark"]` の両方がある
- [ ] `motion.json` を含む場合：フィールド名と値の型が正当。使用する `enter` / `leave` / `pop` キーフレームがテーマ自身の CSS で定義済み。`Default` に戻すとモーションがデフォルトに復帰する
- [ ] `fonts.css` が相対パス `url('../fonts/...')` を使用している
- [ ] 使用するアイコンがすべて `icons/hmos.svg` に対応する `symbol` を持つ
- [ ] **ライト**と**ダーク**の両モードで確認済み：ホーム、ドキュメントページ、ダウンロードページ、設定ページ、ツールページ
- [ ] モバイル幅（≤768px）でナビゲーションとカードを確認済み
- [ ] `Default` に戻してもすべて正常（共有リソースを汚染していない証明）
- [ ] テーマの圧縮ファイル内にネストしたフォルダは不要。テーマファイルを圧縮ファイルのルート直下に置くだけでよい
