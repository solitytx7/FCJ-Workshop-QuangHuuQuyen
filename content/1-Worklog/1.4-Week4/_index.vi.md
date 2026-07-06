---
title: "Worklog Tuần 4"
date: 2026-05-08
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu dịch vụ Amazon CloudFront và cơ chế phân phối nội dung (CDN).
* Hiểu cách CloudFront hoạt động cùng với Amazon S3 trong việc triển khai website.
* Tìm hiểu Amazon Route 53 và AWS Certificate Manager (ACM).
* Cấu hình HTTPS cho website và tối ưu hiệu suất truy cập.
* Chuẩn bị hạ tầng Frontend hoàn chỉnh trước khi triển khai Backend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2|- Tìm hiểu Amazon CloudFront.<br>- Nghiên cứu CDN, Edge Location, Cache Behavior và Origin.|04/05/2026|04/05/2026|https://cloudjourney.awsstudygroup.com/|
|3|- Tạo CloudFront Distribution.<br>- Kết nối CloudFront với Amazon S3 Bucket.<br>- Kiểm tra việc phân phối nội dung thông qua CloudFront.|05/05/2026|05/05/2026|https://docs.aws.amazon.com/cloudfront/|
|4|- Tìm hiểu AWS Certificate Manager (ACM).<br>- Tạo SSL/TLS Certificate.<br>- Cấu hình HTTPS cho CloudFront Distribution.|06/05/2026|06/05/2026|https://docs.aws.amazon.com/acm/|
|5|- Tìm hiểu Amazon Route 53.<br>- Cấu hình Hosted Zone.<br>- Tạo bản ghi DNS để liên kết tên miền với CloudFront Distribution.|07/05/2026|07/05/2026|https://docs.aws.amazon.com/route53/|
|6|- Kiểm tra khả năng truy cập website thông qua tên miền.<br>- Đánh giá tốc độ tải trang và hiệu quả Cache của CloudFront.<br>- Chuẩn bị Frontend cho quá trình tích hợp Backend ở tuần tiếp theo.|08/05/2026|08/05/2026|https://docs.aws.amazon.com/cloudfront/|

### Kết quả đạt được tuần 4:

* Hiểu được nguyên lý hoạt động của Amazon CloudFront trong việc phân phối nội dung trên toàn cầu.
* Nắm được khái niệm CDN và lợi ích của việc sử dụng Edge Location để giảm độ trễ khi truy cập website.
* Tạo thành công CloudFront Distribution và kết nối với Amazon S3 làm Origin.
* Cấu hình thành công AWS Certificate Manager (ACM) để cấp chứng chỉ SSL/TLS cho website.
* Kích hoạt HTTPS giúp đảm bảo quá trình truyền tải dữ liệu được mã hóa và an toàn.
* Hiểu được vai trò của Amazon Route 53 trong việc quản lý DNS và định tuyến tên miền.
* Liên kết thành công tên miền với CloudFront Distribution thông qua Route 53.
* Kiểm tra và xác nhận website có thể truy cập ổn định bằng giao thức HTTPS.
* Đánh giá được hiệu quả của CloudFront trong việc giảm thời gian tải trang nhờ cơ chế Cache.
* Hoàn thiện lớp Frontend của kiến trúc hệ thống, sẵn sàng triển khai Backend và các API trong các tuần tiếp theo.