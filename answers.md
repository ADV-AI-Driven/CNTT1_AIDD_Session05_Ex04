# Báo cáo Bài 04: File quy ước có mà như không

## 1. Đối chiếu màn hình với file quy ước

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` (`{booking.date}` trong `src/MyBookings.jsx`) | `Thứ Hai, 14/12` | `src/MyBookings.jsx` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu gạch nối `-` có khoảng trắng) | `09:00–10:00` (dấu gạch dài `–`, không khoảng trắng) | `src/MyBookings.jsx` |
| 3 | Hủy lịch | Dùng `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` |
| 4 | Màu chính & bo góc nút | `#b3121b`, `border-radius: 8px` | `#b3121b`, nút bo góc `8px` (đã đạt) | `src/styles.css` |
| 5 | Hiển thị danh sách | Dùng thẻ `.booking-card` | Hiển thị bằng thẻ, không dùng bảng (đã đạt) | `src/MyBookings.jsx` |

## 2. Nguyên nhân ở file quy ước và cách sửa

- **Nguyên nhân:** Tệp `.agents/rules/conventions.md` không có phần YAML frontmatter khai báo `trigger: always_on`. Theo cơ chế Rules của Antigravity, tệp quy ước không có `trigger: always_on` sẽ không tự động được nạp vào mọi hội thoại mới.
- **Cách sửa:** Thêm frontmatter vào đầu `.agents/rules/conventions.md`:
  ```yaml
  ---
  trigger: always_on
  ---
  ```
- **Kiểm chứng:** Sau khi sửa `conventions.md`, đã cập nhật `src/MyBookings.jsx` để định dạng ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, và thay `window.confirm()` bằng nút xác nhận `"Chắc chắn hủy"` ngay trên thẻ.
