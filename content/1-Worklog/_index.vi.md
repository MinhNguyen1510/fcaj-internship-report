---
title: "Nhật ký công việc"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Trang này tổng hợp lại những gì mình đã học và thực hành trong suốt **12 tuần thực tập theo định hướng AWS Data Engineering**, ghi nhận chi tiết theo từng tuần kèm tài liệu tham khảo.

### Nền tảng & Nhịp độ học

* **Kiến thức chuẩn bị:** SQL cơ bản, Python cơ bản (`pandas`), Git và thao tác dòng lệnh cơ bản.
* **Lịch học mỗi tuần:** **3 buổi/tuần linh hoạt** (khoảng **6–8 giờ/tuần**), kết hợp tự học và các buổi làm việc trực tiếp tại văn phòng.
* **Thói quen tránh phát sinh phí:** Cài cảnh báo chi phí **AWS Budgets** ngay từ ngày đầu và luôn xóa tài nguyên thử nghiệm sau mỗi buổi thực hành.

---

### Tổng quan hành trình 12 tuần

#### Giai đoạn 1: Nền tảng Cloud, S3 & Truy vấn SQL trên Data Lake (Tuần 1 – 3)

* **[Tuần 1: Làm quen AWS, Phân quyền (IAM) & Mạng riêng (VPC)](1.1-week1/)**
  * Hiểu cách giữ an toàn tài khoản (MFA + cảnh báo chi phí), cách dùng **IAM Role** cấp quyền không cần mật khẩu cứng, và cách dùng **VPC + S3 Gateway Endpoint** để kết nối nội bộ miễn phí.

* **[Tuần 2: Lưu trữ trên Amazon S3 & Định dạng Parquet](1.2-week2/)**
  * Nắm cách **Amazon S3** lưu trữ dữ liệu, cách tiết kiệm tiền với các gói lưu trữ và tự dọn file cũ, cách chia thư mục (`Bronze / Silver / Gold`), và chuyển CSV sang **Parquet** bằng Python.

* **[Tuần 3: Truy vấn S3 bằng SQL (Athena) & Iceberg cơ bản](1.3-week3/)**
  * Biết cách dùng **Glue Catalog & Crawler** để lập bảng trên S3, chạy SQL trực tiếp bằng **Amazon Athena**, và hiểu cách **Apache Iceberg** hỗ trợ sửa/xóa dòng trên S3.

#### Giai đoạn 2: Thu thập & Biến đổi dữ liệu (Tuần 4 – 6)

* **[Tuần 4: Tự động xử lý file S3 & Đồng bộ Database cơ bản](1.4-week4/)**
  * Biết cách dùng **Lambda + SQS** tự động xử lý file mới tải lên S3 mà không làm mất dữ liệu khi gặp file lỗi, cùng cách **AWS DMS** sao chép thay đổi từ database về S3.

* **[Tuần 5: Dữ liệu thời gian thực với Kinesis & Firehose](1.5-week5/)**
  * Hiểu cách **Kinesis Data Streams** và **Amazon Data Firehose** tiếp nhận sự kiện liên tục và lưu thành file Parquet sẵn sàng truy vấn trên S3.

* **[Tuần 6: Xử lý dữ liệu lớn với AWS Glue (PySpark)](1.6-week6/)**
  * Học viết script **PySpark** trên **AWS Glue**, chạy thử miễn phí trên máy cá nhân bằng Docker, tránh chạy lại file cũ (**Job Bookmarks**), và tìm hiểu **EMR Serverless**.

#### Giai đoạn 3: Kho dữ liệu, Tự động hóa & Vận hành (Tuần 7 – 9)

* **[Tuần 7: Kho dữ liệu với Amazon Redshift Serverless](1.7-week7/)**
  * Hiểu cách **Redshift Serverless** chạy báo cáo tốc độ cao, cách thiết kế bảng **Fact & Dimension**, nạp dữ liệu từ S3 bằng `COPY` và vẽ biểu đồ cơ bản.

* **[Tuần 8: Tự động hóa quy trình với AWS Step Functions](1.8-week8/)**
  * Biết cách dùng **AWS Step Functions** nối Crawler, Glue và Athena thành quy trình tự động có tự thử lại khi lỗi và gửi email cảnh báo, kèm tổng quan về Apache Airflow.

* **[Tuần 9: Tạo hạ tầng bằng Terraform, Kiểm thử & CloudWatch](1.9-week9/)**
  * Biết dùng **Terraform** để tạo và xóa tài nguyên AWS bằng code, viết test Python đơn giản với `pytest` và theo dõi lỗi bằng **CloudWatch**.

#### Giai đoạn 4: Bảo mật, Dự án nhóm (Member 5) & Tổng kết báo cáo (Tuần 10 – 12)

* **[Tuần 10: Phân quyền dữ liệu, Mã hóa & Kiểm tra chất lượng](1.10-week10/)**
  * Học cách dùng **AWS Lake Formation** ẩn cột nhạy cảm theo từng vai trò, dùng **KMS** và **Secrets Manager** bảo vệ khóa/mật khẩu, và dùng **Glue Data Quality** chặn dữ liệu lỗi.

* **[Tuần 11: Dự án nhóm (Member 5) — Chaos Testing, Đối soát & QuickSight BI](1.11-week11/)**
  * Triển khai phân hệ QA, Chaos Testing và BI cho dự án **GHN Logistics Analytics Platform**: bộ giả lập 10.000 đơn, bộ kiểm thử tự động 69/69 test cases, 6 kịch bản Chaos Test (TC-01 → TC-06), đối soát 3 lớp và Dashboard **Amazon QuickSight 7 KPI**.

* **[Tuần 12: Tối ưu chi phí, Hoàn thiện Báo cáo thực tập & Dọn tài nguyên](1.12-week12/)**
  * Tổng kết mẹo tối ưu chi phí, làm thử câu hỏi **DEA-C01**, hoàn thiện báo cáo Hugo (Workshop, Tự đánh giá, Đóng góp ý kiến) và kiểm tra tài khoản AWS sạch phí.
