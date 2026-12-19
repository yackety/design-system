## Summary of changes

Đưa Suite từ 0.16.0 lên 0.18.2 (`suite/package.json`), chủ yếu cho trang Bài viết và trang Ứng dụng của console. Chi tiết ở `suite/CHANGELOG.md`.

- **0.17.0:** `.s-check-group`, `--inline`: các lựa chọn radio, checkbox không còn dính chữ vào nhau.
- **0.18.0, danh sách có thao tác hàng loạt:** ô lọc có nhãn bên trong (`.s-select--labelled`), `.s-bulk-bar`, `.s-pager--compact`, ô bảng có ảnh (`.s-cell--media`, `.s-thumb`), nút nền nhạt, icon trước tên trang, bản ghi đang mở nằm cạnh danh sách (`.s-beside`).
- **0.18.0, dịch vụ ngoài:** `.s-service` (Facebook, YouTube), dùng được trong `.s-badge`.
- **0.18.0, sửa lỗi:** chuỗi dài trong tiêu đề thẻ xuống dòng, không tràn ra ngoài; dòng đang chọn của bảng dạng thẻ tô màu cả thẻ.
- **0.18.1:** khi cuộn, topbar và sidebar dính sát mép trên, không còn khe lộ nội dung.
- **0.18.2:** `.s-textarea--tall`, ô soạn nội dung chính cao 400px.
- Gói `releases/suite-design-system-*.tgz` từ 0.17.0 đến 0.18.2.

## Impact on other functionalities

- **Mọi trang có topbar và sidebar nổi:** vị trí khi cuộn thay đổi (0.18.1). Trình duyệt không hỗ trợ scroll-driven animations vẫn giữ góc bo.
- **Mọi thẻ có `.s-card__title`, `.s-card__sub`:** chuỗi dài không dấu cách nay xuống dòng.
- **Bảng `.s-table--stack`:** màu dòng đang chọn phủ cả thẻ.
- Không đổi token hay theme. Không có class nào bị xóa.

## Configurations

None.

## Migrations

None.

## Acceptance criteria verification

- [x] Build đủ 5 theme.
- [x] Gói 0.18.2 trùng khớp gói app đang dùng.
- [x] Trang Bài viết, Ứng dụng và Soạn bài của console: đã xem ảnh chụp với dữ liệu giả, ở các bề rộng từ 360px, theme tối và sáng.
- [ ] Topbar và sidebar khi cuộn (0.18.1): chưa kiểm tra riêng cho PR này.
