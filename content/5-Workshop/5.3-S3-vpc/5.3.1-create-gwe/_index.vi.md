---
title: "Webhook Receiver, S3 Raw & SQS FIFO"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

### 1. Thu thập ưu tiên Webhook

Thay vì gọi API liên tục (polling), hệ thống mở một HTTPS endpoint (API Gateway trên AWS hoặc HTTP server ở local) để nhận thông báo trực tiếp từ GHN:
* **Xác thực:** Kiểm tra chữ ký **HMAC** hoặc Shared Token của callback gửi tới.
* **Lưu bản gốc:** Ghi nguyên vẹn JSON gốc vào **S3 Raw** để phục vụ đối chiếu và chạy lại khi cần.
* **Đăng ký Watchlist:** Lưu mã đơn mới vào bảng DynamoDB Watchlist để theo dõi các đơn chưa kết thúc.
* **Xếp hàng theo thứ tự:** Đẩy sự kiện vào **SQS FIFO** phân nhóm theo mã đơn hàng giúp các sự kiện của cùng 1 đơn xử lý tuần tự, trong khi nhiều đơn khác nhau vẫn chạy song song.

---

### 2. Đối soát tự động hằng ngày

Vào **03:00 sáng (ICT)** mỗi ngày, EventBridge kích hoạt hàm **Reconciler** quét các đơn mở trong Watchlist:
* Xin khóa phân tán **Fencing Lease** để tránh hai tiến trình chạy đè lên nhau.
* Gọi GHN API lấy trạng thái mới nhất, so khớp mã băm dữ liệu với bảng DynamoDB Orders và đẩy sự kiện bù vào **SQS FIFO** nếu phát hiện bị rớt webhook.

---

### 3. Minh chứng triển khai trên AWS Console

Hàng đợi `WebhookQueue.fifo` hoạt động ổn định và toàn bộ các Dead-Letter Queue (DLQ) giữ mức `0` thông điệp lỗi sau khi chạy luồng thực tế:

![Amazon SQS FIFO và DLQs trên AWS Console](/images/5-Workshop/aws-console-ingestion.png)

---

### 4. Chạy kiểm thử nhanh ở Local

```bash
# Chạy smoke test tự động (Webhook giả -> SQS FIFO -> Processor -> DynamoDB + MinIO Bronze)
python3 scripts/smoke_local_pipeline.py --status delivered --minio

# Hoặc bật HTTP receiver cục bộ để nhận webhook qua tunnel
python3 scripts/serve_webhook_local.py
```
