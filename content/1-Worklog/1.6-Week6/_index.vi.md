---
title: "Worklog Tuần 6"
date: 2026-11-07
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Tóm tắt tuần 6

Tuần này tập trung vào **xử lý dữ liệu lớn với AWS Glue (PySpark)**. Mình đã học cách Spark chia việc chạy song song, cách chạy thử code Glue miễn phí trên máy cá nhân bằng Docker, và cách dùng **Job Bookmarks** để chỉ xử lý file mới.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 7)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (03/11)** | **Spark cơ bản & Test miễn phí ở máy** | • **Vì sao cần Spark:** Khi file quá lớn vượt giới hạn của Lambda, Spark chia dữ liệu cho nhiều máy chạy song song.<br>• **Test miễn phí trên máy cá nhân:** Dùng **AWS Glue Docker image** trên laptop giúp viết và sửa lỗi PySpark miễn phí trước khi đẩy lên AWS. | • Tải AWS Glue Docker image và chạy thử script PySpark chuyển CSV/JSON sang Parquet ngay trên máy cá nhân.<br>• [Developing Glue Scripts Locally](https://docs.aws.amazon.com/glue/latest/dg/develop-local-docker-image.html) |
| **Thứ 5 (05/11)** | **AWS Glue ETL & Job Bookmarks** | • **Glue ETL Job:** Chạy PySpark trên AWS mà không cần tự dựng máy chủ.<br>• **Job Bookmarks:** Giúp Glue nhớ những file S3 đã xử lý hôm trước, lần chạy sau chỉ đọc **file mới**.<br>• **Glue Studio:** Giao diện kéo-thả trực quan giúp tạo luồng ETL nhanh gọn. | • Chạy Glue PySpark Job làm sạch `bronze/` sang Parquet `silver/` có bật **Job Bookmarks**, kiểm tra lần chạy thứ hai bỏ qua file cũ.<br>• [AWS Glue Programming Guide](https://docs.aws.amazon.com/glue/latest/dg/programming-etl.html) |
| **Thứ 7 (07/11)** | **Mẹo tăng tốc & Tổng quan EMR** | • **2 mẹo dễ áp dụng:** Dùng **Broadcast Join** khi nối bảng lớn với bảng tra cứu nhỏ, và gom lại để tránh sinh quá nhiều file nhỏ (`coalesce`).<br>• **Glue vs EMR Serverless:** Glue đủ dùng cho hầu hết bài toán ETL; **EMR Serverless** dùng khi cần chạy cụm Spark rất lớn hoặc tùy biến sâu. | • Thử tối ưu phép nối bảng trong PySpark, đặt giới hạn timeout 15 phút cho Glue Job và kiểm tra tắt hết phiên làm việc.<br>• [AWS Glue Best Practices](https://docs.aws.amazon.com/glue/latest/dg/best-practices.html) |

---

### Điều đọng lại sau tuần 6

1. Luôn chạy thử PySpark **trên Docker ở máy cá nhân** trước để đỡ tốn tiền chạy thử trên AWS.
2. Bật **Job Bookmarks** giúp tiết kiệm thời gian và tiền bạc vì không phải đọc lại dữ liệu cũ mỗi ngày.
3. Đặt giới hạn thời gian chạy (timeout) và số worker cho Glue Job để kiểm soát chi phí.
