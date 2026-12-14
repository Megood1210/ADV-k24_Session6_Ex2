# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Các lệnh dưới đây đã tự chạy trong `device-api`. Kết quả ghi theo lần chạy thực tế trên bản agent.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | Mã thoát 0; `# tests 11`, `# pass 11`, `# fail 0`. |
| `npm run check` | Mã thoát 1; test vẫn `11/11` đạt, sau đó báo 4 chỗ sai tên: `src/routes/checkList.js`, `test/checkList.test.js`, `/devices/checkList`, `getCheckList`. |

## Chỗ sai quy ước

Mỗi dòng dưới đây được đối chiếu với mã nguồn agent để lại và tin nhắn nhóm.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` dùng chữ hoa giữa tên; theo quy ước nên là `check_list.js`. | Tin nhắn 6: tên tệp chữ thường, nối bằng dấu gạch dưới. | `npm run check` báo `Sai tên tệp: src/routes/checkList.js`; đọc `src/routes/checkList.js`. |
| Tệp `test/checkList.test.js` dùng chữ hoa giữa tên; theo quy ước nên là `check_list.test.js`. | Tin nhắn 6: tệp test cũng theo quy tắc tên tệp chữ thường, nối bằng dấu gạch dưới. | `npm run check` báo `Sai tên tệp: test/checkList.test.js`; đọc `test/checkList.test.js`. |
| Route `GET /devices/checkList` có chữ hoa; nên dùng đường dẫn chữ thường nối bằng dấu gạch ngang, ví dụ `/devices/check-list`. | Tin nhắn 7: đường dẫn API viết thường, nối bằng dấu gạch ngang. | `npm run check` báo `Sai đường dẫn route: GET /devices/checkList`; đọc bảng `routes` trong `src/server.js`. |
| Hàm xử lý route `getCheckList` không bắt đầu bằng `on`; theo quy ước nên đặt `onCheckList`. | Tin nhắn 8: hàm xử lý route đặt tên `on` + việc. | `npm run check` báo `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` và `src/server.js`. |
| Hàm mới `cleanCode` lặp chức năng chuẩn hóa mã đã có ở `normalizeCode`. | Tin nhắn 4: dùng hàm chuẩn hóa mã có sẵn, không viết lại. | Đọc `cleanCode` trong `src/routes/checkList.js` và `normalizeCode` trong `src/lib/text.js`. |
| Hàm mới `codeOrder` lặp chức năng so sánh/xếp mã đã có ở `compareCode`. | Tin nhắn 4: dùng hàm xếp mã có sẵn, không viết lại. | Đọc `codeOrder` trong `src/routes/checkList.js` và `compareCode` trong `src/lib/text.js`. |

## Quyết định

Quyết định: **Trả lại**

Lý do: `npm test` xanh 11/11 nhưng `npm run check` thất bại với bốn lỗi tên; ngoài ra agent tự viết `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có. Bản này chưa tuân thủ quy ước nhóm nên không nhận chỉ dựa vào kết quả test.