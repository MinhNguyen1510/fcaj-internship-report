---
title: "From Coding Agents towards the Software Factory"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

### 1. Thông tin chung về sự kiện

* **Tên sự kiện:** From Coding Agents towards the Software Factory
* **Thời gian:** Thứ Bảy, 19/12/2026
* **Địa điểm:** Văn phòng AWS, TP. Hồ Chí Minh
* **Vai trò:** Người tham dự (Attendee)

---

### 2. Nội dung chính tiếp thu

#### 1. Sự chuyển dịch sang AI Coding Agents & Điểm nghẽn mới
Buổi workshop mở đầu bằng bức tranh tiến hóa của ngành phần mềm qua 3 giai đoạn: trước 2001 với mô hình Waterfall (điểm nghẽn là Hạ tầng), giai đoạn 2001–2022 với Cloud, Agile và DevOps (điểm nghẽn là Nhân sự), và từ 2023 đến nay với AI Agents. Điểm nghẽn lớn nhất hiện tại đã dịch chuyển sang **Niềm tin & Quản trị (Trust + Governance)**, bởi AI tạo ra mã nguồn nhanh hơn tốc độ đội ngũ kỹ sư có thể đọc và kiểm duyệt.

Diễn giả cũng phân tích 4 cấp độ ứng dụng AI trong phát triển phần mềm gồm: **Code Completion** (gợi ý hoàn thành dòng lệnh), **Code Generation** (sinh đoạn mã hỗ trợ lập trình viên), **Agentic Coding** (tự động thực thi công cụ theo vòng lặp) và **Autonomous Software Engineering** (tự chủ xử lý các bài toán kỹ thuật nhiều bước).

#### 2. Các bài toán đánh đổi: Tốc độ vs. Chất lượng & Tự chủ vs. Kiểm soát
Một điểm nhấn quan trọng của buổi thảo luận là những đánh đổi khi dùng AI viết code. Dù AI có thể giúp đóng hàng chục đầu việc trong tuần đầu tiên, nếu bỏ qua bước review kỹ lưỡng thì nợ kỹ thuật sẽ tích tụ nhanh chóng và làm tốc độ phát triển chậm lại sau vài tháng.

Cả nhóm cũng trao đổi về ranh giới giữa **Autonomy vs. Control** — từ mức AI gợi ý cho đến mức AI tự chạy hoàn toàn — thông qua tình huống lúc 3 giờ sáng khi một AI agent tự đẩy tính năng liên quan đến bảo mật lên production dù chưa có người review. Điều này cho thấy tầm quan trọng của việc đặt ngưỡng kiểm duyệt cho các phần hệ thống nhạy cảm.

#### 3. Khái niệm Software Factory & Mô hình Knowledge Hub
Khi sử dụng coding agent trên máy cá nhân, ngoại trừ việc gõ code do AI đảm nhận, toàn bộ các khâu còn lại vẫn thuộc về kỹ sư: chọn đầu việc, theo dõi quá trình chạy, đọc diff và quyết định merge. Vì **sự chú ý của con người là giới hạn**, kỹ sư cần chuẩn hóa ngữ cảnh làm việc thay vì chỉ nhắc lệnh rời rạc.

Ở phiên cuối, mình được tìm hiểu mô hình **Knowledge Hub**: duy trì một kho Git chung lưu quy tắc cho agent, tài liệu quyết định kiến trúc (ADRs), chuẩn code, test case và runbook vận hành. Kỹ sư đồng bộ kho tri thức này mỗi sáng trước khi làm việc và ghi lại mọi quyết định mới trước khi kết thúc phiên — đúng với tinh thần *code do agent sinh ra, còn tri thức là do con người thiết kế*.

---

### 3. Hình ảnh tham dự

![Hình ảnh tham dự Workshop Software Factory](/images/4-EventParticipated/4.3-Event3/event3_checkin.jpg)

---

### 4. Bài học rút ra

* AI giúp tăng tốc độ viết code và kiểm thử, nhưng kỹ sư vẫn là người chịu trách nhiệm đặt ra tiêu chí đúng, đọc kỹ diff và làm chủ kiến trúc hệ thống.
* Việc tổ chức tài liệu chuẩn hóa, test case và ADRs gọn gàng trong một Knowledge Hub chung giúp cả con người lẫn công cụ AI phối hợp hiệu quả và an toàn hơn.
