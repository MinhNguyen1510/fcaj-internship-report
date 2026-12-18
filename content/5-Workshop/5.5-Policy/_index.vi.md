---
title: "Triển khai AWS CDK & Sổ tay vận hành"
date: 2026-11-15
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 1. Triển khai 5 Stack AWS CDK

1. **Kiểm tra biến môi trường và đóng gói mã nguồn Lambda (ARM64):**
```bash
python3 scripts/validate_env.py
python3 scripts/build_lambdas.py --arch arm64
```

2. **Biên dịch và triển khai đồng bộ 5 stack (Base, Ingestion, Processing, Analytics, Monitoring):**
```bash
cd cdk
cdk synth --all --quiet -c "alert_email=<email>"
cdk deploy --all -c "alert_email=<email>"
cd ..
```

3. **Nạp token bí mật vào AWS Secrets Manager và khởi tạo bảng Iceberg trên Athena:**
```bash
aws secretsmanager put-secret-value \
  --secret-id ghn-analytics-dev-ingestion-ghn-api \
  --secret-string '{"token":"<GHN_API_TOKEN>"}'

python3 scripts/init_lakehouse_local.py --env aws --bucket <DataBucketName>
python3 scripts/sync_dimensions.py --target athena
```

---

### 2. Tự động hóa & Giám sát hệ thống

* **AWS Step Functions:**
  * **Curation State Machine:** Chạy mỗi giờ vào phút :15 (né 02:00 ICT) để xử lý Staging → Silver → Gold.
  * **Maintenance State Machine:** Chạy hằng ngày lúc 02:00 ICT để dọn Staging (>7 ngày), Quarantine (>30 ngày) và nén file cho các bảng Silver & Gold.
* **Amazon CloudWatch:** Gồm 8 Alarms (lỗi API 5xx, lỗi Processor, độ trễ hàng đợi, 3 DLQ và 2 Step Functions) gửi cảnh báo qua SNS kèm giới hạn ngân sách hằng tháng.

---

### 3. Xử lý DLQ & Nạp bù dữ liệu (Backfill)

```bash
# Đọc trước bản tin lỗi trong DLQ (tự che PII), sau đó đẩy lại SQS FIFO hoặc cách ly poison-pill
python3 scripts/replay_dlq.py <DLQ_URL> --dry-run
python3 scripts/replay_dlq.py <DLQ_URL> --target-queue-url <WEBHOOK_FIFO_URL> --limit 100
python3 scripts/replay_dlq.py <DLQ_URL> --quarantine --bucket <RAW_BUCKET>

# Nạp bù lịch sử cho danh sách mã đơn trong 7 ngày gần nhất
python3 scripts/backfill.py --days 7 --codes ORDER1,ORDER2
```
