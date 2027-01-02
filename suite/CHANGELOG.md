# Changelog

Mọi thay đổi của Suite design system, mới nhất ở trên. Ghi thay đổi vào **Unreleased** khi làm, chia theo *Breaking*, *Added*, *Changed*, *Deprecated*, *Fixed*.

## [Unreleased]

## [0.28.1] — 2027-01-01

### Fixed
- `.s-kpi__delta` không có `--up`, `--down` thì thẳng hàng với con số phía trên. Trước đây lùi vào 8px dù không có nền màu.

## [0.28.0] — 2027-01-01

### Added
- `.s-chart`: khung biểu đồ cho `<svg>` do app vẽ, gồm `__grid`, `__axis`, `__line`, `__area`, `__dot`, `__cross` và `__tip` (hộp số khi rê chuột).
- `.s-series-1` … `.s-series-6`: màu của một chuỗi dữ liệu, lấy từ `chart-1` … `chart-6`. Màu đi theo đối tượng, không theo thứ hạng. Chữ không dùng màu này.
- `.s-legend`, `.s-key`: chú giải và vạch màu cạnh tên chuỗi.
- `.s-bars`: danh sách thanh ngang, tên ở trên, số ở bên phải.

## [0.27.0] — 2026-12-30

### Added
- `.s-sidebar__scroll`: bọc quanh `nav.s-nav` để chỉ menu cuộn, logo và chân sidebar đứng yên. Không dùng thì cả sidebar cuộn như trước.
- `.s-sidebar__toggle`: nút tròn thu gọn sidebar, nằm trên mép phải, ngang hàng logo. Chỉ hiện từ 1024px.

## [0.26.0] — 2026-12-29

### Added
- `.s-topbar__search`: nút tìm kiếm trên topbar từ 1024px, trông như ô nhập, mở hộp tìm. Từ 1024px đến 1279px chỉ có icon và phím tắt. Dưới 1024px ẩn.
- `.s-command`: hộp tìm (thêm vào `.s-dialog`), gồm `__search`, `__input`, `__list` và `.s-option` có `__label`, `__place`. Con trỏ luôn ở ô nhập, phím mũi tên đổi `.is-active`. Dưới 768px là bottom sheet như mọi dialog.

## [0.25.1] — 2026-12-28

### Fixed
- `.s-doc__logo` có nền trắng khi tờ `.s-doc` lấy màu của theme (màn hình hẹp dưới 840px). Trước đây logo chữ tối, nền trong suốt không đọc được ở theme tối. Bản in và PDF không đổi.

## [0.25.0] — 2026-12-28

### Added
- `.s-color`: ô chọn màu, gồm ô màu của trình duyệt (`.s-color__well`) và ô gõ mã bên cạnh. `.is-empty` khi chưa chọn màu. `.s-swatch`: chấm màu nhỏ trong dòng chữ. Dùng ở trang cài đặt "Logo và giao diện".

## [0.24.0] — 2026-12-28

### Added
- `dist/branding-cases.json` (export `@suite/design-system/branding-cases.json`): ca mẫu cho giao diện khách hàng tự chọn (màu chính, màu nhấn, bo góc, font) trên mọi theme, hai chế độ. Mỗi ca ghi các token suy ra và tỉ lệ tương phản theo thứ tự `contract.contrast`. Máy chủ của app viết lại thuật toán bằng C# và so với file này.
- `tokens/base.json` → `branding`: ba mức bo góc (`small`, `medium`, `large`) và ba font khách hàng được chọn.
- `dist/tokens.json` có thêm `contract`.

### Fixed
- Màu chính suy ra cho kiểu glass: chữ thương hiệu (`primary-text`, `focus`) được kiểm trên nền nhạt trong suốt thật, không phải nền đặc. Trước đây khoảng 13% màu, gồm đỏ và cam, không qua được kiểm tra tương phản ở chế độ sáng. Các theme đang có không đổi giá trị nào.

## [0.23.0] — 2026-12-28

### Added
- `.s-logo-well`: ô xem logo đã tải lên, luôn trên nền trắng, hoặc nền tối với `--dark`, không đổi theo chế độ sáng tối của trang. `--sm` cho ô trong bảng. Dùng ở trang cài đặt "Logo và giao diện".

## [0.22.0] — 2026-12-28

### Added
- Logo của khách hàng: `.s-brand__logo` thay chữ cái và tên trong `.s-brand` (kèm `.s-brand--logo`) và `.s-auth__brand`; `.s-brand__mark--image` cho biểu tượng vuông, hiện khi sidebar thu gọn; `.s-brand__logo--plate` đặt nền trắng dưới logo không có bản cho nền tối. Ảnh ngang, vuông hay dọc đều giữ tỉ lệ.
- `.s-doc__logo`: logo ở đầu phần bên bán của giấy tờ, tối đa 60 × 18 mm. Giấy tờ không có logo: không đổi.
- Theme có trường `selectable`: `true` thì khách hàng được tự chọn (`default`, `classic`, `civic`). Không kế thừa theo `extends`, mặc định `false`, nên theme làm riêng cho một khách không lộ ra cho khách khác. Có trong `dist/tokens.json`.

## [0.21.0] — 2026-12-25

### Added
- `.s-doc__sign-box`: ô trống 70 × 30 mm trong `.s-doc__sign`, dành cho chữ ký số. Họ tên (`span`) và chức vụ (`p`) của người ký nằm ngay dưới ô. Tiêu đề, ô và người ký luôn nằm trên cùng một trang. Giấy tờ không có ô này: không đổi.

## [0.20.2] — 2026-12-24

### Fixed
- `.s-btn--link` xuống dòng được: tên dài trong link không còn làm trang trên điện thoại rộng hơn màn hình.

## [0.20.1] — 2026-12-24

### Fixed
- `.s-doc.s-print-page` (nhiều giấy tờ trong một bản in) chừa 2 mm phía trên khi in: dấu của tiêu đề chữ hoa tiếng Việt không còn lem xuống đáy trang trước.

## [0.20.0] — 2026-12-23

### Added
- `dist/document.css` (export `@suite/design-system/document.css`): CSS độc lập cho giấy tờ dựng ngoài ứng dụng (server tạo PDF). Gồm các token sáng cần dùng của theme `default`, `.s-doc` và quy tắc in; không có theme khách hàng, shell hay script. Khổ A4, số trang dạng `1/3` ở góc dưới bên phải. Trang dùng file này tự khai `@font-face`.
- `demo/document.html`: báo giá 48 dòng, in ra 3 trang A4.

### Changed
- `.s-doc` khi in: dòng bảng thuế không bị cắt đôi; phần tổng tiền, số tiền bằng chữ và chữ ký không đứng một mình ở đầu trang mới.

## [0.19.0] — 2026-12-22

### Added
- `.s-nav-product` (`.s-nav-product__head`, `__name`, `__body`, `__items`): mỗi sản phẩm là một section của sidebar. Section đang mở có `.is-open`; đóng thì danh sách mục co lại có chuyển động (tắt khi `prefers-reduced-motion`) và ẩn với bàn phím. Trong rail, đầu section chỉ còn ô sản phẩm.
- `.s-product-tile--xs`: ô sản phẩm 24px cho đầu section.

## [0.18.2] — 2026-12-19

### Added
- `.s-textarea--tall`: ô soạn nội dung chính của trang, cao 400px (màn hình thấp: 60% chiều cao), vẫn kéo to nhỏ được.

## [0.18.1] — 2026-12-19

### Fixed
- Khi cuộn trang, `.s-topbar` và `.s-sidebar` dính sát mép trên màn hình, góc trên vuông lại. Trước đây chúng dính cách mép `--shell-inset`, nội dung trang lộ ra ở khe phía trên topbar. Khi chưa cuộn vẫn nổi như cũ.

## [0.18.0] — 2026-12-18

### Added
- `.s-select--labelled` (`.s-select__text`): ô lọc có icon, nhãn nhỏ và giá trị nằm trong cùng một ô. `.s-filter-bar--labelled` đưa ô tìm và nút về cùng chiều cao.
- `.s-input-group__action`: nút nằm trong ô nhập, ở cuối (xóa ô tìm).
- `.s-btn--soft`, `.s-btn--danger-soft`: nút nền nhạt cho thao tác hàng loạt.
- `.s-bulk-bar`: thanh giữa bộ lọc và bảng, gồm số dòng đang chọn, thao tác và `.s-pager--compact` (khoảng đang hiện, ‹ trang ›).
- `.s-cell--media`, `.s-thumb`: ô bảng có ảnh thu nhỏ, tiêu đề tối đa hai dòng. `tr.is-active`: dòng đang mở cạnh bảng.
- `.s-service`, `.s-service-group`: dấu hiệu của dịch vụ ngoài (Facebook, YouTube) theo màu của họ, không theo theme.
- `.s-popover--info` (`.s-popover__title`, `.s-popover__row`): popover chỉ để đọc.
- `.s-page-head__lead`, `.s-page-head__icon`: ô icon trước tên trang.
- `.s-beside` (`.s-beside__main`, `.s-beside__aside`): danh sách và bản ghi đang mở nằm cạnh nhau từ 1440px; hẹp hơn thì mở bằng `.s-drawer`.

- `.s-badge` chứa `.s-service`: nhãn tên dịch vụ có dấu hiệu đứng trước, chữ rõ hơn nhãn thường.
- `.s-dl > .s-span-all`: mục dài (địa chỉ, ghi chú) chiếm cả hàng.

### Fixed
- `.s-card__title`, `.s-card__sub`: chuỗi dài không có dấu cách (Client ID, địa chỉ) xuống dòng trong thẻ, không tràn ra ngoài.
- Bảng dạng thẻ (`.s-table--stack`): dòng đang chọn tô màu cả thẻ, không còn tô từng ô.

## [0.17.0] — 2026-12-17

### Added
- `.s-check-group`: nhóm lựa chọn (radio, checkbox), mỗi lựa chọn một `.s-check`, xếp dọc cách nhau `--space-2`. `.s-check-group--inline` xếp thành hàng, cách nhau `--space-5`, hết chỗ thì xuống hàng. Trước đây các `.s-check` (inline-flex) đặt cạnh nhau bị dính chữ.

## [0.16.0] — 2026-12-11

### Added
- `.s-filters`: nhóm ô lọc có nhãn (`.s-field`) trong `.s-filter-bar__filters`. Trên thanh lọc các ô xếp một hàng, mỗi ô 10rem đến 15rem, hết chỗ thì xuống hàng; trong bottom sheet (`.s-dialog`) các ô xếp dọc, rộng hết khung. Ô chứa khoảng ngày (`.s-date-range`) rộng gấp đôi; ô đánh dấu (`.s-check`) đứng thẳng hàng đáy với các ô khác.
- `.s-popover--fill`: popover rộng bằng overlay pane (pane lấy độ rộng của nút chọn). Dùng cho select.
- `.s-popover__search`: ô tìm ở đầu một danh sách dài, dính ở trên khi cuộn.
- Style cho ô ngày giờ native (`.s-input[type="date"|"time"|"datetime-local"]`): giá trị canh trái (iOS canh giữa), số đều nhau, biểu tượng lịch có con trỏ tay.

### Changed
- `.s-filter-bar`: canh đáy (`align-items: flex-end`) để ô tìm không nhãn thẳng hàng với ô lọc có nhãn; ô tìm rộng tối đa 26rem; nhóm lọc không vừa bên cạnh ô tìm thì xuống hàng riêng cả nhóm (không gãy thành hai hàng bên cạnh ô tìm); khoảng cách `--space-3`.

### Fixed
- Danh sách của select hẹp hơn nút chọn: `.s-popover` co theo nội dung (220px) dù pane rộng bằng nút. Dùng `.s-popover--fill`.

## [0.15.0] — 2026-12-11

### Added
- Tài liệu giấy (`components/doc.css`): `.s-doc` vẽ một tờ A4 trên màn hình (rộng 210mm, nền trắng, chữ đen ở mọi theme) và in đúng khổ A4 (`@page { size: A4 }`). Gồm đầu trang `.s-doc__head` (bên bán `.s-doc__brand`, tiêu đề và số `.s-doc__meta`), các bên `.s-doc__parties` / `.s-doc__party`, bảng dòng `.s-doc__table` (ô số `.is-num`, đầu bảng lặp lại mỗi trang, dòng không bị cắt), tóm tắt `.s-doc__summary` với bảng thuế `.s-doc__taxes` và tổng `.s-doc__totals` (dòng tổng cuối `.is-grand`), số tiền bằng chữ `.s-doc__words`, điều khoản `.s-doc__terms`, chữ ký `.s-doc__signs` / `.s-doc__sign` và dấu chìm `.s-doc__watermark` (bản nháp; chữ đặt trong `data-mark` và vẽ bằng `::after`, nên trình đọc màn hình và kiểm tra tương phản bỏ qua). Dưới 840px tờ giấy co theo màn hình và lấy màu thẻ của theme (giấy trắng dưới thanh điều hướng kính làm chữ của thanh không đọc được), bảng cuộn ngang trong `.s-doc__scroll`; khi in vẫn là giấy trắng chữ đen. Khi in, đầu trang của app (tiêu đề, breadcrumb, nút) cạnh một `.s-doc` bị ẩn, tờ in chỉ còn tài liệu. Dùng cho bản in báo giá CRM.

### Fixed
- Chữ của live announcer (`@angular/cdk`, dùng cho toast) hiện ở cuối trang và trên bản in: `.cdk-visually-hidden` nay ẩn như `.s-sr-only`.
- Bản in có thêm một tờ trắng: `body` và `.s-shell` giữ `min-height: 100dvh` khi in, bằng đúng chiều cao tờ giấy. Khi in, chiều cao tối thiểu bỏ đi.

## [0.14.0] — 2026-12-11

### Added
- Bảng cột kéo thả (`components/board.css`): `.s-board` gồm các cột `.s-board__column` cuộn ngang, đầu cột có tên, số thẻ và dòng tổng (`.s-board__totals`), danh sách `.s-board__list` và thẻ `.s-board__card` (tiêu đề, dòng phụ, giá trị). Cột không nhận thẻ `--muted`; cột đích hẹp không có thẻ `--drop` kèm `--success`, `--danger` (thắng, thua). Trạng thái cho bàn phím: thẻ đang nhấc `.is-picked`, cột sẽ thả vào `.is-drop-target`. Có sẵn style cho class của `@angular/cdk/drag-drop` (preview, placeholder, danh sách đang nhận). Tắt chuyển động khi `prefers-reduced-motion`.

## [0.13.0] — 2026-12-06

### Added
- Bản in (`components/print.css`): khi in chỉ còn nội dung trang, bỏ sidebar, topbar, thanh điều hướng dưới, breadcrumb, nút của trang và toast; chữ đen nền trắng, không bóng, không kính; thẻ có viền mảnh và không bị cắt ngang trang.
- `.s-print-only` (chỉ hiện khi in), `.s-no-print` (không in), `.s-print-page` (mỗi phần tử bắt đầu một tờ mới, dùng cho in hàng loạt bảng kê).

## [0.12.1] — 2026-12-06

### Fixed
- Ô đầu của dòng tổng `<tfoot>` mang nền thẻ của cột dính thay vì nền hàng tiêu đề như các ô còn lại.

## [0.12.0] — 2026-12-06

### Added
- Bảng có nhóm cột: hàng đầu `<tr class="s-table__groups">` với `<th colspan>` cho từng nhóm (giữ dính khi cuộn), ô mở nhóm có `.is-group-start` để có vạch chia. Dùng cho bảng lương (thu nhập, bảo hiểm, thuế, thực nhận).
- Dòng tổng `<tfoot>` của `.s-table`: nền như hàng tiêu đề, chữ đậm, vạch trên. Ở dạng thẻ (dưới 640px) dòng tổng thành một thẻ cuối có nhãn từng ô.

## [0.11.0] — 2026-12-04

### Added
- Style preset `soft` (đặc, không kính): sidebar nổi bo tròn, card bo lớn với bóng mềm, tab dạng viên thuốc, mục menu đang chọn tô `primary-fill`, topbar nền `bg`.
- Theme `pulso` (style `soft`, mặc định sáng), dựng từ template Pulso: nền kem `#eeeeea`, chữ đen mực, chanh `#d6f163` và cam `#f2884b`, bo góc 8/13/26/32px. Chế độ sáng: nút chính đen chữ chanh, vì chanh trên nền kem không đạt 3:1 cho checkbox, vòng focus và gạch chỉ báo. Chế độ tối: nút chính chanh chữ đen. Đạt 86/86 cặp tương phản.
- `Plus Jakarta Sans` vào `fontWhitelist` (có subset tiếng Việt). Pulso gốc dùng Urbanist, không có dấu tiếng Việt.
- `new-theme --style soft` kế thừa `pulso`.
- `.s-date-range`: hai ô ngày của một khoảng nằm cùng hàng, mỗi ô nửa chiều rộng, không xuống dòng.

### Fixed
- `.s-dialog` nằm giữa màn hình trên máy tính. Trước đây preflight của Tailwind đặt `margin: 0` nên dialog dính góc trên bên trái.
- Dialog và drawer có `<form>` bọc `__body` và `__foot`: `__body` cuộn được, `__foot` luôn hiện. Trước đây form cao hơn khung và bị cắt, không cuộn được.
- Sidebar có nhiều mục: `.s-nav` không còn bị co lại, nên `.s-sidebar__foot` (nút Thu gọn) không đè lên mục menu. Sidebar cuộn như bình thường.

## [0.10.0] — 2026-12-01

### Added
- `.s-btn--xl`: nút cao tối thiểu 56px cho hành động duy nhất của một màn hình điện thoại (chấm công), không đổi theo mật độ.

### Fixed
- Trên màn hình cảm ứng (`pointer: coarse`), `.s-btn--lg` không còn bị hạ về chiều cao nút thường.
- `.s-page-actions` rỗng bị ẩn. Trên điện thoại, trang không có hành động không còn một thanh nổi trống ở đáy.

## [0.9.4] — 2026-11-30

### Fixed
- Làm sáng không bo hai góc dưới. Làm chiều không bo hai góc trên. Cạnh giữa ô là đường thẳng. Cạnh ngoài vẫn theo bo góc của ô.

## [0.9.3] — 2026-11-30

### Changed
- Khối làm sáng và làm chiều chỉ bo hai góc phía giữa ô ngày. Cạnh sát viền ô đi theo bo góc của ô.

## [0.9.2] — 2026-11-30

### Fixed
- Nghỉ công ty kẻ sọc `accent` thay vì ô đặc. Theme mặc định có `accent` và `danger` cùng tông ấm, hai ô đặc trông như một màu.

## [0.9.1] — 2026-11-30

### Fixed
- Làm sáng và làm chiều là một khối `primary` chiếm đúng nửa ô (trên hoặc dưới), nằm sau số ngày. Không còn dải màu cắt ngang đỉnh ô.
- Làm bù dùng viền `success` kín ô. Bỏ bóng lồng bên trái, vì trên góc bo nó thành hình lưỡi liềm.

## [0.9.0] — 2026-11-30

### Added
- `.s-calendar__day.is-morning` và `.is-afternoon`: nửa trên hoặc nửa dưới của ô tô `primary`, để ngày làm sáng và ngày làm chiều khác nhau.
- `.s-calendar-weekform`: một hàng cho mỗi thứ, tên ngắn và bốn lựa chọn Cả ngày / Sáng / Chiều / Nghỉ.

### Changed
- Năm loại ngày trên lịch khác nhau bằng hình, không chỉ bằng nền nhạt: lễ là khối `danger`, nghỉ bù là viền `warning`, nghỉ hoán đổi là viền đứt `info`, làm bù là thanh `success` bên trái, nghỉ công ty là khối `accent`.

## [0.8.0] — 2026-11-30

### Added
- `.s-calendar--board`: ô ngày thấp hơn (2rem) khi xem cả năm bằng chuột. Ngón tay vẫn giữ `--touch-min`.
- `.s-calendar-week`: bảy ô thứ của tuần làm việc, cùng ngôn ngữ với lưới tháng (nghỉ lõm, nửa buổi có gạch `primary`).
- `.s-calendar-standard`: công chuẩn mười hai tháng, 3 cột trên điện thoại và 12 cột từ 1280px.

### Changed
- Ô ngày lễ, nghỉ bù, nghỉ hoán đổi và làm bù dùng nền `*-soft` với chữ cùng màu trạng thái, để cả năm đọc được thành khối màu. Ngày nghỉ công ty viền `accent`. Ngày ngoài tháng không giữ các nền này. Hôm nay là viền `primary`, không đổi màu chữ.
- Chú thích lịch bỏ chiều cao 44px của từng mục, vì đó không phải control.
- Thanh hành động trên điện thoại xuống dòng, mỗi nút một nửa hàng. Flex đặt trên host của nút (không chỉ `.s-btn` trực tiếp) để nút Angular co được, chữ xuống dòng trong nút. Phần nội dung chừa 148px (220px khi có thanh tab) để hai hàng nút không đè nội dung.

## [0.7.0] — 2026-11-29

### Added
- Ô lịch `.is-weekly-rest` (nền `surface-2`, chữ `muted`) và `.is-half` (gạch dưới `primary`) cho ngày nghỉ hằng tuần và ngày làm nửa buổi. Chú thích dùng cùng hai class trên `.s-calendar-legend__swatch`.
- `.s-choice`: nhóm radio một hàng cho một lựa chọn ngắn (Cả ngày / Sáng / Chiều / Nghỉ). Mục đang chọn dùng `primary-fill` và `primary-fg`.

## [0.6.0] — 2026-11-29

### Added
- Lịch năm: màu chữ cho 5 loại ngày (`.is-holiday`, `.is-compensatory`, `.is-swap-off`, `.is-makeup`, `.is-company-off`) và chú thích `.s-calendar-legend`.
- `.s-calendar--month` giữ lưới tháng trên điện thoại, khi trang tự hiện danh sách agenda bên dưới.

## [0.5.2] — 2026-11-29

### Fixed
- Mũi tên sắp xếp của bảng vẽ theo `th[aria-sort] > .s-sort`. ARIA chỉ cho `aria-sort` trên `columnheader`; đặt trên `button.s-sort` thì axe báo `aria-allowed-attr` (critical). Markup đúng: `<th aria-sort="ascending"><button class="s-sort">…</button></th>`. Demo đã đổi theo.

### Deprecated
- `.s-sort[aria-sort]` (đặt `aria-sort` trên nút). Vẫn chạy ở 0.5.x, sẽ bỏ ở 0.6.0.

## [0.5.1] — 2026-11-29

### Fixed
- Dưới 768px, `.s-page-actions` trong page head kính (`.s-page-head.s-card--glass`) bị neo vào page head thay vì đáy màn hình, nằm dưới topbar và không bấm được. `backdrop-filter` của page head biến nó thành containing block cho con `position: fixed`. Page head có `.s-page-actions` giờ bỏ blur dưới 768px (vẫn giữ màu kính).

## [0.5.0] — 2026-11-28

Topbar desktop có breadcrumb, không còn dải màu workspace.

### Added
- `.s-topbar .s-breadcrumb`: một dòng, căn giữa theo chiều dọc, không margin. Mục cuối đậm và cắt bằng "…" khi dài. Ẩn dưới 1024px.
- Từ 1024px, `.s-topbar__title` ẩn khi topbar có `.s-breadcrumb`.
- Demo: sơ đồ topbar desktop (breadcrumb, chuông, chọn pháp nhân, avatar).

### Changed
- Bóng của theme sáng (`default`, và `evergreen` kế thừa) chuyển từ nâu ấm `#282014` sang màu trung tính `#0f172a` cho `--shadow-sm`, `--shadow-md` và `--shadow-lg`.

### Removed
- Dải màu workspace trên topbar (`--product-strip`). `data-product` chỉ còn đặt `--product`.

## [0.4.1] — 2026-11-27

Thanh tab ở đáy và topbar gọn cho điện thoại, dùng được ở mọi vùng, không chỉ cổng tự phục vụ.

### Added
- `button.s-bottom-nav__more`: mục "Thêm" mở drawer. Khi có nút này, nút ☰ trên topbar tự ẩn dưới 768px.
- `.s-count` trong thanh tab nằm ở góc icon.
- `.s-user-menu`: nút avatar ở cuối topbar (avatar và tên từ 768px, chỉ avatar khi hẹp hơn), và `.s-menu__head` (dòng avatar, tên, email trong menu).
- `.s-topbar__back`: nút quay lại ở trang chi tiết, dưới 1024px, thay chỗ của ☰.
- Demo: shell thường (không còn tự phục vụ) có thanh tab 5 mục, mục "Thêm" và menu tài khoản.

### Changed
- `.s-bottom-nav` hiện ở mọi `.s-shell` dưới 768px, không còn cần `.s-shell--self-service`.
- Thanh tab chừa chỗ cho nội dung, và `.s-page-actions` nằm trên thanh tab, cho mọi shell có thanh tab.
- Mục của thanh tab có thể là `<a>` hoặc `<button>`. Nhãn dài bị cắt bằng dấu "…".

### Fixed
- `.s-pill-track` (0.4.0) ghi đè `position: fixed` của thanh tab ở đáy khi thanh tab có pill. Giờ rule này có độ ưu tiên 0 (`:where()`).

## [0.4.0] — 2026-11-27

Điều hướng có cấu trúc, component cây và danh sách, và lớp chuyển động chuyển từ Halvo.

### Added
- **Điều hướng:**
  - `.s-nav` và `.s-nav-section`: sidebar chia vùng Chung / Workspace / Cài đặt, luôn hiện đủ các vùng.
  - `.s-nav-item__label`, `.s-sidebar__foot`.
  - `.s-switcher` (bộ chuyển sản phẩm), `.s-product-tile` (theo `data-product`).
  - `.s-shell--rail`: sidebar chỉ có icon trên desktop.
- **Cây và danh sách:**
  - `.s-list`: hàng gồm lead, text, meta và chevron; có trạng thái đang chọn; biến thể `--divided`.
  - `.s-tree`: thụt lề theo `--level`, nút mở/đóng xoay, trạng thái đang chọn.
  - `.s-split`: bố cục master-detail, cột trái dính khi cuộn từ 1024px.
- **Chuyển động** (`components/motion.css`, `dist/motion.mjs` / `motion.js`, export `@suite/design-system/motion`):
  - `.s-motion-rise`, `.s-motion-slide`, `.s-motion-fade`, `.s-lift`, `.s-flash`.
  - Popover và menu bật ra.
  - Pill trượt cho tab, segmented, sidebar và thanh tab ở đáy (`pill()`, dùng `@property` để cạnh trước đi trước, cạnh sau đuổi theo như Halvo).
  - Số đếm lên (`countTo()`), `replay()`.
  - Chuyển trang bằng View Transitions (chỉ `.s-content` di chuyển).
- Token chuyển động lấy từ Halvo: `--ease-expo`, `--ease-power3`, `--ease-inout`, `--ease-spring`, `--dur-reveal`, `--stagger`. Đổi `--ease-in` sang đường cong power2.in của Halvo.
- Select: `button.s-select` cùng `.s-select__value`, `.s-select__placeholder`, và trạng thái mở (`aria-expanded`).

### Fixed
- `.s-select` dạng `<button>` bị canh chữ giữa. Giờ canh trái như input.
- `.s-page-actions` (từ 0.3.1) không dính được đáy màn hình trên điện thoại, vì `position: sticky` nằm trong page head. Giờ là thanh nổi `position: fixed` có kính, và vùng nội dung được chừa chỗ ở dưới. Ở cổng tự phục vụ, thanh này nằm phía trên thanh tab ở đáy.

## [0.3.1] — 2026-11-27

### Added
- `.s-pager__pages` và `.s-pager__more`: số trang hiện từ 768px, nút xem thêm khi hẹp hơn.
- `.s-page-actions`: hàng nút của page head. Dưới 768px hàng này dính đáy và chừa `safe-area`.

## [0.3.0] — 2026-11-27

Theme mặc định chuyển sang ngôn ngữ thiết kế Halvo. Suite trở thành nền để dựng design system cho từng khách hàng: mỗi khách hàng là một theme, và theme chọn một style preset.

### Breaking (cho app đang dùng 0.2.0)
- `themes/default` giờ là kính, mặc định tối. Giao diện phẳng cũ nay là theme `classic`. Deployment muốn giữ giao diện cũ thì đổi `Branding:ThemeId` sang `classic`.
- Theme không còn tự theo `prefers-color-scheme`. Không đặt `data-theme` thì dùng `defaultMode` của theme. Khi user chọn "Theo hệ thống", `ThemeService` phải tự đặt `data-theme` theo `matchMedia`.
- `civic` và `evergreen` kế thừa `classic` / `default` thay cho `default` cũ.

### Added
- Hợp đồng token bản 2:
  - Token màu mới: `surface-glass`, `surface-raised`, `rim`, `rim-2`, `primary-hi`, `glow`.
  - Paint `backdrop` (nền trang) và `primary-fill` (nền nút chính, mặc định là gradient ở kiểu kính).
  - Theme token `radius-xl`, `blur`, `blur-overlay`.
  - 30 **component token**: sidebar, topbar, card, nút, input, tab, mục menu, header bảng, badge.
  - Một số token màu được phép có alpha. Tương phản được đo sau khi chồng màu lên "ground" của token đó. Riêng kính được đo trên từng màu lấy từ `backdrop`.
- Style preset `flat` và `glass` trong `tokens/base.json`. Theme chọn preset bằng `style`, và có thể ghi đè từng component token trong `components`.
- Theme `classic` (phẳng). `evergreen` thành mẫu kính dựng từ `default` chỉ bằng màu thương hiệu.
- `new-theme` nhận thêm `--style`, `--mode`, `--extends`. Lệnh tự suy ra thêm `primary-hi`, `glow` và `primary-fill`.
- `.s-auth`: layout trang đăng nhập (card ở giữa, logo, form một cột, nút submit rộng hết card, link cạnh label).
- `.s-card--glass`, `.s-glass`, `.s-section-label`, `.s-field__row`, `.s-form-actions`, `.s-page-head__eyebrow`, `.s-brand__text`, `.s-launcher__icon`.
- `prefers-reduced-transparency`: kính thành đặc.

### Changed
- Khung ứng dụng: sidebar và topbar nổi, cách mép `--shell-inset`, bo `radius-xl` / `radius-lg`, có kính. Thanh tab ở đáy trên điện thoại nổi, mục đang chọn là pill màu thương hiệu.
- Nút cao 42px, nút chính có gradient và quầng sáng. Input cao 44px, focus có vòng sáng. Tab dạng pill trong một dải kính. Mục sidebar đang chọn có nền kính. Badge dạng pill. KPI có quầng màu ở góc.
- Dialog, drawer, menu, popover, toast dùng `surface-raised` với blur. Dialog bo `radius-xl`, và có tay nắm khi thành bottom sheet.
- Header bảng trong suốt ở kiểu kính. Cột đầu dính trái tô màu card bên dưới để nội dung cuộn không lộ qua.
- Dải màu workspace trên topbar chỉ hiện khi có `data-product`.

## [0.2.0] — 2026-11-26

### Added
- `s-popover` và `s-listbox`: option, option đang active, option đã chọn, nhóm, trạng thái loading và empty.
- `s-calendar`: lưới tháng (hôm nay, đã chọn, trong khoảng, vô hiệu, ngày nghỉ) và dạng agenda khi hẹp hơn 768px.
- `s-dropzone` và `s-file-list`: vùng kéo thả, tiến trình và lỗi.
- `s-stepper`: dạng ngang, và dạng "Bước n/N" khi hẹp.
- `s-filter-bar` và `s-chip`: bộ lọc đang áp dụng, có nút xóa. Dưới 768px chỉ còn ô tìm kiếm và nút mở bộ lọc.
- `s-tooltip`, `s-timeline`, `s-launcher`.
- Bảng: `.is-hide-stack` ẩn ô khi dạng thẻ, ẩn cột theo `data-priority` bằng container query, cột chọn dòng.

## [0.1.0] — 2026-11-26

Bản mẫu đầu tiên.

### Added
- Hợp đồng token `tokens/contract.json`: 40 màu, 3 bóng (theo chế độ sáng/tối), 5 token theme (font, bo góc), danh sách token admin khách hàng được đổi, 35 cặp tương phản phải đạt.
- Token cố định `tokens/base.json`: thang chữ, khoảng cách, chuyển động, z-index, 2 mức mật độ, danh sách font hỗ trợ tiếng Việt.
- 3 theme: `default`, `evergreen` (mẫu), `civic` (mẫu).
- `tools/build.mjs`: build `dist/`, kiểm tra theme, lệnh `new-theme` suy ra màu từ màu thương hiệu.
- CSS component tiền tố `s-`: button, form (input, select, textarea, checkbox, radio, switch, form grid), card, KPI, description list, badge, avatar, alert, banner, tabs, segmented, table (tự xếp thành thẻ khi hẹp), dialog và bottom sheet, drawer, menu, toast, app shell (sidebar, topbar, bottom nav), empty, skeleton, progress.
- Trang demo `demo/index.html`.
