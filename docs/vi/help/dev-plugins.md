---
title: Hướng dẫn phát triển plugin
slug: dev-plugins
updated: 2026-12-24
---

# Tài liệu phát triển plugin

---

## 1. Cấu trúc thư mục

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

Các tệp trong `public/` lấy địa chỉ qua `api.asset('public/icon.svg')`, đường dẫn thực tế là
`/assets/plugins/<Id>/public/icon.svg`.

Ba tệp `page.html` / `GUIDE.md` / `README.md` đều **không cần khai báo trong meta.json**, chỉ cần đặt ở gốc gói
(nếu `page.html` muốn đổi tên, hãy ghi tên đó vào `settings.page`).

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

### 2.1 settings: menu «Thêm» ở trang cài đặt

Mỗi thẻ plugin trong trang cài đặt có một nút «Thêm» ở góc dưới bên phải. Nó **chỉ xuất hiện khi plugin có đăng ký thứ gì đó**: đã đăng ký mục cấu hình,
đã đăng ký trang plugin, hoặc ở gốc gói có `GUIDE.md` / `README.md`. Plugin không đăng ký gì sẽ không có thêm nút này.

Nhấp «Thêm» sẽ ra bốn mục, mỗi mục xuất hiện theo điều kiện riêng:

| Mục menu | Điều kiện xuất hiện | Nhấp vào làm gì |
|---|---|---|
| Cấu hình | `settings.config` có ít nhất một mục | Hộp thoại, kết xuất từng điều khiển theo từng mục |
| Trang plugin | `settings.page` trỏ đến HTML trong gói | Chuyển đến `/settings/plugins/pages/<tên gói>` |
| Hướng dẫn sử dụng | Gốc gói có `GUIDE.md` | Hộp thoại, kết xuất thành HTML |
| Giới thiệu | Gốc gói có `README.md` | Hộp thoại, kết xuất thành HTML |

Toàn bộ `settings` là tùy chọn; bốn mục không phụ thuộc lẫn nhau, chỉ đăng ký mục cấu hình mà không cung cấp trang cũng hoàn toàn được.

#### Trang plugin

```json
"settings": { "page": "page.html" }
```

Viết `true` tương đương `page.html`. Tệp phải thực sự có trong gói, nếu không mục này sẽ không xuất hiện — mở lối vào mà bị 404 còn tệ hơn
lối vào không tồn tại.

Địa chỉ là `/settings/plugins/pages/<packagename>`, **đi theo tên gói**, nên cùng một liên kết trên thiết bị nào cũng
trỏ đến cùng một plugin. Trang được mở bằng iframe ngay trong site (cùng thẻ, không mở thẻ mới), plugin tự quyết định bên trong sắp xếp thế nào.
Khi plugin chưa bật, địa chỉ này sẽ hiển thị «Plugin chưa được bật», không kết xuất mã trong gói — nếu không thì tắt plugin cũng như không tắt.

#### Bố cục trang tùy chỉnh `page_header`

```json
"settings": { "page": "page.html", "page_header": true }
```

`page_header` mặc định `false`, chỉ nhận giá trị boolean `true`. Cách viết giống `page` có hai vị trí: đặt trong
`settings` (khuyến nghị), hoặc đặt ở cấp ngoài cùng của `meta.json`; nếu cả hai nơi đều viết thì ưu tiên trong `settings`.
`page` và `page_header` là hai công tắc độc lập: cái trước quyết định trang có tồn tại không, `registerPage()` có hiệu lực không,
cái sau chỉ quyết định bố cục. Tương tự, `page` cũng có thể viết ở cấp ngoài cùng (`"page": true`).

Khi `page_header: true`, toàn bộ `#mcsog-view` được giao cho trang riêng của plugin quyết định, site không bọc định dạng cố định nữa:

- **Trang HTML theo quy ước** (`settings.page` viết `true` hoặc tên tệp): không còn xuất `.mcsog-page-body`,
  tiêu đề `.mcsog-section-head` và khung iframe có viền; vùng xem bỏ đệm trong, `<iframe>` trực tiếp làm
  nút con duy nhất của vùng xem phủ kín khu vực. Tài liệu của trang cần tự xử lý tiêu đề và dàn trang.
- **Trang đăng ký bằng `registerPage()`**: HTML mà `render()` trả về nguyên vẹn trở thành nội dung của `#mcsog-view`, không thêm
  lớp bọc, không viết lại tiêu đề; đồng thời vùng xem mang lớp `mcsog-view--plugin-free`, đệm mặc định của site được đưa về không, toàn bộ
  khu vực do plugin tự phụ trách. Sau khi rời tuyến đường lớp này tự động bị gỡ.

Khi không viết hoặc viết `false`, hành vi hoàn toàn không đổi. Kiểu bố cục dùng biến của site (`--mcsog-bg-page`,
`--mcsog-topbar-h`、`--mcsog-bottomnav-h`、`--mcsog-sp-48` etc.); chủ đề có thể ghi đè `.mcsog-view.mcsog-view--plugin-free` và `.mcsog-plugin-frame--free` trong `components.css` của mình.

#### Mục cấu hình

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

Mỗi mục cấu hình có ba trường bắt buộc:

| Trường | Mô tả |
|---|---|
| `key` | Bắt đầu bằng chữ cái, `A-Z a-z 0-9 _ -`, tối đa 48 ký tự, duy nhất trong plugin |
| `name` | Tên, đối tượng 7 ngôn ngữ |
| `default` | Giá trị mặc định, kiểu phải tương ứng |

`desc` (mô tả ngắn, cũng là đối tượng 7 ngôn ngữ) nên viết: dòng chữ nhỏ bên cạnh điều khiển trong hộp thoại chính là nó.

`name` / `desc` là đối tượng 7 ngôn ngữ, ngôn ngữ thiếu sẽ lùi theo thứ tự ngôn ngữ hiện tại → mã chính của ngôn ngữ → `en` → `zh`, nên site tiếng Trung
tối thiểu hãy viết `zh` và `en`.

Các `type` khả dụng:

| type | Điều khiển | Trường bổ sung |
|---|---|---|
| `switch` | Công tắc | — |
| `select` | Chọn thả xuống | `options: [{value, label}]`, `label` là đối tượng 7 ngôn ngữ |
| `text` | Văn bản một dòng | `placeholder` (đối tượng 7 ngôn ngữ, tùy chọn) |
| `textarea` | Văn bản nhiều dòng | `placeholder`, `rows` |
| `number` | Số | `min`, `max`, `step` |
| `range` | Phạm vi hai điểm (một rãnh hai tay nắm, trả về `[thấp, cao]`) | `min`, `max`, `step`, `default` viết thành `[thấp, cao]` |
| `color` | Bộ chọn màu | — |

`default` của `range` là một cặp số:

```json
{ "key": "size", "type": "range", "min": 8, "max": 64, "step": 2,
  "name": { "zh": "卡片宽度", "en": "Card width" },
  "desc": { "zh": "最小与最大之间的一个区间", "en": "A range between min and max" },
  "default": [16, 48] }
```

Đọc ra là `api.config.get('size')` → `[16, 48]`, luôn là `thấp ≤ cao`; viết ngược, vượt biên, hoặc chỉ đưa một
số, đều sẽ bị kẹp về phạm vi hợp lệ, không bao giờ giao giá trị không vẽ được cho plugin. `dual` là bí danh của `range`, viết cái nào cũng được.

Giá trị được lưu trong `mcsog_plugin_config:<id>` của trình duyệt người đọc, **đi theo trình duyệt, không xuyên thiết bị** (giống
`api.storage`). Người đọc nhấp «Lưu» mới được ghi; «Khôi phục mặc định» chỉ đổi biểu mẫu, không nhấp lưu thì không có hiệu lực.

Đọc giá trị:

```js
const badge = api.config.get('badge')      // 没有这一项时返回 undefined
const all = api.config.all()               // { badge: true, mode: 'normal' }
const off = api.config.onChange((values) => {
  // 读者在设置页改了配置，不需要重新加载插件
})
```

#### Hướng dẫn và giới thiệu

Đặt `GUIDE.md` (hướng dẫn sử dụng) và `README.md` (giới thiệu) ở gốc gói là được, không cần khai báo trong meta. Cả hai đều do máy chủ
dùng trình kết xuất Markdown của site chuyển thành HTML, cùng một phương ngữ với trang tài liệu; YAML front matter ở đầu sẽ bị bỏ.

---

---

## 3. index.js

Lối vào chỉ yêu cầu xuất một `activate`:

```js
export async function activate(api) {
  // 在这里注册事件、页面、API
}
```

`activate` có thể là async, site sẽ đợi nó hoàn tất rồi mới tiếp tục. Nó chỉ được gọi một lần.

---

## 4. Tham chiếu API

Đối tượng nhận được từ `activate(api)`:

### 4.1 Danh tính

| Thành viên | Mô tả |
|---|---|
| `api.id` | ID plugin (tên thư mục) |
| `api.packagename` | Tên gói, dùng làm không gian tên khi `provide` |
| `api.version` | Số phiên bản |
| `api.meta` | Đối tượng meta đầy đủ |
| `api.asset(rel)` | Địa chỉ công khai của tệp trong plugin |

### 4.2 Sự kiện

```js
const off = api.on('page:ready', (payload) => {
  console.log('现在在', payload.path)
})

api.emit('my-event', { a: 1 })   // 只能被本插件自己的 on 收到
off()                            // 取消订阅
```

Sự kiện được cô lập theo `ID plugin:tên sự kiện`, hai plugin dùng cùng tên sự kiện sẽ không ảnh hưởng lẫn nhau.

**Sự kiện của site**:

| Sự kiện | Thời điểm kích hoạt | payload |
|---|---|---|
| `page:ready` | Trang kết xuất xong (kể cả khi chuyển tuyến đường) | `{ path }` |


#### Vòng đời và sự kiện của site

Ngoài sự kiện riêng của plugin, máy chủ còn gửi hai loại sự kiện vào kênh của mỗi plugin đang hoạt động:

| Sự kiện | Khi nào | Tải trọng |
|---|---|---|
| `lifecycle:loaded` | Plugin này kích hoạt xong | `{ id, ms }`, `ms` gồm kéo mô-đun và activate |
| `lifecycle:unloaded` | Plugin này hủy đăng ký, trước khi dọn dẹp | `{ id }` |
| `lifecycle:failed` | Quá trình kích hoạt ném lỗi | `{ id, error }` |
| `site:locale` | Đổi ngôn ngữ | `{ locale }` |
| `site:auth` | Trạng thái đăng nhập thay đổi | `{ session, user, authenticated }` |
| `site:theme` | Đổi chủ đề | `{ mode, preference }` |
| `site:route` | Vào tuyến đường mới | `{ path, toPath, from, fromPath }` |
| `site:route-leave` | Rời tuyến đường hiện tại | `{ from, fromPath }` |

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

`lifecycle:loaded` chỉ phát sau khi `activate` trả về, nên trình nghe bạn đăng ký trong `activate` vẫn nhận được nó.
Bắt đầu bằng `site:` là sự kiện cấp site, do máy chủ chuyển tiếp từ bus của site; sự kiện riêng của plugin (`api.emit`) không mang tiền tố này,
hai hệ thống không trùng tên. Khi plugin dừng, máy chủ sẽ xóa toàn bộ trình nghe của nó cùng lúc.
### 4.3 Đăng ký trang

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

`path` sẽ ghi đè tuyến đường tĩnh cùng tên — nên **đừng đăng ký đường dẫn đã có trong site**. `render()` trả về chuỗi HTML.

`registerPage()` bị ràng buộc bởi công tắc `page` trong `meta.json`: khi không viết, viết `false` thì lệnh gọi bị bỏ qua và trả về
`false`, console sẽ để lại `[plugin] <tên gói> registerPage ignored: meta.settings.page is not enabled`.
`settings.page` viết `true`, tên tệp không rỗng, hoặc `page` cấp ngoài cùng viết `true` đều tính là bật.

Sau khi viết `"page_header": true` trong `meta.json` (`settings.page_header` hoặc cấp ngoài cùng đều được), trang này
bước vào bố cục tùy chỉnh hoàn toàn: HTML mà `render()` trả về chính là toàn bộ nội dung của `#mcsog-view`, site không bọc thêm,
không thêm tiêu đề, và thêm `mcsog-view--plugin-free` vào vùng xem để xóa đệm mặc định. Khi chưa đặt hoặc `false` giữ cách kết xuất mặc định
ở trên. `rootEl` mà `mounted(rootEl)` nhận vẫn là phần tử đầu tiên trong vùng xem (tức nút gốc bạn trả về).

### 4.4 Bộ nhớ lưu trữ

```js
api.storage.set('theme', { color: 'red' })
api.storage.get('theme', {})      // 读不到时返回第二个参数
api.storage.remove('theme')
```

Có tiền tố theo ID plugin (`mcsog_plugin_<id>_*`), không xung đột với plugin khác hay dữ liệu của site.
Lưu trong localStorage, **đi theo trình duyệt, không xuyên thiết bị**.

### 4.5 Khác

| Thành viên | Mô tả |
|---|---|
| `api.ui.toast(msg, kind)` | Gợi ý của site, `kind` có thể là `success`/`warn`/`error` |
| `api.i18n.locale()` | Ngôn ngữ hiện tại, như `zh`, `en` |
| `api.i18n.pick(map, fallback)` | Chọn ngôn ngữ hiện tại từ đối tượng 7 ngôn ngữ |
| `api.http.get(path)` | GET cùng nguồn, trả về JSON |
| `api.http.post(path, body)` | POST JSON cùng nguồn |
| `api.dom.el(tag, cls, text)` | Tạo phần tử |
| `api.dom.on(node, evt, fn)` | Gắn sự kiện, trả về hàm gỡ gắn |
| `api.config.get(key)` | Đọc mục cấu hình plugin đã đăng ký (xem 2.1) |
| `api.dev.info/warn/error(msg)` | Xuất log console kèm tên gói và thời gian (xem 4.9) |

### 4.6 Hộp thoại và thông báo

Gợi ý (toast) ba mức, tương ứng ba biểu tượng và màu:

| kind | Dùng khi nào |
|---|---|
| `success` | Đã làm xong việc gì đó (mặc định, không viết chính là cái này) |
| `warn` | Chưa làm xong, nhưng vẫn có thể tiếp tục |
| `error` | Thất bại, cần người đọc xử lý |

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

`body` / `footer` là chuỗi HTML, cùng bộ kiểu với hộp thoại của chính site (`.mcsog-btn`,
`.mcsog-modal__actions` etc.). `data-mcsog-modal-close` là dấu hiệu quy ước của nút đóng, nhấp lớp phủ và Esc
cũng đều đóng.

Khi cần «Có / Không» hãy dùng `confirm`, nó trả về `Promise<boolean>`:

```js
const ok = await api.ui.confirm({
  title: '删除这个文件？',
  body: '删除后无法恢复。',
  confirmText: '删除',
  cancelText: '取消'
})
if (ok) { /* … */ }
```

Đóng hộp thoại tương đương «Không» — không nhấp xác nhận thì không tính là đồng ý, không cần phía gọi phán đoán thêm lần nữa.

### 4.7 Kiểu dáng

Khi plugin muốn hòa hợp với việc đổi giao diện của site, **đừng chèn bảng kiểu riêng vào trang**: đổi chủ đề là nó thành một mảng màu không nghe lời.
Hãy dùng biến CSS:

```js
api.style.set({
  '--mcsog-plugin-accent': '#3E7BFA',
  '--mcsog-plugin-radius': '12px'
})
```

Tên biến phải bắt đầu bằng `--mcsog-plugin` (ngăn việc ghi đè biến dàn trang của site làm rối cả trang). Giá trị được viết trên
`document.documentElement`, khi tắt plugin tự động khôi phục về giá trị trước khi đặt.

Trong bảng kiểu riêng của plugin dùng như sau:

```css
.my-badge {
  background: var(--mcsog-plugin-accent, #3E7BFA);
  border-radius: var(--mcsog-plugin-radius, 8px);
}
```

### 4.8 Điều hướng

Plugin có thể thêm ba thứ vào điều hướng trong site. Tất cả đều được ghi sổ theo quyền sở hữu plugin, **khi tắt plugin sẽ rút hết cùng lúc**, không để lại mục bấm không được. Plugin chỉ được động vào thứ mình thêm, các nhóm sẵn có trong site không thuộc phạm vi này.

#### Nhóm (có mục)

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

Kết xuất ra chính là một nhóm có thể thu gọn trong thanh bên, cùng dạng với «Hướng dẫn mở máy chủ», «Tải tài nguyên».

#### Mục không phân loại

```js
api.nav.item({
  key: 'my-entry',
  icon: 'clock',
  path: '/recent',
  label: { zh: '我的入口', en: 'My entry' },
  sub: { zh: 'ENTRY', en: '我的入口' }
})
```

Không thuộc nhóm nào, xếp sau tất cả các nhóm và trước lối vào cài đặt.

#### Nút trên thanh trên cùng

```js
api.nav.topbar({
  key: 'my-bar',
  icon: 'sparkle',
  label: { zh: '快速操作', en: 'Quick action' },
  path: '/tools/regex'              // 或者 onClick: () => { … }
})
```

Nút xếp ở phía phải thanh trên cùng, trước nút chuyển chủ đề. **Khi cửa sổ hẹp đến mức không chứa nổi**, nút plugin sẽ được gom cả nhóm vào một menu thả xuống «Thêm»
(có nhãn chữ), thay vì đẩy hộp tìm kiếm và ảnh đại diện ra ngoài; chứa được thì không thay đổi.

Tên biểu tượng lấy từ tên symbol trong `assets/icons/icon.svg` (`sparkle`, `clock`, `book-open`, `settings` etc.).


### 4.9 Xuất log

```js
api.dev.log('info', '插件启动了')
api.dev.log('warn', '配置文件缺失，用默认值')
api.dev.log('error', '请求失败', { status: 500 })

// 等价写法
api.dev.info('插件启动了')
api.dev.warn('配置文件缺失，用默认值')
api.dev.error('请求失败')
```

Trong console sẽ thành một dòng như thế này:

```
[21:24:19][cn.example.pkg][ INFO ] 插件启动了
[21:24:19][cn.example.pkg][ WARN ] 配置文件缺失，用默认值
[21:24:19][cn.example.pkg][ ERROR ] 请求失败 {status: 500}
```

Ba phần cố định: thời gian địa phương (giờ:phút:giây), **tên gói** của plugin, mức log. Thời gian và tên gói giúp bạn trong một màn hình vài chục dòng
log nhận ra ngay đó là dòng nào, plugin nào in; mức quyết định dùng `console.info` / `warn` / `error`, nên trình duyệt
sẽ tự tô màu cho chúng, những dòng có vấn đề sẽ là vàng và đỏ.

Các tham số đưa thêm được in song song theo quy tắc của `console`, đối tượng vẫn có thể mở rộng, không bị chuyển thành chuỗi trước. Viết sai mức (ví dụ
`'debug'`) sẽ được xử lý như `info`, không âm thầm bỏ mất dòng log này.

### 4.10 Thông báo tin nhắn `api.notify(options)`

Ghi một tin nhắn vào hộp thư của chính người dùng đang đăng nhập, và theo nhu cầu bật thêm một thông báo trình duyệt.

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

| Tham số | Kiểu | Mô tả |
|---|---|---|
| `title` | `string` | Bắt buộc. Tiêu đề tin nhắn, tối đa 200 ký tự; sau khi bỏ khoảng trắng đầu cuối mà rỗng thì trả về `false` |
| `body` | `string` | Bắt buộc. Nội dung tin nhắn, tối đa 5000 ký tự; sau khi bỏ khoảng trắng đầu cuối mà rỗng thì trả về `false` |
| `kind` | `string` | Tùy chọn. Phân loại tin nhắn, mặc định `plugin`, tối đa 32 ký tự (bỏ khoảng trắng đầu cuối rồi cắt; chuỗi rỗng tính là `plugin`) |
| `browser` | `boolean` | Tùy chọn, mặc định `true`. Khi khác `false`, và trình duyệt hỗ trợ thông báo và đã được cấp quyền thông báo (`Notification.permission === 'granted'`), sau khi ghi thành công đồng thời bật một thông báo trình duyệt; nhấp thông báo sẽ chuyển đến `/messages` |
| `email` | `string` | Tùy chọn. Hiện chỉ giữ làm chỗ trống cho tham số, **sẽ không gửi email** |

**Hành vi**

- Trả về `Promise<boolean>`: ghi thành công vào hộp thư của người dùng đang đăng nhập thì trả về `true` (khi đủ điều kiện thì cùng lệnh gọi đó đã bật thông báo trình duyệt), nếu không thì trả về `false`.
- Chỉ ghi vào hộp thư của chính người dùng phiên đăng nhập hiện tại; **chưa đăng nhập thì trả về `false`**. `title` / `body` rỗng cũng trả về `false` ngay; nội dung vượt giới hạn độ dài sẽ bị cắt về giới hạn, không vì thế mà báo lỗi.
- Thông báo trình duyệt cần người đọc cấp quyền trước; khi chưa cấp quyền, bị từ chối hoặc trình duyệt không hỗ trợ, **tin nhắn vẫn được ghi như thường**, chỉ là không bật thông báo hệ thống. Khi `browser: false` thì chỉ ghi tin nhắn.
- Sau khi ghi thành công, nút tin nhắn đang mở trên thanh trên cùng (huy hiệu chưa đọc), hộp tin nhắn thả xuống và trang tin nhắn `/messages` sẽ làm mới.
- Năng lực thông báo tin nhắn do site mở theo định danh gói plugin; plugin chưa có năng lực này khi gọi sẽ trả về `false` ngay, không ghi tin nhắn, không bật thông báo, cũng không xuất hiện trong danh sách «Thông báo plugin».
- Sau lần gọi `api.notify()` đầu tiên của plugin có năng lực, nó sẽ tự động được đăng ký vào khung «Cài đặt → Thông báo → Thông báo plugin». Khung này mỗi plugin có một công tắc, **mặc định tắt sau lần đăng ký đầu, có thể bật trong khung «Thông báo plugin» ở trang cài đặt**; khi công tắc tắt, mỗi lần gọi của plugin đó đều trả về `false`, tin nhắn và thông báo trình duyệt đều không phát, bật lên thì khôi phục. Trạng thái công tắc lưu trong trình duyệt hiện tại.
- Thông báo plugin độc lập với các mục đăng ký thông báo / tài nguyên / hướng dẫn trong «Cài đặt → Thông báo», cũng độc lập với công tắc tổng thông báo của trang đó.

**Tổng quan mô-đun tin nhắn**

- Phía người đọc: nút phong bì trên thanh trên cùng hiển thị huy hiệu chưa đọc, nhấp vào là hộp tin nhắn thả xuống; danh sách tin nhắn đầy đủ ở `/messages` (bí danh cũ `/massages` sẽ chuyển đến đó); chưa đăng nhập sẽ thấy «Đăng nhập để xem tin nhắn».
- Phía gửi: người đọc có quyền biên tập có thể dùng nút «Tin nhắn» trên thanh công cụ biên tập dưới cùng ở chế độ biên tập để gửi tin nhắn (tất cả người dùng hoặc người dùng chỉ định), mở cùng một bảng gửi; cả hai đều gửi tới `POST /api/messages/send`.
- Phía plugin: tin nhắn plugin do `api.notify()` ghi vào được đưa vào hộp thư của chính người đọc đang đăng nhập; người đọc có nhận được tin nhắn của một plugin hay không do công tắc của plugin đó trong khung «Cài đặt → Thông báo → Thông báo plugin» quyết định.


---

## 5. Đăng ký API riêng

Plugin có thể công bố chức năng ra ngoài cho plugin khác dùng.

### 5.1 Công bố

```js
export function activate(api) {
  api.provide('formatDate', (d) => new Date(d).toISOString().slice(0, 10))
  api.provide('config', { locale: 'zh', verbose: false })
}
```

Không gian tên chính là `packagename` trong `meta.json`. Đăng ký trùng tên sẽ giữ lần đầu và in cảnh báo —
ngăn một plugin âm thầm thay thế API của plugin khác.

### 5.2 Gọi

**Trong plugin khác:**

```js
export function activate(api) {
  const base = api.use('com.example.base')
  base.formatDate(Date.now())
}
```

**Trong console trình duyệt:**

```js
mcsogPlugins['com.example.base'].formatDate(Date.now())
```

Hình thức gọi chính là **`tên gói.tên API()`**.

`api.use()` trả về đối tượng rỗng `{}` với gói chưa tải, nên trước khi gọi có thể kiểm tra:

```js
const base = api.use('com.example.base')
if (typeof base.formatDate !== 'function') {
  console.warn('基础插件没有加载')
  return
}
```

---

## 6. Phụ thuộc

### 6.1 Khai báo

```json
"dependencies": {
  "com.example.base": ">=1.0.0",
  "com.example.icons": "^2.1.0"
}
```

Khóa là **tên gói**, giá trị là phạm vi phiên bản.

### 6.2 Các cách viết phạm vi được hỗ trợ

| Cách viết | Ý nghĩa |
|---|---|
| `>=1.0.0` / `>1.0.0` / `<=2.0.0` / `<2.0.0` | So sánh |
| `=1.2.3` hoặc `1.2.3` | Chính xác |
| `^1.2.3` | Cùng phiên bản chính và không thấp hơn |
| `~1.2.3` | Cùng phiên bản phụ và không thấp hơn |
| `*` hoặc bỏ qua | Phiên bản bất kỳ |

Cách viết không phân tích được đều xử lý là «không thỏa mãn» — thà không mở còn hơn chạy với phụ thuộc sai.

### 6.3 Thứ tự tải

Site tải **nhiều vòng** theo quan hệ phụ thuộc: mỗi vòng kích hoạt tất cả plugin đã thỏa mãn phụ thuộc, cho đến khi một vòng không có thêm mới.
Nên khi A phụ thuộc B, B chắc chắn kích hoạt trước A.

### 6.4 Khi phụ thuộc không thỏa mãn

Khi bật công tắc trong «Cài đặt → Plugin», nếu thiếu phụ thuộc sẽ hiện hộp thoại nói rõ thiếu gì:

```
这个插件需要先启用

缺少依赖：
· com.example.base >=1.0.0 (0.9.0) — 版本不满足
· com.example.icons ^2.1.0 — 未安装
```

**Công tắc sẽ không được bật**, cho đến khi phụ thuộc sẵn sàng.

---

## 7. Quy tắc an toàn

Khi cài đặt sẽ quét tĩnh toàn bộ `js` / `mjs` / `css` / `html` trong gói, trúng là từ chối cài đặt và liệt kê lý do.

### 7.1 Các cách viết JavaScript bị từ chối

| Mẫu | Lý do |
|---|---|
| `document.cookie` | Đọc cookie |
| `eval(` / `new Function(` / `Function("...")` | Thực thi chuỗi |
| `XMLHttpRequest` / `sendBeacon` / `Worker` / `WebSocket` / `EventSource` | Tự phát yêu cầu mạng |
| `document.write(` | Ghi đè tài liệu |
| `window.open(` / `location.href =` | Chuyển hướng hoặc bật cửa sổ |
| `createElement('script')` / `src="https://..."` | Chèn hoặc tải script từ xa |

**Cần yêu cầu dữ liệu hãy dùng `api.http`**, nó đi cùng nguồn và có thể kiểm toán.

### 7.2 Các cách viết CSS / HTML bị từ chối

| Mẫu | Lý do |
|---|---|
| `url(https://...)` trỏ đến máy chủ ngoài danh sách cho phép | Rò rỉ dữ liệu |
| `expression(` / `-moz-binding` / `behavior:` | Lỗ hổng thực thi trong lịch sử |
| `javascript:` | Giao thức giả |
| `<script>` / `<iframe>` / `<object>` / `<embed>` | Nội dung có thể thực thi |
| `onclick=` và sự kiện nội tuyến khác | Xử lý sự kiện chưa khai báo |
| `<meta http-equiv="refresh">` | Tự động chuyển hướng |
| `<link rel=stylesheet>` từ xa | Bảng kiểu bên ngoài |

### 7.3 Giới hạn khác

- Chỉ nhận phần mở rộng mà chủ đề/plugin nên có, **tệp thực thi như PHP đều bị loại bỏ**
- Một tệp chờ quét > 4MB bị xử lý ngay là không an toàn
- Trong gói không được có đường dẫn `..` (chống duyệt thư mục)
- Tệp nén ≤ 32MB, sau giải nén ≤ 96MB, số mục ≤ 4000

---

## 8. Tạo một plugin

Plugin chỉ là một thư mục, tối thiểu chỉ cần hai tệp: `meta.json` và `index.js`. Làm xong có thể nhập và xem trước ngay trong trình duyệt, không cần đụng đến máy chủ.

### 8.1 Plugin tối giản dùng được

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

**Quy tắc then chốt**:

- `id` phải bằng tên thư mục, nếu không plugin sẽ không xuất hiện trong danh sách
- `index.js` phải xuất `activate(api)`, nếu không khi nhập sẽ báo lỗi
- `packagename` dùng tên miền đảo ngược, là khóa tham chiếu khi plugin khác `api.use()`

### 8.2 Trong thư mục còn gì

```
My-plugin/
├── meta.json      必需。身份声明
├── index.js       必需。入口，导出 activate(api)
├── src/           可选。逻辑模块，index.js 里 import 它们
└── public/        可选。图片、图标、样式
```

Các tệp trong `public/` lấy địa chỉ tương đối qua `api.asset('public/icon.svg')`; plugin cục bộ trả về địa chỉ blob trong trình duyệt, cũng dùng trực tiếp làm `<img src>` được.

### 8.3 Nhập và xem trước

**Bước một: chuẩn bị gói**

Đóng gói thư mục plugin thành zip, hoặc giữ nguyên thư mục — cả hai cách đều có thể nhập.

```
My-plugin.zip          ← 整个文件夹压成 zip
    └── My-plugin/
        ├── meta.json
        └── index.js
```

Trong tệp nén có thêm một lớp thư mục cùng tên cũng không sao, khi nhập sẽ tự động bóc bỏ.

**Bước hai: mở tùy chọn nhà phát triển**

Số phiên bản ở chân trang (dạng `:12ab89ac16`) **nhấp liên tiếp 10 lần**, sẽ hiện thông báo «Đã bật chế độ nhà phát triển», lúc này trang **Cài đặt** xuất hiện thêm thẻ «Tùy chọn nhà phát triển».

> Tắt đi thẻ sẽ ẩn, muốn mở lại thì nhấp liên tiếp 10 lần nữa.

**Bước ba: nhập**

Vào **Cài đặt → Tùy chọn nhà phát triển**, trong «Nhập gói chủ đề / plugin cục bộ»:

- Nhấp **«Chọn thư mục»** → chọn toàn bộ thư mục `My-plugin/`
- Hoặc nhấp **«Chọn tệp hoặc zip»** → chọn `My-plugin.zip`

Không phân biệt chủ đề và plugin, khi nhập sẽ đọc manifest để tự phán đoán: có `meta.json` là plugin, có `theme.json` là gói chủ đề.

**Bước bốn: bật**

Sau khi nhập thành công sẽ xuất hiện một dòng:

```
我的插件  插件
v1.0.0  你的名字
1.2 KB  2 files
[启用] [更新] [删除]
```

Nhấp **Bật**, dòng này thu lại thành một dòng, plugin bắt đầu chạy ngay.

**Bước năm: xem**

Vào **Cài đặt → Plugin**, bạn sẽ thấy plugin của mình xuất hiện bên cạnh plugin của site, có nhãn «Cục bộ» màu cam:

```
┌────────────────────────────────────────┐
│ 本地 我的插件                  [●━] 开 │
│ v1.0.0 · 你的名字 · 本机导入            │
│ 一句话说明这个插件做什么                 │
└────────────────────────────────────────┘
```

Công tắc trượt bên phải điều khiển trạng thái chạy, tắt đi là dừng.

### 8.4 Quản lý plugin cục bộ

Trong **Cài đặt → Tùy chọn nhà phát triển**, mỗi dòng có ba nút:

| Nút | Tác dụng |
|---|---|
| **Bật / Tắt** | Bật xong mới xuất hiện ở trang plugin và chạy |
| **Cập nhật** | Chọn lại thư mục, dùng nội dung hiện tại ghi đè phiên bản đã nhập |
| **Xóa** | Gỡ bỏ hoàn toàn khỏi trình duyệt, đồng thời dừng chạy |

Sửa mã xong chỉ cần dùng «Cập nhật» để nhập lại là thấy hiệu ứng mới, không cần xóa rồi thêm lại.

### 8.5 Giới hạn của plugin cục bộ

| Mục | Mô tả |
|---|---|
| Vị trí lưu trữ | Chỉ lưu trong trình duyệt hiện tại, đổi trình duyệt hoặc xóa dữ liệu trang sẽ mất |
| Phạm vi hiệu lực | Chỉ ảnh hưởng chính bạn, khách truy cập khác không thấy |
| Giới hạn mỗi tệp | 4 MB; khi mã có đoạn dữ liệu lớn hãy chú ý |
| `registerPage` | Plugin cục bộ không có tuyến đường phía máy chủ, lệnh gọi bị bỏ qua; dùng chèn DOM thay thế |
| Kiểm tra phụ thuộc | `dependencies` chỉ có hiệu lực với plugin của site, plugin cục bộ không kiểm tra phiên bản |

### 8.6 Giao cho quản trị viên

Sau khi hài lòng với bản xem trước cục bộ, hãy giao thư mục plugin cho quản trị viên site. Quản trị viên sẽ đưa nó vào kho và triển khai, sau đó mọi khách truy cập đều thấy nó ở trang plugin.

Giao cho quản trị viên chỉ cần cung cấp hai thứ:

1. Thư mục plugin (hoặc zip)
2. Một câu mô tả plugin này làm gì

Phiên bản nhập cục bộ chỉ nằm trong trình duyệt của bạn, quản trị viên cần đặt lại một bản vào thư mục site, bước này do quản trị viên thực hiện.


## 9. Gỡ lỗi

| Hiện tượng | Kiểm tra |
|---|---|
| Không có trong danh sách quản lý | `meta.json` có ở gốc tệp nén không (hoặc trong thư mục con duy nhất) |
| Bật công tắc không phản hồi | Xem console có `[plugin] <id> failed to activate` |
| Trang 404 | `path` của `registerPage` có khớp hoàn toàn với địa chỉ truy cập không |
| Plugin khác gọi không được API của tôi | `packagename` đã điền chưa; `api.provide` có được thực thi đồng bộ trong `activate` không |
| Tải lên bị từ chối `unsafe` | Hộp thoại sẽ liệt kê tệp và lý do, sửa theo mục 7 |
| Tải lên bị từ chối `not_newer` | Đổi số phiên bản, phải cao hơn phiên bản đã cài |
| Tải lên bị từ chối `no_manifest` | Trong tệp nén không có `meta.json` |

Trong console có thể gọi trực tiếp API của bất kỳ plugin đã tải nào:

```js
Object.keys(mcsogPlugins)                  // 已注册的包名
mcsogPlugins['com.example.base']           // 该包的全部导出
```

---

## 10. Danh sách kiểm tra

- [ ] `meta.json` ở gốc tệp nén
- [ ] `id` khớp với tên tệp nén
- [ ] Đã điền `packagename` (nếu muốn plugin khác gọi)
- [ ] `name` và `description` đủ bảy ngôn ngữ
- [ ] Khi cập nhật, `version` cao hơn phiên bản đã cài
- [ ] Tên gói trong `dependencies` khớp hoàn toàn với `packagename` của bên kia
- [ ] Không dùng các cách viết liệt kê ở mục 7
- [ ] Cần mạng thì dùng `api.http`, không tự phát yêu cầu
- [ ] Trình nghe gắn trong `mounted` được gỡ trong `unmounted`
