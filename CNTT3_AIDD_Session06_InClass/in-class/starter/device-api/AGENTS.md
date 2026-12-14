# Quy ước repo device-api

## Lệnh
- Chạy API: `npm start`
- Chạy test: `npm test`
- Chạy đầy đủ test và kiểm tên: `npm run check`
- Xem trạng thái thay đổi: `git status --short`
- Xem lịch sử commit: `git log --oneline`

## Cấu trúc thư mục
- `src/routes/devices.js`: các hàm xử lý route thiết bị.
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`.
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị.
- `src/server.js`: khai báo bảng `routes` và khởi tạo máy chủ.
- `scripts/check_names.js`: kiểm tra tên tệp, route và hàm xử lý.
- `test/devices.test.js`: kiểm thử API thiết bị.
- `data/devices.json`: dữ liệu thiết bị của nhóm.

## Quy ước code
- Tên tệp viết chữ thường; nhiều từ nối bằng dấu gạch dưới, ví dụ `device_store.js`; áp dụng cả cho tệp test.
- Đường dẫn route viết chữ thường, nhiều từ nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên `on` + hành động, ví dụ `onListDevices`; khai báo hàm trong `src/routes/devices.js` và đăng ký trong `routes` ở `src/server.js`.
- Dùng `normalizeCode` để chuẩn hóa mã và `compareCode` để xếp mã; không viết hàm khác thay thế hai chức năng này.
- Trả kết quả bằng `reply`, trả lỗi bằng `replyError` trong `src/lib/reply.js`.
- Phản hồi thành công theo dạng `{ "ok": true, "data": ... }`; phản hồi lỗi theo dạng `{ "ok": false, "code": "...", "message": "..." }`.

## Không được làm
- Không sửa tay hoặc để mã thử nghiệm ghi vào `data/devices.json` (đây là sổ mượn thật; test dùng dữ liệu sao chép trong thư mục tạm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi tên (đây là luật kiểm tra chung của nhóm).
- Không cài thêm gói npm (repo dùng Node thuần, không có gói ngoài).
- Không tự commit thay Nam (Nam phải đọc diff trước khi commit).