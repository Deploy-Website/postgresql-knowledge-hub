# Patroni

Patroni phối hợp vai trò PostgreSQL qua leader lock trong DCS. Khi proxy báo hết backend ghi, đối chiếu trạng thái cụm với health check từ chính mạng proxy.

## Thực hành trên dòng lệnh

```bash
patronictl -c /etc/patroni.yml list shop
curl -sS -o /dev/null -w '%{http_code}\n' http://pg1:8008/primary
curl -sS -o /dev/null -w '%{http_code}\n' http://pg2:8008/primary
```

## Đọc kết quả

Trong cụm ổn định dự kiến một HTTP 200 trên node leader. Nếu không có, phân biệt lỗi kết nối REST với phản hồi 503 rồi xem trạng thái DCS và log vòng lặp Patroni.

## Đọc ba loại health check

Trong lúc replica đang bootstrap, một HTTP endpoint có thể phản hồi dù database chưa sẵn sàng cho truy vấn. Kiểm tra trực tiếp từ máy proxy. Các URL dưới giả định REST HTTP chỉ mở trong mạng thử.

```bash
curl -sS -i http://pg1:8008/health
curl -sS -i http://pg1:8008/primary
curl -sS -i 'http://pg1:8008/replica?lag=16MB'
```

health kiểm tra PostgreSQL đang chạy. primary cần vai trò primary có leader lock. replica với lag giới hạn yêu cầu node phù hợp để đọc và độ trễ theo byte nằm trong ngưỡng. Một replica khỏe có thể trả 200 cho health nhưng 503 cho primary, là kết quả đúng.

16 MB chỉ là ngưỡng thử, không tương ứng với số giây cố định. Thu số byte WAL sinh ra trong giờ cao điểm và đối chiếu yêu cầu độ mới phía ứng dụng. Kiểm tra lại đường ghi bằng một phiên mới qua proxy sau mỗi lần đổi leader.

!!! warning "Lưu ý khi áp dụng"

    Không ép promote bằng pg_ctl khi controller vẫn quản lý node. Kiểm tra fencing, timeline và độ trễ ứng viên trước khi can thiệp.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Patroni](https://patroni.readthedocs.io/en/latest/rest_api.html)
