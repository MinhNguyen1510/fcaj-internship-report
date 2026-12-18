---
title: "Worklog Tuần 7"
date: 2026-11-14
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Tóm tắt tuần 7

Tuần này tập trung vào **Amazon Redshift Serverless** — kho dữ liệu đám mây của AWS phục vụ báo cáo tốc độ cao. Mình bỏ qua phần quản trị cụm máy chủ phức tạp để tập trung vào cách thiết kế bảng **Fact & Dimension**, nạp dữ liệu từ S3 bằng lệnh `COPY` và kết nối vẽ biểu đồ.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 4 – Thứ 5)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (10/11)** | **Làm quen Redshift Serverless** | • **Kho dữ liệu là gì:** Nơi tối ưu để tính tổng, đếm và tổng hợp hàng triệu dòng cho báo cáo kinh doanh.<br>• **Vì sao chọn Serverless:** **Redshift Serverless** tự bật khi có người truy vấn và tự nghỉ khi rảnh, không phải tự quản lý cụm máy chủ 24/7. | • Tạo một **Redshift Serverless** workgroup có đặt giới hạn dùng theo ngày và chạy thử SQL trên **Query Editor v2**.<br>• [Amazon Redshift Serverless Guide](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-serverless.html) |
| **Thứ 4 (11/11)<br>*(Lên VP)*** | **Thiết kế bảng báo cáo & Lệnh `COPY`** | • **Bảng Fact & Dimension:** **Bảng Fact** chứa các con số (doanh thu, số lượng); **bảng Dimension** chứa thông tin mô tả (khách hàng, sản phẩm, ngày tháng).<br>• **Nạp dữ liệu bằng `COPY`:** Không dùng `INSERT` từng dòng; `COPY` nạp song song file Parquet/CSV từ S3 vào Redshift chỉ trong vài giây. | • Tạo Star Schema đơn giản (`dim_customer`, `dim_product`, `fact_orders`) và nạp dữ liệu Gold Parquet từ S3 bằng lệnh `COPY`.<br>• [Using COPY in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html) |
| **Thứ 5 (12/11)** | **Vẽ biểu đồ báo cáo & Dọn dẹp** | • **Trực quan hóa:** Kết nối **Amazon QuickSight** (hoặc Metabase cục bộ) tới Athena/Redshift để tạo biểu đồ KPI.<br>• **Athena vs Redshift:** Dùng Athena để khám phá dữ liệu trên S3; dùng Redshift khi nhiều người cùng xem dashboard cần tốc độ ổn định.<br>• **Dọn dẹp:** Xóa Redshift Serverless sau khi thực hành xong. | • Dựng 3 biểu đồ KPI đơn giản trên dữ liệu Gold, sau đó xóa sạch Redshift Serverless workgroup/namespace.<br>• [Amazon QuickSight Guide](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) |

---

### Điều đọng lại sau tuần 7

1. **Redshift Serverless** giúp dùng kho dữ liệu tốc độ cao mà không tốn công vận hành máy chủ.
2. Luôn dùng lệnh **`COPY`** để nạp dữ liệu từ S3 vào các bảng **Fact & Dimension**.
3. Dùng **Athena** khi cần truy vấn nhanh trên S3, và dùng **Redshift** khi cần phục vụ dashboard cho nhiều người xem.
