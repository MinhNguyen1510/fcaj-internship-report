---
title: "Worklog Tuần 8"
date: 2026-11-21
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Tóm tắt tuần 8

Tuần này tập trung vào **tự động hóa luồng chạy dữ liệu nhiều bước** bằng **AWS Step Functions**. Thay vì mất nhiều thời gian tự cài đặt cụm Apache Airflow phức tạp, mình tập trung dựng quy trình bằng Step Functions kèm tự thử lại khi lỗi và nắm tổng quan khi nào cần dùng Airflow/MWAA.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 7)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (17/11)** | **Làm quen AWS Step Functions** | • **Step Functions là gì:** Giống như sơ đồ quy trình tự động — chạy xong Glue Crawler rồi mới chạy Glue ETL, sau đó chạy kiểm tra trên Athena.<br>• **Gọi trực tiếp dịch vụ:** Gọi thẳng Glue, Athena và SNS mà không cần viết thêm hàm Lambda trung gian. | • Dựng quy trình Step Functions: Chạy Glue Crawler → Chạy Glue ETL Job → Chạy truy vấn kiểm tra trên Athena.<br>• [AWS Step Functions Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |
| **Thứ 5 (19/11)** | **Tự thử lại khi lỗi, Cảnh báo & Hẹn giờ** | • **Xử lý sự cố:** Thêm **Retry** (tự thử lại nếu gặp lỗi tạm thời) và **Catch** (gửi email cảnh báo qua SNS nếu vẫn lỗi).<br>• **Hẹn lịch chạy:** Dùng **EventBridge** để tự động chạy pipeline vào khung giờ cố định (ví dụ 2 giờ sáng mỗi ngày). | • Thêm nhánh Retry + Catch → gửi SNS, thử gây lỗi để kiểm tra cảnh báo và tắt lịch hẹn sau khi test.<br>• [Error Handling in Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) |
| **Thứ 7 (21/11)** | **Tổng quan Apache Airflow & MWAA** | • **Airflow là gì:** Công cụ lập lịch phổ biến viết quy trình bằng code Python theo một chiều không lặp vòng.<br>• **Step Functions vs Airflow (MWAA):** **Step Functions** gọn nhẹ, trả tiền theo bước cho hệ thống thuần AWS; **Airflow/MWAA** hợp quy trình phức tạp kết nối nhiều hệ thống ngoài (MWAA tốn khoảng 200–300 USD/tháng nên chỉ tìm hiểu lý thuyết). | • Ghi chú bảng so sánh nhanh Step Functions vs Airflow/MWAA và kiểm tra không còn lịch chạy tự động nào.<br>• [AWS Data Orchestration Overview](https://aws.amazon.com/what-is/data-orchestration/) |

---

### Điều đọng lại sau tuần 8

1. **AWS Step Functions** là cách nhanh và tiết kiệm nhất để tự động hóa Glue, Athena và SNS trên AWS.
2. Luôn cài đặt **Retry** và **Catch** để hệ thống tự vượt qua lỗi nhỏ và báo ngay khi có lỗi thật.
3. Biết phân biệt khi nào chọn **Step Functions** (gọn nhẹ, thuần AWS) và **Airflow/MWAA** (quy trình Python phức tạp đa nền tảng).
