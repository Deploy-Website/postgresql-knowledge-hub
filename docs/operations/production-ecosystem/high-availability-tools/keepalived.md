# Keepalived

Keepalived dùng VRRP để chuyển virtual IP giữa hai proxy. Đặt VIP ở lớp proxy giúp tách sự cố máy proxy khỏi bầu chọn primary ở tầng database.

## Thực hành trên dòng lệnh

```bash
ip -brief address
systemctl status keepalived
journalctl -u keepalived --since "10 minutes ago"
```

## Đọc kết quả

Chạy trên cả hai proxy cùng thời điểm. Xác nhận chỉ một máy có VIP và trạng thái MASTER khớp log. Kiểm tra từ máy ứng dụng qua VIP rồi so với kết nối trực tiếp từng proxy.

!!! warning "Lưu ý khi áp dụng"

    Nếu hai máy cùng giữ VIP, kiểm tra VRID, interface, firewall cho VRRP và unicast peer. Mạng cloud có thể không hỗ trợ VIP trôi, cần cơ chế định tuyến của nhà cung cấp.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Keepalived](https://www.keepalived.org/manpage.html)
