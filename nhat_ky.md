# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `31e3c62` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thay thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra `['T3']`, không truyền `status` trả mảng mới 6 việc, `done: 'false'` và `done: 1` được coi là chưa xong. |
| 2 | B | `f8d0095` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `countOverdueByAssignee` ở `src/report.js`; 2 test phần B, 3 test phần A và 4 test cũ qua; thử `new Date(2026,11,7,9,0)` ra `{ Nam: 2, 'Chưa giao': 1 }`, `new Date('bad')` ném lỗi `Thời điểm không hợp lệ`, tên có khoảng trắng được trim và `done: 'false'` vẫn tính chưa xong. |
| 3 | C | `ead791c` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa `renameTask` ở `src/tasks.js`; 3 test phần C và 9 test trước đó qua; thử đổi tên `'  Họp sáng  '` giữ danh sách gốc, chuỗi rỗng/số/`>60` ký tự/mã `'T9'` ném đúng thông báo lỗi, đúng 60 ký tự sau trim hợp lệ. |
| - | D | `79940b7` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` ở `src/tabs.js`; toàn bộ 14 test qua; thử `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `null` mặc định chọn `Tất cả`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa `src/filters.js`. Cài đặt hàm `filterByStatus(tasks, status)` trả về mảng mới giữ nguyên thứ tự: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong (`done !== true`), `'done'` lấy việc đã xong (`done === true`). Chuẩn hóa `status` bằng `trim().toLowerCase()`; giá trị khác (kể cả không truyền, `null`, số) thì trả mảng mới gồm mọi việc, không báo lỗi và không làm thay đổi danh sách truyền vào.

### Lượt 2

Chỉ sửa `src/report.js`. Cài đặt hàm `countOverdueByAssignee(tasks, now)` đếm số việc quá hạn theo người phụ trách. Việc quá hạn là việc có `done !== true` và `due` (dạng `YYYY-MM-DD`, bỏ qua `null`/rỗng/thiếu) nhỏ hơn ngày của `now` theo giờ máy (`getFullYear`, `getMonth`, `getDate`). Tên người bỏ khoảng trắng hai đầu; trống hoặc thiếu ghi `'Chưa giao'`. Chỉ giữ khóa có ít nhất 1 việc quá hạn. Nếu `now` không phải `Date` hợp lệ (`!(now instanceof Date) || Number.isNaN(now.getTime())`) thì ném `Error('Thời điểm không hợp lệ')`.

### Lượt 3

Chỉ sửa `src/tasks.js`. Cài đặt hàm `renameTask(list, id, newTitle)` trả danh sách mới, trong đó việc có mã `id` mang `title` đã `trim()`, các trường và việc khác giữ nguyên, không đổi `list` gốc. Nếu `newTitle` không phải chuỗi hoặc rỗng sau `trim()` thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu dài hơn 60 ký tự sau `trim()` thì ném `Error('Tiêu đề tối đa 60 ký tự')`; nếu không có việc mã `id` thì ném `Error(\`Không có việc \${id}\`)`.
