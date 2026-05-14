# Phần 1 - Phân tích logic

## 1. SOAP và REST trong hệ thống tài chính

### SOAP

#### Ưu điểm

* Bảo mật cao với các chuẩn như WS-Security.
* Hỗ trợ transaction phân tán và đảm bảo tính toàn vẹn dữ liệu.
* Hoạt động tốt trong môi trường doanh nghiệp lớn.
* Có chuẩn hợp đồng dịch vụ rõ ràng thông qua WSDL.

#### Nhược điểm

* Dữ liệu XML nặng, xử lý chậm hơn.
* Phức tạp trong phát triển và bảo trì.
* Khó mở rộng linh hoạt cho hệ thống hiện đại.

---

### REST

#### Ưu điểm

* Hiệu suất cao do dùng JSON nhẹ.
* Dễ phát triển và tích hợp với web/mobile.
* Stateless nên mở rộng hệ thống dễ dàng.
* Phù hợp với kiến trúc Microservices hiện đại.

#### Nhược điểm

* Không có chuẩn bảo mật mạnh như WS-Security của SOAP.
* Không hỗ trợ transaction phức tạp tốt bằng SOAP.
* Thiếu contract chặt chẽ như WSDL.

---

# 2. Đề xuất cho từng hệ thống

## Hệ thống Legacy Core Banking → Nên dùng SOAP

### Lý do

* Hệ thống ngân hàng yêu cầu:

    * Độ tin cậy cực cao.
    * Bảo mật nghiêm ngặt.
    * Transaction chính xác tuyệt đối.

SOAP phù hợp vì:

* Hỗ trợ WS-Security.
* Hỗ trợ transaction chuẩn enterprise.
* XML và WSDL giúp kiểm soát dữ liệu chặt chẽ.
* Phù hợp với các hệ thống legacy doanh nghiệp lớn.

---

## Hệ thống Microservices mới → Nên dùng REST

### Lý do

* Hệ thống mobile/web cần:

    * Hiệu suất cao.
    * Phát triển nhanh.
    * Dễ mở rộng.
    * Linh hoạt triển khai.

REST phù hợp vì:

* JSON nhẹ và nhanh.
* Stateless giúp scale tốt.
* Dễ tích hợp frontend/mobile.
* Giảm độ phức tạp khi phát triển microservices.

---

# 3. So sánh theo yêu cầu nghiệp vụ

| Tiêu chí            | SOAP                     | REST                  |
| ------------------- | ------------------------ | --------------------- |
| Hiệu suất           | Thấp hơn do XML nặng     | Cao hơn nhờ JSON nhẹ  |
| Bảo mật             | Rất mạnh với WS-Security | Thường dùng HTTPS/JWT |
| Độ phức tạp         | Cao                      | Thấp                  |
| Phát triển nhanh    | Khó hơn                  | Nhanh và linh hoạt    |
| Khả năng mở rộng    | Hạn chế hơn              | Rất tốt               |
| Tích hợp mobile/web | Không tối ưu             | Rất phù hợp           |

---

# 4. Kết luận

* SOAP nên dùng cho hệ thống Legacy Core Banking vì yêu cầu bảo mật, transaction và độ tin cậy cao.
* REST nên dùng cho hệ thống Microservices hiện đại vì hiệu suất tốt, dễ mở rộng và phát triển nhanh.
