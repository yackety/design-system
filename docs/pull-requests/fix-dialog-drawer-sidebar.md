## Summary of changes

Đưa Suite từ 0.11.0 lên 0.16.0 (`suite/package.json`): bảng có nhóm cột, bản in, bảng kéo thả, tài liệu A4 và thanh lọc có nhãn. Nhánh này đã merge một lần ở PR #3 (0.11.0); PR này chỉ gồm phần sau đó. Chi tiết ở `suite/CHANGELOG.md`.

- **0.12.0–0.12.1, bảng** (`table.css`): hàng nhóm cột `.s-table__groups`, vạch chia `.is-group-start`, dòng tổng `<tfoot>` (thành thẻ cuối khi bảng xếp dọc).
- **0.13.0, bản in** (`print.css`): khi in chỉ còn nội dung trang, chữ đen nền trắng. Thêm `.s-print-only`, `.s-no-print`, `.s-print-page`.
- **0.14.0, kanban** (`board.css`): `.s-board` với cột, thẻ, cột đích thắng/thua, trạng thái cho bàn phím và style cho `@angular/cdk/drag-drop`.
- **0.15.0, tài liệu A4** (`doc.css`): `.s-doc` cho báo giá, gồm các bên, bảng dòng, thuế, tổng, chữ ký và dấu chìm. Sửa tờ trắng thừa khi in và chữ của live announcer hiện ở cuối trang.
- **0.16.0, lọc và select** (`filter.css`, `listbox.css`, `form.css`): `.s-filters`, `.s-popover--fill`, `.s-popover__search`, style cho ô ngày giờ native.
- **Khác:** gói `releases/suite-design-system-*.tgz` từ 0.12.0 đến 0.16.0, tài liệu PR trong `docs/pull-requests/`, `.claude/launch.json` để chạy demo ở cổng 4180.

## Impact on other functionalities

- **Mọi trang khi in:** `print.css` áp dụng toàn cục với `!important`, bỏ màu, nền và bóng của mọi phần tử. Màu mang ý nghĩa (badge, biểu đồ) sẽ mất trên giấy.
- **Khổ giấy:** `@page { size: A4; margin: 12mm }` trong `doc.css` áp dụng cho mọi bản in, không riêng trang có `.s-doc`.
- **Thanh lọc đang có:** `.s-filter-bar` chuyển sang canh đáy, khoảng cách `--space-3`, ô tìm tối đa 26rem. Màn hình danh sách cần xem lại.
- **Bảng đang có `<tfoot>`:** tự nhận nền hàng tiêu đề và chữ đậm.
- **Ô ngày giờ native dùng `.s-input`:** đổi cách canh và biểu tượng.
- **`.cdk-visually-hidden`:** nay do Suite ẩn, giống `.s-sr-only`.
- **Select:** muốn danh sách rộng bằng nút thì app phải thêm `.s-popover--fill`.
- Không đổi token hay theme. Không có class nào bị xóa.

## Configurations

None. `.claude/launch.json` chỉ dùng khi phát triển.

## Migrations

None.

## Acceptance criteria verification

_(inferred)_
- [x] Mọi theme hợp lệ và đạt tương phản: `node suite/tools/build.mjs` báo 5/5 theme, 86/86 cặp mỗi theme.
- [x] `dist/` khớp source: build lại không tạo thay đổi nào.
- [x] Gói phát hành đúng phiên bản: `package.json` trong 5 gói 0.12.1–0.16.0 khớp tên file; nội dung gói 0.16.0 khớp `suite/`.
- [ ] In không còn tờ trắng thừa, `.s-doc` in đúng A4: có CSS trong `print.css`, `doc.css`; chưa in thử cho PR này.
- [ ] Kanban, thanh lọc và select hiển thị đúng trên app thật, desktop và điện thoại: chưa kiểm tra cho PR này.

## Pre-Completion checklist
* [x] Update the PublishOne.Client when the API(s) have changed. (including version)
  * N/A, không đổi API (repo chỉ có CSS/token).
* [ ] Test cases added for the changes.
  * Repo không có test tự động, chỉ có kiểm tra tương phản lúc build.
* [x] API tests implemented for the changes.
  * N/A, không đổi API.
* [ ] API tests run successfully.
  * N/A, không có API test.
