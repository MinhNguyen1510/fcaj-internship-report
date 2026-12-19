---
title: "Bronze → Staging → Silver & Gold (Apache Iceberg)"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Đường ống Lakehouse không máy chủ

Thay vì vận hành cụm AWS Glue Spark nặng nề, hệ thống thực thi biến đổi **Apache Iceberg** thuần SQL trực tiếp trên **Amazon Athena Engine v3** (và **Trino** ở môi trường local):

1. **Bronze → Staging:**
   * Đọc JSON ở tầng Bronze và chuẩn hóa thành 28 cột phẳng trong bảng Staging.
   * Tự động tách các bản ghi lỗi kiểu dữ liệu hoặc sai trạng thái sang bảng Quarantine kèm mã lỗi và đường dẫn file gốc.
2. **Staging → Silver:**
   * Ghi lịch sử sự kiện chống trùng theo mã sự kiện vào bảng Order Events.
   * Dùng SQL MERGE cập nhật trạng thái mới nhất vào bảng Silver Orders theo đúng quy tắc **Máy trạng thái hai cấp** như DynamoDB.
3. **Silver + Dimensions → Gold:**
   * Kết hợp với 3 bảng danh mục (Shop, Tỉnh thành, Gói dịch vụ) để tổng hợp 3 bảng Gold hoàn toàn không chứa PII (Delivery KPIs, Shop Daily KPIs và Route KPIs).

---

### 2. Điều phối AWS Step Functions trên AWS Console

Quy trình `LakehouseCurationStateMachine` điều phối tự động 6 bước từ Staging đến Silver và Gold trên Athena v3 với trạng thái `Succeeded`:

![AWS Step Functions LakehouseCurationStateMachine](/images/5-Workshop/aws-console-stepfunctions.png)

---

### 3. Chạy luồng Lakehouse ở Local

```bash
# Đẩy dữ liệu Bronze JSON từ MinIO vào Iceberg Staging
python3 scripts/project_bronze_to_staging.py

# Chạy MERGE INTO sang Silver và tổng hợp Gold KPIs trên Trino
python3 scripts/run_lakehouse_local.py --date $(date -u +%F) --gold

# Kiểm tra tính đúng đắn dữ liệu qua các tầng
python3 scripts/validate_lakehouse.py
```
