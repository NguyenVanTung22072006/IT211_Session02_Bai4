# Phần 2 - Báo cáo phân tích lựa chọn kiến trúc SOAP và REST

# 1. Đề xuất kiến trúc

## Hệ thống Legacy Core Banking

### Khuyến nghị: Sử dụng SOAP Web Service

### Lý do

* Hỗ trợ bảo mật mạnh với WS-Security.
* Hỗ trợ transaction phân tán và đảm bảo tính toàn vẹn dữ liệu.
* Có WSDL giúp định nghĩa contract dịch vụ rõ ràng.
* Phù hợp với các hệ thống doanh nghiệp truyền thống yêu cầu độ tin cậy cao.

### Lợi ích

* Giảm rủi ro sai lệch dữ liệu tài chính.
* Dễ tuân thủ các chuẩn bảo mật và quy định ngân hàng.
* Tăng tính ổn định cho hệ thống giao dịch cốt lõi.

---

## Hệ thống Microservices hiện đại

### Khuyến nghị: Sử dụng REST API

### Lý do

* JSON nhẹ giúp tăng hiệu suất.
* Stateless giúp scale hệ thống dễ dàng.
* Dễ tích hợp với ứng dụng web/mobile.
* Tăng tốc độ phát triển và triển khai tính năng mới.

### Lợi ích

* Hệ thống linh hoạt và mở rộng tốt.
* Tối ưu trải nghiệm người dùng.
* Giảm độ phức tạp trong phát triển microservices.

---

# 2. Khuyến nghị tổng thể cho công ty

* Dùng SOAP cho các nghiệp vụ tài chính quan trọng trong hệ thống legacy.
* Dùng REST cho các dịch vụ frontend, mobile và microservices mới.
* Có thể triển khai song song SOAP và REST để phục vụ từng nhu cầu riêng.
* Nên xây dựng API Gateway để quản lý bảo mật và routing tập trung.

---

# 3. Glossary (Khái niệm cốt lõi)

| Khái niệm     | Mô tả                                           |
| ------------- | ----------------------------------------------- |
| SOAP          | Giao thức Web Service dựa trên XML              |
| REST          | Kiến trúc Web Service sử dụng HTTP              |
| XML           | Định dạng dữ liệu có cấu trúc chặt chẽ          |
| JSON          | Định dạng dữ liệu nhẹ, dễ xử lý                 |
| WSDL          | File mô tả dịch vụ SOAP                         |
| Stateless     | Server không lưu trạng thái client              |
| WS-Security   | Chuẩn bảo mật của SOAP                          |
| JWT Token     | Cơ chế xác thực thường dùng trong REST          |
| Microservices | Kiến trúc chia hệ thống thành nhiều service nhỏ |
| API Gateway   | Cổng quản lý request và bảo mật tập trung       |

---

# 4. Kết luận

SOAP phù hợp với hệ thống ngân hàng legacy cần bảo mật và transaction mạnh.
REST phù hợp với hệ thống microservices hiện đại cần hiệu suất cao và khả năng mở rộng linh hoạt.
