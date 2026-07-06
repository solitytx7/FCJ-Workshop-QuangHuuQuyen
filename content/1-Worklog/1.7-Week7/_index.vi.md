---
title: "Worklog Tuần 7"
date: 2026-05-29
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Tìm hiểu các giải pháp bảo mật ứng dụng trên nền tảng AWS.
* Hiểu cách hoạt động của AWS WAF trong việc bảo vệ ứng dụng Web.
* Tìm hiểu dịch vụ Amazon Simple Email Service (SES).
* Xây dựng chức năng xác thực người dùng bằng JWT.
* Tích hợp chức năng gửi email xác thực tài khoản và quên mật khẩu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2| - Tìm hiểu AWS Web Application Firewall (AWS WAF).<br>- Nghiên cứu các Web ACL, Rule và Managed Rule Groups.<br>- Tìm hiểu các hình thức tấn công phổ biến như SQL Injection và Cross-site Scripting (XSS). |25/05/2026|25/05/2026|https://docs.aws.amazon.com/waf/|
|3| - Cấu hình AWS WAF cho CloudFront Distribution.<br>- Thiết lập các Managed Rules để bảo vệ ứng dụng.<br>- Kiểm tra khả năng chặn các request không hợp lệ. |26/05/2026|26/05/2026|https://docs.aws.amazon.com/waf/|
|4| - Tìm hiểu Amazon Simple Email Service (SES).<br>- Xác minh địa chỉ email gửi.<br>- Cấu hình quyền truy cập và thử gửi email bằng AWS SDK. |27/05/2026|27/05/2026|https://docs.aws.amazon.com/ses/|
|5| - Xây dựng chức năng đăng ký và đăng nhập người dùng.<br>- Tích hợp JWT (JSON Web Token) để xác thực người dùng.<br>- Phân quyền truy cập cho các API. |28/05/2026|28/05/2026|https://jwt.io/|
|6| - Tích hợp Amazon SES vào hệ thống.<br>- Xây dựng chức năng gửi email xác thực tài khoản và quên mật khẩu.<br>- Kiểm thử toàn bộ quy trình xác thực người dùng. |29/05/2026|29/05/2026|https://docs.aws.amazon.com/ses/|

### Kết quả đạt được tuần 7:

* Hiểu được vai trò của AWS WAF trong việc bảo vệ ứng dụng Web trước các mối đe dọa phổ biến.
* Nắm được cách xây dựng Web ACL và áp dụng Managed Rule Groups để tăng cường bảo mật.
* Cấu hình thành công AWS WAF cho CloudFront Distribution nhằm giảm thiểu các truy cập trái phép.
* Hiểu quy trình gửi email bằng Amazon SES và cách xác minh địa chỉ email trước khi sử dụng.
* Gửi thành công email thông qua Amazon SES bằng AWS SDK.
* Xây dựng hoàn chỉnh chức năng đăng ký và đăng nhập người dùng.
* Áp dụng JWT để xác thực và phân quyền người dùng khi truy cập các API.
* Hoàn thiện chức năng gửi email xác thực tài khoản và email quên mật khẩu.
* Kiểm thử thành công toàn bộ quy trình đăng ký, đăng nhập và xác thực email.
* Nâng cao tính bảo mật cho hệ thống, tạo nền tảng cho các chức năng nghiệp vụ và tích hợp thanh toán trong các tuần tiếp theo.