---
title: "Worklog Tuần 10"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Tóm tắt tuần 10

Tuần này tập trung vào **bảo vệ dữ liệu và kiểm tra chất lượng dữ liệu sạch**. Mình đã học phần cốt lõi của **AWS Lake Formation** (ẩn cột nhạy cảm), **KMS & Secrets Manager** (mã hóa và giấu mật khẩu an toàn), và **AWS Glue Data Quality** (chặn dữ liệu lỗi tự động).

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 4 – Thứ 6)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (01/12)** | **Ẩn cột nhạy cảm (Lake Formation)** | • **Vì sao chỉ dùng S3 chưa đủ:** S3 thông thường chỉ chặn được cả thư mục, không ẩn riêng được cột `số_điện_thoại` trong bảng.<br>• **AWS Lake Formation:** Cho phép phân quyền chi tiết tới từng **cột/dòng** để người phân tích chỉ thấy các cột công khai trên Athena. | • Cấu hình Lake Formation cho bảng mẫu để `DataAnalyst` chỉ xem cột công khai còn `DataEngineer` xem toàn bộ.<br>• [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) |
| **Thứ 4 (02/12)<br>*(Lên VP)*** | **Mã hóa & Giấu mật khẩu (KMS & Secrets Manager)** | • **AWS KMS:** Quản lý khóa mã hóa bảo vệ dữ liệu lưu trữ.<br>• **Secrets Manager:** Lưu mật khẩu database an toàn thay vì viết cứng vào script Python.<br>• **Che thông tin cá nhân:** Băm hoặc che bớt email/SĐT ngay trong bước ETL trước khi lưu sang Silver/Gold. | • Lưu mật khẩu DB giả lập vào Secrets Manager, đọc ra bằng Python và viết bước che bớt cột email/SĐT.<br>• [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| **Thứ 6 (04/12)<br>*(Lên VP)*** | **Chặn dữ liệu lỗi (Glue Data Quality) & Dọn dẹp** | • **Glue Data Quality:** Viết các điều kiện kiểm tra đơn giản (ví dụ: `order_id` không được trống, `amount >= 0`). Nếu gặp dữ liệu lỗi, hệ thống sẽ báo hoặc dừng trước khi đẩy lên Gold.<br>• **Dọn dẹp:** Xóa secret và khóa KMS thử nghiệm để tránh phí hàng tháng. | • Chạy thử kiểm tra Glue Data Quality với 1 dòng giá trị âm giả lập, sau đó dọn sạch tài nguyên bảo mật thử nghiệm.<br>• [AWS Glue Data Quality Guide](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) |

---

### Điều đọng lại sau tuần 10

1. **AWS Lake Formation** giúp ẩn các cột nhạy cảm tùy theo từng vai trò khi truy vấn trên Athena.
2. Luôn cất mật khẩu vào **Secrets Manager** (không để trong code) và che thông tin cá nhân ngay từ tầng xử lý.
3. **AWS Glue Data Quality** giúp chặn dữ liệu sai lệch trước khi lên báo cáo.
