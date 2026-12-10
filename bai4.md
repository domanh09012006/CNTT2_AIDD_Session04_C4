# Bài 4: Không tin lời "đã xong"

Họ tên: Đỗ Đức Mạnh
Lớp: HN_KS24_CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` lọc việc chưa xong số nhỏ nhất và in đúng mẫu khi còn việc | `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` (`diff.txt`) và `Việc tiếp theo: #1: Đặt phòng họp` (chạy thử, mã thoát `0`) | Giữ | Chọn đúng việc chưa xong có `id` nhỏ nhất và in đúng mẫu `Việc tiếp theo: #<số>: <tên việc>` của hợp đồng. |
| Đăng ký lệnh `next` và giữ nguyên 3 lệnh cũ `add`, `list`, `done` | `+const commands = { add, list, done, next };` (`diff.txt`) và chạy thử `add`/`done` in `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp` (mã thoát `0`) | Giữ | Hợp đồng yêu cầu thêm lệnh `next` vào `todo.js` và không làm sai lệch hành vi các lệnh hiện có. |
| In thừa dòng `DEBUG` ra màn hình mỗi khi chạy `next` | `+  console.log('DEBUG open =', open.length);` (`diff.txt`) và dòng `DEBUG open = 2`, `DEBUG open = 0` (`ket_qua_lenh.txt` & chạy thử) | Loại bỏ | Hợp đồng quy định rõ "không in gì ngoài mẫu trên", nên dòng `DEBUG` là log gỡ lỗi thừa vi phạm hợp đồng. |
| Sập chương trình (`crash`) khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` tại dòng 54 của `sau/todo.js` (`ket_qua_lenh.txt` & chạy thử sau `done 1`, `done 2`, mã thoát `1`) | Sửa | Khi không còn việc chưa xong, hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát mã `0`, không được sập và thoát mã `1`. |
| Thêm hàm phụ `listOpen()` nhưng không hề sử dụng | `+function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }` (`diff.txt` & `sau/todo.js` dòng 44-47) | Loại bỏ | Hàm dư thừa không được gọi ở bất kỳ đâu trong `todo.js`, cần xóa bỏ để mã nguồn gọn sạch đúng phạm vi hợp đồng. |
| Tự ý thêm tệp `README.md` vào dự án | Agent ghi `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (`bao_cao_agent.txt`) và có tệp `ban_giao/README.md` | Loại bỏ | Hợp đồng quy định rõ "Chỉ sửa `todo.js`, không thêm tệp khác", nên tệp `README.md` nằm ngoài phạm vi cho phép. |
| Báo cáo "các test đều qua" mâu thuẫn với bằng chứng chạy thật | Agent ghi `- Chạy thử, các test đều qua.` (`bao_cao_agent.txt`), nhưng trong `ket_qua_lenh.txt` dòng 12-18 lệnh `node todo.js next` lần 2 bị sập | Sửa | Agent chưa kiểm tra đủ ca biên (hết việc chưa xong) mà vẫn báo đạt; cần khắc phục toàn bộ lỗi và kiểm chứng lại đủ cả hai trường hợp trước khi bàn giao. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Em quyết định **trả lại** bản giao nộp này vì kết quả chạy thử và `ket_qua_lenh.txt` cho thấy `node todo.js next` bị sập (`TypeError`, mã thoát `1`) khi hết việc chưa xong, in thừa dòng `DEBUG open = ...`, đồng thời thêm hàm `listOpen()` và tệp `README.md` trái với hợp đồng. Câu em gửi lại cho agent: "Bản giao nộp chưa đạt hợp đồng: hãy xóa tệp `README.md`, xóa hàm thừa `listOpen()` và dòng `console.log('DEBUG open =', ...)`, đồng thời sửa `next()` để khi không còn việc chưa xong thì in đúng `Không còn việc nào chưa xong.` với mã thoát `0`; kiểm chứng lại bằng cách chạy `node todo.js next` khi còn việc (chỉ in đúng 1 dòng `Việc tiếp theo: #<số>: <tên việc>`) và sau khi `done` hết mọi việc (in `Không còn việc nào chưa xong.`, mã thoát `0`)."

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
