---
title: "Các bài blogs đã đăng"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trang này tổng hợp các bài viết chia sẻ kiến thức kỹ thuật và kinh nghiệm thực chiến đã được đăng tải trên diễn đàn cộng đồng **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)** trong suốt quá trình tham gia chương trình thực tập First Cloud AI Journey.

Các bài viết tập trung vào các giải pháp xử lý dữ liệu đám mây (Cloud Data Engineering), từ việc tách lớp pipeline bằng Amazon SQS cho tới tối ưu hóa quy trình trích xuất, chuyển đổi và nạp dữ liệu (ETL) với AWS Glue và AWS Lambda:

---

### [Blog 1: Amazon SQS - Tại sao không nên để Amazon S3 gọi AWS Lambda trực tiếp trong mọi trường hợp?](3.4-Blog4/)
* **Người thực hiện:** Nguyễn Vũ Minh (Nhóm HelloWorld)
* **Ngày đăng:** 16/12/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
* **Tóm tắt nội dung:** Phân tích lợi ích khi đặt **Amazon SQS** làm lớp đệm giữa S3 và Lambda (tách biệt thành phần, điều tiết tải, tự động thử lại và cách ly lỗi bằng DLQ), cách cấu hình Visibility Timeout (tối thiểu 6 lần Lambda timeout), phòng tránh trùng lặp dữ liệu và lưu ý khi kết hợp SQS FIFO qua EventBridge.

---

### [Blog 2: AWS Glue - ETL dành cho người mới bắt đầu](3.1-Blog1/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 20/10/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)
* **Tóm tắt nội dung:** Giới thiệu tổng quan về dịch vụ AWS Glue, vai trò của Serverless Data Integration trong kiến trúc Data Lake và hướng dẫn từng bước xây dựng một ETL job cơ bản bằng PySpark để làm sạch và chuyển đổi dữ liệu trên Amazon S3.

---

### [Blog 3: AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?](3.2-Blog2/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 28/10/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)
* **Tóm tắt nội dung:** Phân tích và so sánh chuyên sâu hai dịch vụ tính toán không máy chủ của AWS. Xây dựng ma trận quyết định kiến trúc dựa trên thời gian chạy (Timeout), dung lượng dữ liệu, năng lực tính toán phân tán và chi phí vận hành để lựa chọn công cụ tối ưu cho từng bài toán dữ liệu.

---

### [Blog 4: AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí](3.3-Blog3/)
* **Người thực hiện:** Nguyễn Đình Tấn Lộc (Nhóm HelloWorld)
* **Ngày đăng:** 03/11/2026
* **Liên kết cộng đồng:** [Bài viết trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)
* **Tóm tắt nội dung:** Phân tích cơ chế hoạt động của tính năng Job Bookmarks trong AWS Glue. Hướng dẫn kỹ thuật theo dõi trạng thái và trích xuất dữ liệu gia tăng (Incremental Data Loading) tự động, giúp tối ưu hóa thời gian chạy của cụm Spark, tiết kiệm chi phí DPU và chống trùng lặp bản ghi.
