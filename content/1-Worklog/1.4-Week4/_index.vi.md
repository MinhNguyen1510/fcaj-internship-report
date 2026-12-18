---
title: "Worklog Tuần 4"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Tóm tắt tuần 4

Tuần này tập trung vào cách **tự động đưa dữ liệu vào AWS**. Mình đã học cách dùng **Lambda + SQS** để tự động xử lý file mới tải lên S3 mà không sợ mất file lỗi, và cách dùng **AWS DMS** để sao chép thay đổi từ cơ sở dữ liệu về S3.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 4 – Thứ 6)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (20/10)** | **Tự động xử lý file mới (Lambda + EventBridge)** | • **AWS Lambda:** Chạy đoạn code Python ngắn (tối đa 15 phút) chỉ khi có sự kiện, không tốn tiền khi rảnh.<br>• **Kích hoạt tự động:** Khi có file mới vào `bronze/incoming/`, S3/EventBridge tự gọi Lambda kiểm tra dữ liệu và lưu bản sạch sang `silver/`. | • Dựng luồng S3 → EventBridge → Lambda kiểm tra cấu trúc file JSON mới tải lên.<br>• [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| **Thứ 4 (21/10)<br>*(Lên VP)*** | **Xử lý file lỗi (SQS & Dead-Letter Queue)** | • **Hàng đợi SQS:** Giúp các file đổ về cùng lúc xếp hàng chờ xử lý trật tự, tránh làm quá tải Lambda.<br>• **Dead-Letter Queue (DLQ):** Hàng đợi chứa lỗi riêng cho các file bị hỏng sau nhiều lần thử lại, không làm kẹt các file bình thường. | • Gắn SQS + DLQ trước Lambda và gửi thử một file JSON hỏng để kiểm tra file lỗi được tách riêng sang DLQ.<br>• [Amazon SQS & DLQ Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| **Thứ 6 (23/10)<br>*(Lên VP)*** | **Đồng bộ Database (AWS DMS) & Dọn dẹp** | • **AWS DMS làm gì:** Sao chép bảng và các thay đổi (`INSERT`, `UPDATE`, `DELETE`) từ database (như PostgreSQL) về S3.<br>• **Biết thêm công cụ khác:** Nắm nhanh Transfer Family (nhận file SFTP) và AppFlow (lấy dữ liệu SaaS).<br>• **Dọn dẹp:** Xóa ngay RDS và DMS sau khi test. | • Thử nghiệm luồng RDS PostgreSQL → AWS DMS → S3, gộp thay đổi vào Iceberg rồi xóa sạch RDS và DMS.<br>• [AWS DMS User Guide](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) |

---

### Điều đọng lại sau tuần 4

1. **Lambda + SQS + DLQ** là mẫu thiết kế gọn nhẹ, an toàn để tự động hóa việc nhận file trên S3.
2. **AWS DMS** giúp chép dữ liệu và thay đổi từ database về S3 nhanh chóng mà không cần tự viết script kết nối.
3. Luôn xóa ngay RDS và DMS thử nghiệm sau khi làm xong để tránh phí tính theo giờ.
