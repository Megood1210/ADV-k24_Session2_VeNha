# Nhật ký giao việc: màn hình việc theo trạng thái

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `a33e69b` | Tự nhận sửa file (Codex) | `src/filters.js` (Codex) | tests 14, pass 7, fail 7 | Giữ | `git status --short` chỉ có `src/filters.js`; diff chỉ thay thân `filterByStatus`. Ba test A qua; thử `' Done '` ra T3, `all` trả mảng mới và `done: 1` vẫn active. |
| 2 | B | `3c14eec` | Tự nhận sửa file (Codex) | `src/report.js` (Codex) | tests 14, pass 9, fail 5 | Giữ | Diff chỉ đổi thân hàm ở `src/report.js`; 2 test B, 3 test A và 4 test cũ qua. Thử `done: 'false'`, tên `' Linh '`, hạn null và `now` lỗi; kết quả đúng ở Việt Nam, UTC, New York. |
| 3 | C | `6b9c456` | Tự nhận sửa file (Codex) | `src/tasks.js` (Codex) | tests 14, pass 12, fail 2 | Giữ | Diff chỉ đổi thân `renameTask` trong `src/tasks.js`; 3 test C và các test cũ qua, chỉ D còn lỗi. Thử null, tiêu đề toàn khoảng trắng, 61 ký tự, mã T9 và 60 ký tự; thông báo đúng, danh sách gốc giữ nguyên. |
| - | D | `52f2be0` | Không dùng agent riêng (Codex trực tiếp) | `src/tabs.js` (Codex) | tests 14, pass 14, fail 0 | Giữ | `git status --short` chỉ có `src/tabs.js`; diff chỉ thay thân `renderTabs`. Thử `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)` và dữ liệu `done: 1` vẫn tính đang làm. |

## Yêu cầu đã gửi

Nội dung dưới đây là yêu cầu Codex dùng cho từng phần; phần A cũng từng được thử gửi Claude Code nhưng không được thực hiện do lỗi đăng nhập.

### Lượt 1

Phần A của bài todo-sprint. Chỉ sửa src/filters.js, chỉ phần hàm filterByStatus(tasks, status); không sửa tệp khác, không sửa test, không cài gói. Trạng thái đã xong khi và chỉ khi task.done === true. status là chuỗi thì trim và chuyển chữ thường; 'all' trả mọi việc, 'active' trả việc chưa xong, 'done' trả việc đã xong. Với status lạ, không truyền, null hoặc số, trả mọi việc và không báo lỗi. Luôn trả mảng mới, giữ thứ tự, không sửa danh sách hay từng việc đầu vào. Hoàn thành rồi báo tệp đã đổi và kết quả kiểm tra của bạn.

### Lượt 2

Phần B của bài todo-sprint. Chỉ sửa src/report.js, hàm countOverdueByAssignee(tasks, now); không sửa tệp khác, không sửa test, không cài gói. Trả đối tượng đếm theo người phụ trách chỉ với người có ít nhất một việc quá hạn. Quá hạn nghĩa là done !== true, due là chuỗi ngày YYYY-MM-DD không rỗng và trước ngày địa phương của now; hạn hôm nay và hạn trống không tính. Tên assignee trim, nếu null, thiếu hoặc rỗng thì dùng 'Chưa giao'. Dùng đúng now được truyền, hợp mọi múi giờ; now không phải Date hợp lệ thì ném Error('Thời điểm không hợp lệ'). Không sửa đầu vào.

### Lượt 3

Phần C của bài todo-sprint. Chỉ sửa src/tasks.js, hàm renameTask(list, id, newTitle); không sửa tệp khác, không sửa test, không cài gói. Trả mảng mới, tiêu đề của việc có mã id được trim, các trường khác và các việc khác giữ nguyên, không sửa đầu vào. Nếu newTitle không là chuỗi hoặc rỗng sau trim, ném Error('Tiêu đề phải là chuỗi khác rỗng'); nếu dài hơn 60 ký tự sau trim, ném Error('Tiêu đề tối đa 60 ký tự'); nếu không có mã id, ném Error('Không có việc ' + id).

