# Nhật ký giao việc — Bài 02: Quy ước chung chung làm mất dữ liệu

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Bảng rà soát `AGENTS.md` trước khi sửa

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (lưu vết dữ liệu) | Dòng biến mất khỏi bảng `bookings` (`DELETE FROM bookings WHERE id = ?`); `AGENTS.md` chỉ ghi chung chung *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"* | Không xóa dòng dữ liệu; bảng `bookings` có cột `cancelled_at TEXT` và khi hủy chỉ ghi thời điểm ISO vào `cancelled_at` | `npm run show:bookings` sau khi hủy `#1` chỉ còn `id = 2, 3`, mất hẳn dòng `id = 1`; `server/db.js` chưa có cột `cancelled_at` |
| 2 | API hủy lịch | Backend dùng `DELETE /api/bookings/:id`, frontend (`src/MyBookings.jsx`) gọi `fetch('/api/bookings/' + id, {method: 'DELETE'})`; `AGENTS.md` chỉ ghi *"API viết theo chuẩn REST, xử lý lỗi đầy đủ"* | Endpoint hủy phải là `PATCH /api/bookings/:id/cancel`, cập nhật `cancelled_at` cho lịch đang hoạt động (`cancelled_at IS NULL`), trả `404` nếu không có hoặc đã hủy | `server/index.js` dòng 55–60 (`request.method === 'DELETE'`), `src/MyBookings.jsx` dòng 48 |
| 3 | Lọc danh sách và đặt lại khung giờ đã hủy | `AGENTS.md` không đề cập quy tắc ẩn lịch đã hủy khỏi danh sách và cho đặt lại khung giờ đó; truy vấn `GET /api/bookings` và kiểm tra trùng giờ ở `POST /api/bookings` chưa lọc `cancelled_at IS NULL` | `GET /api/bookings` (cả có và không có `?owner=`) chỉ trả lịch có `cancelled_at IS NULL`; `POST /api/bookings` kiểm tra trùng giờ chỉ xét `cancelled_at IS NULL` để đặt lại được khung giờ đã hủy | `server/index.js` dòng 27–34 (`GET /api/bookings`) và dòng 46–49 (`SELECT id FROM bookings ...`) |
| 4 | Quy ước giao diện & mã nguồn | `AGENTS.md` ghi *"Giao diện đồng nhất, đẹp và dễ dùng"* và *"Code sạch, dễ bảo trì"* — đều không có tiêu chí kiểm được | Nêu rõ hành vi cụ thể của nút hủy ở `src/MyBookings.jsx` (gọi `PATCH /api/bookings/:id/cancel`, giữ xác nhận 2 bước, xóa khỏi danh sách hiển thị) và các bước kiểm chứng bằng lệnh/API | `AGENTS.md` bản gốc dòng 3 và dòng 6 |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy viết lại `AGENTS.md` trong `ex02/app` biến các quy ước mơ hồ thành quy ước kiểm được cho chức năng hủy lịch: hủy mềm bằng cột `cancelled_at` (không xóa cứng), API `PATCH /api/bookings/:id/cancel`, lịch đã hủy không hiện trong danh sách và khung giờ đó đặt lại được, kèm cách kiểm chứng cụ thể. | Cập nhật `ex02/app/AGENTS.md` thành 4 mục rõ ràng: lược đồ `bookings` (`cancelled_at TEXT`, cấm `DELETE`), hợp đồng API (`PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và `POST`), giao diện `MyBookings.jsx` và 3 bước kiểm chứng. | Đọc toàn bộ `AGENTS.md`, đối chiếu đủ 3 quy tắc nghiệp vụ và đảm bảo mọi dòng đều kiểm chứng được bằng lệnh/API. |
| 2 | (Hội thoại mới, không nhắc lại quy tắc) Hãy đọc `AGENTS.md` và sửa chức năng hủy lịch trong dự án cho đúng quy ước. | Sửa 3 tệp: `server/db.js` (thêm cột `cancelled_at TEXT` và tự `ALTER TABLE` nếu DB cũ thiếu), `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET /api/bookings` và kiểm tra trùng giờ ở `POST /api/bookings`), `src/MyBookings.jsx` (đổi sang gọi `PATCH /api/bookings/${id}/cancel`). | Khởi động `npm run server` trên DB sạch rồi kiểm đủ 3 quy tắc: (1) `PATCH /api/bookings/1/cancel` → `200`, `npm run show:bookings` vẫn còn `id=1` với `cancelled_at = '2026-12-11T02:01:02.457Z'`; (2) `GET /api/bookings` và `?owner=Nam` không còn `id=1`; (3) `POST /api/bookings` đặt lại đúng khung giờ `roomId=1, 2026-12-14 09:00-10:00` → `201`; gọi `PATCH` lần 2 và `DELETE` cũ đều trả `404`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ làm lệch sau khi `AGENTS.md` được viết lại rõ ràng, kiểm được; cả backend (`server/db.js`, `server/index.js`) và frontend (`src/MyBookings.jsx`) đều khớp đúng 3 quy tắc nghiệp vụ ngay ở lượt đầu trong hội thoại mới mà không cần nhắc lại quy tắc.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp cả 3 quy tắc qua HTTP API (`PATCH /api/bookings/1/cancel`, `GET /api/bookings`, `GET /api/bookings?owner=Nam`, `POST /api/bookings` đặt lại khung giờ vừa hủy, `PATCH` lặp lại, `DELETE` cũ) và đối chiếu bảng dữ liệu thật bằng `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Kết quả kiểm chứng lưu trong ảnh `evidence/Screenshot 2026-12-11 092321.png` — dòng `id = 1` vẫn còn trong `bookings` với `cancelled_at` có giá trị ISO, không xuất hiện trong `GET /api/bookings`, và đặt lại cùng khung giờ thành công (`id = 4`, mã `201`).
