---
title: "Worklog Tuần 2"
date: 2026-10-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Tóm tắt tuần 2

Tuần này tập trung vào **Amazon S3** — nơi lưu trữ chính của Data Lake trên AWS. Mình đã học cách sắp xếp thư mục dữ liệu gọn gàng, tự động tiết kiệm chi phí lưu trữ và viết Python chuyển file CSV thô sang định dạng **Parquet**.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 7)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (06/10)** | **Amazon S3 & Tiết kiệm chi phí lưu trữ** | • **Lưu trữ đối tượng:** S3 lưu file trong Bucket gần như không giới hạn dung lượng.<br>• **An toàn & Tiết kiệm:** Bật **Versioning** để giữ bản cũ khi lỡ ghi đè; cài **Lifecycle Rules** để tự động chuyển file cũ sang gói rẻ hơn (*Standard-IA*, *Glacier*) hoặc xóa file tạm. | • Tạo S3 Bucket cho Data Lake, bật chặn truy cập công khai, Versioning và cài Lifecycle Rule 30/90 ngày.<br>• [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **Thứ 5 (08/10)** | **Tổ chức Data Lake 3 tầng thư mục** | • **Mô hình Medallion:** Chia S3 thành 3 tầng rõ ràng: **Bronze** (dữ liệu thô gốc), **Silver** (đã làm sạch), và **Gold** (bảng tổng hợp cho báo cáo).<br>• **Phân vùng (Partitioning):** Chia thư mục theo ngày (`year=2026/month=10/day=16/`) để khi cần xem ngày nào chỉ mở đúng thư mục đó. | • Thiết kế cây thư mục Bronze/Silver/Gold và cách chia thư mục theo ngày cho bộ dữ liệu mẫu.<br>• [What is a Data Lake on AWS](https://aws.amazon.com/big-data/datalakes-and-analytics/what-is-a-data-lake/) |
| **Thứ 7 (10/10)** | **Chuyển CSV sang Parquet bằng Python** | • **Vì sao dùng Parquet:** CSV đọc theo dòng rất nặng. **Parquet** lưu theo cột và nén gọn (Snappy), giúp file nhẹ hơn 70–90% và đọc nhanh hơn hẳn.<br>• **Đẩy lên S3 bằng Python:** Dùng `boto3` và `pyarrow`/`awswrangler` để chuyển định dạng và tải file phân vùng lên S3. | • Viết script Python chuyển file CSV mẫu sang Parquet chia theo ngày, rồi đẩy bản gốc vào `bronze/` và Parquet vào `silver/`.<br>• [Apache Parquet Docs](https://parquet.apache.org/docs/) |

---

### Điều đọng lại sau tuần 2

1. Chia S3 thành **Bronze → Silver → Gold** giúp vừa giữ được dữ liệu gốc, vừa có bảng sạch để phân tích.
2. Chia thư mục theo ngày (**Partitioning**) + định dạng **Parquet** giúp giảm mạnh dung lượng và tăng tốc truy vấn.
3. **Lifecycle Rules** giúp tự động dọn file cũ để hóa đơn S3 không tăng theo thời gian.
