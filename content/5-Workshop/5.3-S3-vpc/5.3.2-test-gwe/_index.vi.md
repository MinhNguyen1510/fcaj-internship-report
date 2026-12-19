---
title: "Lambda Processor & Máy trạng thái hai cấp"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

### 1. Lambda Processor

Hàm **Processor** đọc sự kiện từ **SQS FIFO**, chuẩn hóa trạng thái đơn hàng, ghi an toàn vào **DynamoDB Orders**, lưu bản sao sang tầng **Bronze** và đẩy các bản ghi lỗi sang **SQS DLQ**.

---

### 2. Máy trạng thái hai cấp

Khi webhook đến sai thứ tự hoặc lệch đồng hồ (ví dụ tin đang giao lúc 11:05 đến sau tin đã giao lúc 11:00), cả DynamoDB Conditional Write và Iceberg MERGE đều áp dụng cùng một thứ tự ưu tiên:

```text
is_terminal  >  delivery_attempt  >  phase_rank  >  updated_at
```

1. **Bảo vệ trạng thái kết thúc:** Các trạng thái cuối (đã giao, hoàn hàng, hủy, ngoại lệ, thất lạc, hư hỏng) là bất biến — tin cũ đến muộn không thể ghi đè.
2. **Hỗ trợ giao lại nhiều lần:** Trạng thái giao thất bại **không phải** trạng thái cuối, nên lần giao thứ 2 được phép cập nhật đè lên lần 1.
3. **Chống lệch giờ:** So sánh thứ bậc giai đoạn (chờ lấy → đã lấy → trung chuyển → đang giao → giao thất bại → đang hoàn → kết thúc) trước khi xét thời gian cập nhật.
4. **Bỏ qua an toàn:** Bản tin cũ hoặc trùng lặp được bỏ qua an toàn mà không báo lỗi, giữ cho DLQ sạch.

---

### 3. Minh chứng trên Amazon DynamoDB

Bảng `Orders` trên DynamoDB lưu trữ trạng thái mới nhất của từng vận đơn (ví dụ `pk=ORDER#LYPB9X`) khớp 100% với kết quả tổng hợp tại tầng Silver trên Athena:

![Bảng DynamoDB Orders trên AWS Console](/images/5-Workshop/aws-console-dynamodb.png)

---

### 4. Chạy thử minh họa State Machine

```bash
# Minh họa giao lại lần 2 và chặn sự kiện cũ đến muộn
python3 scripts/demo_state_machine.py
```
