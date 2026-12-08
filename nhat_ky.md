# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `f23d8c7` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js`; 3/3 test phần A và 4 test cũ qua; thử thêm `node -e` với `' Done '` ra `['T3']`, không truyền/`null`/số trả mảng mới 6 việc, dữ liệu xấu `done: 'false'` và `done: 1` được tính là chưa xong. |
| 2 | B | `56a9c8d` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa thân hàm `countOverdueByAssignee` trong `src/report.js`, lấy ngày theo giờ máy (`getFullYear`/`getMonth`/`getDate`); 2/2 test phần B, 3 test phần A và 4 test cũ qua; thử thêm `node -e` lúc `00:30` ngày `08/12` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, ngày `01/12` ra `{}`, dữ liệu xấu trim tên và gom `'Chưa giao'`, `now` sai ném `Thời điểm không hợp lệ`. |
| 3 | C | `831e3b3` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` trong `src/tasks.js`, giữ nguyên `tasks` và `markDone`; 3/3 test phần C, phần A, phần B và 4 test cũ qua; thử thêm `node -e` với chuỗi 60 ký tự có khoảng trắng hai đầu được trim và không đổi mảng gốc, chuỗi toàn dấu cách/`null`/số báo `Tiêu đề phải là chuỗi khác rỗng`, 61 ký tự báo `Tiêu đề tối đa 60 ký tự`, mã `T9` báo `Không có việc T9`. |
| - | D | `1e262aa` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Chỉ sửa thân hàm `renderTabs` trong `src/tabs.js`; toàn bộ 14/14 test qua; thử thêm `node -e` với `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `'  Done  '` chọn `Đã xong`, không truyền/`null`/số/chuỗi lạ mặc định chọn `Tất cả`, dữ liệu xấu `done: 'false'` và `done: 1` được đếm vào `Đang làm`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm hay tệp khác. Một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, thiếu `done`, `'false'`, `1`) là chưa xong. `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong; giá trị khác (kể cả không truyền, `null`, số) thì lấy mọi việc và không báo lỗi. Luôn trả mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách hay phần tử truyền vào.

### Lượt 2
Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa tệp nào khác. Kiểm tra `now` phải là đối tượng `Date` hợp lệ, nếu không thì ném `Error('Thời điểm không hợp lệ')`. Việc quá hạn là việc có `done !== true` và có `due` dạng `YYYY-MM-DD` nhỏ hơn ngày của `now` theo giờ máy (đúng ngày hôm nay chưa quá hạn; hạn trống, `null` hoặc thiếu `due` thì bỏ qua). Tên người phụ trách bỏ khoảng trắng hai đầu; nếu trống, `null` hoặc thiếu trường `assignee` thì tính vào `'Chưa giao'`. Chỉ trả các khóa có số việc quá hạn >= 1, không có ai thì trả `{}`; không làm thay đổi dữ liệu truyền vào.

### Lượt 3
Chỉ sửa hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, không sửa `tasks`, `markDone` hay tệp khác. Kiểm tra `newTitle`: nếu không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu sau khi bỏ khoảng trắng hai đầu dài hơn 60 ký tự thì ném `Error('Tiêu đề tối đa 60 ký tự')`; nếu không có việc nào có mã `id` thì ném `Error('Không có việc ' + id)`. Khi hợp lệ, trả danh sách mới với tiêu đề của việc `id` đã bỏ khoảng trắng hai đầu, giữ nguyên mọi trường khác và không làm thay đổi danh sách hay đối tượng việc truyền vào.

