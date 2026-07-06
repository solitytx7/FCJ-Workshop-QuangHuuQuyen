---
title: "Worklog Tuần 2"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cơ chế quản lý danh tính và phân quyền của AWS thông qua dịch vụ IAM.
* Nắm được các thành phần cơ bản của một mạng trong AWS (VPC, Subnet, Route Table, Internet Gateway, NAT Gateway).
* Thực hành xây dựng một hệ thống mạng cơ bản phục vụ cho việc triển khai ứng dụng trong các tuần tiếp theo.
* Hiểu được vai trò của Security Group và Network ACL trong việc bảo vệ tài nguyên trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2|- Tìm hiểu AWS Identity and Access Management (IAM).<br>- Nghiên cứu User, Group, Role và Policy.<br>- Tìm hiểu nguyên tắc Least Privilege trong AWS.|20/04/2026|20/04/2026|https://cloudjourney.awsstudygroup.com/|
|3|- Thực hành tạo IAM User và IAM Group.<br>- Cấu hình MFA cho tài khoản quản trị.<br>- Gán Managed Policy và kiểm tra quyền truy cập.|21/04/2026|21/04/2026|https://docs.aws.amazon.com/|
|4|- Tìm hiểu kiến trúc mạng AWS gồm VPC, CIDR Block, Public Subnet, Private Subnet.<br>- Nghiên cứu Route Table, Internet Gateway và NAT Gateway.|22/04/2026|22/04/2026|https://cloudjourney.awsstudygroup.com/|
|5|- Thực hành tạo VPC theo mô hình 2 Public Subnet và 2 Private Subnet.<br>- Cấu hình Route Table và Internet Gateway để Public Subnet có thể truy cập Internet.|23/04/2026|23/04/2026|https://docs.aws.amazon.com/|
|6|- Tìm hiểu Security Group và Network ACL.<br>- Cấu hình Security Group cho EC2 chỉ cho phép SSH và HTTP.<br>- Kiểm tra kết nối từ Internet đến EC2 thông qua Security Group.|24/04/2026|24/04/2026|https://docs.aws.amazon.com/|

### Kết quả đạt được tuần 2:

* Hiểu được vai trò của AWS IAM trong việc quản lý người dùng và phân quyền truy cập tài nguyên.
* Tạo thành công IAM User, IAM Group và phân quyền thông qua Managed Policy.
* Kích hoạt xác thực đa yếu tố (MFA) nhằm tăng cường bảo mật cho tài khoản AWS.
* Nắm được kiến trúc mạng cơ bản của AWS và mối quan hệ giữa VPC, Subnet, Route Table và Internet Gateway.
* Xây dựng thành công một VPC với Public Subnet và Private Subnet làm nền tảng cho hệ thống triển khai dự án.
* Cấu hình Route Table giúp Public Subnet có thể truy cập Internet thông qua Internet Gateway.
* Hiểu được sự khác nhau giữa Security Group (Firewall ở mức Instance) và Network ACL (Firewall ở mức Subnet).
* Cấu hình Security Group cho EC2, cho phép truy cập SSH và HTTP theo đúng yêu cầu thực hành.
* Có thể giải thích được luồng kết nối từ người dùng đến EC2 thông qua Internet Gateway và Security Group.
* Hoàn thành sơ đồ mạng cơ bản phục vụ cho kiến trúc dự án Cloud sẽ được triển khai trong các tuần tiếp theo.