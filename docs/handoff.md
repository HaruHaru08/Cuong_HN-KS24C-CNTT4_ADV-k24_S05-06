# Bàn giao

## Mục tiêu
Triển khai quy tắc nghiệp vụ: **đổi giờ lịch đặt phòng không được sửa dòng cũ**; phải đánh dấu hủy lịch cũ (`cancelled_at`) và tạo lịch mới.

## Đã xong
- Cập nhật endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js`:
  1. Kiểm tra xung đột giờ (clash) với lịch khác trong cùng phòng/ngày (loại trừ lịch đang đổi).
  2. Cập nhật lịch cũ: `UPDATE bookings SET cancelled_at = ? WHERE id = ?`.
  3. Tạo lịch mới: `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (...)`.
  4. Trả về lịch mới tạo (có `id` mới).

## Còn lại
- Không còn việc code cần làm cho quy tắc này.

## Quyết định đã chốt
- Chị Linh xác nhận: đổi giờ = hủy lịch cũ + tạo lịch mới (không bao giờ `UPDATE start_time/end_time` trên dòng cũ).
- Số dòng trong bảng `bookings` **tăng 1** sau mỗi lần đổi giờ.
- Lịch cũ vẫn giữ nguyên dữ liệu (room, owner, title, date, giờ cũ) để truy vết.

## Bước tiếp
- Kiểm thử thủ công: đổi giờ một lịch → chạy `npm run show:bookings` → xác nhận số dòng tăng 1, lịch cũ có `cancelled_at`, lịch mới có giờ mới.
- Kiểm thử trường hợp trùng giờ: đổi sang khung giờ đã có người đặt → phải trả 409.

## Cách kiểm
```bash
# 1. Xem trạng thái ban đầu
npm run show:bookings

# 2. Khởi động server
npm run server
# (trong terminal khác) npm run dev

# 3. Trên UI: chọn lịch "Họp nhóm tuần" (id=1) → Đổi giờ → chọn 10:00–11:00 → Lưu
# 4. Xem lại DB
npm run show:bookings
# Kỳ vọng: 4 dòng (tăng 1), dòng id=1 có cancelled_at, dòng id=4 giờ 10:00–11:00

# 5. Kiểm tra trùng giờ: đổi lịch khác sang 10:00–11:00 cùng phòng/ngày → phải báo lỗi 409
```