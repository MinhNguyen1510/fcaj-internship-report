---
title: "Bảo mật dữ liệu, Che mờ PII & Tuân thủ"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### 1. Bảo vệ dữ liệu cá nhân (Tuân thủ Luật 91/2025/QH15)

Thông tin nhạy cảm của khách hàng (tên, số điện thoại người nhận) được tách biệt hoàn toàn khỏi lớp báo cáo phân tích:
* **Mã hóa khi lưu trữ:** Sử dụng khóa **AWS KMS CMK** riêng để mã hóa S3 Raw/Curated và các bảng DynamoDB.
* **View che mờ PII:** Toàn bộ biểu đồ BI chỉ được đọc từ bảng Gold (0 PII) hoặc View đã che mờ thông tin, trong đó tên hiển thị dạng `N***` và số điện thoại hiển thị dạng `090*****89`.

---

### 2. Quét rò rỉ PII & Thực thi quyền được xóa

Hệ thống trang bị bộ công cụ kiểm tra và xử lý bảo mật tự động:
* **Quét rò rỉ PII:** Tự động kiểm tra toàn bộ truy vấn SQL Gold, SQL BI, dữ liệu mẫu và log Lambda để đảm bảo **0 rò rỉ PII**.
* **Xóa dữ liệu cá nhân:** Thực thi xóa/ẩn thông tin cá nhân của một đơn hàng đồng bộ trên cả **DynamoDB** và **Apache Iceberg**.

```bash
# Quét chống rò rỉ PII trong SQL và dữ liệu mẫu
python3 scripts/scan_pii.py

# Xem trước hoặc thực thi xóa dữ liệu cá nhân theo mã đơn
python3 scripts/redact_order.py --order-code <ORDER_CODE>
```
