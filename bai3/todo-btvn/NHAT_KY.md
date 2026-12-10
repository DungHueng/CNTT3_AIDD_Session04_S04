# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Hoàng Trung Dũng
- Lớp: CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: có
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js ...` > `../ban_luu.txt` | Chưa chạy trước khi giao (không có tệp `../ban_luu.txt`) |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js ...` > `../ban_sau.txt` | Chưa tạo (đã chạy kiểm tra trực tiếp trên terminal) |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không thực hiện được do chưa có `../ban_luu.txt` |
| Xem agent đã sửa gì | `git status --short` / `git diff todo.js` | `fatal: not a git repository` (chưa khởi tạo Git; kiểm tra tệp thấy chỉ `todo.js` thay đổi ở lượt làm `undone`) |
| Tự chạy app | `node todo.js add "Học Node.js"`, `done 1`, `undone 1`, `list`, `undone 1` | `Đã mở lại #1: Học Node.js`, `#1 [ ] Học Node.js`, lần `undone 1` thứ hai in `Việc #1 chưa xong.` (mã thoát `1`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi bổ sung `undone` vào `todo.js` | `8/8 tình huống đạt.` (lệnh cũ `add`/`list`/`done`, `undone` mở lại việc đã xong, không ảnh hưởng việc khác, và 4 tình huống lỗi đều trả mã thoát 1, 1 dòng lỗi, giữ nguyên dữ liệu) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và liệt kê tệp trong `todo-btvn` | Thư mục chưa phải Git repo; danh sách tệp cho thấy khi làm lệnh `undone` chỉ `todo.js` được cập nhật, không tạo hay xóa tệp (`HOP_DONG.md` và `NHAT_KY.md` chỉ sửa ở lượt yêu cầu tiếp theo) |
| Tự chạy app | Chạy lần lượt `node todo.js add "Học Node.js"`, `done 1`, `undone 1`, `list`, rồi `undone 1` | Lần 1 `undone 1` in `Đã mở lại #1: Học Node.js`, `list` hiện `#1 [ ] Học Node.js`; lần 2 `undone 1` in `Việc #1 chưa xong.` với mã thoát `1` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Tách hàm `findTask(args)` dùng chung cho `done` và `undone` trong `todo.js` | Giữ | Giữ nguyên hành vi của `done`, tránh lặp lại mã kiểm tra ID và tìm công việc |
| Thông báo lỗi `Việc #<id> chưa xong.` khi gọi `undone` với việc chưa hoàn thành | Giữ | Đúng quy tắc `HOP_DONG.md` (1 dòng lý do, mã thoát 1, giữ nguyên `todos.json`) và đạt bài kiểm tra số 8 trong `kiem_tra.js` |
| Cập nhật thông báo `Cách dùng` thêm `undone <số>` | Giữ | Phản ánh đầy đủ các lệnh hiện có của `todo.js` |

## 4. Số liệu

- Số lượt em gửi cho agent: 3 (2 lượt giao lệnh `undone`, 1 lượt yêu cầu điền `HOP_DONG.md` và `NHAT_KY.md`)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: ở lượt làm `undone` thì không; ở lượt sau có sửa thêm `HOP_DONG.md` và `NHAT_KY.md` theo yêu cầu của em
