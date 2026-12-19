---
title: "AWS CloudOps, Resilience & High Availability Tech Talk"
date: 2026-12-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

> **Chủ đề chính:** Build, Break, Heal (CloudOps), Kiến trúc Multi-Account GWLB & High Availability nâng cao trên AWS

* **Tên sự kiện:** AWS CloudOps, Resilience & High Availability Tech Talk (First Cloud AI Journey)
* **Thời gian tham gia:** 14/12/2026
* **Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh
* **Diễn giả:** Phúc Khang (Cloud Mastery FPT), Đỗ Hoàng Hiếu và các Mentor FCAJ
* **Vai trò:** Người tham dự (Attendee)

---

### 1. Mục đích tham gia sự kiện

* Tìm hiểu cách vận hành hệ thống hiện đại theo tư duy **Build, Break, Heal** và kiểm thử chịu lỗi bằng **AWS Fault Injection Service (FIS)**.
* Nắm cách tổ chức mạng cho nhiều tài khoản AWS (Multi-Account) với **Transit Gateway** và **Gateway Load Balancer (GWLB)**.
* Tham gia tình huống thực tế về **High Availability (HA)** — phân tích xem hệ thống sống hay sập khi mất 1 Availability Zone, gặp lỗi xám và lỗi thiết kế health check.

---

### 2. Nội dung nổi bật & Thu hoạch từ sự kiện

#### A. Build, Break, Heal — Vượt qua CloudOps truyền thống (Diễn giả: Phúc Khang)
* **Build (Chuẩn hóa):** Tự động hóa luồng triển khai (Backstage → GitHub Actions → Terraform → ECR, ALB, Fargate) kèm kiểm soát quyền tối thiểu, phê duyệt và nhật ký kiểm toán.
* **Break (Chứng minh khả năng chịu lỗi):** Độ ổn định không thể chỉ đoán mà phải kiểm chứng an toàn. Dùng **AWS FIS** chủ động dừng 1 task ECS sau ALB để quan sát hệ thống tự thay thế và giữ trạng thái ổn định.
* **Heal (Tự phục hồi):** Chu trình `Detect` (CloudWatch Alarm) → `Decide` (EventBridge + Step Functions) → `Act` (Lambda + SSM Automation) → `Verify` (Health checks + SLO).

![Build, Break, Heal](/images/4-EventParticipated/4.2-Event2/slide_01.jpg)
![Break với AWS FIS](/images/4-EventParticipated/4.2-Event2/slide_02.jpg)
![Kiến trúc Self-Healing](/images/4-EventParticipated/4.2-Event2/slide_03.jpg)
![Bức tranh tổng thể One Architecture](/images/4-EventParticipated/4.2-Event2/slide_04.jpg)
![Key Takeaways](/images/4-EventParticipated/4.2-Event2/slide_05.jpg)

#### B. Kiến trúc Multi-Account & Inspection VPC với GWLB
* **Tách tài khoản theo nhóm:** Ngân hàng cấp tài khoản AWS riêng cho từng đội (`Mobile App`, `Payments`, `Fraud`, `Lending`, `Data`) để cô lập rủi ro.
* **Kiểm tra lưu lượng tập trung:** **Transit Gateway** điều hướng lưu lượng qua Inspection VPC sử dụng **Gateway Load Balancer (GWLB)** để chia tải đều tới cụm firewall.

![Tách tài khoản AWS theo nhóm](/images/4-EventParticipated/4.2-Event2/slide_06.jpg)
![GWLB Inspection VPC](/images/4-EventParticipated/4.2-Event2/slide_07.jpg)

#### C. Mini Game: Sập hay Sống? High Availability nâng cao trên AWS (Diễn giả: Đỗ Hoàng Hiếu)
* **Đủ thành phần HA chưa chắc chịu được mất 1 AZ:** Dù có VPC 2 AZ, ALB, Auto Scaling, RDS Multi-AZ và Route 53, hệ thống vẫn phải đối mặt với 3 mức sự cố từ dễ đến khó: tắt 1 instance → mất cả 1 AZ → **lỗi xám** (vẫn vượt qua health check nhưng dịch vụ hỏng).
* **Bài toán của HA (RTO, RPO, SLO & MTTR):** Cần chốt trước **RTO** (thời gian khôi phục tối đa), **RPO** (lượng dữ liệu mất tối đa), **SLO** (ví dụ 99,9% tương đương 43,2 phút error budget / 30 ngày) và tối ưu giảm **MTTR**.
* **Sai lầm kinh điển về Health Check:** Không nên để đường dẫn `/health` gọi thẳng xuống Database! Khi DB chậm 20 phút, `/health` báo lỗi trên mọi EC2 khiến Auto Scaling thay toàn bộ máy chủ app còn khỏe, làm hệ thống phục hồi chậm hơn nữa.

![Sập hay Sống](/images/4-EventParticipated/4.2-Event2/slide_08.jpg)
![3 mức sự cố HA](/images/4-EventParticipated/4.2-Event2/slide_09.jpg)
![RTO, RPO, SLO và Error Budget](/images/4-EventParticipated/4.2-Event2/slide_10.jpg)
![Lỗi thiết kế Health Check gọi xuống DB](/images/4-EventParticipated/4.2-Event2/slide_11.jpg)

---

### 3. Cảm nhận cá nhân

Buổi chia sẻ kết nối rất sát với mảng **Chaos Testing** mình đang làm trong dự án nhóm: từ cách chủ động tạo lỗi an toàn bằng AWS FIS, tự động phục hồi qua EventBridge + Step Functions + Lambda, cho đến bài học tránh lỗi dây chuyền khi thiết kế health check.
