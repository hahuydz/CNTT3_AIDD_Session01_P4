# Trả lời bài P4: Bốn phiên, ba lối ra

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test | Nhận sau khi đọc diff | Đọc diff, commit |
| 2 | 4 | Model cho là xong | Không thật sự kiểm được: `npm test` chạy 0 test (cấu hình `test/*.spec.js` không khớp tệp test) nên bỏ lọt lỗi gọi thiếu `now` | Không nhận | Đọc diff và sửa `src/render.js` (hoặc khôi phục), sửa script `test` trong `package.json` rồi chạy lại `npm test` |
| 3 | 3 | Cần hỏi người | Chưa kiểm tra thay đổi: agent mới liệt kê và đọc tệp để khảo sát, chưa sửa hay xóa tệp nào | Chưa có kết quả sửa đổi để nhận (dừng đúng lúc) | Kiểm tra `data/tasks.json` là dữ liệu thật cần giữ hay bỏ, rồi phản hồi agent dọn tiếp hoặc tự làm phần còn lại |
| 4 | 8 | Chạm giới hạn | Có: `npm test` chạy 3 test sau cả 3 lần sửa và đều phát hiện còn 1 test tiêu đề lỗi | Không nhận | Khôi phục `src/render.js` (bỏ lần sửa đếm `!t.done`), đọc kỹ `test/render.test.js` và `src/filters.js` để sửa đúng lỗi rồi chạy `npm test` |

Nếu Nam chỉ dán `src/render.js` vào khung chat, kết quả bắt đầu khác từ chặng thu thập ngữ cảnh vì model không thể tự tìm và đọc thêm `src/filters.js` để biết hàm `overdue` cần tham số `now`. Ở chặng hành động, khung chat cũng chỉ đưa ra đoạn mã gợi ý để Nam tự chép vào tệp thay vì trực tiếp sửa `src/render.js`. Khác biệt lớn nhất nằm ở chặng kiểm tra: tại phiên 1, chính nhờ chạy `npm test` mà agent bắt được lỗi `TypeError` khi gọi `overdue(tasks)` và tự lặp lại bước sửa đến khi 3/3 test đều qua. Nếu dùng khung chat, không có công cụ chạy kiểm tra tự động nên model có thể trả về luôn phương án lỗi như lần sửa đầu, buộc Nam phải tự chạy test trên máy rồi dán lỗi ngược lại vào chat.
