---
title: "Worklog Tuần 1"
date: 2026-10-03
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Tóm tắt tuần 1

Tuần đầu tiên tập trung vào các bước nền tảng trước khi đụng vào dịch vụ dữ liệu: bảo vệ tài khoản, cài cảnh báo chi phí, phân quyền bằng **IAM** và hiểu kiến thức cơ bản về mạng nội bộ (**VPC**).

---

### Những gì đã học & thực hành (Thứ 5 – Thứ 6 – Thứ 7)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 5 (01/10)** | **Làm quen AWS, MFA & Cảnh báo chi phí** | • **Region & Availability Zone:** Cách AWS đặt các cụm trung tâm dữ liệu để hệ thống luôn ổn định.<br>• **Trách nhiệm bảo mật:** AWS bảo vệ hạ tầng phần cứng; mình tự bảo vệ tài khoản và dữ liệu.<br>• **Kiểm soát chi phí:** Bật xác thực 2 bước (MFA) cho tài khoản gốc (Root) và cài **AWS Budgets** ngay từ ngày đầu. | • Bật MFA cho Root, tạo tài khoản Admin riêng và cài cảnh báo chi phí mức 5 USD/tháng.<br>• [AWS Budgets Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| **Thứ 6 (02/10)** | **Phân quyền với IAM & AWS CLI** | • **User vs Role:** User dùng cho người; **Role** là thẻ quyền tạm thời cấp cho dịch vụ AWS (như Glue, Lambda) để không lưu mật khẩu trong code.<br>• **Quyền tối thiểu:** Chỉ cấp đúng quyền cần dùng.<br>• **AWS CLI & `boto3`:** Cài công cụ dòng lệnh AWS và thư viện Python `boto3`. | • Viết Policy chỉ cấp quyền cho 1 thư mục S3, gắn vào Role và chạy thử lệnh kiểm tra tài khoản.<br>• [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| **Thứ 7 (03/10)** | **Mạng nội bộ cơ bản (VPC & S3 Endpoint)** | • **Public vs Private Subnet:** Vùng Public ra thẳng Internet; vùng Private ẩn khỏi Internet (nơi đặt database và máy xử lý dữ liệu).<br>• **S3 Gateway Endpoint:** Đường tắt nội bộ miễn phí giúp các dịch vụ trong VPC nối thẳng tới S3 mà không tốn phí NAT Gateway. | • Tạo một VPC cơ bản gồm Public/Private Subnet và gắn **S3 Gateway Endpoint**.<br>• [VPC Endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |

---

### Điều đọng lại sau tuần 1

1. Luôn bật **MFA** và cài cảnh báo **AWS Budgets** trước khi tạo bất kỳ tài nguyên nào.
2. Dùng **IAM Role** với quyền vừa đủ thay vì nhúng Access Key vào code.
3. Gắn **S3 Gateway Endpoint** giúp kết nối S3 vừa an toàn vừa không tốn thêm phí mạng.
