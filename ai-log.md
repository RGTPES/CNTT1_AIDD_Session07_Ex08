# Nhật ký giao việc — Session 07 Bài 08

- Họ tên: Mai Duy Anh
- Lớp: CNTT1

## 0. Bảng kiểm hai task đầu theo `docs/plans/equipment-request.md`

| Task | Cách kiểm | Bạn đã làm gì | Thấy gì | Đạt? |
|---|---|---|---|---|
| **Task 1** (Dữ liệu: thêm cột `equipment` trong `server/db.js`) | Chạy `npm run show:bookings`: còn đủ 3 lịch cũ (`id = 1, 2, 3`) và có cột `equipment = '[]'` | Chạy `npm run show:bookings` trên `ex08/app` | Hiện đủ 3 lịch gốc (`Họp nhóm tuần`, `Demo cho khách`, `Phỏng vấn`), cột `equipment` đều là `'[]'`, không mất dữ liệu cũ | **Đạt** |
| **Task 2** (API: lưu/trả/kiểm tra `equipment` và giữ nguyên khi `reschedule` trong `server/index.js`) | Gọi `POST /api/bookings` với `["Micro", "Máy chiếu"]`, không truyền `equipment`, `PATCH /reschedule`, và `["Tivi"]`; kiểm `npm run build` | Khởi chạy `node server/index.js`, gọi lần lượt 4 tình huống API và chạy `npm run build` | `POST ["Micro", "Máy chiếu"]` -> `201`, `GET` trả `["Máy chiếu", "Micro"]`; `POST` không truyền -> `[]`; `PATCH /reschedule` -> `200`, lịch mới giữ nguyên `["Máy chiếu", "Micro"]`; `POST ["Tivi"]` -> `400` (`Thiết bị không hợp lệ`), không tạo bản ghi mới; 3 lịch cũ vẫn trả `equipment: []`; `vite build` 0 lỗi | **Đạt** |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Từ spec đã duyệt trong docs/specs/equipment-request.md, hãy lập kế hoạch thực hiện tại docs/plans/equipment-request.md theo thứ tự: Dữ liệu -> API -> Màn hình. Mỗi task ghi rõ phạm vi tệp và cách kiểm cụ thể. Không sửa spec và chưa viết code.` | Tạo `docs/plans/equipment-request.md` gồm 4 task (Dữ liệu, API, Màn hình Đặt phòng, Màn hình Lịch của tôi). | Đọc duyệt từng task đối chiếu với 5 tiêu chí nghiệm thu của spec; sửa plan để bổ sung di trú an toàn (`PRAGMA table_info` + `ALTER TABLE`) ở Task 1 và chép cột `equipment` khi `reschedule` ở Task 2. |
| 2 | `Thực hiện Task 1 trong docs/plans/equipment-request.md (chỉ sửa server/db.js). Không đổi spec, chưa làm Task 2.` | Thêm cột `equipment TEXT NOT NULL DEFAULT '[]'` và kiểm tra di trú `PRAGMA table_info(bookings)` trong `server/db.js`. | Chạy `npm run show:bookings`: 3 lịch cũ còn nguyên, có cột `equipment = '[]'`. |
| 3 | `Task 1 đã đạt. Tiếp tục thực hiện Task 2 trong docs/plans/equipment-request.md (chỉ sửa server/index.js). Không đổi spec và chưa sửa giao diện.` | Thêm `ALLOWED_EQUIPMENT`, `normalizeEquipment`, cập nhật `GET /api/bookings`, `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule` trong `server/index.js`. | Chạy server thật, gọi đủ 4 tình huống API (`["Micro", "Máy chiếu"]`, rỗng, `reschedule`, `["Tivi"]`), kiểm 3 màn cũ build sạch (`npm run build` 0 lỗi). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách lưu danh sách thiết bị trong SQLite | Cột `equipment TEXT NOT NULL DEFAULT '[]'` (JSON array) với di trú `ALTER TABLE` | Đơn giản, giữ nguyên toàn bộ bản ghi cũ trong `server/data.db` và không làm vỡ 3 màn hình cũ. |
| Chuẩn hóa thứ tự thiết bị ở API | Sắp theo đúng thứ tự chuẩn `['Máy chiếu', 'Micro', 'Bảng trắng']` và loại trùng ngay ở `POST /api/bookings` | Đảm bảo Tiêu chí nghiệm thu #1 (`["Micro", "Máy chiếu"]` -> `"Cần: Máy chiếu, Micro"`) nhất quán ở mọi client. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì (ở bản plan nháp trước khi duyệt):** Bản plan đầu tiên của agent chưa nêu rõ việc giữ nguyên cột `equipment` trong `PATCH /api/bookings/:id/reschedule` (dễ bỏ sót Tiêu chí nghiệm thu #3) và chưa nêu `ALTER TABLE` cho DB cũ.
- **Phát hiện bằng cách nào:** Duyệt từng dòng `docs/plans/equipment-request.md` đối chiếu với 5 tiêu chí trong `docs/specs/equipment-request.md` trước khi cho viết code.
- **Đã xử lý và kiểm lại ra sao:** Sửa plan trước khi code; sau khi làm xong Task 1 và Task 2, kiểm thử thật trên API và `npm run show:bookings` đều đạt 100%, spec gốc trong `docs/specs/equipment-request.md` giữ nguyên không đổi. Bằng chứng lưu trong `evidence/verify-ex08.txt`.
