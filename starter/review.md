# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 test qua) |
| `npm run check` | Test 11/11 qua, nhưng kiểm tên chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết camelCase, không viết chữ thường nối bằng dấu `_` | Tin nhắn 6 (kiểm tự động bởi `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Tên tệp test `test/checkList.test.js` viết camelCase, không viết chữ thường nối bằng dấu `_` | Tin nhắn 6 (kiểm tự động bởi `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng, không viết chữ thường nối bằng dấu `-` | Tin nhắn 7 (kiểm tự động bởi `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`) và đọc `git diff` / `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` + việc (như `onListDevices`) | Tin nhắn 8 (kiểm tự động bởi `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList`) và đọc `src/routes/checkList.js`, `src/server.js` |
| Đặt hàm xử lý route ở tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short` và đọc `src/server.js`, `src/routes/devices.js` |
| Viết mới hàm `cleanCode` (trong `src/routes/checkList.js`) trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` (trong `src/lib/text.js`) | Tin nhắn 4, 10 (`upperCode` đổi thành `normalizeCode` ở commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show 671b810` |
| Viết mới hàm `codeOrder` (trong `src/routes/checkList.js`) trùng chức năng xếp mã với hàm đã có `compareCode` (trong `src/lib/text.js`) | Tin nhắn 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Bản của agent tuy qua 11/11 test (`npm test`) nhưng không đạt lệnh kiểm đầy đủ của nhóm (`npm run check` báo 4 chỗ sai quy ước đặt tên tệp, đường dẫn route và tên hàm xử lý). Ngoài ra, agent tự viết lại hai hàm `cleanCode`, `codeOrder` trùng với hàm dùng chung `normalizeCode`, `compareCode` trong `src/lib/text.js` và tách route ra ngoài `src/routes/devices.js`, nên cần trả lại để sửa đúng quy ước trước khi commit.
