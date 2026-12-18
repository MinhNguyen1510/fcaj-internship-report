---
title: "Worklog Tuần 12"
date: 2026-12-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Tóm tắt tuần 12

Tuần cuối cùng tập trung vào **tổng kết và hoàn thiện kỳ thực tập 12 tuần**: ôn lại các nguyên tắc tối ưu tốc độ & chi phí AWS, làm thử câu hỏi **DEA-C01**, hoàn thiện toàn bộ Báo cáo thực tập song ngữ trên Hugo (Worklog, Workshop, Tự đánh giá, Đóng góp ý kiến) và kiểm tra dọn sạch tài nguyên AWS.

---

### Những gì đã ôn tập & hoàn thiện (Thứ 2 – Thứ 5 – Thứ 7)

| Thứ | Chủ đề | Nội dung đã làm | Kết quả & Tài liệu tham khảo |
| :---: | :--- | :--- | :--- |
| **Thứ 2 (14/12)<br>*(Lên VP)*** | **Ôn tập Tối ưu chi phí & Câu hỏi DEA-C01** | • Tổng hợp thói quen giữ chi phí thấp: dùng Parquet + chia thư mục theo ngày, gắn S3 Gateway Endpoint, đặt giới hạn quét Athena và tắt dịch vụ khi không dùng.<br>• Làm thử câu hỏi mẫu theo 4 mảng của chứng chỉ **AWS Certified Data Engineer – Associate (DEA-C01)**. | • Bản ghi chú chọn dịch vụ & tối ưu chi phí.<br>• [AWS Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html) · [DEA-C01 Exam Guide](https://aws.amazon.com/certification/certified-data-engineer-associate/) |
| **Thứ 5 (17/12)** | **Hoàn thiện Workshop & Báo cáo thực tập** | • Cập nhật đầy đủ Báo cáo thực tập Hugo gồm **Worklog**, **Workshop** (tài liệu hệ thống GHN Logistics Analytics Platform & Dashboard QuickSight), **Sự kiện đã tham gia**, **Tự đánh giá** và **Đóng góp ý kiến**.<br>• Kiểm tra hiển thị song ngữ Anh/Việt và build thử bằng `hugo --minify`. | • Website báo cáo thực tập hoàn chỉnh, không lỗi định dạng.<br>• [Hugo Documentation](https://gohugo.io/documentation/) |
| **Thứ 7 (19/12)** | **Dọn tài nguyên & Kiểm tra AWS Billing** | • Thực hiện quy trình dọn tài nguyên Docker Local và AWS (tắt container, hủy stack CDK thử nghiệm, kiểm tra S3/DynamoDB/KMS/Secrets Manager).<br>• Kiểm tra **AWS Billing & Cost Explorer** lần cuối xác nhận không còn chi phí phát sinh ngoài ý muốn. | • Tài khoản AWS sạch phí và hoàn thành trọn vẹn báo cáo 12 tuần.<br>• [AWS Cost Explorer Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |

---

### Kết quả tổng thể sau 12 tuần

1. **Nắm vững bức tranh cốt lõi:** Hiểu cách kết nối S3, Glue, Athena, Iceberg, Lambda, SQS, Kinesis/Firehose, Redshift Serverless, Step Functions, Terraform, Lake Formation và QuickSight.
2. **Đóng góp thực tế trong dự án nhóm:** Hoàn thành vai trò **Member 5** với bộ giả lập 10.000 đơn, Chaos Testing, đối soát 3 lớp và Dashboard QuickSight 7 KPI cho **GHN Logistics Analytics Platform**.
3. **Sẵn sàng cho bước tiếp theo:** Có Portfolio hoàn chỉnh và nền tảng vững để đi phỏng vấn hoặc ôn thi chứng chỉ **DEA-C01**.
