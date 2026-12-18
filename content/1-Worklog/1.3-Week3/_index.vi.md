---
title: "Worklog Tuần 3"
date: 2026-10-17
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Tóm tắt tuần 3

Tuần này tập trung vào cách **truy vấn file trên S3 bằng câu lệnh SQL**. Thay vì dựng máy chủ database, mình đã học cách **AWS Glue Data Catalog** lập danh mục bảng cho S3, dùng **Amazon Athena** để chạy SQL trực tiếp và dùng **Apache Iceberg** để sửa/xóa từng dòng dữ liệu.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 6)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (13/10)** | **Glue Data Catalog & Crawlers** | • **Data Catalog:** Cuốn mục lục lưu tên bảng, tên cột và đường dẫn thư mục S3.<br>• **Glue Crawler:** Công cụ tự động quét thư mục S3 và tạo sẵn bảng vào Catalog giúp mình không cần gõ `CREATE TABLE` bằng tay. | • Chạy Glue Crawler quét 2 vùng `bronze/` và `silver/` từ Tuần 2 và kiểm tra bảng được tạo.<br>• [AWS Glue Data Catalog Docs](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) |
| **Thứ 5 (15/10)** | **Truy vấn S3 bằng Amazon Athena** | • **SQL không cần server:** Athena chạy SQL thẳng trên S3, tính phí theo **lượng dữ liệu quét (5 USD / 1 TB)**.<br>• **Giữ chi phí cực thấp:** Đặt **giới hạn quét trên Workgroup** (ví dụ 1 GB/câu), đọc file **Parquet** và lọc theo thư mục ngày (`WHERE year=...`) giúp giảm hơn 90% lượng quét. | • Tạo Athena Workgroup giới hạn 1 GB/truy vấn và so sánh lượng dữ liệu quét giữa CSV thô và Parquet phân vùng.<br>• [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |
| **Thứ 6 (16/10)<br>*(Lên VP)*** | **Sửa & Xóa dòng trên S3 (Apache Iceberg)** | • **Vì sao cần Iceberg:** File S3 thông thường rất khó sửa hay xóa từng dòng lẻ.<br>• **Apache Iceberg:** Cho phép `INSERT`, `UPDATE`, `DELETE`, `MERGE` an toàn và xem lại dữ liệu quá khứ (**Time Travel**) ngay trên S3. | • Tạo bảng Iceberg trên Athena, thử `UPDATE`, `DELETE`, `Time Travel` và chạy `OPTIMIZE` gộp file nhỏ.<br>• [Querying Iceberg in Athena](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) |

---

### Điều đọng lại sau tuần 3

1. **Glue Data Catalog + Athena** biến S3 thành nơi chạy SQL tiện lợi mà không cần vận hành server.
2. Dùng **Parquet**, lọc theo **ngày** và đặt **giới hạn Workgroup** giúp chi phí Athena rất rẻ.
3. **Apache Iceberg** giúp S3 hỗ trợ sửa/xóa từng dòng và xem lại dữ liệu cũ dễ dàng.
