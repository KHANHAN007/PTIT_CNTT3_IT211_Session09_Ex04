# Phân tích cấu hình Logback đa môi trường

## 1. Môi trường Dev

- Mục đích chính của Dev là hỗ trợ lập trình viên debug nhanh.
- Log nên được in trực tiếp ra Console để dễ quan sát khi chạy ứng dụng trong IntelliJ hoặc Terminal.
- Level phù hợp là DEBUG vì Dev cần xem nhiều thông tin chi tiết hơn trong quá trình kiểm tra lỗi.
- Không nhất thiết phải ghi log ra file vì máy Dev thường chỉ chạy tạm thời.

## 2. Môi trường Prod

- Mục đích chính của Prod là giám sát hệ thống khi chạy thật.
- Log cần được lưu ra file để sau khi server restart vẫn còn dữ liệu kiểm tra.
- Level phù hợp là INFO để ghi nhận các hoạt động quan trọng nhưng không quá chi tiết như DEBUG.
- Cần Rolling File để tránh file log tăng vô hạn làm đầy ổ cứng.
- Cần nén và lưu log theo ngày để dễ quản lý, tra cứu và tiết kiệm dung lượng.
- Quy tắc cắt file 10MB và giữ tối đa 30 ngày giúp hệ thống ổn định lâu dài.