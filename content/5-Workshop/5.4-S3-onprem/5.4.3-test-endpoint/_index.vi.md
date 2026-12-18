---
title: "Chaos Testing (TC-01 → TC-06) & Đối soát 3 lớp"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### 1. Bộ sinh dữ liệu hỗn loạn 10.000 đơn

Để kiểm chứng độ bền của toàn hệ thống trước khi đưa lên AWS, hệ thống sử dụng bộ sinh dữ liệu đa shop tạo **10.000 đơn hàng (~53.326 sự kiện)** kèm chữ ký HMAC:
* **Tỷ lệ luồng:** ~70% giao thành công, ~15% giao lại, ~10% hoàn hàng, ~5% hủy đơn.
* **Tiêm lỗi thực tế:** **5% đơn lệch đồng hồ (500 đơn)** và **>6% sự kiện đến sai thứ tự (666 đơn)**.

```bash
python3 scripts/simulate_webhook.py generate --output /tmp/10k_orders.jsonl
```

---

### 2. Bộ 6 Kịch bản Chaos Test (TC-01 → TC-06)

Bộ kiểm thử tự động xác minh 6 bất biến cốt lõi của đường ống dữ liệu (**Đạt 6/6**):

| Mã TC | Kịch bản kiểm thử | Kết quả kiểm chứng |
|---|---|---|
| **TC-01** | Đối soát số lượng & nội dung | Số lượng khớp hoàn toàn giữa Source, DynamoDB và Iceberg; khớp MD5; **Drift = 0.00%** |
| **TC-02** | Giao lại lần 2 | Cả DynamoDB và Iceberg hội tụ về trạng thái đã giao ở lần giao thứ 2 |
| **TC-03** | Chống sự kiện cũ sai thứ tự | Tin đang giao (11:05) đến sau đã giao (11:00) được bỏ qua an toàn, DLQ không tăng |
| **TC-04** | Chống trùng lặp lịch sử sự kiện | Chạy lặp lệnh MERGE giữ nguyên số dòng duy nhất, 0 bản ghi trùng |
| **TC-05** | Tranh chấp khóa Fencing Lease | Worker A thắng khóa, Worker B bị chặn tới khi hết hạn, Worker A cũ bị từ chối |
| **TC-06** | Gộp tệp nhỏ Iceberg | Nén nhiều file Parquet nhỏ thành 1 file gọn nhẹ, giữ nguyên số dòng |

---

### 3. Chạy Chaos Test & Đối soát 3 lớp

```bash
python3 scripts/run_chaos_suite.py --date 2026-12-01 --tc01-count 8
python3 scripts/reconcile_pipeline.py --date 2026-12-01 --json
```
