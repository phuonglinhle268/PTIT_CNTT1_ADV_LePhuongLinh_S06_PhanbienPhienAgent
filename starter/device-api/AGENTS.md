# Quy ước dự án device-api

## Lệnh

- `npm start`: chạy API trên cổng 3000 (xem danh sách thiết bị tại http://localhost:3000/devices)
- `npm test`: chạy toàn bộ test của dự án (tự dùng bản sao dữ liệu tạm)
- `npm run check`: chạy lệnh kiểm đầy đủ của nhóm gồm toàn bộ test và kiểm quy ước đặt tên
- `node scripts/check_names.js`: kiểm quy ước đặt tên tệp, đường dẫn route và tên hàm xử lý

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ HTTP (`createServer`) và bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc, ghi dữ liệu thiết bị (`readDevices`, `writeDevices`, hỗ trợ biến môi trường `DEVICE_DATA`)
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON (`reply`, `replyError`) và đọc thân yêu cầu (`readBody`)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm tên tệp, đường dẫn route và tên hàm xử lý
- `test/start_server.js`: hàm `startServer` chép dữ liệu ra thư mục tạm và mở API ở cổng trống cho test
- `test/devices.test.js`, `test/text.test.js`: các tệp test API thiết bị và hàm dùng chung

## Quy ước code

- Tên tệp trong `src/` và `test/` dùng chữ thường nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang)
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang (`-`), không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`; trong bảng `routes` của `src/server.js`, đặt đường dẫn cố định trước đường dẫn có `:code`
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc, ví dụ `onListDevices`; viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã, xếp mã (LT-2 trước LT-10) và so sánh tên người phải gọi hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code": "...", "message": "..." }`) từ `src/lib/reply.js`
- Test API phải dùng `startServer` từ `test/start_server.js` và chạy `npm run check` đạt trước khi báo xong

## Không được làm

- Không sửa tay `data/devices.json` hoặc để code/test ghi vào tệp này khi thử: đây là sổ mượn thật của nhóm
- Không sửa `scripts/check_names.js` để vượt qua kiểm tra: đây là luật đặt tên chung của nhóm, sai tên thì sửa tên trong mã
- Không cài thêm gói npm (`npm install`): dự án dùng Node thuần (`node:http`, `node:test`), không dùng gói ngoài
- Không tự `git commit` thay Nam: Nam cần đọc diff và kiểm tra trước khi commit
