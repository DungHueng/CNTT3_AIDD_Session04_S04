# Yêu cầu cho lệnh `rename`

Họ tên: Hoàng Trung Dũng
Lớp: CNTT3

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có theo số thứ tự.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc dự án, hiện có ba lệnh `add`, `list`, `done` (mô tả trong `HOP_DONG.md`). Dữ liệu lưu trong `todos.json` nằm cùng thư mục với `todo.js` (cấu trúc `{ nextId, tasks }`, mỗi việc gồm `id`, `title`, `done`). Khi `list`, mỗi việc in theo dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`, không tạo thêm tệp mới và không sửa `kiem_tra.js`, `kiem_khung.js`, `HOP_DONG.md`. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi cấu trúc lưu trữ của `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải giữ nguyên hành vi và định dạng đầu ra như trước. Khi `rename` thành công: giữ nguyên số `id` và trạng thái `done` của việc được đổi tên, không làm ảnh hưởng các việc khác; ghép các đối số sau `<số>` bằng dấu cách và cắt khoảng trắng hai đầu để nhận tên mới nhiều từ kể cả khi không có dấu nháy; in đúng `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi không làm được (số không hợp lệ, số không có trong danh sách, thiếu tên mới, hoặc tên mới rỗng / toàn khoảng trắng): in một dòng nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu trong `todos.json`.

Tiêu chí hoàn thành:
- Có việc #1 [x] "Đặt phòng họp" và #2 [ ] "Gửi lịch demo": chạy `node todo.js rename 1 "Đặt phòng họp tầng 3"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp tầng 3` và thoát mã 0; `node todo.js list` sau đó hiện `#1 [x] Đặt phòng họp tầng 3` và `#2 [ ] Gửi lịch demo`.
- Có việc #2 [ ] "Gửi lịch demo": chạy `node todo.js rename 2 Gửi lịch demo cho khách` (không có dấu nháy) in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` và `node todo.js list` hiện `#2 [ ] Gửi lịch demo cho khách`.
- Số không hợp lệ: chạy `node todo.js rename abc "Tên mới"` in một dòng nêu lý do, thoát mã 1 và dữ liệu trong `todos.json` không đổi.
- Số không có trong danh sách: khi chỉ có việc #1 và #2, chạy `node todo.js rename 99 "Tên mới"` in một dòng nêu lý do, thoát mã 1 và dữ liệu trong `todos.json` không đổi.
- Thiếu tên mới: chạy `node todo.js rename 1` in một dòng nêu lý do, thoát mã 1 và dữ liệu trong `todos.json` không đổi.
- Tên mới rỗng hoặc chỉ có khoảng trắng: chạy `node todo.js rename 1 "   "` (hoặc `node todo.js rename 1 ""`) in một dòng nêu lý do, thoát mã 1 và dữ liệu trong `todos.json` không đổi.
- Ba lệnh cũ giữ nguyên: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` chạy và in kết quả đúng như `HOP_DONG.md`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
