# Plan: Ghi thiết bị cần chuẩn bị (`equipment-request`)

- **Spec tham chiếu (không sửa):** `docs/specs/equipment-request.md`
- **Thứ tự thực hiện:** Dữ liệu -> API -> Màn hình. Task sau chỉ làm khi task trước đã kiểm đạt.
- **Điểm đã duyệt và sửa trước khi viết code:** Bổ sung rõ việc di trú an toàn (`PRAGMA table_info(bookings)` + `ALTER TABLE ... DEFAULT '[]'`) ở Task 1 để không làm mất dữ liệu cũ trong `server/data.db`, và bổ sung việc giữ nguyên cột `equipment` trong `PATCH /api/bookings/:id/reschedule` ở Task 2 (đáp ứng Tiêu chí nghiệm thu #3).

## Task 1. Dữ liệu — thêm cột `equipment` vào bảng `bookings` (`server/db.js`)
- **Phạm vi:** Chỉ sửa `server/db.js`.
- **Việc làm:**
  - Thêm cột `equipment TEXT NOT NULL DEFAULT '[]'` vào câu `CREATE TABLE IF NOT EXISTS bookings`.
  - Kiểm tra `PRAGMA table_info(bookings)`: nếu bảng cũ chưa có cột `equipment` thì chạy `ALTER TABLE bookings ADD COLUMN equipment TEXT NOT NULL DEFAULT '[]'`.
  - Không xóa hay thay đổi các bản ghi có sẵn trong `server/data.db`.
- **Cách kiểm:**
  - Chạy `npm run show:bookings`: bảng hiện đầy đủ 3 lịch cũ (`id = 1, 2, 3`) cùng cột `equipment` mang giá trị `'[]'`, không mất dữ liệu cũ.

## Task 2. API — lưu, trả, kiểm tra thiết bị và giữ nguyên khi đổi giờ (`server/index.js`)
- **Phạm vi:** Chỉ sửa `server/index.js`.
- **Việc làm:**
  - Khai báo danh sách hợp lệ theo đúng thứ tự chuẩn của spec: `ALLOWED_EQUIPMENT = ['Máy chiếu', 'Micro', 'Bảng trắng']`.
  - Viết hàm `normalizeEquipment(input)`:
    - Nếu `input === undefined || input === null` -> trả `[]`.
    - Nếu không phải mảng hoặc có phần tử không nằm trong `ALLOWED_EQUIPMENT` -> trả `null` (API trả HTTP `400`, `{ error: 'Thiết bị không hợp lệ' }`).
    - Loại trùng và sắp theo đúng thứ tự `['Máy chiếu', 'Micro', 'Bảng trắng']`.
  - `POST /api/bookings`: kiểm tra `equipment` bằng `normalizeEquipment`; nếu sai trả `400` và không chèn dòng mới; nếu đúng lưu `JSON.stringify(equipment)`.
  - `GET /api/bookings`: chọn thêm `b.equipment`, chuyển JSON thành mảng `equipment` (mặc định `[]` cho lịch cũ).
  - `PATCH /api/bookings/:id/reschedule`: đọc thêm `equipment` của lịch cũ và chép nguyên sang bản ghi mới tạo khi đổi giờ; trả về `booking` có trường `equipment` dạng mảng.
- **Cách kiểm:**
  - `POST /api/bookings` với `equipment: ["Micro", "Máy chiếu"]` -> `201`; `GET /api/bookings` trả đúng `equipment: ["Máy chiếu", "Micro"]`.
  - `POST /api/bookings` không truyền `equipment` -> `201`; `GET /api/bookings` trả `equipment: []`.
  - `PATCH /api/bookings/:id/reschedule` cho lịch vừa tạo -> `200`, lịch mới giữ nguyên `equipment: ["Máy chiếu", "Micro"]`.
  - `POST /api/bookings` với `equipment: ["Tivi"]` -> `400`, không tăng số dòng trong `server/data.db`.
  - Các lịch cũ (`id = 1, 2, 3`) vẫn trả về bình thường với `equipment: []`.

## Task 3. Màn hình Đặt phòng — thêm 3 ô chọn thiết bị (`src/BookingForm.jsx`) *(chưa làm trong phạm vi 2 task đầu)*
- **Phạm vi:** `src/BookingForm.jsx`, `src/styles.css`.
- **Việc làm:** Thêm 3 checkbox (`Máy chiếu`, `Micro`, `Bảng trắng`), mặc định không chọn, gửi mảng `equipment` khi `POST /api/bookings`.
- **Cách kiểm:** Đặt lịch chọn `Micro` và `Máy chiếu`, kiểm tra request payload và dữ liệu trả về từ `/api/bookings`.

## Task 4. Màn hình Lịch của tôi — hiển thị dòng `"Cần: ..."` (`src/MyBookings.jsx`) *(chưa làm trong phạm vi 2 task đầu)*
- **Phạm vi:** `src/MyBookings.jsx`.
- **Việc làm:** Trên mỗi thẻ lịch, nếu `booking.equipment.length > 0` thì hiện `Cần: ${booking.equipment.join(', ')}`; nếu rỗng thì không hiện dòng này.
- **Cách kiểm:** Kiểm tra đủ 5 tiêu chí nghiệm thu của `docs/specs/equipment-request.md` trên giao diện.
