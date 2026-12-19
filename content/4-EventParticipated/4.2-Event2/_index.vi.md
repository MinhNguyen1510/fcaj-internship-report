---
title: "AWS CloudOps, Resilience & High Availability Tech Talk"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. Thông tin chung về sự kiện

* **Tên sự kiện:** AWS CloudOps, Resilience & High Availability Tech Talk (First Cloud AI Journey)
* **Thời gian:** Thứ Bảy, 12/12/2026
* **Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh
* **Diễn giả:** Phúc Khang, Đỗ Hoàng Hiếu và các Mentor FCAJ
* **Vai trò:** Người tham dự (Attendee)

---

### 2. Nội dung chính tiếp thu

#### 1. Vận hành Cloud hiện đại theo vòng đời Build – Break – Heal
Trong phần chia sẻ mở đầu về CloudOps, mình hiểu rõ hơn cách các đội ngũ vận hành chuyên nghiệp chuyển từ xử lý sự cố thủ công sang quy trình tự động hóa khép kín. Ở giai đoạn xây dựng, hạ tầng và quy trình triển khai được chuẩn hóa thành khuôn mẫu sẵn sàng (golden path) đi kèm nguyên tắc phân quyền tối thiểu và kiểm soát phê duyệt rõ ràng.

Điểm mình ấn tượng nhất là tư duy chủ động kiểm chứng độ bền vững thay vì chỉ tin vào thiết kế trên giấy. Nhờ công cụ **AWS Fault Injection Service (FIS)**, kỹ sư có thể giả lập sự cố có kiểm soát như tắt thử một container đang chạy để xem hệ thống có tự điều phối thay thế mượt mà hay không. Khi sự cố xảy ra thật, hệ thống giám sát và tự động hóa sẽ phối hợp phát hiện, kích hoạt kịch bản khắc phục và xác nhận dịch vụ trở lại ổn định.

#### 2. Thiết kế Multi-Account & Quản lý lưu lượng tập trung
Với các hệ thống quy mô lớn như tài chính – ngân hàng, việc tách từng mảng nghiệp vụ sang các tài khoản AWS riêng biệt giúp giới hạn phạm vi ảnh hưởng nếu một thành phần gặp sự cố bảo mật hoặc vận hành.

Thay vì phải cấu hình tường lửa rời rạc tại từng tài khoản gây khó khăn khi bảo trì, toàn bộ lưu lượng mạng được gom qua **AWS Transit Gateway** về một vùng kiểm tra tập trung sử dụng **Gateway Load Balancer**. Cách làm này vừa đảm bảo chính sách bảo mật đồng nhất, vừa giúp mở rộng và giám sát hệ thống dễ dàng hơn.

#### 3. Đánh giá độ sẵn sàng cao (High Availability) qua tình huống thực tế
Ở phần giao lưu cuối buổi, cả hội trường cùng thảo luận về việc một kiến trúc có đầy đủ các thành phần dự phòng (đa vùng Availability Zone, cân bằng tải, tự động mở rộng, cơ sở dữ liệu dự phòng) liệu có thực sự an toàn trước mọi sự cố. Thông qua các tình huống từ mất một máy chủ, mất cả một vùng dữ liệu cho đến các lỗi ngầm khó phát hiện, mình nhận ra việc xác định trước các chỉ số **RTO**, **RPO** và ngân sách lỗi (error budget) là cơ sở quan trọng để thiết kế đúng mức cần thiết.

Một bài học rất thực tế được rút ra là không nên gắn trực tiếp kiểm tra cơ sở dữ liệu vào đường dẫn `/health` của ứng dụng. Nếu làm vậy, chỉ cần cơ sở dữ liệu phản hồi chậm tạm thời, bộ cân bằng tải sẽ hiểu nhầm toàn bộ máy chủ ứng dụng đang lỗi và kích hoạt xóa hàng loạt, dẫn đến sập dây chuyền.

---

### 3. Hình ảnh tham dự

![Hình ảnh tham dự sự kiện CloudOps & High Availability](/images/4-EventParticipated/4.2-Event2/event2_checkin.jpg)

---

### 4. Bài học rút ra

* Độ ổn định của hệ thống cần được kiểm chứng bằng các bài test lỗi có kiểm soát, không chỉ dừng lại ở việc vẽ đủ thành phần trên sơ đồ.
* Thiết kế health check nhẹ và tách biệt khỏi Database giúp ngăn chặn hiệu ứng domino khiến cụm ứng dụng tự sập dây chuyền khi DB phản hồi chậm.
