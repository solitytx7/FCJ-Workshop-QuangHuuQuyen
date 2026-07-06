---
title: "Worklog Tuần 6"
date: 2026-05-22
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu dịch vụ Amazon DocumentDB (MongoDB Compatible).
* Hiểu kiến trúc cơ sở dữ liệu NoSQL và cách hoạt động của MongoDB.
* Thực hành tạo và cấu hình cụm Amazon DocumentDB.
* Kết nối ứng dụng Node.js/Express với Amazon DocumentDB.
* Xây dựng các API CRUD phục vụ cho dự án.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2| - Tìm hiểu Amazon DocumentDB và MongoDB.<br>- Nghiên cứu Cluster, Instance, Endpoint và Replica.<br>- So sánh cơ sở dữ liệu SQL và NoSQL. |18/05/2026|18/05/2026|https://cloudjourney.awsstudygroup.com/|
|3| - Tạo Amazon DocumentDB Cluster.<br>- Cấu hình VPC, Security Group và Subnet Group.<br>- Tạo Database User và kiểm tra trạng thái Cluster. |19/05/2026|19/05/2026|https://docs.aws.amazon.com/documentdb/|
|4| - Kết nối ứng dụng Node.js với Amazon DocumentDB bằng Mongoose.<br>- Cấu hình biến môi trường và Connection String.<br>- Kiểm tra kết nối cơ sở dữ liệu. |20/05/2026|20/05/2026|https://mongoosejs.com/|
|5| - Thiết kế Collection và Schema cho dự án.<br>- Xây dựng các API CRUD (Create, Read, Update, Delete).<br>- Kiểm thử API bằng Postman. |21/05/2026|21/05/2026|https://expressjs.com/|
|6| - Kiểm tra luồng dữ liệu giữa Frontend, Backend và Database.<br>- Xử lý lỗi kết nối và tối ưu truy vấn cơ bản.<br>- Đánh giá hiệu năng của hệ thống sau khi tích hợp cơ sở dữ liệu. |22/05/2026|22/05/2026|https://docs.aws.amazon.com/documentdb/|

### Kết quả đạt được tuần 6:

* Hiểu được kiến trúc và nguyên lý hoạt động của Amazon DocumentDB.
* Phân biệt được sự khác nhau giữa cơ sở dữ liệu quan hệ (SQL) và cơ sở dữ liệu NoSQL.
* Tạo thành công một cụm Amazon DocumentDB và cấu hình các thành phần cần thiết như VPC, Security Group và Subnet Group.
* Kết nối thành công ứng dụng Backend Node.js/Express với Amazon DocumentDB thông qua thư viện Mongoose.
* Thiết kế được Collection và Schema phù hợp với yêu cầu của hệ thống.
* Xây dựng thành công các API CRUD để thêm, xem, cập nhật và xóa dữ liệu.
* Kiểm thử các API bằng Postman và xác nhận dữ liệu được lưu trữ chính xác trong cơ sở dữ liệu.
* Hoàn thiện việc tích hợp giữa Frontend, Backend và Database, tạo nền tảng cho các chức năng nghiệp vụ của dự án.
* Sẵn sàng triển khai các tính năng bảo mật, xác thực người dùng và dịch vụ gửi email trong các tuần tiếp theo.