---
title: プラグイン開発チュートリアル
slug: dev-plugins
updated: 2026-12-02
---

# プラグイン開発ドキュメント

---

## 1. ディレクトリ構成

```
plugins/
└── My-plugin/
    ├── meta.json      元文件（必须）
    ├── index.js       入口点（必须）
    ├── src/           可选
    ├── public/        可选
    ├── page.html      可选，设置页「插件页面」打开的就是它（见 2.1）
    ├── GUIDE.md       可选，设置页「更多 → 使用指南」
    └── README.md      可选，设置页「更多 → 关于」
```

`public/` 内のファイルは `api.asset('public/icon.svg')` でアドレスを取得します。実際のパスは
`/assets/plugins/<Id>/public/icon.svg` です。

`page.html` / `GUIDE.md` / `README.md` の3ファイルは**meta.json に宣言する必要はありません**。パッケージのルートに置くだけです
（`page.html` の名前を変えたい場合は、`settings.page` にその名前を書きます）。

---

## 2. meta.json

```json
{
  "id": "",  //id
  "packagename": "",  //包名
  "version": "",  //版本号x.x.x
  "name": {  //插件名
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  },
  "description": {  //简介
    "zh": "",
    "zh-TW": "",
    "en": "",
    "ja-JP": "",
    "ru-RU": "",
    "ar": "",
    "vi": ""
  },
  "author": "",  //作者
  "link": "",  //链接（可选）
  "dependencies": { //依赖，可选如"com.example.base": ">=1.0.0"（可选）
  },
  "settings": { //设置页「更多」菜单，可选，见 2.1
    "page": "page.html",
    "page_header": false, //页面版式开关：true 时插件页整块自定义，见 2.1 / 4.3
    "config": []
  }
}
```

### 2.1 settings：設定ページの「その他」メニュー

設定ページの各プラグインカードの右下には「その他」があります。これは**プラグインが何かを登録している場合にのみ表示されます**：設定項目を登録している、プラグインページを登録している、またはパッケージのルートに `GUIDE.md` / `README.md` がある場合です。何も登録していないプラグインにはこのボタンは追加されません。

「その他」を開くと4項目あり、それぞれ条件に応じて表示されます：

| メニュー項目 | 表示条件 | クリック時の動作 |
|---|---|---|
| 設定 | `settings.config` に1項目以上 | モーダルで項目ごとにコントロールをレンダリング |
| プラグインページ | `settings.page` がパッケージ内の HTML を指す | `/settings/plugins/pages/<パッケージ名>` へ移動 |
| 使い方ガイド | パッケージルートに `GUIDE.md` がある | モーダルで HTML としてレンダリング |
| このプラグインについて | パッケージルートに `README.md` がある | モーダルで HTML としてレンダリング |

`settings` ブロック全体は任意です。4項目は互いに依存しません。設定項目だけ登録してページを提供しなくてもまったく問題ありません。

#### プラグインページ

```json
"settings": { "page": "page.html" }
```

`true` を書くと `page.html` と同等です。ファイルが実際にパッケージ内に存在しなければこの項目は表示されません——エントリーポイントを開くと 404 になるのは、エントリーポイントが存在しないより悪いことです。

アドレスは `/settings/plugins/pages/<packagename>` で、**パッケージ名で解決**されるため、同じリンクはどのデバイスでも同じプラグインを指します。ページはサイト内で iframe として開かれ（同じタブ内、新しいタブは開かない）、内部のレイアウトはプラグインが決めます。
プラグインが有効でない場合、このアドレスは「プラグインが有効ではありません」と表示し、パッケージ内のコードはレンダリングしません——そうでなければプラグインをオフにしてもオフにしたことになりません。

#### カスタムページレイアウト `page_header`

```json
"settings": { "page": "page.html", "page_header": true }
```

`page_header` のデフォルトは `false` で、真偽値 `true` のみ受け付けます。`page` と同じく2か所に書けます：`settings` 内（推奨）、または `meta.json` トップレベル。両方に書いた場合は `settings` 内が優先されます。
`page` と `page_header` は独立した2つのスイッチです：前者はページが存在するか、`registerPage()` が有効かどうかを決め、後者はレイアウトのみを決めます。同様に `page` もトップレベルに書けます（`"page": true`）。

`page_header: true` の場合、`#mcsog-view` 全体をプラグイン自身のページに任せ、サイトは既定の形式を適用しません：

- **規約ベースの HTML ページ**（`settings.page` が `true` またはファイル名）：`.mcsog-page-body`、`.mcsog-section-head` のタイトル、枠付き iframe 枠は出力されなくなり、ビューの内側パディングが除去され、`<iframe>` がビューの唯一の子ノードとして領域全体を埋めます。ページドキュメント側でタイトルとレイアウトを自分で処理する必要があります。
- **`registerPage()` で登録したページ**：`render()` が返す HTML がそのまま `#mcsog-view` の内容になり、ラッパーもタイトル書き換えも行われません。同時にビューに `mcsog-view--plugin-free` クラスが付与され、サイトの既定のパディングが 0 になり、領域全体をプラグインが担います。ルートを離れるとこのクラスは自動的に除去されます。

書かない場合や `false` の場合は動作はまったく変わりません。レイアウトスタイルはサイトの変数（`--mcsog-bg-page`、`--mcsog-topbar-h`、`--mcsog-bottomnav-h`、`--mcsog-sp-48` など）を使用します。テーマは自身の `components.css` で `.mcsog-view.mcsog-view--plugin-free` と `.mcsog-plugin-frame--free` を上書きできます。

#### 設定項目

```json
"settings": {
  "config": [
    {
      "key": "badge",
      "type": "switch",
      "name": { "zh": "显示角标", "en": "Show badge", "zh-TW": "…", "ja-JP": "…", "ru-RU": "…", "ar": "…", "vi": "…" },
      "desc": { "zh": "在页脚加一个小标记", "en": "Adds a small mark in the footer" },
      "default": true
    }
  ]
}
```

各設定項目には3つの必須フィールドがあります：

| フィールド | 説明 |
|---|---|
| `key` | 英字で始まり `A-Z a-z 0-9 _ -` のみ、最大48文字、プラグイン内で一意 |
| `name` | 名前、7言語オブジェクト |
| `default` | デフォルト値。型が一致している必要があります |

`desc`（説明、こちらも7言語オブジェクト）は書くことを推奨します：モーダルでコントロールの隣に表示される小さな一行がこれです。

`name` / `desc` は7言語オブジェクトで、欠けている言語は 現在の言語 → 言語の主要コード → `en` → `zh` の順にフォールバックされるため、中国語サイトでは少なくとも `zh` と `en` を書いてください。

使用可能な `type`：

| type | コントロール | 追加フィールド |
|---|---|---|
| `switch` | スイッチ | — |
| `select` | ドロップダウン選択 | `options: [{value, label}]`、`label` は7言語オブジェクト |
| `text` | 単一行テキスト | `placeholder`（7言語オブジェクト、任意） |
| `textarea` | 複数行テキスト | `placeholder`、`rows` |
| `number` | 数値 | `min`、`max`、`step` |
| `range` | 2点式範囲（1本のトラックに2つのハンドル、`[低, 高]` を返す） | `min`、`max`、`step`、`default` は `[低, 高]` と書く |
| `color` | カラーピッカー | — |

`range` の `default` は数値のペアです：

```json
{ "key": "size", "type": "range", "min": 8, "max": 64, "step": 2,
  "name": { "zh": "卡片宽度", "en": "Card width" },
  "desc": { "zh": "最小与最大之间的一个区间", "en": "A range between min and max" },
  "default": [16, 48] }
```

読み取り値は `api.config.get('size')` → `[16, 48]` で、常に `低 ≤ 高` です。逆順、範囲外、数値1つのみの場合は合法な範囲にクランプされ、描画できない値がプラグインに渡ることはありません。`dual` は `range` の別名で、どちらで書いても構いません。

値は読者のブラウザの `mcsog_plugin_config:<id>` に保存され、**ブラウザごとに保持され、デバイス間で共有されません**（`api.storage` と同じ）。保存されるのは読者が「保存」をクリックしたときだけです。「デフォルトに戻す」はフォームを変えるだけで、保存をクリックしなければ反映されません。

値の読み取り：

```js
const badge = api.config.get('badge')      // 没有这一项时返回 undefined
const all = api.config.all()               // { badge: true, mode: 'normal' }
const off = api.config.onChange((values) => {
  // 读者在设置页改了配置，不需要重新加载插件
})
```

#### ガイドとこのプラグインについて

パッケージルートに `GUIDE.md`（使い方ガイド）と `README.md`（このプラグインについて）を置けばよく、meta に宣言は不要です。どちらもサーバー側でサイトの Markdown レンダラーにより HTML に変換され、ドキュメントページと同じ方言を使用します。先頭の YAML front matter は除去されます。

---

---

## 3. index.js

エントリーポイントは `activate` を1つエクスポートするだけです：

```js
export async function activate(api) {
  // 在这里注册事件、页面、API
}
```

`activate` は async にでき、サイトは完了を待ってから続行します。呼び出されるのは1回だけです。

---

## 4. API リファレンス

`activate(api)` が受け取るオブジェクト：

### 4.1 識別情報

| メンバー | 説明 |
|---|---|
| `api.id` | プラグイン ID（フォルダ名） |
| `api.packagename` | パッケージ名。`provide` 時の名前空間に使用 |
| `api.version` | バージョン番号 |
| `api.meta` | 完全な meta オブジェクト |
| `api.asset(rel)` | プラグイン内ファイルの公開アドレス |

### 4.2 イベント

```js
const off = api.on('page:ready', (payload) => {
  console.log('现在在', payload.path)
})

api.emit('my-event', { a: 1 })   // 只能被本插件自己的 on 收到
off()                            // 取消订阅
```

イベントは `プラグインID:イベント名` で分離され、2つのプラグインが同名イベントを使っても互いに干渉しません。

**サイトイベント**：

| イベント | 発火タイミング | payload |
|---|---|---|
| `page:ready` | ページのレンダリング完了（ルート切り替えを含む） | `{ path }` |


#### ライフサイクルとサイトイベント

プラグイン固有のイベント以外に、ホストは各アクティブプラグインのチャンネルへ2種類のイベントを送ります：

| イベント | タイミング | ペイロード |
|---|---|---|
| `lifecycle:loaded` | このプラグインのアクティベーション完了 | `{ id, ms }`、`ms` はモジュール取得と activate を含む |
| `lifecycle:unloaded` | このプラグインの登録解除、クリーンアップ前 | `{ id }` |
| `lifecycle:failed` | アクティベーション中にエラーが発生 | `{ id, error }` |
| `site:locale` | 言語切り替え | `{ locale }` |
| `site:auth` | ログイン状態の変化 | `{ session, user, authenticated }` |
| `site:theme` | テーマ切り替え | `{ mode, preference }` |
| `site:route` | 新しいルートへ遷移 | `{ path, toPath, from, fromPath }` |
| `site:route-leave` | 現在のルートを離れる | `{ from, fromPath }` |

```js
export function activate(api) {
  api.on('lifecycle:loaded', ({ ms }) => api.dev.log('info', 'Done！(' + (ms / 1000).toFixed(3) + 's)'))
  api.on('lifecycle:unloaded', () => api.dev.log('info', 'Unloading...'))
  api.on('site:locale', ({ locale }) => api.dev.log('info', '语言切换 → ' + locale))
  api.on('site:auth', ({ authenticated, user }) => {
    api.dev.log('info', '登录状态 → ' + (authenticated ? (user && user.name) || '已登录' : '未登录'))
  })
}
```

`lifecycle:loaded` は `activate` が返った後に発火するため、`activate` 内で登録したリスナーも受け取れます。
`site:` で始まるのはサイトレベルのイベントで、ホストがサイトバスから転送します。プラグイン固有のイベント（`api.emit`）にはこの接頭辞がなく、2つの系統が名前衝突することはありません。プラグインを停止すると、ホストはそのすべてのリスナーも一緒に削除します。
### 4.3 ページ登録

```js
api.registerPage({
  path: '/tools/my-page',
  title: '我的页面',
  render() {
    return '<div class="mcsog-page-body"><h1>你好</h1></div>'
  },
  mounted(rootEl) {
    // 页面插入 DOM 后调用，可以在这里绑事件
  },
  unmounted() {
    // 页面被替换前调用，清理定时器/监听
  }
})
```

`path` は同じ名前の静的ルートを上書きします——そのため**サイトに既にあるパスは登録しないでください**。`render()` は HTML 文字列を返します。

`registerPage()` は `meta.json` の `page` スイッチに制約されます：書かない場合や `false` の場合は呼び出しが無視され `false` を返し、コンソールに `[plugin] <パッケージ名> registerPage ignored: meta.settings.page is not enabled` が残ります。
`settings.page` に `true`、空でないファイル名、またはトップレベルの `page` に `true` を書けば有効になります。

`meta.json` に `"page_header": true`（`settings.page_header` またはトップレベルどちらでも可）を書くと、このページは完全なカスタムレイアウトになります：`render()` が返す HTML が `#mcsog-view` のすべてとなり、サイトは追加のラッパーやタイトルを付けず、ビューに `mcsog-view--plugin-free` を付けて既定のパディングを解除します。未設定または `false` の場合は上記の既定のレンダリング方式のままです。`mounted(rootEl)` が受け取る `rootEl` はビュー内の最初の要素（つまり返したルートノード）です。

### 4.4 ストレージ

```js
api.storage.set('theme', { color: 'red' })
api.storage.get('theme', {})      // 读不到时返回第二个参数
api.storage.remove('theme')
```

プラグイン ID で接頭辞が付き（`mcsog_plugin_<id>_*`）、他のプラグインやサイトデータと衝突しません。
localStorage に保存され、**ブラウザごとに保持され、デバイス間で共有されません**。

### 4.5 その他

| メンバー | 説明 |
|---|---|
| `api.ui.toast(msg, kind)` | サイト通知。`kind` は `success`/`warn`/`error` |
| `api.i18n.locale()` | 現在の言語。例 `zh`、`en` |
| `api.i18n.pick(map, fallback)` | 7言語オブジェクトから現在の言語を選択 |
| `api.http.get(path)` | 同一オリジン GET、JSON を返す |
| `api.http.post(path, body)` | 同一オリジン POST JSON |
| `api.dom.el(tag, cls, text)` | 要素を作成 |
| `api.dom.on(node, evt, fn)` | イベントをバインドし、解除関数を返す |
| `api.config.get(key)` | このプラグインに登録された設定項目を読む（2.1 参照） |
| `api.dev.info/warn/error(msg)` | パッケージ名と時刻付きのコンソールログ出力（4.9 参照） |

### 4.6 モーダルと通知

通知（toast）は3段階で、それぞれアイコンと色が対応します：

| kind | 使用箇所 |
|---|---|
| `success` | 何かに成功した（デフォルト、書かない場合はこれ） |
| `warn` | 失敗したが続行可能 |
| `error` | 失敗し、読者による対処が必要 |

```js
api.ui.toast('已复制')                    // 不写就是 success
api.ui.toast('已复制', 'success')
api.ui.toast('部分文件没同步成功', 'warn')
api.ui.toast('请求失败', 'error')

api.ui.modal({
  title: '标题',
  body: '<p class="mcsog-modal__lead">正文可以是 HTML</p>',
  footer: '<div class="mcsog-modal__actions">'
    + '<button class="mcsog-btn mcsog-btn--primary" type="button" data-mcsog-modal-close>好</button>'
    + '</div>'
})

api.ui.closeModal()
```

`body` / `footer` は HTML 文字列で、サイト自身のモーダルと同じスタイル（`.mcsog-btn`、`.mcsog-modal__actions` など）を使用します。`data-mcsog-modal-close` は閉じるボタンの規約マーカーで、オーバーレイのクリックと Esc でも閉じられます。

「はい / いいえ」が必要な場合は `confirm` を使います。`Promise<boolean>` を返します：

```js
const ok = await api.ui.confirm({
  title: '删除这个文件？',
  body: '删除后无法恢复。',
  confirmText: '删除',
  cancelText: '取消'
})
if (ok) { /* … */ }
```

モーダルを閉じることは「いいえ」と同等です——確認をクリックしなければ同意したことにならず、呼び出し側で再度判定する必要はありません。

### 4.7 スタイル

プラグインがサイトのテーマに追従するには、**ページに独自のスタイルシートを注入しないでください**：テーマが切り替わるとそこだけ浮いた色の塊になります。
代わりに CSS 変数を使います：

```js
api.style.set({
  '--mcsog-plugin-accent': '#3E7BFA',
  '--mcsog-plugin-radius': '12px'
})
```

変数名は `--mcsog-plugin` で始まる必要があります（サイトのレイアウト変数を上書きしてページ全体を壊すのを防ぐため）。値は `document.documentElement` に書き込まれ、プラグイン停止時に設定前の値へ自動的に復元されます。

プラグイン独自のスタイルシートでは次のように使います：

```css
.my-badge {
  background: var(--mcsog-plugin-accent, #3E7BFA);
  border-radius: var(--mcsog-plugin-radius, 8px);
}
```

### 4.8 ナビゲーション

プラグインはサイトのナビゲーションに3種類のものを追加できます。すべてプラグインに帰属して管理され、**プラグインをオフにすると一括で撤去**され、押しても反応しない項目が残ることはありません。プラグインが変更できるのは自分が追加したものだけです。

#### グループ（項目付き）

```js
api.nav.group({
  key: 'my-group',                       // 分组唯一标识，别和站内的重名
  label: { zh: '我的工具', en: 'My tools' },
  items: [
    {
      key: 'my-page',                    // 条目唯一标识
      icon: 'sparkle',                   // 图标名，见 assets/icons/icon.svg
      path: '/settings/plugins/pages/cn.example.pkg',  // 站内路径，不带语言前缀
      label: { zh: '打开面板', en: 'Open panel' },
      sub: { zh: 'PANEL', en: '打开面板' }              // 第二行小字，可选
    }
  ]
})
```

レンダリング結果はサイドバーの折りたたみ可能なグループで、「サーバー開設チュートリアル」「リソースダウンロード」と同じ形です。

#### カテゴリなし項目

```js
api.nav.item({
  key: 'my-entry',
  icon: 'clock',
  path: '/recent',
  label: { zh: '我的入口', en: 'My entry' },
  sub: { zh: 'ENTRY', en: '我的入口' }
})
```

どのグループにも入らず、すべてのグループの後、設定入口の前に並びます。

#### トップバーボタン

```js
api.nav.topbar({
  key: 'my-bar',
  icon: 'sparkle',
  label: { zh: '快速操作', en: 'Quick action' },
  path: '/tools/regex'              // 或者 onClick: () => { … }
})
```

ボタンはトップバー右側、テーマ切り替えの前に並びます。**ウィンドウが狭くて収まらない場合**、プラグインボタンはまとめて「その他」ドロップダウン（テキストラベル付き）に収納され、検索ボックスやアバターを押し出しません。収まる場合は変わりません。

アイコン名は `assets/icons/icon.svg` の symbol 名（`sparkle`、`clock`、`book-open`、`settings` など）から取ります。


### 4.9 ログ出力

```js
api.dev.log('info', '插件启动了')
api.dev.log('warn', '配置文件缺失，用默认值')
api.dev.log('error', '请求失败', { status: 500 })

// 等价写法
api.dev.info('插件启动了')
api.dev.warn('配置文件缺失，用默认值')
api.dev.error('请求失败')
```

コンソールにはこのような1行が出ます：

```
[21:24:19][cn.example.pkg][ INFO ] 插件启动了
[21:24:19][cn.example.pkg][ WARN ] 配置文件缺失，用默认值
[21:24:19][cn.example.pkg][ ERROR ] 请求失败 {status: 500}
```

固定の3要素：ローカル時刻（時:分:秒）、プラグインの**パッケージ名**、ログレベル。時刻とパッケージ名のおかげで、1画面に何十行あってもどの行がどのプラグインのものか一目でわかり、レベルに応じて `console.info` / `warn` / `error` が使われるため、ブラウザが自動で色分けし、問題のある行は黄色や赤になります。

追加の引数は `console` の規則に従って並べて出力され、オブジェクトは展開可能なまま保持され、先に文字列化されることはありません。レベルを間違えても（例えば `'debug'`）`info` として扱われ、ログが黙って捨てられることはありません。

### 4.10 メッセージ通知 `api.notify(options)`

現在ログイン中のユーザー自身の受信箱にメッセージを1件書き込み、必要に応じてブラウザ通知も1件表示します。

```js
const sent = await api.notify({
  title: '构建完成',
  body: '你的数据包已经打包好了。',
  kind: 'plugin',       // 可选，默认 'plugin'
  browser: true,        // 可选，默认 true；false 表示只写消息、不弹浏览器通知
  email: ''             // 可选，目前仅占位
})
if (!sent) console.warn('消息未发出')
```

| 引数 | 型 | 説明 |
|---|---|---|
| `title` | `string` | 必須。メッセージタイトル、最大200文字。前後の空白を除いて空の場合は `false` を返す |
| `body` | `string` | 必須。メッセージ本文、最大5000文字。前後の空白を除いて空の場合は `false` を返す |
| `kind` | `string` | 任意。メッセージ種別、デフォルト `plugin`、最大32文字（前後の空白を除いて切り詰め、空文字列は `plugin` として扱う） |
| `browser` | `boolean` | 任意、デフォルト `true`。`false` でなく、ブラウザが通知をサポートし通知権限が付与済み（`Notification.permission === 'granted'`）の場合、書き込み成功と同時にブラウザ通知を1件表示する。通知をクリックすると `/messages` へ移動 |
| `email` | `string` | 任意。現在は引数のプレースホルダーとしてのみ保持され、**メールは送信されません** |

**動作**

- `Promise<boolean>` を返す：現在ログイン中のユーザーの受信箱への書き込みに成功すると `true`（条件を満たせば同じ呼び出しでブラウザ通知も表示済み）、それ以外は `false`。
- 現在のログインセッションのユーザー自身の受信箱にのみ書き込みます。**未ログインの場合は `false`**。`title` / `body` が空の場合も直接 `false` を返します。長さ上限を超える内容は上限で切り詰められ、エラーにはなりません。
- ブラウザ通知には読者の事前の許可が必要です。未許可、拒否済み、またはブラウザが非対応の場合も、**メッセージは通常どおり書き込まれ**、システム通知だけが表示されません。`browser: false` の場合はメッセージのみ書き込みます。
- 書き込み成功後、開いているトップバーのメッセージボタン（未読バッジ）、ドロップダウンメッセージボックス、`/messages` メッセージページが更新されます。
- メッセージ通知機能はサイトがプラグインパッケージごとに許可します。この機能を持たないプラグインが呼び出すと直接 `false` を返し、メッセージの書き込みも通知も行われず、「プラグイン通知」一覧にも表示されません。
- 機能を持つプラグインが初めて `api.notify()` を呼び出すと、「設定 → 通知 → プラグイン通知」欄に自動登録されます。この欄ではプラグインごとにスイッチが1つ用意され、**初回登録時はデフォルトでオフ**で、設定ページの「プラグイン通知」欄から有効にできます。スイッチがオフの間はそのプラグインの呼び出しがすべて `false` を返し、メッセージもブラウザ通知も送られません。有効にすると復帰します。スイッチの状態は現在のブラウザに保存されます。
- プラグイン通知は「設定 → 通知」の公告 / リソース / チュートリアルなどの購読項目とは独立しており、同ページの通知マスタースイッチからも独立しています。

**メッセージモジュール一覧**

- 読者側：トップバーの封筒ボタンに未読バッジが表示され、クリックするとドロップダウンメッセージボックスが開きます。完全なメッセージ一覧は `/messages` にあります（旧エイリアス `/massages` はそこへリダイレクトされます）。未ログイン時は「ログイン後にメッセージを表示」と表示されます。
- 送信側：編集権限を持つ読者は編集モードの下部編集ツールバーの「メッセージ」ボタンからメッセージを送信でき（全ユーザーまたは指定ユーザー）、同じ送信パネルが開きます。どちらも `POST /api/messages/send` に送信します。
- プラグイン側：`api.notify()` で書き込まれたプラグインメッセージは、現在ログイン中の読者自身の受信箱に入ります。読者が特定プラグインのメッセージを受け取れるかは、「設定 → 通知 → プラグイン通知」欄のそのプラグインのスイッチで決まります。


---

## 5. 独自 API の登録

プラグインは機能を公開し、他のプラグインから利用させることができます。

### 5.1 公開

```js
export function activate(api) {
  api.provide('formatDate', (d) => new Date(d).toISOString().slice(0, 10))
  api.provide('config', { locale: 'zh', verbose: false })
}
```

名前空間は `meta.json` の `packagename` です。同じ名前を重複登録すると最初の1つが保持され警告が出ます——あるプラグインが別のプラグインの API をこっそり置き換えるのを防ぐためです。

### 5.2 呼び出し

**別のプラグインから：**

```js
export function activate(api) {
  const base = api.use('com.example.base')
  base.formatDate(Date.now())
}
```

**ブラウザコンソールから：**

```js
mcsogPlugins['com.example.base'].formatDate(Date.now())
```

呼び出し形式は **`パッケージ名.API名()`** です。

`api.use()` は未読み込みのパッケージに対して空のオブジェクト `{}` を返すため、呼び出す前に判定できます：

```js
const base = api.use('com.example.base')
if (typeof base.formatDate !== 'function') {
  console.warn('基础插件没有加载')
  return
}
```

---

## 6. 依存関係

### 6.1 宣言

```json
"dependencies": {
  "com.example.base": ">=1.0.0",
  "com.example.icons": "^2.1.0"
}
```

キーは**パッケージ名**、値はバージョン範囲です。

### 6.2 対応する範囲の書き方

| 書き方 | 意味 |
|---|---|
| `>=1.0.0` / `>1.0.0` / `<=2.0.0` / `<2.0.0` | 比較 |
| `=1.2.3` または `1.2.3` | 完全一致 |
| `^1.2.3` | メジャーバージョンが同じで、かつこれ以上 |
| `~1.2.3` | マイナーバージョンが同じで、かつこれ以上 |
| `*` または省略 | 任意のバージョン |

解析できない書き方はすべて「不満足」として扱われます——正しくない依存を抱えて動かすより、読み込まないほうがましです。

### 6.3 読み込み順

サイトは依存関係に従って**複数ラウンドで読み込み**ます：各ラウンドで依存が満たされたプラグインをすべてアクティブ化し、そのラウンドで新たな読み込みがなくなるまで続けます。
そのため A が B に依存する場合、B は必ず A より先にアクティブ化されます。

### 6.4 依存が満たされない場合

「設定 → プラグイン」でスイッチをオンにしたとき依存が不足していると、何が不足しているかを説明するモーダルが表示されます：

```
这个插件需要先启用

缺少依赖：
· com.example.base >=1.0.0 (0.9.0) — 版本不满足
· com.example.icons ^2.1.0 — 未安装
```

**スイッチはオンになりません**。依存が揃うまで待ちます。

---

## 7. セキュリティルール

インストール時にパッケージ内のすべての `js` / `mjs` / `css` / `html` を静的スキャンし、ヒットした場合はインストールを拒否して理由を一覧表示します。

### 7.1 JavaScript で拒否される書き方

| パターン | 理由 |
|---|---|
| `document.cookie` | cookie の読み取り |
| `eval(` / `new Function(` / `Function("...")` | 文字列の評価 |
| `XMLHttpRequest` / `sendBeacon` / `Worker` / `WebSocket` / `EventSource` | 独自のネットワーク通信 |
| `document.write(` | ドキュメントの上書き |
| `window.open(` / `location.href =` | 遷移またはポップアップ |
| `createElement('script')` / `src="https://..."` | リモートスクリプトの注入または読み込み |

**データを取得するには `api.http` を使ってください**。同一オリジンで監査可能です。

### 7.2 CSS / HTML で拒否される書き方

| パターン | 理由 |
|---|---|
| `url(https://...)` でホワイトリスト外のホストを指す | データ漏洩 |
| `expression(` / `-moz-binding` / `behavior:` | 過去の実行脆弱性 |
| `javascript:` | 疑似プロトコル |
| `<script>` / `<iframe>` / `<object>` / `<embed>` | 実行可能コンテンツ |
| `onclick=` などのインラインイベント | 宣言されていないイベントハンドラー |
| `<meta http-equiv="refresh">` | 自動遷移 |
| リモートの `<link rel=stylesheet>` | 外部スタイルシート |

### 7.3 その他の制限

- テーマ / プラグインに許された拡張子のみ受け付け、**PHP などの実行可能ファイルは一律破棄**
- スキャン対象の単一ファイルが 4MB 超の場合は即座に危険と判定
- パッケージ内に `..` パスは不可（ディレクトリトラバーサル防止）
- 圧縮ファイル ≤ 32MB、展開後 ≤ 96MB、エントリー数 ≤ 4000

---

## 8. プラグインを作る

プラグインは1つのフォルダで、最低限 `meta.json` と `index.js` の2ファイルだけです。作ったらブラウザから直接インポートしてプレビューでき、サーバーに触る必要はありません。

### 8.1 最小構成のプラグイン

```
My-plugin/
├── meta.json
└── index.js
```

`meta.json`：

```json
{
  "id": "My-plugin",
  "packagename": "com.example.myplugin",
  "version": "1.0.0",
  "name": {
    "zh": "我的插件",
    "en": "My Plugin"
  },
  "author": "你的名字",
  "description": {
    "zh": "一句话说明这个插件做什么",
    "en": "One line about what it does"
  }
}
```

`index.js`：

```js
export function activate(api) {
  /* 每次页面渲染完发一条提示 */
  api.on('page:ready', (payload) => {
    api.ui.toast('当前页面：' + payload.path)
  })

  /* 记一个自己的计数，命名空间由系统按插件隔离 */
  const visits = api.storage.get('visits', 0) + 1
  api.storage.set('visits', visits)
}
```

**重要なルール**：

- `id` はフォルダ名と等しくなければならず、そうでないとプラグインは一覧に表示されません
- `index.js` は `activate(api)` をエクスポートしなければならず、そうでないとインポート時にエラーになります
- `packagename` は逆ドメイン名で、他のプラグインが `api.use()` する際の参照キーです

### 8.2 ディレクトリ内のその他のもの

```
My-plugin/
├── meta.json      必需。身份声明
├── index.js       必需。入口，导出 activate(api)
├── src/           可选。逻辑模块，index.js 里 import 它们
└── public/        可选。图片、图标、样式
```

`public/` 内のファイルは `api.asset('public/icon.svg')` で相対アドレスを取得します。ローカルプラグインではブラウザ内の blob アドレスが返され、同様に `<img src>` として直接使えます。

### 8.3 インポートしてプレビューする

**ステップ1：パッケージを用意する**

プラグインフォルダを zip にまとめるか、フォルダのままにします——どちらでもインポートできます。

```
My-plugin.zip          ← 整个文件夹压成 zip
    └── My-plugin/
        ├── meta.json
        └── index.js
```

圧縮ファイルに同名フォルダが1階層あっても問題なく、インポート時に自動で取り除かれます。

**ステップ2：開発者オプションを開く**

フッターのバージョン番号（`12ab89ac16` のような形式）を**10回連続でクリック**すると「開発者モードを有効にしました」と表示され、**設定**ページに「開発者オプション」タブが追加されます。

> オフにするとタブは非表示になります。再度開きたい場合はもう一度10回クリックしてください。

**ステップ3：インポートする**

**設定 → 開発者オプション**の「ローカルテーマパッケージ / プラグインをインポート」で：

- **「フォルダを選択」** → `My-plugin/` ディレクトリ全体を選択
- または **「ファイルまたは zip を選択」** → `My-plugin.zip` を選択

テーマとプラグインは区別されず、インポート時にマニフェストを読んで自動判定されます：`meta.json` があればプラグイン、`theme.json` があればテーマパッケージです。

**ステップ4：有効化する**

インポート成功後に1行表示されます：

```
我的插件  插件
v1.0.0  你的名字
1.2 KB  2 files
[启用] [更新] [删除]
```

**有効** をクリックすると、この行は1行に折りたたまれ、プラグインは即座に動作を始めます。

**ステップ5：確認する**

**設定 → プラグイン**に移動すると、自分のプラグインがサイトのプラグインの隣にオレンジ色の「ローカル」マーク付きで表示されます：

```
┌────────────────────────────────────────┐
│ 本地 我的插件                  [●━] 开 │
│ v1.0.0 · 你的名字 · 本机导入            │
│ 一句话说明这个插件做什么                 │
└────────────────────────────────────────┘
```

右側のスライドスイッチが動作状態を制御し、オフにすると停止します。

### 8.4 ローカルプラグインの管理

**設定 → 開発者オプション**で、各行の3つのボタン：

| ボタン | 動作 |
|---|---|
| **有効 / 無効** | 有効にするとプラグインページに表示され動作する |
| **更新** | フォルダを再選択し、現在の内容でインポート済みバージョンを上書き |
| **削除** | ブラウザから完全に削除し、動作も停止 |

コードを変更した後は「更新」で再インポートすれば新しい効果を確認できます。削除して再追加する必要はありません。

### 8.5 ローカルプラグインの制限

| 項目 | 説明 |
|---|---|
| 保存場所 | 現在のブラウザにのみ保存。ブラウザを変えるかサイトデータを消去すると消える |
| 反映範囲 | 自分にのみ影響し、他の訪問者には見えない |
| 単一ファイル上限 | 4 MB。コードに大量のデータを含める場合は注意 |
| `registerPage` | ローカルプラグインにはサーバー側ルートがないため、呼び出しは無視される。DOM 注入で代替する |
| 依存チェック | `dependencies` はサイトのプラグインにのみ有効で、ローカルプラグインはバージョン検証を行わない |

### 8.6 管理者に引き渡す

ローカルプレビューに満足したら、プラグインフォルダをサイト管理者に渡します。管理者がリポジトリに入れてデプロイすると、以降すべての訪問者がプラグインページで見られるようになります。

管理者に渡すときは次の2つで十分です：

1. プラグインフォルダ（または zip）
2. このプラグインが何をするかを説明する一文

ローカルでインポートしたバージョンは自分のブラウザにしかないため、管理者がサイトディレクトリにもう一度配置する必要があります。この手順は管理者が行います。


## 9. デバッグ

| 現象 | 確認事項 |
|---|---|
| 管理一覧にない | `meta.json` が圧縮ファイルのルート（または唯一のサブディレクトリ内）にあるか |
| スイッチをオンにしても反応しない | コンソールで `[plugin] <id> failed to activate` を確認 |
| ページが 404 | `registerPage` の `path` がアクセス URL と完全に一致しているか |
| 他のプラグインから API を呼べない | `packagename` を記入したか、`api.provide` を `activate` 内で同期的に実行しているか |
| アップロードが `unsafe` で拒否された | モーダルにファイルと理由が表示されるので、第7節に従って修正 |
| アップロードが `not_newer` で拒否された | バージョン番号を上げる。インストール済みより高い必要がある |
| アップロードが `no_manifest` で拒否された | 圧縮ファイルに `meta.json` がない |

コンソールから読み込み済みプラグインの API を直接呼び出せます：

```js
Object.keys(mcsogPlugins)                  // 已注册的包名
mcsogPlugins['com.example.base']           // 该包的全部导出
```

---

## 10. チェックリスト

- [ ] `meta.json` が圧縮ファイルのルートにある
- [ ] `id` と圧縮ファイル名（フォルダ名）が一致している
- [ ] `packagename` を記入した（他のプラグインから呼ばせる場合）
- [ ] `name` と `description` の7言語がすべて揃っている
- [ ] 更新時は `version` がインストール済みバージョンより高い
- [ ] `dependencies` のパッケージ名が相手の `packagename` と完全に一致している
- [ ] 第7節に挙げられた書き方を使用していない
- [ ] ネットワークが必要なら `api.http` を使用し、独自にリクエストを送っていない
- [ ] `mounted` でバインドしたリスナーを `unmounted` で解除している
