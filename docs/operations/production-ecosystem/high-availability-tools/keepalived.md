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

## Thử lỗi proxy khi máy vẫn còn sống

Một máy giữ VIP có thể vẫn gửi VRRP dù HAProxy đã dừng. Trên mạng lab hỗ trợ VRRP, kiểm tra từ một client khác máy để kiểm tra cả đường đi của gói tin. Thay địa chỉ bằng VIP dành riêng cho thử nghiệm.

```bash
ip route get 10.20.0.50
pg_isready -h 10.20.0.50 -p 5000 -t 3
psql -h 10.20.0.50 -p 5000 -U app -d shop -c "SELECT pg_is_in_recovery()"
```

Trong cửa sổ diễn tập, dừng riêng dịch vụ proxy ở node giữ VIP rồi quan sát hai máy. Nếu VIP vẫn ở đó, xem track_script, số lần fall và mức giảm priority. Script phải đánh giá khả năng phục vụ của proxy trên chính máy đó để tránh hai node cùng mất ưu tiên khi database lỗi.

Khởi động lại proxy lab sau thử nghiệm, theo dõi preemption và thời gian client kết nối lại. Ghi cả số lần chuyển VIP. Nếu trạng thái dao động, kiểm tra ngưỡng rise, fall và khoảng kiểm tra trước khi thay đổi priority.

!!! warning "Lưu ý khi áp dụng"

    Nếu hai máy cùng giữ VIP, kiểm tra VRID, interface, firewall cho VRRP và unicast peer. Mạng cloud có thể không hỗ trợ VIP trôi, cần cơ chế định tuyến của nhà cung cấp.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Keepalived](https://www.keepalived.org/manpage.html)
