# HAProxy

HAProxy chuyển kết nối TCP tới máy đang giữ vai trò ghi. Dùng REST API Patroni để kiểm tra vai trò vì replica cũng mở cổng PostgreSQL.

## Cấu hình HAProxy

```text
backend shop_write
    mode tcp
    option httpchk GET /primary
    http-check expect status 200
    server pg1 pg1:5432 check port 8008 inter 2s fall 3 rise 2
    server pg2 pg2:5432 check port 8008 inter 2s fall 3 rise 2
```

## Đọc kết quả

Ghép backend vào cấu hình có frontend TCP trỏ default_backend shop_write. Ví dụ dùng REST HTTP trong mạng lab. Kiểm tra cú pháp bằng haproxy -c -f /etc/haproxy/haproxy.cfg rồi so phản hồi /primary trên cả hai node.

## Kiểm tra chuyển tuyến qua frontend

Thêm frontend riêng cho lab, trỏ tới backend bên trên. Ví dụ máy proxy có địa chỉ nội bộ 10.20.0.10 và cổng 5000 đã được giới hạn bằng firewall. Giữ REST API Patroni trong mạng quản trị.

```text
frontend shop_in
    bind 10.20.0.10:5000
    mode tcp
    default_backend shop_write
```

Sau khi xác minh cấu hình và reload, chạy `psql -h 10.20.0.10 -p 5000 -U app -d shop -c "SELECT inet_server_addr(), pg_is_in_recovery()"` bằng nhiều kết nối mới. Ghi lại node đích trước và sau switchover lab. Kết quả ổn định phải luôn trả false.

Nếu API trả 200 cho primary nhưng frontend từ chối, kiểm tra đường từ proxy tới cả cổng 8008 và 5432. Nếu đăng nhập thất bại, kiểm tra địa chỉ nguồn mà backend thấy trong HBA. Cấu hình HTTP mẫu phải đổi khi REST yêu cầu TLS hoặc xác thực.

!!! warning "Lưu ý khi áp dụng"

    Ba lần lỗi liên tiếp mới hạ server, hai lần đạt để đưa lại vào pool. Phiên TCP cũ có thể còn tồn tại. Cần fencing độc lập và retry ở client.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · HAProxy](https://patroni.readthedocs.io/en/latest/rest_api.html)
