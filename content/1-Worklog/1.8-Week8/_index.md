---
title: "Worklog Week 8"
date: 2026-06-05
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Objectives of Week 8:

* Learn the online payment workflow using the VNPay payment gateway.
* Understand Create Payment URL, Return URL, and Instant Payment Notification (IPN).
* Integrate VNPay payment services into the backend application.
* Synchronize transaction status with Amazon DocumentDB.
* Test the complete payment workflow from frontend to backend.

### Tasks for Week 8:

| Day | Tasks | Start Date | Finish Date | Reference |
|------|-------|------------|-------------|-----------|
| Monday | - Study the VNPay integration documentation.<br>- Learn the payment workflow, Create Payment URL, Return URL, and IPN.<br>- Prepare the Sandbox testing environment. |01/06/2026|01/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
| Tuesday | - Configure Merchant Code, Secret Key, and Return URL.<br>- Develop the API for generating VNPay payment URLs.<br>- Verify request parameters sent to VNPay. |02/06/2026|02/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
| Wednesday | - Handle the Return URL after customer payment.<br>- Verify the Secure Hash signature.<br>- Display transaction results to users. |03/06/2026|03/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
| Thursday | - Develop the IPN endpoint.<br>- Update order status in Amazon DocumentDB.<br>- Test successful and failed payment scenarios. |04/06/2026|04/06/2026|https://sandbox.vnpayment.vn/apis/docs/|
| Friday | - Perform end-to-end payment testing from frontend to backend.<br>- Resolve integration issues and optimize transaction processing.<br>- Finalize the payment feature. |05/06/2026|05/06/2026|https://sandbox.vnpayment.vn/apis/docs/|

### Achievements of Week 8:

* Understood the complete online payment workflow using the VNPay payment gateway.
* Learned the purpose of Merchant Code, Secret Key, Return URL, and Instant Payment Notification (IPN).
* Successfully implemented an API to generate secure VNPay payment URLs.
* Processed the Return URL and verified the Secure Hash signature to ensure transaction integrity.
* Developed an IPN endpoint to receive payment notifications and update transaction status in Amazon DocumentDB.
* Successfully synchronized payment data between the application and VNPay.
* Tested multiple payment scenarios, including:
  * Successful payment.
  * Failed payment.
  * User-cancelled transaction.
* Completed the online payment module and ensured accurate order status updates after each transaction.
* Prepared the system for monitoring, logging, and performance optimization in the following stage of the project.