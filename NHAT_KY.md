# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Hoàng Trung Dũng
- Lớp: CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: có
- Ngày làm: 11/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 5/9 đạt; tình huống hỏng: 2, 3, 4, 5. |
| Diff | `git status --short`, `git diff --stat` | Không có tệp thay đổi. Working tree sạch. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | Lệnh rename không được hỗ trợ, app in thông báo cách dùng chỉ có add/list/done. Lệnh list vẫn hiển thị tên cũ và trạng thái ban đầu. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chưa có kết quả đối chiếu ban_luu.txt và ban_sau.txt. |

Bổ sung bằng chứng Git:

- git log --oneline -5: chỉ có c1cad65 Yêu cầu: lệnh rename và ed8ce9c Điểm xuất phát.

- git status: working tree clean.

- Kiểm tra todos.json: dữ liệu không thay đổi, nextId vẫn là 3; công việc #1 vẫn đã xong, công việc #2 vẫn chưa xong.

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lệnh rename chưa được triển khai. | Loại bỏ | Chạy node todo.js rename 1 "Đặt phòng họp tầng 3" nhưng app báo cách dùng, không hỗ trợ rename. |
| Kiểm thử tự động chỉ đạt 5/9. | Loại bỏ | Các tình huống 2, 3, 4, 5 bị hỏng, đều liên quan đến chức năng rename. |
| Không có thay đổi code từ Agent. | Loại bỏ | git status báo working tree clean, git diff không có nội dung thay đổi. |
| Ba lệnh add, list, done vẫn hoạt động. | Giữ | Kiểm thử tình huống 1 đạt; chạy node todo.js list hiển thị đúng danh sách công việc. |
| Dữ liệu công việc được giữ nguyên sau lần thử rename thất bại. | Giữ | Kiểm tra todos.json: ID, tên, trạng thái và nextId không thay đổi. |

## 3. Số liệu

- Số lượt em gửi cho agent: 5
- Bộ kiểm tra ngay khi agent báo xong: 5/9
- Bộ kiểm tra sau khi em xử lý: 5/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không ghi nhận tệp nào bị thay đổi qua Git diff.
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
