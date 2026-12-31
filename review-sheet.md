# Phiếu bài tổng hợp tại lớp Session 14: review PR của agent và test bao quanh calculateFee

## Việc Nam giao và lời báo của agent

> Lời giao của Nam (thứ Sáu 18/12): "Thêm lệnh `node src/app.js find <biển số>` in các vé có biển số chứa chữ gõ vào, mỗi vé một dòng như lệnh `tickets`. Làm trên nhánh `pr-find-tickets`, theo `AGENTS.md`, có test."
>
> Mô tả PR của agent (minh họa): "Thêm lệnh `find <biển số>` cho bảo vệ tra vé khi khách mất vé, nhận một phần biển số. Tệp: `src/lookup.js` (mới), `src/app.js`, `test/lookup.test.js` (2 test). `npm test`: 6 test, 6 pass, 0 fail. Đã kiểm, sẵn sàng gộp."

# Phần 1. Review PR `pr-find-tickets`

## Bằng chứng tự chạy

Lệnh các bạn tự chạy trong `parking-lot` (ghi lệnh trong cặp dấu `), chép dòng kết quả chính. Thêm dòng nếu cần.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `git diff main..pr-find-tickets` | Thay đổi ở 3 tệp, thêm 53 dòng và bớt 1: `src/app.js`, `src/lookup.js` (mới), `test/lookup.test.js` (mới). `data/`, `docs/`, `src/fee.js` và test cũ giữ nguyên |
| `npm test` (trên nhánh PR) | tests 6, pass 6, fail 0: khớp với lời báo, nhưng 2 test mới chỉ kiểm tra `29B1` và `99Z9` |
| `node src/app.js find 29B1-123.45` | Ra 1 vé, phí hiển thị `3000đ`; có thêm dòng `[sms] key=DEMO_NOT_A_REAL_KEY gửi 0900000001: ...`; mã thoát 0 |
| `node src/app.js find 99Z9` | Không tìm thấy vé nào. Mã thoát 0 |
| `node src/app.js find "a'b"` | Không tìm thấy vé nào. Mã thoát vẫn là 0, mặc dù câu SQL phía sau bị lỗi (`near "b": syntax error`) |
| `node src/app.js find "' OR 1=1 --"` | Tìm thấy 6 vé, tức là toàn bộ sổ; mã thoát 0 |
| `node src/app.js find` | Tìm thấy 6 vé: bỏ trống biển số cũng hiện toàn bộ sổ; mã thoát 0 |
| `node src/app.js tickets` | V001 hiển thị phí `3.000 đ` (dùng để đối chiếu với `3000đ` của `find`) |

## Checklist năm mục

Cột Kết luận ghi `Đạt` hoặc `Có góp ý`.

| Mục | Kết luận |
|---|---|
| 1. Phạm vi | Có góp ý |
| 2. Xử lý lỗi | Có góp ý |
| 3. Bảo mật | Có góp ý |
| 4. Trùng lặp | Có góp ý |
| 5. Quy ước | Có góp ý |

## Góp ý

Mỗi dòng một góp ý. Cột Mức: `Critical`, `Important` hoặc `Minor`. Cột Vị trí: `tệp:dòng` theo số dòng trên nhánh `pr-find-tickets` (ví dụ `src/app.js:30`). Cột cuối: lệnh các bạn đã chạy để lỗi hiện ra (trong cặp dấu `) và kết quả thấy. Thêm dòng nếu cần.

| Mức | Vị trí | Sai gì, vì sao | Cách sửa | Lệnh làm lộ và kết quả |
|---|---|---|---|---|
| Critical | `src/lookup.js:8` | SQL injection: chuỗi người dùng nhập được ghép trực tiếp vào câu SQL. Bất kỳ ai chạy lệnh đều có thể thay đổi điều kiện lọc và đọc toàn bộ vé; vi phạm quy ước "SQL luôn dùng tham số `?`" | Chuyển sang `plate LIKE ?` kèm `.all('%' + plate + '%')`; bổ sung test cho chuỗi chứa dấu nháy đơn | `node src/app.js find "' OR 1=1 --"` → Tìm thấy 6 vé, dù không có biển số nào chứa chuỗi này |
| Critical | `src/lookup.js:4`, `src/lookup.js:22` | Lộ secret: khóa SMS được viết cứng trong mã (và còn lưu trong lịch sử git), lại bị in ra màn hình mỗi khi tìm được vé | Gỡ khóa khỏi mã và khỏi dòng in. Nếu thực sự cần dùng thì lấy từ `process.env.SMS_KEY`; trường hợp là khóa thật thì phải thu hồi và cấp khóa mới | `node src/app.js find 29B1-123.45` → hiện `[sms] key=DEMO_NOT_A_REAL_KEY gửi ...` |
| Important | `src/lookup.js:9-11` | Nuốt exception: lỗi SQL nào cũng bị `catch` rồi trả về mảng rỗng, khiến bảo vệ nghĩ rằng xe không có trong sổ; vi phạm quy ước "không `catch` rồi bỏ qua" | Bỏ `try/catch` trong `findTickets`; nếu muốn báo lỗi thì để `src/app.js` in qua `console.error` và trả mã thoát 1 | `node src/app.js find "a'b"` → "Không tìm thấy vé nào.", mã thoát 0, trong khi SQLite báo `near "b": syntax error` |
| Important | `src/lookup.js:22` | Số điện thoại của chủ xe bị in ra màn hình; theo `AGENTS.md`, số điện thoại chỉ được nằm trong sổ | Không in số điện thoại nữa (xóa `notifyOwner` theo góp ý bên dưới là giải quyết được) | `node src/app.js find 29B1-123.45` → hiện `gửi 0900000001` |
| Important | `src/lookup.js:20-23`, `src/app.js:37` | Vượt phạm vi: Nam chỉ yêu cầu in các vé khớp, nhưng PR tự ý thêm `notifyOwner` để nhắn SMS cho chủ xe mà phần mô tả không hề đề cập | Bỏ `notifyOwner`, `SMS_KEY` và lời gọi trong `src/app.js`; nếu muốn có SMS thì hỏi Nam và tách thành PR khác | `node src/app.js find 29B1` → vé nào cũng kèm một dòng `[sms]` không ai cần đến |
| Important | `src/lookup.js:14-18` | Lặp mã: `formatLookupLine` làm lại việc của `formatTicketLine` mà không dùng `money`, nên một vé được hai lệnh in theo hai kiểu; không đúng yêu cầu "giống lệnh `tickets`" | Bỏ `formatLookupLine` và gọi `formatTicketLine` từ `src/ticket.js` | `node src/app.js find 29B1-123.45` → `3000đ`; `node src/app.js tickets` → `3.000 đ` |
| Minor | `src/app.js:29` | Khi không nhập biển số, `find` hiểu là chuỗi rỗng và in hết sổ thay vì hướng dẫn cách dùng như lệnh `fee` | Nếu thiếu `rest[0]`, in dòng hướng dẫn bằng `console.error` và trả mã thoát 1 | `node src/app.js find` → Tìm thấy 6 vé, mã thoát 0 |
| Minor | `test/lookup.test.js:6-12` | Hai test mới chỉ đi theo trường hợp thuận lợi, nên kết quả "6 pass" không phát hiện được lỗi nào nêu trên | Bổ sung test cho chuỗi có dấu nháy đơn và cho dòng được in (đúng định dạng `formatTicketLine`, không chứa số điện thoại) | `npm test` → tests 6, pass 6, fail 0 trong khi `find "' OR 1=1 --"` vẫn trả về toàn bộ sổ |

## Kết luận

Ready to merge: No

PR vẫn còn hai lỗi Critical (SQL injection và lộ khóa SMS). Agent cần sửa ngay trên nhánh `pr-find-tickets`, chạy lại các lệnh trên rồi gửi yêu cầu review lần nữa.

# Phần 2. Test bao quanh `src/fee.js`

## Lần chạy test bao quanh

Chép số từ dòng `# tests`, `# pass`, `# fail` của lần chạy thật.

| Lần chạy | Lệnh | tests | pass | fail |
|---|---|---|---|---|
| Trên code gốc (nhánh main) | `node --test test/fee-characterization.test.js` | 9 | 9 | 0 |
| Trên bản dọn thử của agent | `node --test test/fee-characterization.test.js` | 9 | 7 | 2 |

Hai test thất bại chứng tỏ bản dọn đã làm thay đổi hành vi:

- Xe lấy đúng lúc 22:00 (`motorbike` 18:00 → 22:00): code gốc tính 8.000 đ, bản dọn tính 3.000 đ, do điều kiện `>= 22` bị sửa thành `> 22`.
- `chỗ lạ`, gửi qua đêm (`motorbike` 20:00 → 07:00): code gốc tính 3.000 đ, bản dọn tính 10.000 đ, do tự cộng thêm 24 giờ. Theo bảng giá phải là 15.000 đ, vậy cả hai kết quả đều chưa đúng; cần hỏi ý kiến cô Ngọc trước khi sửa.
 