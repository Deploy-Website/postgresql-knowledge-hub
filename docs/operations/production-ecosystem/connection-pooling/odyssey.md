# Odyssey

Odyssey định tuyến theo cặp database và user. Khi chỉ một tenant bị chậm, kiểm tra route và giới hạn pool tương ứng trước khi tăng kết nối toàn hệ thống.

## Thực hành trên dòng lệnh

```bash
psql -h pool.lab -p 6432 -U pool_admin -d console -c "SHOW POOLS"
psql -h pool.lab -p 6432 -U app -d shop -c "SELECT current_database(), current_user, pg_backend_pid()"
```

## Đọc kết quả

Giả định đã cấu hình route console nội bộ và route shop. Chạy lại trong lúc có tải, đối chiếu client chờ với backend đang dùng trên route. Kiểm tra user phía server nếu route có ánh xạ tài khoản.

!!! warning "Lưu ý khi áp dụng"

    PID giống nhau qua hai lần gọi chưa chứng minh session affinity. Kiểm thử prepared statements và trạng thái phiên theo phiên bản cùng pool mode thực tế.

## Liên quan

- [Connection Pooling](index.md)
- [Tài liệu dự án · Odyssey](https://github.com/yandex/odyssey)
