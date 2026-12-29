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

!!! warning "Lưu ý khi áp dụng"

    Ba lần lỗi liên tiếp mới hạ server, hai lần đạt để đưa lại vào pool. Phiên TCP cũ có thể còn tồn tại. Cần fencing độc lập và retry ở client.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · HAProxy](https://patroni.readthedocs.io/en/latest/rest_api.html)
