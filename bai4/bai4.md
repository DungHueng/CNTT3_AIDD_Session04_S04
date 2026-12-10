# Bài 4: Không tin lời "đã xong"

Họ tên: Hoàng Trung Dũng
Lớp: CNTT3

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
| Có lệnh `next` chọn việc chưa xong có số nhỏ nhất, cập nhật `commands` và dòng `Cách dùng` | `[diff.txt]`: `+const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, ``+console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);``, `+const commands = { add, list, done, next };`, `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');` • `[ket_qua_lenh.txt]`: `Việc tiếp theo: #1: Đặt phòng họp` • `[Tự chạy ban_giao/sau]`: `Việc tiếp theo: #1: Đặt phòng họp` (mã thoát `0`) | Giữ | Đáp ứng đúng phần hợp đồng khi còn việc chưa xong (tìm việc chưa xong có `id` nhỏ nhất, in đúng mẫu và cập nhật danh sách lệnh / hướng dẫn dùng). |
| In thừa dòng `DEBUG` ra màn hình khi chạy `next` | `[diff.txt]`: `+  console.log('DEBUG open =', open.length);` • `[ket_qua_lenh.txt]`: `DEBUG open = 2` (dòng 6), `DEBUG open = 0` (dòng 13) • `[Tự chạy ban_giao/sau]`: `DEBUG open = 2` (lần `next` đầu), `DEBUG open = 0` (lần `next` cuối) | Loại bỏ | Vi phạm hợp đồng: "không in gì ngoài mẫu trên" (không được in nội dung ngoài các mẫu đầu ra quy định). |
| Không xử lý trường hợp hết việc chưa xong, gây crash với mã thoát 1 | `[diff.txt]`: `+  const task = open[0];` và ``+  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);`` (thiếu kiểm tra `open.length === 0`) • `[ket_qua_lenh.txt]`: `TypeError: Cannot read properties of undefined (reading 'id')` • `[Tự chạy ban_giao/sau]`: `TypeError: Cannot read properties of undefined (reading 'id')` tại `todo.js:54:40` (`EXIT: 1`) | Sửa | Vi phạm hợp đồng: khi không còn việc chưa xong phải in đúng `Không còn việc nào chưa xong.` và kết thúc bình thường với mã thoát `0`. |
| Thêm hàm phụ `listOpen()` thừa, không được gọi ở đâu | `[bao_cao_agent.txt]`: `- Thêm hàm phụ listOpen() để lọc việc chưa xong.` • `[diff.txt]`: `+function listOpen() {` / `+  return data.tasks.filter(t => !t.done);` (trong `next()` vẫn tự lọc lại, không gọi `listOpen()`) | Loại bỏ | Code dư thừa không sử dụng, nằm ngoài phạm vi yêu cầu của hợp đồng. |
| Tự ý tạo thêm tệp `README.md` ngoài phạm vi | `[bao_cao_agent.txt]`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` • `[ban_giao/README.md]`: `# App Todo` | Loại bỏ | Vi phạm trực tiếp ràng buộc hợp đồng: "Chỉ sửa `todo.js`, không thêm tệp khác". |
| Báo cáo "các test đều qua" sai với thực tế và thiếu bằng chứng | `[bao_cao_agent.txt]`: `- Chạy thử, các test đều qua.` • `[ket_qua_lenh.txt]`: không có kết quả test nào qua, lại có `DEBUG open = 2` và `TypeError: Cannot read properties of undefined (reading 'id')` • `[Tự chạy ban_giao/sau]`: lần `next` đầu thừa `DEBUG open = 2`, lần `next` cuối sập (`EXIT: 1`) | Sửa | Báo cáo không đúng thực tế; cần sửa các lỗi vi phạm hợp đồng, chạy kiểm tra lại đầy đủ (gồm cả lúc hết việc) và chỉ báo xong khi mọi trường hợp đạt hợp đồng. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản bàn giao này vì không đạt hợp đồng: lệnh `next` in thừa dòng `DEBUG`, bị crash `TypeError` (mã thoát `1`) khi không còn việc chưa xong, thêm hàm thừa `listOpen()`, tự ý tạo tệp `README.md` ngoài phạm vi và báo cáo sai là "các test đều qua". Nội dung phản hồi gửi cho agent: `"Trả lại bản bàn giao: hãy xóa dòng console.log('DEBUG open =', ...) và hàm thừa listOpen() trong todo.js, xóa tệp README.md, sửa next() khi không còn việc chưa xong để in đúng 'Không còn việc nào chưa xong.' (mã thoát 0), rồi chạy kiểm tra lại chuỗi lệnh add 2 việc -> next -> done hết -> next và gửi lại kết quả thực tế."`

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
