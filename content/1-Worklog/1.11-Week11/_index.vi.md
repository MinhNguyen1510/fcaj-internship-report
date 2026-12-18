---
title: "Worklog Tuần 11"
date: 2026-12-12
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Tóm tắt tuần 11

Tuần này tập trung triển khai toàn bộ phần việc **Member 5 (QA, Chaos Testing & BI)** trong dự án nhóm **GHN Logistics Analytics Platform**: xây dựng bộ giả lập 10.000 đơn hàng, chạy bộ kiểm thử tự động **69/69 test cases** và **6 kịch bản Chaos Test (TC-01 → TC-06)**, đối soát 3 lớp và thiết kế Dashboard **Amazon QuickSight** với **7 KPI trọng tâm**.

---

### Những gì đã thực hiện & kiểm chứng (Thứ 3 – Thứ 5 – Thứ 7)

| Thứ | Cột mốc | Công việc đã làm | Thực hành & Tài liệu tham khảo |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (08/12)** | **Bộ giả lập 10.000 đơn & Kiểm thử 69/69** | • Xây dựng bộ giả lập sinh **10.000 đơn hàng (~53.326 sự kiện webhook)** có ký xác thực HMAC, **500 đơn lệch thời gian** và **≥500 sự kiện đến sai thứ tự** để thử tải hệ thống.<br>• Chạy và xác nhận bộ kiểm thử tự động đạt **69/69 test cases**. | • Sinh bộ dữ liệu 10.000 đơn và chạy đạt toàn bộ 69/69 ca kiểm thử.<br>• [AWS API Security Overview](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-to-api.html) |
| **Thứ 5 (10/12)** | **6 Kịch bản Chaos Test & Đối soát 3 lớp** | • Chạy **6 kịch bản Chaos Test (TC-01 → TC-06)** kiểm chứng khớp số lượng & mã băm MD5 (**Drift = 0.00%**), cập nhật giao lại lần 2, chặn tin cũ sai thứ tự, chống trùng lịch sử sự kiện, tranh chấp khóa và gộp file nhỏ Iceberg.<br>• Xác nhận không mất bản ghi giữa Source, DynamoDB và Iceberg. | • Chạy thông suốt bộ Chaos Test (đạt 6/6) và đối soát 3 lớp trên LocalStack, MinIO và Trino.<br>• [Amazon DynamoDB Conditional Writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate) |
| **Thứ 7 (12/12)** | **Dashboard Amazon QuickSight (7 KPI)** | • Thiết kế Dashboard **GHN Logistics Operations & SLA Analytics** trên **Amazon QuickSight** cho **tập dữ liệu báo cáo BI (3.901 đơn hàng)** gồm **7 KPI không chứa PII** (Tổng đơn, FADR %, Tỷ lệ hoàn hàng, Thời gian giao trung bình, SLA %, Bản đồ nhiệt tuyến giao và Bảng xếp hạng Shop).<br>• Kiểm tra toàn bộ câu truy vấn BI không làm lộ thông tin cá nhân. | • Xuất bản Dashboard QuickSight hoàn chỉnh và xác nhận 0 rò rỉ PII trên bảng Gold và View che mờ.<br>• [Amazon QuickSight User Guide](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) |

---

### Kết quả đạt được

1. **Chứng minh độ bền hệ thống:** Xác nhận pipeline xử lý ổn định tải 10.000 đơn hàng có lệch giờ và sai thứ tự với **độ lệch 0.00%** giữa DynamoDB và Apache Iceberg.
2. **Báo cáo BI an toàn PII:** Hoàn thiện Dashboard **Amazon QuickSight** theo dõi **7 KPI trọng tâm** tách biệt hoàn toàn khỏi dữ liệu cá nhân.
