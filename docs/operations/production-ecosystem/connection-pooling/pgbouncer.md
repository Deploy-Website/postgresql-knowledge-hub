# PgBouncer

PgBouncer ghép client với backend theo session hoặc transaction. Transaction pooling trả backend về pool sau COMMIT để request sau có thể dùng lại.

## Thực hành trên dòng lệnh

```bash
psql -h pool.lab -p 6432 -U pool_admin -d pgbouncer -c "SHOW POOLS"
psql -h pool.lab -p 6432 -U pool_admin -d pgbouncer -c "SHOW STATS"
```

## Đọc kết quả

Theo dõi cl_waiting, sv_active và sv_idle theo từng cặp database/user. Nếu cl_waiting tăng trong khi không có server rảnh, tìm transaction giữ backend lâu. So avg_wait_time giữa hai giai đoạn tải tương đương.

## Tái hiện hàng đợi khi pool đầy

Tạo alias riêng trong phần databases của pgbouncer.ini lab. Giả định role app đã xác thực được với database shop và không có reserve pool. Nạp lại cấu hình rồi mở hai cửa sổ psql vào cùng alias với cùng user.

```ini
[databases]
queue_lab = host=pg1 port=5432 dbname=shop pool_size=1 pool_mode=transaction
```

Phiên A chạy `BEGIN; SELECT pg_backend_pid();` và giữ giao dịch. Phiên B chạy `SELECT 1;`. Từ console quản trị, SHOW POOLS sẽ cho thấy một client chờ trên queue_lab. COMMIT ở A phải giải phóng backend để B nhận kết quả. Nếu B không chờ, kiểm tra database alias và user.

So với trường hợp B đã được cấp backend nhưng đang chờ khóa trong pg_stat_activity. Trường hợp đầu xử lý thời gian giữ backend và ngân sách pool. Trường hợp sau tìm blocker. Kết thúc cả hai phiên rồi gỡ alias thử khỏi cấu hình.

!!! warning "Lưu ý khi áp dụng"

    Trong transaction mode, đặt SET LOCAL bên trong BEGIN và tránh phụ thuộc temp table qua nhiều transaction. LISTEN cần phiên ổn định. Kiểm tra hỗ trợ prepared statements của driver và pool.

## Liên quan

- [Connection Pooling](index.md)
- [Tài liệu dự án · PgBouncer](https://www.pgbouncer.org/usage.html)
