# Phân loại thông tin trước khi giao việc

Việc: thêm phần "Việc chưa giao" vào báo cáo tuần.

- Cột Agent: ghi `Đọc được` hoặc `Phải hỏi`.
- Cột Nguồn: nếu Đọc được, ghi tệp và dòng trong `todo-app` theo dạng `src/tasks.js:3`; nếu Phải hỏi, ghi câu bạn sẽ hỏi chị Linh, kết thúc bằng dấu chấm hỏi.
- Không sửa cột "Thông tin Nam cần".

| # | Thông tin Nam cần | Agent | Nguồn |
|---|---|---|---|
| 1 | Việc nào đang chưa có người phụ trách |Đọc được|src/tasks.js:7 — việc chưa giao có owner: null|
| 2 | Nhóm có những ai |Đọc được|src/team.js:1 — danh sách thành viên|
| 3 | Việc thế nào thì tính là quá hạn |Đọc được|src/filters.js:9 — điều kiện xác định việc quá hạn|
| 4 | Báo cáo chung tính theo mấy giờ trong ngày |Đọc được|src/app.js:6 — thời gian được đặt là T17:00:00|
| 5 | Bảng tính của chị Linh đọc những dòng nào của báo cáo |Phải hỏi|Bảng tính của chị đọc những dòng nào trong báo cáo tuần?|
| 6 | Phần mới đặt ở đâu trong báo cáo |Phải hỏi|Chị muốn phần ‘Việc chưa giao’ xuất hiện ở vị trí nào trong báo cáo?|
| 7 | Việc đã xong mà chưa có người thì có ghi vào phần mới không |Phải hỏi|Việc đã hoàn thành nhưng chưa có người phụ trách có cần đưa vào phần mới không?|
| 8 | Chị Linh cần phần này để làm gì |Phải hỏi|Chị cần phần ‘Việc chưa giao’ để phục vụ việc gì?|
