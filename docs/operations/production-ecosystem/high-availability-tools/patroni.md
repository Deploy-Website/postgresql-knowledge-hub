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

!!! warning "Lưu ý khi áp dụng"

    Không ép promote bằng pg_ctl khi controller vẫn quản lý node. Kiểm tra fencing, timeline và độ trễ ứng viên trước khi can thiệp.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Patroni](https://patroni.readthedocs.io/en/latest/rest_api.html)
