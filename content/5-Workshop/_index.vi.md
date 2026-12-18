---
title: "Workshop"
date: 2026-11-15
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Nền tảng Phân tích Dữ liệu Logistics GHN (Serverless Lakehouse trên AWS)

#### Tổng quan

Workshop này trình bày toàn diện hệ thống **GHN Logistics Analytics Platform** — nền tảng thu thập, xử lý thời gian thực và phân tích dữ liệu vận đơn **Giao Hàng Nhanh (GHN)** trên AWS theo kiến trúc **Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg (Athena Engine v3 / Trino)**.

Mỗi tầng dữ liệu đảm nhiệm đúng một vai trò duy nhất:
* **S3 Raw:** Lưu trữ nguyên bản payload Webhook, dữ liệu danh mục, bản đối soát và dữ liệu cách ly từ DLQ.
* **Amazon DynamoDB:** Tra cứu trạng thái đơn hàng theo thời gian thực, theo dõi danh sách đơn chưa kết thúc và khóa phân tán (Fencing Lease).
* **Amazon SQS FIFO + DLQ:** Đảm bảo thứ tự sự kiện theo từng mã đơn hàng, chống trùng trong cửa sổ 5 phút và giữ lại toàn bộ bản ghi lỗi để xử lý lại.
* **Apache Iceberg Medallion (Bronze → Staging → Silver → Gold):** Lưu trữ phân tích chuẩn hóa áp dụng **Máy trạng thái hai cấp**, View che mờ PII và 7 KPI phục vụ **Amazon QuickSight**.

#### Nội dung

1. [Tổng quan Workshop & Kiến trúc hệ thống](5.1-Workshop-overview/)
2. [Chuẩn bị & Thiết lập môi trường Local](5.2-Prerequiste/)
3. [Tầng Thu thập & Phục vụ Thời gian thực](5.3-S3-vpc/)
   * [5.3.1 Webhook Receiver, S3 Raw & SQS FIFO](5.3-S3-vpc/5.3.1-create-gwe/)
   * [5.3.2 Lambda Processor & Máy trạng thái hai cấp](5.3-S3-vpc/5.3.2-test-gwe/)
4. [Iceberg Lakehouse, Bảo mật, Chaos Testing & BI](5.4-S3-onprem/)
   * [5.4.1 Bronze → Staging → Silver & Gold (Apache Iceberg)](5.4-S3-onprem/5.4.1-prepare/)
   * [5.4.2 Bảo mật dữ liệu, Che mờ PII & Tuân thủ](5.4-S3-onprem/5.4.2-create-interface-enpoint/)
   * [5.4.3 Chaos Testing (TC-01 → TC-06) & Đối soát 3 lớp](5.4-S3-onprem/5.4.3-test-endpoint/)
   * [5.4.4 Phân tích BI & 7 KPI trọng tâm (Amazon QuickSight)](5.4-S3-onprem/5.4.4-dns-simulation/)
5. [Triển khai AWS CDK & Sổ tay vận hành](5.5-Policy/)
6. [Kiểm thử & Dọn dẹp tài nguyên](5.6-Cleanup/)
