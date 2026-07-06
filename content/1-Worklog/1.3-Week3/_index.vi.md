---
title: "Worklog Tuần 3"
date: 2026-05-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu các dịch vụ lưu trữ trên AWS.
* Hiểu cách hoạt động của Amazon S3 trong việc lưu trữ dữ liệu và triển khai website tĩnh.
* Nắm được sự khác nhau giữa Amazon S3, Amazon EBS và Amazon EFS.
* Thực hành triển khai giao diện Frontend của dự án lên Amazon S3 Static Website Hosting.
* Chuẩn bị nền tảng để tích hợp CloudFront trong các tuần tiếp theo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2|- Tìm hiểu Amazon S3.<br>- Nghiên cứu Bucket, Object, Storage Class, Bucket Policy và Versioning.|27/04/2026|27/04/2026|https://cloudjourney.awsstudygroup.com/|
|3|- Thực hành tạo S3 Bucket.<br>- Upload hình ảnh, tài liệu và các tệp tĩnh.<br>- Cấu hình Bucket Policy và Static Website Hosting.|28/04/2026|28/04/2026|https://docs.aws.amazon.com/s3/|
|4|- Tìm hiểu Amazon EBS và Amazon EFS.<br>- So sánh ưu điểm, nhược điểm và các trường hợp sử dụng của từng dịch vụ lưu trữ.|29/04/2026|29/04/2026|https://docs.aws.amazon.com/|
|5|- Build giao diện React/Vite của dự án.<br>- Triển khai mã nguồn Frontend lên Amazon S3.<br>- Kiểm tra khả năng truy cập website thông qua Endpoint của S3.|30/04/2026|30/04/2026|https://vitejs.dev/|
|6|- Kiểm tra hoạt động của website sau khi triển khai.<br>- Thực hành bật Versioning và Lifecycle Rule.<br>- Đánh giá khả năng lưu trữ và mở rộng của Amazon S3.|01/05/2026|01/05/2026|https://docs.aws.amazon.com/s3/|

### Kết quả đạt được tuần 3:

* Hiểu được vai trò của Amazon S3 trong hệ sinh thái AWS và khả năng lưu trữ dữ liệu với độ bền cao.
* Phân biệt được các thành phần của Amazon S3 gồm Bucket, Object, Storage Class và Bucket Policy.
* Tạo thành công S3 Bucket và quản lý dữ liệu thông qua AWS Management Console.
* Cấu hình thành công Static Website Hosting cho Bucket.
* Upload và quản lý các tệp HTML, CSS, JavaScript, hình ảnh và tài nguyên của dự án.
* Hiểu được sự khác nhau giữa Amazon S3, Amazon EBS và Amazon EFS:
  * Amazon S3 dùng để lưu trữ đối tượng (Object Storage).
  * Amazon EBS dùng làm ổ đĩa cho EC2 (Block Storage).
  * Amazon EFS dùng làm hệ thống tệp chia sẻ (File Storage).
* Triển khai thành công giao diện Frontend của dự án React/Vite lên Amazon S3.
* Kích hoạt Versioning để quản lý nhiều phiên bản của tệp.
* Thiết lập Lifecycle Rule nhằm tối ưu chi phí lưu trữ.
* Hoàn thành bước triển khai Frontend đầu tiên của dự án, sẵn sàng tích hợp Amazon CloudFront để phân phối nội dung trong các tuần tiếp theo.