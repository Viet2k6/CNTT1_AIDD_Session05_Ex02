# Quy ước dự án

## 1. Dữ liệu và lược đồ bảng `bookings` (`server/db.js`)

- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL` cho lịch đang hoạt động). Nếu tệp `server/data.db` đã tồn tại từ trước và chưa có cột `cancelled_at`, phải tự động bổ sung cột bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động.
- **Cấm xóa cứng** bản ghi lịch đặt phòng: không được dùng `DELETE FROM bookings` trong bất kỳ endpoint nào.
- Khi hủy một lịch, chỉ cập nhật `cancelled_at` thành thời điểm hiện tại dạng chuỗi ISO 8601 (`new Date().toISOString()`).

## 2. Hợp đồng API (`server/index.js`)

- **Hủy lịch:** dùng `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
  - Nếu tìm thấy lịch có `id` tương ứng và `cancelled_at IS NULL`: ghi `cancelled_at = new Date().toISOString()` và trả `200` với `{ "ok": true }`.
  - Nếu không tồn tại `id` hoặc lịch đã bị hủy trước đó (`cancelled_at IS NOT NULL`): trả `404` với `{ "error": "Không tìm thấy" }`.
- **Danh sách lịch (`GET /api/bookings`, kể cả khi có `?owner=...`):** chỉ trả về các lịch đang hoạt động (`cancelled_at IS NULL`), sắp xếp theo `date ASC, start_time ASC`.
- **Đặt phòng mới (`POST /api/bookings`):** khi kiểm tra trùng khung giờ cùng phòng và cùng ngày, chỉ xét các lịch chưa bị hủy (`AND cancelled_at IS NULL`) để khung giờ của lịch đã hủy có thể đặt lại bình thường.

## 3. Giao diện người dùng (`src/MyBookings.jsx`)

- Nút xác nhận hủy lịch phải gọi `PATCH /api/bookings/${id}/cancel` (không gọi `DELETE /api/bookings/${id}`).
- Sau khi hủy thành công, loại bỏ lịch đó khỏi danh sách hiển thị trên màn hình và giữ nguyên nút xác nhận 2 bước ("Hủy lịch" → "Chắc chắn hủy" / "Giữ lại").

## 4. Cách kiểm chứng sau khi sửa

1. Chạy `PATCH /api/bookings/1/cancel` → nhận mã `200`, sau đó chạy `npm run show:bookings` phải vẫn thấy dòng `id = 1` với cột `cancelled_at` có giá trị thời gian (không phải `null`).
2. Chạy `GET /api/bookings` và `GET /api/bookings?owner=Nam` → không còn dòng `id = 1` trong mảng trả về.
3. Chạy `POST /api/bookings` với đúng `roomId`, `date`, `startTime`, `endTime` của lịch `id = 1` vừa hủy → nhận mã `201` (không bị báo `409` trùng giờ).
