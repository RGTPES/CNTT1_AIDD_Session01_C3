# Lý do chọn từng hàng trong bảng trường hợp `cases`

1. **`A 09:00 07/12` (`'T2,T4,T6'`)**: Kiểm tra trường hợp ban ngày bình thường có đủ việc hạn hôm nay (`T2`), việc hạn ngày mai (`T4, T6`) và việc đã xong hạn hôm nay (`T5`) để bắt lỗi quên lọc `!t.done`, lỗi chỉ lấy hôm nay hoặc lỗi chỉ lấy ngày mai.
2. **`B 06:30 08/12` (`'T4,T6'`)**: Kiểm tra thời điểm sáng sớm trước 07:00 để bắt lỗi lấy ngày theo giờ UTC (lúc này giờ UTC vẫn là `2026-12-07` nên sẽ trả thừa `T2`).
3. **`C 10:00 31/12` (`'T7'`)**: Kiểm tra ngày cuối tháng, cuối năm để bắt lỗi tính ngày mai bằng cách cộng 1 vào số ngày (tạo ra `2026-12-32` thay vì `2027-01-01` khiến bỏ sót `T7`).
4. **`D 09:00 10/12` (`''`)**: Kiểm tra trường hợp không có việc nào đến hạn trong hôm nay hay ngày mai, đảm bảo hàm trả về rỗng và không đưa nhầm việc quá hạn hay việc không có hạn (`T8`) vào kết quả.
