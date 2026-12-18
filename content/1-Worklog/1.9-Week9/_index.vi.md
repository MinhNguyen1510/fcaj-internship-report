---
title: "Worklog Tuần 9"
date: 2026-11-28
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Tóm tắt tuần 9

Tuần này tập trung vào **tạo hạ tầng AWS bằng code** và **theo dõi lỗi**. Thay vì cấu hình CI/CD phức tạp, mình học phần cốt lõi của **Terraform** (tạo và xóa tài nguyên AWS gọn gàng), viết test Python đơn giản bằng `pytest` và xem log/cảnh báo lỗi bằng **CloudWatch**.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 6)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (24/11)** | **Tạo tài nguyên AWS bằng Terraform** | • **Vì sao dùng Terraform:** Bấm tay trên web AWS rất lâu và dễ quên xóa tài nguyên. Viết cấu hình bằng Terraform giúp tạo S3, IAM Role, Glue Job chỉ với `terraform apply` và xóa sạch chỉ với `terraform destroy`. | • Viết script Terraform đơn giản tạo S3 Bucket, IAM Role và Glue Database, sau đó dọn sạch bằng `terraform destroy`.<br>• [Terraform AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| **Thứ 5 (26/11)** | **Viết test đơn giản cho Python (`pytest`)** | • **Vì sao cần test code dữ liệu:** Phát hiện lỗi (thiếu cột, trùng dòng) trên máy cá nhân trong vài giây giúp đỡ mất thời gian và tiền bạc khi chạy trên AWS. | • Tách hàm làm sạch dữ liệu ra khỏi script Glue và viết 3–4 bài test `pytest` kiểm tra dữ liệu thiếu/trùng.<br>• [pytest Documentation](https://docs.pytest.org/) |
| **Thứ 6 (27/11)<br>*(Lên VP)*** | **Xem log & Cảnh báo lỗi (CloudWatch)** | • **CloudWatch Logs & Alarms:** Nơi tập trung nhật ký chạy của Lambda, Glue, Step Functions; có thể cài cảnh báo gửi email qua SNS khi job lỗi.<br>• **CloudTrail:** Nhật ký ghi lại *ai* đã sửa hoặc xóa tài nguyên trên AWS. | • Thực hành mở log của Glue/Lambda trên CloudWatch và cài một cảnh báo lỗi gửi qua SNS.<br>• [Amazon CloudWatch Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |

---

### Điều đọng lại sau tuần 9

1. **Terraform** giúp dựng lại môi trường AWS nhanh chóng và thu hồi sạch sẽ bằng `terraform destroy`.
2. Viết vài bài test **`pytest`** giúp bắt sớm lỗi logic trước khi chạy trên cloud.
3. **CloudWatch Logs & Alarms** giúp phát hiện và xử lý ngay khi pipeline gặp sự cố.
