# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `31e3c62` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thay thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra `['T3']`, không truyền `status` trả mảng mới 6 việc, `done: 'false'` và `done: 1` được coi là chưa xong. |
| 2 | B | `f8d0095` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `countOverdueByAssignee` ở `src/report.js`; 2 test phần B, 3 test phần A và 4 test cũ qua; thử `new Date(2026,11,7,9,0)` ra `{ Nam: 2, 'Chưa giao': 1 }`, `new Date('bad')` ném lỗi `Thời điểm không hợp lệ`, tên có khoảng trắng được trim và `done: 'false'` vẫn tính chưa xong. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa `src/filters.js`. Cài đặt hàm `filterByStatus(tasks, status)` trả về mảng mới giữ nguyên thứ tự: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong (`done !== true`), `'done'` lấy việc đã xong (`done === true`). Chuẩn hóa `status` bằng `trim().toLowerCase()`; giá trị khác (kể cả không truyền, `null`, số) thì trả mảng mới gồm mọi việc, không báo lỗi và không làm thay đổi danh sách truyền vào.

### Lượt 2

Chỉ sửa `src/report.js`. Cài đặt hàm `countOverdueByAssignee(tasks, now)` đếm số việc quá hạn theo người phụ trách. Việc quá hạn là việc có `done !== true` và `due` (dạng `YYYY-MM-DD`, bỏ qua `null`/rỗng/thiếu) nhỏ hơn ngày của `now` theo giờ máy (`getFullYear`, `getMonth`, `getDate`). Tên người bỏ khoảng trắng hai đầu; trống hoặc thiếu ghi `'Chưa giao'`. Chỉ giữ khóa có ít nhất 1 việc quá hạn. Nếu `now` không phải `Date` hợp lệ (`!(now instanceof Date) || Number.isNaN(now.getTime())`) thì ném `Error('Thời điểm không hợp lệ')`.
