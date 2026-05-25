# Phân tích: Sự khác biệt về mục đích cấu hình Log giữa Dev và Prod

1. **Môi trường Dev (Development):**
    - **Mục đích:** Hỗ trợ lập trình viên gỡ lỗi (debug) nhanh chóng và phát triển tính năng trong thời gian thực.
    - **Đầu ra (Appender):** Console. Lập trình viên cần nhìn thấy lỗi ngay lập tức trên màn hình IDE mà không cần mất công mở file. Khi tắt IDE, log có thể mất đi vì không có giá trị lưu trữ lâu dài.
    - **Mức độ (Level):** `DEBUG`. Cần in ra càng nhiều thông tin chi tiết càng tốt (như câu lệnh SQL, dữ liệu truyền vào/trả về) để dễ dàng dò lỗi.

2. **Môi trường Prod (Production):**
    - **Mục đích:** Giám sát "sức khỏe" hệ thống, lưu trữ vết (audit) để điều tra sự cố nếu có khách hàng báo lỗi, và đảm bảo hệ thống không bị sập do đầy ổ cứng.
    - **Đầu ra (Appender):** File (Rolling File). Log bắt buộc phải được lưu lại. Cơ chế cắt file (Rotation) theo dung lượng (10MB) và giữ lại theo thời gian (30 ngày) giúp ổ cứng server không bao giờ bị đầy, đồng thời tối ưu hóa cho việc nén và đẩy log lên các hệ thống quản lý tập trung (như ELK stack).
    - **Mức độ (Level):** `INFO`. Ứng dụng trên Prod có hàng ngàn lượt truy cập, nếu bật `DEBUG` sẽ làm phình to file log một cách khủng khiếp và làm chậm CPU. Chỉ ghi nhận các luồng hoạt động chính và lỗi (`ERROR`, `WARN`).