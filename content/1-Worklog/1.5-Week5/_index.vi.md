---
title: "Worklog Tuần 5"
date: 2026-10-31
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Tóm tắt tuần 5

Tuần này tập trung vào **dữ liệu thời gian thực** với **Amazon Kinesis Data Streams** và **Amazon Data Firehose**. Mình lược bỏ các công cụ phức tạp như Kafka (MSK) hay Flink để tập trung vào cách AWS thu thập sự kiện trực tiếp và lưu thành file Parquet trên S3.

---

### Những gì đã học & thực hành (Thứ 3 – Thứ 5 – Thứ 6)

| Thứ | Chủ đề | Nội dung đã học | Thực hành & Tài liệu |
| :---: | :--- | :--- | :--- |
| **Thứ 3 (27/10)** | **Làm quen Kinesis Data Streams** | • **Kinesis làm gì:** Nhận các sự kiện đổ về liên tục từng giây (lượt click, đơn hàng mới) và giữ tạm thời.<br>• **Shard & Partition Key:** Đường ống chia thành các làn (**Shard**). Chọn **Partition Key** phân bố đều giúp không có làn nào bị quá tải. | • Tạo Kinesis Data Stream và viết script Python giả lập gửi sự kiện JSON liên tục vào stream.<br>• [Amazon Kinesis Data Streams Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) |
| **Thứ 5 (29/10)** | **Lưu Stream về S3 (Amazon Data Firehose)** | • **Không cần tự viết code đọc:** **Data Firehose** tự gom sự kiện từ Kinesis (mỗi 60 giây hoặc vài MB) rồi ghi thẳng vào S3.<br>• **Tự chuyển sang Parquet:** Firehose có thể tự đổi JSON sang **Parquet** và xếp vào đúng thư mục ngày tháng trên đường truyền. | • Nối Kinesis Data Streams → **Amazon Data Firehose** → S3 có bật tự động chuyển đổi sang Parquet.<br>• [Amazon Data Firehose Guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) |
| **Thứ 6 (30/10)<br>*(Lên VP)*** | **Truy vấn bằng Athena & Dọn dẹp** | • **Xem dữ liệu ngay:** Khi Firehose vừa đổ file Parquet vào S3 là có thể mở Athena lên truy vấn ngay.<br>• **Biết thêm về MSK:** Chỉ cần nhớ **MSK** là dịch vụ Kafka có sẵn cho đội quen Kafka, còn Kinesis + Firehose gọn hơn nhiều trên AWS.<br>• **Dọn dẹp:** Xóa ngay Kinesis và Firehose sau khi test xong. | • Truy vấn dữ liệu mới đổ về trên Athena, sau đó xóa sạch Kinesis stream và Firehose.<br>• [AWS Streaming Data Overview](https://aws.amazon.com/streaming-data/) |

---

### Điều đọng lại sau tuần 5

1. **Kinesis Data Streams + Data Firehose** là cặp dịch vụ đơn giản nhất để thu thập sự kiện thời gian thực và lưu thành Parquet trên S3.
2. Chọn **Partition Key** đều giúp tránh nghẽn một làn xử lý.
3. Luôn xóa Kinesis stream sau khi thực hành xong để không bị tính phí theo giờ.
