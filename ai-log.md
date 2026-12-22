# Nhật ký làm việc với AI (`ai-log.md`)

- **Bài tập:** S05 Bài 04 - File quy ước có mà như không
- **Ngày làm:** 2026-12-22

## Các bước đã thực hiện
1. Đọc `.agents/rules/conventions.md`, `src/MyBookings.jsx`, `src/styles.css` để đối chiếu quy ước giao diện với mã nguồn hiện tại.
2. Phát hiện `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on` nên không tự động áp dụng ở hội thoại mới.
3. Bổ sung `trigger: always_on` vào `.agents/rules/conventions.md`.
4. Sửa `src/MyBookings.jsx`:
   - Thêm hàm `formatDateVi` định dạng `YYYY-MM-DD` thành `"Thứ Hai, 14/12"`.
   - Đổi định dạng giờ từ `-` sang `–` (`09:00–10:00`).
   - Bỏ `window.confirm()`, thêm trạng thái `confirmingId` để hiện nút `"Chắc chắn hủy"` ngay trên thẻ.
5. Ghi lại bảng đối chiếu và nguyên nhân vào `answers.md`.
