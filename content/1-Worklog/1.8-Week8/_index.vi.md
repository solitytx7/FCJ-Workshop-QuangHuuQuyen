---
title: "Worklog Tuần 8"
date: 2026-06-05
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Mục tiêu tuần 8:

* Tìm hiểu quy trình thanh toán trực tuyến bằng cổng thanh toán VNPay.
* Hiểu cơ chế tạo URL thanh toán, Return URL và Instant Payment Notification (IPN).
* Tích hợp chức năng thanh toán VNPay vào ứng dụng Backend.
* Đồng bộ trạng thái giao dịch giữa VNPay và Amazon DocumentDB.
* Kiểm thử quy trình thanh toán từ Frontend đến Backend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|--------------|-----------------|----------------|
|2| - Tìm hiểu tài liệu tích hợp VNPay.<br>- Nghiên cứu quy trình thanh toán, Create Payment URL, Return URL và IPN.<br>- Chuẩn bị môi trường Sandbox để kiểm thử. |01/06/2026|01/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
|3| - Cấu hình Merchant Code, Secret Key và Return URL.<br>- Xây dựng API tạo liên kết thanh toán VNPay.<br>- Kiểm tra dữ liệu gửi đến VNPay.|02/06/2026|02/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
|4| - Xử lý Return URL sau khi khách hàng hoàn tất thanh toán.<br>- Kiểm tra chữ ký bảo mật (Secure Hash).<br>- Hiển thị kết quả giao dịch cho người dùng.|03/06/2026|03/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
|5| - Xây dựng API xử lý Instant Payment Notification (IPN).<br>- Cập nhật trạng thái đơn hàng vào Amazon DocumentDB.<br>- Kiểm thử các trường hợp thanh toán thành công và thất bại.|04/06/2026|04/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
|6| - Kiểm thử toàn bộ quy trình thanh toán từ Frontend đến Backend.<br>- Xử lý lỗi phát sinh và tối ưu luồng xử lý giao dịch.<br>- Hoàn thiện chức năng thanh toán của hệ thống.|05/06/2026|05/06/2026|https://sandbox.vnpayment.vn/apis/docs/|

### Kết quả đạt được tuần 8:

* Hiểu được quy trình thanh toán trực tuyến thông qua cổng thanh toán VNPay.
* Nắm được vai trò của Merchant Code, Secret Key, Return URL và Instant Payment Notification (IPN).
* Xây dựng thành công API tạo URL thanh toán và chuyển hướng người dùng đến hệ thống VNPay.
* Xử lý thành công Return URL và kiểm tra tính hợp lệ của chữ ký bảo mật (Secure Hash).
* Xây dựng API tiếp nhận IPN và cập nhật trạng thái thanh toán vào Amazon DocumentDB.
* Đồng bộ chính xác dữ liệu giao dịch giữa hệ thống và VNPay.
* Kiểm thử thành công các kịch bản thanh toán như:
  * Thanh toán thành công.
  * Thanh toán thất bại.
  * Người dùng hủy giao dịch.
* Hoàn thiện chức năng thanh toán trực tuyến của dự án và đảm bảo dữ liệu đơn hàng được cập nhật chính xác sau mỗi giao dịch.
* Chuẩn bị hệ thống cho giai đoạn giám sát, theo dõi và tối ưu hiệu năng trong các tuần tiếp theo.