## Summary of changes

Đưa Suite từ 0.4.1 lên 0.10.0 (`suite/package.json`). Gồm sửa KI-23 và KI-24, các component lịch cho chấm công, và design system mới Pulso (style `soft`, PR #1). Chi tiết theo phiên bản ở `suite/CHANGELOG.md`.

- **0.5.0, shell:** topbar desktop có `.s-breadcrumb`, bỏ dải màu workspace (`--product-strip`). Bóng của `default`/`evergreen` đổi từ nâu ấm `#282014` sang trung tính `#0f172a`.
- **0.5.1, KI-24:** dưới 768px, `.s-page-actions` neo vào đáy viewport, không bị kẹt trong page head kính (`backdrop-filter` tạo containing block).
- **0.5.2, KI-23:** mũi tên sắp xếp đọc từ `th[aria-sort] > .s-sort` (axe `aria-allowed-attr`). `.s-sort[aria-sort]` bị deprecate.
- **0.6.0–0.9.4, lịch** (`calendar.css`, `form.css`):
  - lịch năm có 5 loại ngày và chú thích `.s-calendar-legend`;
  - `.is-weekly-rest`, `.is-half`, `.is-morning`/`.is-afternoon`;
  - `.s-calendar--board`, `.s-calendar-week`, `.s-calendar-standard`, `.s-calendar-weekform`;
  - radio một hàng `.s-choice`.
- **0.10.0, nút:** thêm `.s-btn--xl` (56px). `.s-btn--lg` giữ chiều cao trên `pointer: coarse`. `.s-page-actions` rỗng bị ẩn.
- **Pulso** (Unreleased):
  - style preset `soft` trong `tokens/base.json`;
  - theme `themes/pulso.json`;
  - `Plus Jakarta Sans` vào `fontWhitelist`;
  - `new-theme --style soft` kế thừa `pulso`.
- **Khác:** thêm `releases/suite-design-system-*.tgz` (10 gói, 0.1.0–0.10.0).

## Impact on other functionalities

- **Breaking (0.5.0):** app nào còn dùng `--product-strip` sẽ mất dải màu. `data-product` giờ chỉ đặt `--product`.
- **Thay đổi hiển thị:** bóng của mọi màn hình dùng `default`/`evergreen` chuyển sang màu trung tính.
- **Markup bảng:** Angular nên chuyển `aria-sort` từ `button.s-sort` lên `th`. Selector cũ vẫn chạy. CHANGELOG hẹn bỏ nó ở 0.6.0, nhưng ở 0.10.0 vẫn còn trong `table.css`.
- **Lịch:** ô ngày lễ, nghỉ bù, làm bù… đổi hình dạng (khối, viền, sọc). Màn hình chấm công/lịch nghỉ cần xem lại.
- **Theme có sẵn** (`classic`, `civic`, `default`, `evergreen`): token không đổi, ngoài bóng nói trên. Cả 5 theme vẫn đạt 86/86 cặp tương phản.
- **Repo:** các file `.tgz` nhị phân làm repo nặng thêm khoảng 590 KB.

## Configurations

None. Không có token hợp đồng mới. Chỉ thêm giá trị `soft` vào `contract.json → styles`.

## Migrations

None.

## Acceptance criteria verification

_(inferred)_
- [x] KI-24: trên điện thoại, nút trong `.s-page-actions` bấm được và nằm ở đáy màn hình. Bằng chứng: `components/shell.css`, CHANGELOG 0.5.1.
- [x] KI-23: bảng không còn lỗi axe `aria-allowed-attr`, mũi tên đi theo `th[aria-sort]`. Bằng chứng: `components/table.css`. Chưa có chạy axe tự động trong diff.
- [x] Mọi theme hợp lệ và đạt tương phản. Bằng chứng: `node tools/build.mjs` báo 5/5 theme, 86/86 cặp mỗi theme. Build lại thì `dist/` khớp nội dung đã commit.
- [x] Theme `pulso` chọn được trong `demo/`, đúng ở chế độ sáng/tối, desktop/điện thoại. Đã kiểm tra bằng mắt.
- [ ] Các màn hình lịch (0.6.0–0.9.4) đúng trên app thật. Không có bằng chứng trong diff, chỉ có demo.

## Pre-Completion checklist
* [x] Update the PublishOne.Client when the API(s) have changed. (including version)
  * N/A, không đổi API (repo chỉ có CSS/token).
* [ ] Test cases added for the changes.
  * Không có test tự động. Chỉ có kiểm tra tương phản lúc build.
* [x] API tests implemented for the changes.
  * N/A, không đổi API.
* [ ] API tests run successfully.
  * N/A, không có API test.
