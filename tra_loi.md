# C3 - Lý do chọn từng hàng trong bảng trường hợp

Định nghĩa dùng để tính cột "Mong đợi": việc **chưa xong** và có hạn là **hôm nay hoặc ngày mai theo giờ máy**.

| Tên hàng | Thời điểm | Mong đợi | Lý do chọn |
|---|---|---|---|
| A 09:00 07/12 | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` | Hàng mẫu có cả việc hạn hôm nay (T2) và ngày mai (T4, T6), đồng thời có T5 đã xong cùng hạn hôm nay nên bắt được bản quên điều kiện "chưa xong". |
| B 05:00 08/12 | `new Date(2026, 11, 8, 5, 0)` | `'T4,T6'` | Chọn 05:00 sáng, trước 07:00, để bản lấy ngày theo UTC bị lùi sang 07/12 và trả thừa T2, trong khi giờ máy đã là 08/12. |
| C 09:00 31/12 | `new Date(2026, 11, 31, 9, 0)` | `'T7'` | Chọn ngày cuối tháng 12 để bản cộng 1 vào số ngày tạo ra `2026-12-32` và bỏ sót T7 hạn 01/01/2027. |
| D 09:00 06/12 | `new Date(2026, 11, 6, 9, 0)` | `'T1,T2'` | Chọn ngày có việc đã xong ở cả hôm nay (T3) và ngày mai (T5) để bắt bản quên "chưa xong" theo một kiểu khác với hàng A. |
