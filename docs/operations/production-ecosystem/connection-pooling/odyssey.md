# Odyssey

Odyssey định tuyến theo cặp database và user. Khi chỉ một tenant bị chậm, kiểm tra route và giới hạn pool tương ứng trước khi tăng kết nối toàn hệ thống.

## Thực hành trên dòng lệnh

```bash
psql -h pool.lab -p 6432 -U pool_admin -d console -c "SHOW POOLS"
psql -h pool.lab -p 6432 -U app -d shop -c "SELECT current_database(), current_user, pg_backend_pid()"
```

## Đọc kết quả

Giả định đã cấu hình route console nội bộ và route shop. Chạy lại trong lúc có tải, đối chiếu client chờ với backend đang dùng trên route. Kiểm tra user phía server nếu route có ánh xạ tài khoản.

## Đo độ chờ theo route

Trong lab tách biệt, chọn route có transaction pooling và giới hạn một backend. Phiên A và B phải dùng cùng database, user và cổng. Tại A, mở giao dịch rồi dừng trước COMMIT.

```sql
BEGIN;
SELECT pg_backend_pid(), current_database(), current_user;
```

Tại B, bật `\timing on` trong psql rồi chạy `SELECT 1;`. Trong khi B đợi, xem console của Odyssey bằng phiên quản trị riêng. COMMIT tại A sau khoảng năm giây. B phải hoàn tất và thời gian đo gồm phần chờ cấp backend.

Nếu B chạy ngay, kiểm tra lại ánh xạ route, giới hạn pool thực tế và pool mode. Với session pooling phải đóng A mới trả backend. Nếu B tiếp tục chờ sau khi A nhả, kiểm tra kết nối upstream và thông báo xác thực của pool.

!!! warning "Lưu ý khi áp dụng"

    PID giống nhau qua hai lần gọi chưa chứng minh session affinity. Kiểm thử prepared statements và trạng thái phiên theo phiên bản cùng pool mode thực tế.

## Liên quan

- [Connection Pooling](index.md)
- [Tài liệu dự án · Odyssey](https://github.com/yandex/odyssey)
