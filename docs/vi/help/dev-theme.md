---
title: Phát triển chủ đề MCSOG
slug: dev-theme
updated: 2026-12-24
---

# Thiết kế chủ đề
---

## 1. Cấu trúc thư mục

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

Hỗ trợ thay thế theo hình thức tăng dần (chỉ thay thế phần [token.css] được khai báo)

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

## 3. Tệp kiểu và thứ tự tải

Đặt dưới `css/` và được tải theo thứ tự dưới đây. Thứ tự này không thể thay đổi, vì các tệp sau phụ thuộc vào các tệp trước.

| Thứ tự | Tệp | Trách nhiệm |
|---|---|---|
| 1 | `fonts.css` | Khai báo `@font-face`. Sẽ được nội tuyến vào `<style>` của HTML |
| 2 | `tokens.css` | Token thiết kế (biến CSS). **Muốn đổi bảng màu chỉ cần sửa tệp này** |
| 3 | `base.css` | Kiểu mặc định cho phần tử, reset |
| 4 | `layout.css` | Khung trang, lưới, thanh bên |
| 5 | `components.css` | Thành phần: thẻ, nút, điều hướng, hộp thoại, danh sách… |
| 6 | `tools.css` | Trang công cụ |
| 7 | `motion.css` | Chuyển cảnh và hoạt ảnh |
| 8 | `responsive.css` | Điểm dừng màn hình và di động |
| 9 | `container.css` | Chiều rộng vùng chứa |
| 10 | `doc-rich.css` | Nội dung phong phú của tài liệu (bảng, khối mã, khối bước…) |
| 11 | `doc-callout.css` | Khối gọi chú ý trong tài liệu |
| 12 | `ui-enhance.css` | Hiệu ứng nâng cao giao diện, bề mặt mờ và gợi ý LiquidGlass (tệp trùng tên của chủ đề tải sau, có thể ghi đè toàn bộ) |

Ngoài ra còn một tệp được tải theo nhu cầu:

| Tệp | Thời điểm tải |
|---|---|
| `tools-commands.css` | Chỉ tải ở trang `/tools/commands` |

---

## 4. Token thiết kế

`tokens.css` định nghĩa toàn bộ biến CSS, tổng cộng 211 biến. Tên biến đều có tiền tố `--mcsog-`.

Các nhóm chính:

| Nhóm | Ví dụ | Mô tả |
|---|---|---|
| Màu thương hiệu | `--mcsog-brand-lime` `--mcsog-brand-link` `--mcsog-brand-ink` | Màu nhấn, màu liên kết, chữ đậm |
| Màu trạng thái | `--mcsog-state-ok` `--mcsog-state-warn` `--mcsog-state-danger` `--mcsog-state-info` | Thành công / Cảnh báo / Nguy hiểm / Thông tin |
| Nền | `--mcsog-bg-page` `--mcsog-bg-card` `--mcsog-bg-sunk` `--mcsog-bg-code` | Trang, thẻ, vùng chìm, mã |
| Kính | `--mcsog-glass-nav` `--mcsog-glass-main` + `--mcsog-blur-md` | Bề mặt bán trong suốt như thanh điều hướng |
| Chữ | `--mcsog-text-1` … `--mcsog-text-4` | Bốn cấp chữ từ chính đến phụ |
| Đường viền | `--mcsog-line-1` `--mcsog-line-2` `--mcsog-line-3` | Viền và đường phân cách |
| Màu nhạt | `--mcsog-tint-lime` `--mcsog-tint-ok` … | Dùng cho khối gợi ý, nền trạng thái đã chọn |
| Bo góc | `--mcsog-r-4` `--mcsog-r-8` `--mcsog-r-12` `--mcsog-r-full` | |
| Khoảng cách | `--mcsog-sp-4` … `--mcsog-sp-24` | Cơ sở 4px |
| Cỡ chữ | `--mcsog-fs-12` … `--mcsog-fs-24` | |
| Chuyển động | `--mcsog-dur-fast` `--mcsog-ease-out` | Thời lượng và đường cong |

**Chế độ tối**: `tokens.css` đồng thời định nghĩa hai bộ giá trị cho `:root` (sáng) và `[data-theme="dark"]` (tối).
Chủ đề mới bắt buộc phải cung cấp cả hai, nếu không sẽ xuất hiện bảng màu không thể đọc được ở chế độ tối.

Ví dụ chủ đề tối giản dùng được:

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

## 5. Phông chữ

Đặt tệp phông chữ trong `fonts/`, và tham chiếu trong `fonts.css` bằng **đường dẫn tương đối**:

```css
@font-face {
  font-family: "My Sans";
  src: url('../fonts/MySans-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

Cách viết `url('../fonts/...')` là quy ước: máy chủ sẽ nội tuyến `fonts.css` vào HTML,
và viết lại `../fonts/` thành địa chỉ thực tế của chủ đề đó. Viết đường dẫn tuyệt đối sẽ khiến chủ đề khác không dùng được phông riêng của mình.

Tên tệp phông chữ nên kèm mã băm nội dung (như `MySans-Regular.a1b2c3d4.woff2`) để thuận tiện cho bộ nhớ đệm dài hạn.

---

## 6. Biểu tượng

Thư viện biểu tượng là SVG sprite, đặt tại `icons/hmos.svg`, mỗi biểu tượng là một `<symbol id="tên">`.

Chủ đề mặc định hiện cung cấp 39 biểu tượng, các ID thường dùng:

```
home  search  clock  random  book-open  server  box  download  package
map   wrench  settings  shield  cpu  terminal  layers  globe
chevron-right  chevron-down  arrow-left  menu  user  log-out
copy  check  x  plus  minus  grid  list  play
info  alert-circle  warn-triangle  sparkle  sun  moon  auto  contrast
```

Trang tham chiếu qua `icon('tên')`, đầu ra:

```html
<svg class="mcsog-icon"><use href="/assets/theme/<主题ID>/icons/hmos.svg#名字"></use></svg>
```

**Chủ đề mới không bắt buộc phải cung cấp đủ 39 biểu tượng**, nhưng biểu tượng nào được dùng thì phải tồn tại, nếu không vị trí đó sẽ hiển thị trống.
Khi không cung cấp `icons/hmos.svg`, hệ thống sẽ lùi về `/assets/icons/hmos.svg` dùng chung của site.

---

## 7. Tài nguyên khác

Trong thư mục chủ đề có thể đặt tệp tùy ý (hình ảnh, họa tiết…), tham chiếu bằng đường dẫn tương đối:

```
theme/MyTheme/img/pattern.svg
```

```css
background-image: url('../img/pattern.svg');
```

Chỉ được phép truy cập qua `/assets/theme/<ID chủ đề>/...`, đường dẫn không được vượt ra ngoài thư mục chủ đề.

---

## 8. Cơ chế tải và chuyển đổi

Hiểu rõ mấy điểm sau sẽ tiết kiệm rất nhiều thời gian gỡ lỗi:

1. **Lựa chọn được lưu trong cookie `mcsog_theme`**, giá trị là ID chủ đề, có hiệu lực một năm.
2. **ID chủ đề chưa biết hoặc đã bị xóa sẽ tự động lùi về `Default`**, không bị màn hình trắng.
3. **Địa chỉ tệp là `/assets/theme/<ID>/css/...`**, do nginx trả tĩnh trực tiếp, không đi qua PHP.
   Chiến lược bộ nhớ đệm là `immutable` + ETag, tệp chủ đề thay đổi thì phải đổi tên tệp hoặc đợi bộ nhớ đệm hết hạn.
4. **HTML của trang có bộ nhớ đệm phía máy chủ, khóa bộ nhớ đệm bao gồm ID chủ đề**, nên các chủ đề khác nhau không ảnh hưởng lẫn nhau.
   Nếu sửa chủ đề xong mà chưa có hiệu lực, hãy xóa bộ nhớ đệm một lần: `rm -f /www/wwwroot/mcsog/var/cache/shell-*.html*`
5. **`fonts.css` sẽ được nội tuyến**, địa chỉ sprite biểu tượng được phát xuống qua `window.__MCSOG_BOOT__.theme.iconSprite`.

---

## 9. Tạo một chủ đề cục bộ

Gói chủ đề chỉ là một thư mục, tối thiểu chỉ cần hai tệp: `theme.json` và `css/tokens.css`. Làm xong có thể nhập và xem trước ngay trong trình duyệt, không cần đụng đến máy chủ.

### 9.1 Chủ đề tối giản dùng được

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

`css/tokens.css` chỉ cần ghi các biến muốn thay đổi, biến không ghi sẽ dùng tiếp của chủ đề mặc định:

```css
:root {
  --mcsog-bg-page: #fbf9f4;
  --mcsog-text-1: #24211b;
  --mcsog-brand-link: #8a5a2b;
}
```

**Quy tắc then chốt**: `id` phải trùng khớp hoàn toàn với tên thư mục, nếu không chủ đề sẽ không xuất hiện trong danh sách.

### 9.2 Có thể ghi đè những tệp nào

Chủ đề chỉ cần cung cấp tệp cùng tên là sẽ được xếp chồng lên tệp tương ứng của chủ đề mặc định:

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

Muốn đổi nút thì tạo `css/components.css` và viết quy tắc của bạn, không cần sao chép chín trăm quy tắc còn lại. **Chỉ đổi bảng màu thì chỉ cần đặt `tokens.css`**, các tệp còn lại xóa hết là được, chúng sẽ không bị yêu cầu tải.

### 9.3 Nhập và xem trước

**Bước một: chuẩn bị gói**

Đóng gói thư mục chủ đề thành zip, hoặc giữ nguyên thư mục — cả hai cách đều có thể nhập.

```
MyTheme.zip          ← 整个文件夹压成 zip
    └── MyTheme/
        ├── theme.json
        └── css/tokens.css
```

Trong tệp nén có thêm một lớp thư mục cùng tên cũng không sao, khi nhập sẽ tự động bóc bỏ.

**Bước hai: mở tùy chọn nhà phát triển**

Số phiên bản ở chân trang (dạng `:3989115b31`) **nhấp liên tiếp 10 lần**, sẽ hiện thông báo «Đã bật chế độ nhà phát triển», lúc này trang **Cài đặt** xuất hiện thêm thẻ «Tùy chọn nhà phát triển».

**Bước ba: nhập**

Vào **Cài đặt → Tùy chọn nhà phát triển**, trong «Nhập gói chủ đề / plugin cục bộ»:

- Nhấp **«Chọn thư mục»** → chọn toàn bộ thư mục `MyTheme/`
- Hoặc nhấp **«Chọn tệp hoặc zip»** → chọn `MyTheme.zip`

Không phân biệt chủ đề và plugin, khi nhập sẽ đọc manifest để tự phán đoán: có `theme.json` là gói chủ đề, có `meta.json` là plugin.

**Bước bốn: bật**

Sau khi nhập thành công sẽ xuất hiện một dòng:

```
我的主题  主题包
v1.0.0  name
303 B  2 files
[启用] [更新] [删除]
```

**Bước năm: chọn**

Vào **Cài đặt → Giao diện → Cài đặt chủ đề**, sẽ thấy xuất hiện thêm một thẻ có nhãn «Cục bộ» màu cam, nhấp vào để xem trước.

### 9.4 Quản lý chủ đề cục bộ

Trong **Cài đặt → Tùy chọn nhà phát triển**, mỗi dòng có ba nút:

| Nút | Tác dụng |
|---|---|
| **Bật / Tắt** | Bật xong mới xuất hiện trong cài đặt giao diện; khi tắt nếu đang được dùng sẽ gỡ bỏ luôn |
| **Cập nhật** | Chọn lại thư mục, dùng nội dung hiện tại ghi đè phiên bản đã nhập |
| **Xóa** | Gỡ bỏ hoàn toàn khỏi trình duyệt, đồng thời ngừng sử dụng |

> Ở chế độ nhập thư mục, sau khi sửa tệp chủ đề chỉ cần dùng «Cập nhật» để nhập lại là thấy hiệu ứng mới, không cần xóa rồi thêm lại.

### 9.5 Giới hạn của chủ đề cục bộ

| Mục | Mô tả |
|---|---|
| Vị trí lưu trữ | Chỉ lưu trong trình duyệt hiện tại, đổi trình duyệt hoặc xóa dữ liệu trang sẽ mất |
| Phạm vi hiệu lực | Chỉ ảnh hưởng chính bạn, khách truy cập khác không thấy |
| Giới hạn mỗi tệp | 4 MB; nếu chủ đề có nhiều tài nguyên nên nén ảnh |
| `order` | Khi xem trước cục bộ không có tác dụng, chỉ ảnh hưởng đến thứ tự trong danh sách giao diện sau khi triển khai |

### 9.6 Giao cho quản trị viên

Sau khi hài lòng với bản xem trước cục bộ, hãy giao thư mục chủ đề cho quản trị viên site. Quản trị viên sẽ đưa nó vào kho và triển khai, sau đó mọi khách truy cập đều có thể chọn nó trong cài đặt giao diện.

Giao cho quản trị viên chỉ cần cung cấp hai thứ:

1. Thư mục chủ đề (hoặc zip)
2. Một câu mô tả đây là chủ đề gì

Phiên bản nhập cục bộ chỉ nằm trong trình duyệt của bạn, quản trị viên cần đặt lại một bản vào thư mục site, bước này do quản trị viên thực hiện.


### 9.7 Thành phần tin nhắn

Kiểu dáng của tin nhắn (biểu tượng phong bì trên thanh trên cùng, hộp tin nhắn thả xuống, trang tin nhắn, vùng thông báo plugin ở trang cài đặt, công cụ gửi tin nhắn) cũng đi qua cơ chế ghi đè của chủ đề: `theme/Default/css/components.css` tải trước, `css/components.css` của chủ đề tải sau. Trong thành phần không dùng màu cố định hay `!important` để ép token của chủ đề, muốn đổi bảng màu ưu tiên sửa `tokens.css`; muốn đổi hình dạng hoặc kích thước, hãy viết cùng selector trong `components.css` của chủ đề, không cần tăng độ ưu tiên.

| Vị trí | Tên lớp có thể ghi đè |
|---|---|
| Lối vào thanh trên cùng | `.mcsog-topbar__messages`、`.mcsog-topbar__messages-icon`、`.mcsog-topbar__messages-badge` |
| Hộp tin nhắn thả xuống | `.mcsog-msgbox`、`.mcsog-msgbox__list`、`.mcsog-msgbox__item`、`.mcsog-msgbox__main`、`.mcsog-msgbox__row`、`.mcsog-msgbox__item-title`、`.mcsog-msgbox__item-time`、`.mcsog-msgbox__item-body`、`.mcsog-msgbox__empty`、`.mcsog-msgbox__foot`、`.mcsog-msgbox__all`、`.mcsog-msgbox__clear` |
| Trạng thái tin nhắn | `.mcsog-is-unread`（mục chưa đọc）、`.mcsog-is-active`（mục đang chọn, phong bì sáng）、`.mcsog-msgbox__dot` |
| Trang tin nhắn | `.mcsog-messages`、`.mcsog-messages__layout`、`.mcsog-messages__list-pane`、`.mcsog-messages__list`、`.mcsog-messages__item`、`.mcsog-messages__content-pane`、`.mcsog-messages__detail-title`、`.mcsog-messages__detail-meta`、`.mcsog-messages__detail-body`、`.mcsog-messages__state` |
| Thông báo plugin ở trang cài đặt | `.mcsog-settings__plugin-notify`、`.mcsog-settings__plugin-empty` |
| Công cụ gửi tin nhắn | `.mcsog-tool-messages` và `__form` / `__input` / `__textarea` / `__result` của nó |

Ngoài các token chung (`--mcsog-bg-card`、`--mcsog-text-1`…、`--mcsog-line-1`、`--mcsog-brand-lime`、`--mcsog-tint-lime`、`--mcsog-state-danger`, cỡ chữ và bo góc…), hộp thả xuống còn có biến cục bộ riêng:

| Biến | Mặc định | Tác dụng |
|---|---|---|
| `--mcsog-msgbox-item-h` | `68px` | Chiều cao một dòng tin nhắn; chiều cao danh sách cố định 3 dòng (`calc(biến × 3)`) |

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

Mở/đóng dùng `.mcsog-is-open`, xóa dùng `.mcsog-is-clearing`, thoát khi xem tất cả dùng `.mcsog-is-leaving` để chuyển trạng thái, hiệu ứng chuyển do `--mcsog-dur-base`、`--mcsog-dur-fast`、`--mcsog-ease-out` điều khiển. Nếu chủ đề thay đổi các token chuyển động này, hoạt ảnh của hộp thả xuống, xóa và xem tất cả sẽ thay đổi theo; muốn tắt hoạt ảnh, có thể ghi đè quy tắc của ba trạng thái này hoặc đặt trực tiếp `transition: none`.

## 10. Gói chủ đề đăng ký / ghi đè hoạt ảnh (motion.json)

Các hoạt ảnh nâng cao giao diện của site (menu thả xuống, hộp thoại, hộp tin nhắn, bộ chọn, hộp kiểm, công tắc, thẻ tab, gợi ý nhẹ, nút, điều hướng dưới cùng) **có thể được gói chủ đề viết lại**. Cách gọn nhất là đặt một tệp tùy chọn `motion.json` ở thư mục gốc của chủ đề, khai báo tham số hoạt ảnh theo «phần → trường»; site sẽ biến nó thành một nhóm biến CSS trên `:root`, bảng kiểu nâng cao (`Default/css/ui-enhance.css`, mọi chủ đề đều tải) đọc bằng `var(--mcsog-ue-…, giá trị mặc định tích hợp)`. **Trường không ghi sẽ giữ hoạt ảnh của chủ đề mặc định**, nên chỉ cần khai báo phần muốn thay đổi.

### 10.1 Vị trí tệp

```
theme/<主题ID>/motion.json        ← 与 theme.json 同级、可选
```

Chủ đề nhập cục bộ (Tùy chọn nhà phát triển → Gói chủ đề cục bộ) cũng hỗ trợ: khi gói có `motion.json`, xem trước trong trình duyệt cũng áp dụng ngay, không cần triển khai.

### 10.2 Định dạng

```json
{
  "version": 1,
  "parts": {
    "下拉部分名": { "字段": "值" }
  }
}
```

`version` chỉ để ghi nhận, có thể bỏ qua; `parts` cũng có thể bỏ qua, viết trực tiếp tên phần ở cấp ngoài cùng. Phần hoặc trường không nhận biết sẽ bị bỏ qua, trường có giá trị không hợp lệ (sai kiểu) cũng bị bỏ qua và dùng mặc định, không ảnh hưởng đến các phần khác của trang.

### 10.3 Các phần và trường có thể ghi đè

| Phần (khóa `parts`) | Vị trí áp dụng | Trường khả dụng (giá trị mặc định) |
|---|---|---|
| `dropdown` | Menu thả xuống: chuyển ngôn ngữ, menu người dùng, menu plugin, menu «Thêm» trên thanh trên cùng và các mục menu hiện lần lượt so le | `duration` `0.44s` thời lượng mở («Thêm» trên thanh trên cùng `0.34s`, menu plugin `0.36s`) · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `offset` `-8px` độ dịch khi đóng (menu người dùng `-10px`) · `scale` `0.82` tỉ lệ thu khi đóng · `itemDuration` `0.2s` thời lượng mục menu hiện ra · `stagger` `22ms` độ trễ giữa các mục menu liền kề · `enter` `mcsog-ue-menu-in` · `leave` `mcsog-ue-menu-out` · `leaveDuration` `0.2s` (menu người dùng `0.22s`, menu thêm `0.16s`) |
| `msgbox` | Hộp tin nhắn thanh trên cùng (phong bì) mở/đóng, các mục tin nhắn so le | `duration` `0.44s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.22s` (thoát đóng `0.16s`) · `offset` `-10px` · `scale` `0.86` · `itemDuration` `0.2s` · `stagger` `22ms` |
| `dialog` | Hộp thoại (modal) vào/ra | `duration` `0.44s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.24s` · `enter` `mcsog-ue-dialog-in` · `leave` `mcsog-ue-dialog-out` |
| `toast` | Gợi ý nhẹ viết tay của site dùng khi lùi (khi tắt nâng cao giao diện / vendor tải thất bại) vào/ra. Gợi ý nhẹ sau khi bật nâng cao giao diện là `GlassToaster` chính thức, việc xuất hiện / rời đi / mở rộng do spring / transition của chính thành phần điều khiển, không đi qua các biến CSS này | `duration` `0.56s` · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `leaveDuration` `0.2s` · `enter` `mcsog-ue-toast-in` · `leave` `mcsog-ue-toast-out` |
| `select` | Menu thả xuống của bộ chọn tùy biến cho `<select>` gốc (trình duyệt như Chrome hỗ trợ `appearance: base-select`) | `duration` `0.4s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `leaveDuration` `0.2s` · `offset` `-8px` · `scale` `0.92` |
| `checkbox` | Hộp kiểm co lại khi nhấn, nảy khi tích | `duration` `0.34s` (nảy khi tích) · `easing` `cubic-bezier(0.22, 1, 0.36, 1)` · `pressDuration` `0.22s` · `pressEasing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressScale` `0.86` · `pop` `mcsog-ue-check-pop` |
| `switch` | Chuyển cảnh CSS của con trượt công tắc ở trang cài đặt (công tắc gốc khi tắt kính lỏng). Khi bật kính lỏng sẽ dùng `GlassSwitch` chính thức, độ đàn hồi do spring của thành phần canvas điều khiển | `duration` `0.42s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `tabs` | Thanh chỉ báo sáng của thẻ tab phân đoạn | `duration` `0.5s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| `button` | Phản hồi khi di chuột và nhấn của nút / nút biểu tượng | `duration` `0.32s` · `easing` `cubic-bezier(0.34, 1.56, 0.64, 1)` · `pressDuration` `0.1s` · `hoverLift` `1px` · `hoverScale` `1.02` (nút biểu tượng `1.04`) · `pressScale` `0.95` (nút biểu tượng `0.9`) |
| `bottomNav` | Điều hướng dưới cùng: hoạt ảnh vào/ra bản gốc ở màn hình hẹp (khi tắt nâng cao giao diện); khi bật nâng cao giao diện và tắt kính lỏng (thanh dưới mờ) thì con trượt `.bar-glide`, quả cầu tan chảy `.bar-goo` và chuyển cảnh chiều cao thanh. Thấu kính / quả cầu tan chảy của kính lỏng WebGL do động cơ kết xuất bên trong thành phần điều khiển, không đi qua biến CSS | `duration` (con trượt / vào ra bản gốc) · `easing` · `gooDuration` (quả cầu tách / hợp, mặc định `0.5s` / `0.4s`) · `heightDuration` (chiều cao thanh `0.16s`) |

| `glass` | Thành phần kính lỏng (chính thức `GlassToaster` / `GlassTabBar` và các tham số quang học chủ đề có thể điều chỉnh): `tint` / `blur` / `darkBorderAlpha` của toast; còn lại là tỉ lệ khúc xạ / tán sắc / mài mờ | `tint` `0.6` (sắc phủ 0–1) · `blur` `10.25` (px, làm mờ) · `refraction` `1` · `dispersion` `0.12` (toast mặc định dùng `0` theo thành phần, đây là biến thống nhất) · `bendDepth` `0.7` · `bendCurve` `12` · `saturation` `1.5` · `frostMix` `0.89` · `frostEdge` `1.15` · `darkBorderAlpha` `0.22` (độ trong suốt của đường viền trong kính tối, site hạ `.79` của thượng nguồn xuống `.22` để tránh đường trắng sáng lộ ra khi chồng lớp tối) |

**Kiểu giá trị** (không hợp lệ sẽ bị bỏ qua):

| Kiểu | Cách viết | Ví dụ |
|---|---|---|
| Thời lượng (`*Duration`, `duration`, `stagger`) | Số + `ms` hoặc `s` | `"460ms"`, `"0.44s"` |
| Đường cong (`easing`, `*Easing`) | `ease` / `ease-in` / `ease-out` / `ease-in-out` / `linear` / `cubic-bezier(x1, y1, x2, y2)` | `"cubic-bezier(.34,1.56,.64,1)"` |
| Độ dài (`offset`, `hoverLift`) | Số + `px` / `rem` / `em` / `%`, có thể âm | `"-14px"`, `"8px"` |
| Tỉ lệ (`scale`, `pressScale`, `hoverScale`) | Số (hoặc chuỗi số), giá trị tuyệt đối ≤ 20 | `0.9`, `1.04` |
| Tên keyframe (`enter`, `leave`, `pop`) | Bắt đầu bằng chữ cái / gạch dưới, chỉ `A-Z a-z 0-9 _ -` | `"my-drop-in"` |

### 10.4 Ví dụ: đổi bộ hoạt ảnh thả xuống cho một chủ đề

`theme/MyTheme/motion.json`:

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

Hiệu quả: sau khi chuyển sang chủ đề này (cookie `mcsog_theme=MyTheme`), menu ngôn ngữ / người dùng / plugin / thêm trên thanh trên cùng mở bằng đường cong vượt mục tiêu 560ms, bật vào từ -16px / tỉ lệ 0.92 (trước đây 0.44s, -8px, 0.82), mỗi mục menu hiện ra cách nhau 36ms; hộp kiểm nhấn co còn 0.78, nảy khi tích 420ms; gợi ý nhẹ vào 0.72s, rời đi 260ms. Chuyển về `Default` sẽ lập tức khôi phục hoạt ảnh mặc định, không ảnh hưởng lẫn nhau.

### 10.5 Keyframe tùy chỉnh (enter / leave / pop)

`enter`, `leave`, `pop` chỉ chấp nhận **tên keyframe**, `@keyframes` do chủ đề tự định nghĩa trong bất kỳ tệp kiểu nào (khuyến nghị `css/motion.css`, nó cũng tải sau như các tệp kiểu khác của chủ đề). Ví dụ cho menu thả xuống dùng hiệu ứng «trượt vào từ bên trái + nảy lại» của chủ đề:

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

`enter` / `leave` hiện chỉ tác dụng lên `animation` của menu «Thêm» trên thanh trên cùng và menu plugin; chuyển ngôn ngữ, menu người dùng, hộp tin nhắn do `transition` điều khiển (không có tên keyframe riêng), điều chỉnh bằng `duration` / `easing` / `offset` / `scale`. Nếu keyframe không được định nghĩa, hoạt ảnh vào của phần tử tương ứng sẽ không phát (nội dung vẫn hiển thị bình thường); thiết lập tắt hoạt ảnh bằng `prefers-reduced-motion` vẫn ưu tiên hơn các giá trị này như thường lệ.

### 10.6 Biến CSS tương đương (nâng cao)

Mỗi trường của `motion.json` chính là một thuộc tính CSS tự định nghĩa, quy tắc đặt tên: `--mcsog-ue-<phần>-<trường>`, **tên phần và tên trường chuyển từ camelCase sang gạch ngang** (`itemDuration` → `item-duration`, `bottomNav` → `bottom-nav`):

```
--mcsog-ue-dropdown-duration: 560ms;
--mcsog-ue-dropdown-easing: cubic-bezier(0.22, 1.4, 0.36, 1);
--mcsog-ue-dropdown-item-duration: 260ms;
--mcsog-ue-msgbox-offset: -14px;
--mcsog-ue-checkbox-press-scale: 0.78;
--mcsog-ue-bottom-nav-goo-duration: 0.6s;
```

Các biến không thuộc `bottomNav` cũng có thể viết trực tiếp trong `css/tokens.css` của chủ đề (`:root { … }`); quy tắc ghi đè của `bottomNav` chỉ kích hoạt khi chủ đề có `motion.json` (site sẽ thêm `data-mcsog-motion="1"` vào `<html>`), tránh ảnh hưởng nhầm đến hoạt ảnh thanh dưới do chủ đề tự viết trong `motion.css`. Sau khi chủ đề khai báo `motion.json`, site sẽ xuất trong HTML:

```html
<html … data-mcsog-motion="1">
<style data-mcsog-motion="1">:root{--mcsog-ue-dropdown-duration:560ms;…}</style>
```

Sau khi `motion.json` được cập nhật, khóa bộ nhớ đệm HTML của trang có `?v=` sẽ thay đổi theo dấu vân tay tệp (thời gian sửa + kích thước), không cần tự xóa bộ nhớ đệm shell; các tệp CSS của riêng chủ đề vẫn là bộ nhớ đệm dài hạn immutable, khi sửa tệp chứa `@keyframes` hãy xóa một lần `var/cache/shell-*.html*` hoặc đợi bộ nhớ đệm hết hạn (xem trước chủ đề cục bộ không có bộ nhớ đệm, lưu xong nhập lại là được).

### 10.7 Gói chủ đề ghi đè thành phần kính lỏng, bề mặt thả xuống và điều khiển cài đặt

**Hành vi mặc định (bật nâng cao giao diện)**

| Thành phần | Bật kính lỏng (`html[data-mcsog-ui-glass="1"]`) | Tắt kính lỏng |
|---|---|---|
| Menu thả xuống trên thanh trên cùng (ngôn ngữ / chủ đề / người dùng / thêm / plugin) | **Nền thẻ chủ đề đặc** `var(--mcsog-bg-card)`, không trong suốt, không `backdrop-filter`; giữ toàn bộ hoạt ảnh mở / đóng / so le của nâng cao giao diện | Như bên trái (giống khi bật kính lỏng) |
| Hộp tin nhắn | **Nền thẻ chủ đề đặc** `var(--mcsog-bg-card)`, không trong suốt, không `backdrop-filter`; giữ toàn bộ hoạt ảnh mở / đóng / so le của nâng cao giao diện | Nền mờ của nâng cao giao diện (`--mcsog-ue-frost-bg` + `blur(18px) saturate(1.5)`) |
| Gợi ý nhẹ (toast) | `GlassToaster` của LiquidGlass-Vue chính thức (`https://www.shenduzhiyou.com/components/toast`): `GlassLayer` của từng cái đi qua khúc xạ / tán sắc WebGL; biểu tượng trạng thái phía trước đổi sang sprite `mcsog-icon` của `icon.js` của site (thành công `check`, thất bại `x`, cảnh báo `alert-circle`, thông tin `info`; trạng thái tải dùng `.mcsog-toast__spinner` của site), màu lấy từ token trạng thái | Cùng `GlassToaster` chính thức đó ở chế độ mờ lùi (`blur(10.25px) saturate(1.5)`, không tạo WebGL) |
| «Chu kỳ sao lưu» đồng bộ đám mây (`.mcsog-cloud-cycles`) | Đổi sang `GlassTabs` ngang chính thức (`SegmentedControl` + `GlassTravelLens`, cùng một vendor / cùng một `GlassEngine`); mục đang chọn sáng = `--mcsog-brand-lime`, chữ lấy `--mcsog-on-lime` (lùi `#1B1B1B`) | Giữ nhóm nút gốc của site (không đổi DOM) |
| Công tắc trang cài đặt `.mcsog-settings__switch` (giao diện / plugin / AI / nhà phát triển / lịch sử / thông báo / đồng bộ đám mây / hộp thoại cấu hình plugin) | Đổi sang `GlassSwitch` chính thức (`@ui-sdk/vue/switch` + trình kết xuất điều khiển dùng chung), màu nhấn do `--mcsog-ue-switch-accent` quyết định. Nút gốc vẫn ở lại DOM (`.mcsog-ue-control-original`, ẩn) đảm nhận trạng thái và lối vào click của site, thay đổi thuộc tính tự động đồng bộ ngược về điều khiển kính | Giữ công tắc gốc của site (chuyển cảnh CSS đi qua `switch.*` của `motion.json`) |
| Công tắc công cụ Spark `.mcsog-spark-switch` (`label > input[type=checkbox] + .mcsog-spark-switch-slider`) | Cũng đổi sang `GlassSwitch` chính thức: ẩn rãnh gốc `.mcsog-spark-switch-slider` (`.mcsog-ue-control-original`), giữ `input` do React điều khiển làm đầu vào trạng thái và sự kiện; bấm công tắc kính sẽ gọi `input.click()`, thay đổi `input.checked` tự động đồng bộ ngược về điều khiển kính | Giữ công tắc gốc của site (chuyển cảnh CSS đi qua `switch.*` của `motion.json`) |
| Mọi thanh trượt đơn gốc `input[type="range"]` (độ trong suốt thanh dưới `#mcsog-ue-opacity-range`, trường slider của trình tạo lệnh `.mcsog-tool-input`…) và mọi `.mcsog-preview__dual` hai điểm (cấu hình plugin `data-cfg-thumb=low/high`, `[data-mcsog-preview-min]` / `[data-mcsog-preview-max]` của công cụ xem trước litematic, mọi loại vùng chứa tương tự có hai range) | Đổi sang `GlassSlider` chính thức (`@ui-sdk/vue/slider` + canvas thấu kính, tham số quang học mặc định `restFrost 1` / `lensScale 1` / `refraction 37` / `dispersion 0.12` / `rimIntensity 0.55`; điều khiển của site thống nhất `size:"sm"` (nhỏ hơn bản gốc md một bậc: rãnh 12→8px, vùng rãnh 33.5→25px, đầu tròn 49.5→33px)), màu nhấn do `--mcsog-ue-slider-accent` quyết định; loại hai điểm kết xuất thành hai GlassSlider trên-dưới (cận dưới / cận trên, cấu hình plugin đọc `aria-label` gốc, litematic dùng cận dưới / cận trên + số đọc). **Hướng: đoạn đã lấp của thanh cận dưới (low / min) trải từ vị trí con trượt sang đầu phải (tức từ phải sang trái, hướng về cận trên; phần mở rộng cục bộ của GlassSlider `fillFrom:"end"`), cận trên (high / max) giữ trải từ đầu trái đến con trượt (`fillFrom:"start"`); trạng thái kéo / trạng thái tiêu điểm / bản lùi CSS khi không có WebGL cũng phản chiếu tương ứng. Giá trị và ngữ nghĩa tương tác của hai loại nguồn không đổi.** Khi kéo ghi ngược vào input gốc ẩn và phát `input` (sau khi dừng tay khoảng 140ms thì bù `change`); script của site thay đổi lập trình `min/max/step/value/disabled` (tải / xóa litematic, đặt trước lệnh…) được đồng bộ ngược về thanh trượt kính bởi vòng thăm dò 130ms; litematic giữ hành vi gốc «kéo qua đầu bên kia sẽ đẩy đầu kia đi theo», còn cấu hình plugin thì kẹp lại ở đầu kia | Giữ điều khiển của site: range gốc (độ trong suốt thanh dưới là range tùy chỉnh màu chủ đề của vòng trước: `appearance:none`, rãnh 6px + phần lấp màu xanh chủ đề / con trượt tròn), loại hai điểm giữ nguyên `.mcsog-preview__dual` gốc |

**Biến và selector chủ đề có thể ghi đè** (viết vào `theme/<ID>/css/ui-enhance.css`, tệp này tải sau tệp cùng tên của chủ đề mặc định; cũng có thể viết cùng tên biến trong `css/tokens.css`):

| Biến / selector | Mặc định | Tác dụng |
|---|---|---|
| `--mcsog-ue-switch-accent` | Sáng / tối thống nhất `var(--mcsog-brand-lime, #C8EB21)` (màu chủ đề lime của site) | Màu nhấn rãnh bật, vòng tiêu điểm, màu lùi CSS khi không có WebGL của canvas `GlassSwitch`; gói chủ đề có thể ghi đè biến này (như `#e83e8c`), đổi `--mcsog-brand-lime` điều khiển cũng sẽ theo |
| `--mcsog-ue-slider-accent` | Sáng / tối thống nhất `var(--mcsog-brand-lime, #C8EB21)` (màu chủ đề lime của site) | Đoạn đã lấp, vòng tiêu điểm, màu lùi khi không có WebGL của `GlassSlider` (độ trong suốt + hai điểm + range thông dụng); gói chủ đề có thể ghi đè biến này, đổi `--mcsog-brand-lime` điều khiển cũng sẽ theo |
| `--mcsog-ue-dropdown-solid-bg` | `var(--mcsog-bg-card)` | Nền đặc của menu thả xuống trên thanh trên cùng (và hộp tin nhắn khi bật kính lỏng); có thể đổi sang màu thẻ không trong suốt của riêng chủ đề |
| `--mcsog-ue-glass-tint` `--mcsog-ue-glass-blur` `--mcsog-ue-glass-refraction` `--mcsog-ue-glass-dispersion` `--mcsog-ue-glass-bend-depth` `--mcsog-ue-glass-bend-curve` `--mcsog-ue-glass-saturation` `--mcsog-ue-glass-frost-mix` `--mcsog-ue-glass-frost-edge` `--mcsog-ue-glass-dark-border-alpha` | Tương ứng `glass.*` của `motion.json` (mặc định 0.6 / 10.25 / 1 / 0 / 0.7 / 12 / 1.5 / 0.89 / 1.15 / 0.22) | Tham số quang học của `GlassLayer` / `GlassToaster` chính thức (tint / blur / đường viền trong tối của toast được đọc thời gian thực; lớp kính của menu đã bỏ) |
| `--mcsog-ue-frost-bg` `--mcsog-ue-frost-blur` `--mcsog-ue-frost-ring` | Nền thẻ 64% (tối 70%) / 18px / trắng 50% (tối 14%) | Bề mặt hộp tin nhắn (và thả xuống `select`) khi tắt kính lỏng |
| `.mcsog-ue-switch-host` / `.mcsog-ue-slider-host` / `.mcsog-ue-range-host` / `.mcsog-ue-dual-host` / `.mcsog-ue-dual-row` | — | Phần tử bao bọc điều khiển chính thức (`.mcsog-ue-range-host` dùng cho mọi `input[type=range]` khác, mặc định `flex:1 1 160px; width:100%`); chủ đề có thể đổi kích thước, khoảng cách, căn lề ở đây (bên trong điều khiển chính thức do canvas + kiểu Tailwind của vendor quyết định) |
| `.mcsog-ue-toast__icon` (và `--success/--error/--warning/--info/--loading`) | Token trạng thái của site `--mcsog-state-ok/warn/danger/info` (cảnh báo trộn với `--mcsog-text-1` để tăng khả năng đọc ở màu sáng) | Kích thước / màu của biểu tượng phía trước toast (sprite của site); bên trong `loading` là `.mcsog-toast__spinner` |
| `.mcsog-ue-cloud-tabs` / `.mcsog-ue-cloud-tabs__highlight` | Vỏ `--mcsog-bg-sunk` + viền trong `--mcsog-line-2`; sáng `--mcsog-brand-lime` | Giao diện `GlassTabs` chính thức của chu kỳ sao lưu đồng bộ đám mây; chữ đang chọn `--mcsog-on-lime` (lùi `#1B1B1B`) |
| `motion.json` `glass.*` | Xem §10.3 | Ghi vào `--mcsog-ue-glass-*` của `:root` (`tint` `blur` `refraction` `dispersion` `bendDepth` `bendCurve` `saturation` `frostMix` `frostEdge` `darkBorderAlpha`), do `Theme::motionStyle()` xuất ra |

Ví dụ: đổi màu nhấn của công tắc / thanh trượt sang đỏ hồng, nền đặc thả xuống sang xanh xám đậm, và hạ đường viền toast tối:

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

Ghi chú:
- Sau khi chủ đề chuyển về `Default`, các biến và lớp bao bọc trên đều trở về mặc định; màu bên trong thành phần chính thức (ví dụ thấu kính trắng của thanh trượt, rãnh kính của `GlassSwitch`) đến từ token sáng / tối tích hợp trong vendor, `color` được chèn bởi biến màu nhấn trên, **chỉ thay màu chủ đề, không thay đổi tham số quang học gốc**.
- Công tắc / thanh trượt ở trang cài đặt chỉ bị thay thế khi `html[data-mcsog-ui-enhance="1"][data-mcsog-ui-glass="1"]` đồng thời đúng; tắt kính lỏng sẽ hủy tất cả `GlassSwitch` / `GlassSlider` và khôi phục điều khiển gốc của site; khi tắt nâng cao giao diện thì ngay cả `glass-controls.js` cũng không tải, site không thay đổi gì.
- `toast.*` / `switch.*` cũ của `motion.json` vẫn dùng cho bản lùi viết tay / chuyển cảnh công tắc gốc khi tắt nâng cao giao diện, không còn điều khiển `GlassToaster` / `GlassSwitch` chính thức.
- Ghi đè diện mạo gợi ý nhẹ: hiện bên trong `#mcsog-lg-toast-host` gốc là thành phần chính thức, chủ đề có thể ghi đè bằng biến CSS `--mcsog-ue-glass-*` hoặc CSS nhắm vào `#mcsog-lg-toast-host [data-slot="toast"]`; `.mcsog-ue-toast__icon*` trong `ui-enhance.css` điều khiển màu sắc kích thước biểu tượng.

---

### 10.8 Tắt chuyển động dựng sẵn và dùng animation của riêng bạn (off)

Nếu giao diện muốn **bỏ hẳn** chuyển động của phần UI enhance cho một bộ phận và dùng animation của riêng mình, hãy viết `"off": true` trong bộ phận đó:

```json
{
  "version": 1,
  "parts": {
    "button": { "off": true },
    "dropdown": { "off": true }
  }
}
```

`off` áp dụng cho mọi bộ phận chuyển động (`dropdown` `msgbox` `dialog` `toast` `select` `checkbox` `switch` `tabs` `button` `bottomNav`); `glass` với `"off": true` **vô hiệu hóa kính lỏng cho giao diện này**: trang không bật kính lỏng WebGL (thanh dưới, toast, công tắc / thanh trượt, GlassTabs đều quay về kiểu CSS mờ, `<html>` có thêm `data-mcsog-motion-off="glass"`); khi không có `off`, `glass.*` vẫn là tham số quang học của kính lỏng. Với bộ phận được đánh dấu `off`, trang ghi toàn bộ biến chuyển động của bộ phận đó thành giá trị "không chuyển động" — thời lượng `0s`, easing `linear`, độ lệch `0px`, tỉ lệ `1`, keyframe `none` — nên các transition / keyframe dựng sẵn không còn chạy; `off` được ưu tiên hơn mọi trường khác trong cùng bộ phận.

Riêng bộ phận `button` (phản hồi hover / nhấn của `.mcsog-btn`, `.mcsog-icon-btn`, `.mcsog-locale-switch__toggle`, `.mcsog-user-menu__trigger`), ngoài các giá trị trung tính trên, trang còn ghi `data-mcsog-motion-off="button"` lên `<html>`; các quy tắc button trong bảng kiểu enhance được giới hạn bằng `:not([data-mcsog-motion-off~="button"])` nên **không còn khớp nữa**, và giao diện có thể tự viết animation nút của mình mà không phải cạnh tranh độ ưu tiên:

```css
/* theme/MyTheme/css/motion.css */
.mcsog-btn:active { transform: scale(0.86) rotate(-1deg); }
.mcsog-icon-btn:hover { transform: translateY(-2px) rotate(-3deg); }
```

Các quy tắc của bộ phận khác (`dropdown` `dialog` …) vẫn khớp nhưng chỉ cho giá trị trung tính (`transform: scale(1)`, thời lượng 0); để ghi đè chúng trong bảng kiểu của giao diện, hãy dùng bộ chọn có độ ưu tiên ngang hoặc cao hơn quy tắc enhance, ví dụ `html[data-mcsog-ui-enhance="1"] .mcsog-tabs__ink { transition: none }`.

Giao diện nhập cục bộ (Tùy chọn nhà phát triển → Gói giao diện cục bộ) cũng hỗ trợ `off` khi xem trước trong trình duyệt; quay lại `Default` hoặc xoá `off` sẽ khôi phục chuyển động dựng sẵn ngay lập tức.

## 11. Gỡ lỗi

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| Chủ đề không xuất hiện trong danh sách | Thiếu `theme.json` hoặc lỗi cú pháp JSON | `php -r 'json_decode(file_get_contents("theme/X/theme.json"),true);'` |
| Nhấp vào không thay đổi | Bộ nhớ đệm trang chưa xóa | Xóa `var/cache/shell-*.html*` |
| Kiểu không có hiệu lực | Tên tệp / đường dẫn sai, hoặc thiếu tệp phụ thuộc phía trước | Xem `/assets/theme/<ID>/css/xxx.css` có trả 200 không |
| Phông chữ không đổi | Trong `fonts.css` viết đường dẫn tuyệt đối | Bắt buộc dùng `url('../fonts/...')` |
| Biểu tượng trống | Trong sprite không có `symbol id` đó | Bổ sung, hoặc xóa `icons/hmos.svg` để dùng biểu tượng dùng chung |
| Chế độ tối chói mắt | `tokens.css` chỉ viết `:root` | Bổ sung `[data-theme="dark"]` |
| Chữ Trung Quốc hiển thị thành ô vuông | Phông chữ không bao phủ glyph chữ Hán | Cung cấp riêng tệp phông `-subset` cho chữ Hán và khai báo trong `unicode-range` |

Xem đầu ra thực tế của một chủ đề:

```bash
curl -s -H "Cookie: mcsog_theme=MyTheme" https://mcsog.ndpreforged.com/ \
  | grep -oE '/assets/theme/[^/]*/css/[^"]*'
```

---

## 12. Danh sách kiểm tra

Trước khi phát hành một chủ đề hãy xác nhận từng mục:

- [ ] Tên thư mục khớp với `id` trong `theme.json`
- [ ] `name` và `description` đủ bảy ngôn ngữ
- [ ] `tokens.css` đồng thời có `:root` và `[data-theme="dark"]`
- [ ] Nếu có `motion.json`: tên trường, kiểu giá trị hợp lệ; các keyframe `enter` / `leave` / `pop` được dùng đã định nghĩa trong CSS của riêng chủ đề; chuyển về `Default` hoạt ảnh khôi phục mặc định
- [ ] `fonts.css` dùng đường dẫn tương đối `url('../fonts/...')`
- [ ] Biểu tượng được dùng đều có `symbol` tương ứng trong `icons/hmos.svg`
- [ ] Đã xem ở cả hai chế độ **sáng** và **tối**: trang chủ, trang tài liệu, trang tải xuống, trang cài đặt, trang công cụ
- [ ] Đã xem điều hướng và thẻ ở chiều rộng di động (≤768px)
- [ ] Chuyển về `Default` mọi thứ bình thường (chứng minh không làm ô nhiễm tài nguyên dùng chung)
- [ ] Tệp nén đóng gói chủ đề không cần thư mục lồng nhau, đặt trực tiếp tệp chủ đề ở thư mục gốc của tệp nén là được
