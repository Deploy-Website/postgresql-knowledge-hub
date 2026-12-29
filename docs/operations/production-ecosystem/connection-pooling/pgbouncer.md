# PgBouncer

PgBouncer ghép client với backend theo session hoặc transaction. Transaction pooling trả backend về pool sau COMMIT để request sau có thể dùng lại.

## Thực hành trên dòng lệnh

```bash
psql -h pool.lab -p 6432 -U pool_admin -d pgbouncer -c "SHOW POOLS"
psql -h pool.lab -p 6432 -U pool_admin -d pgbouncer -c "SHOW STATS"
```

## Đọc kết quả

Theo dõi cl_waiting, sv_active và sv_idle theo từng cặp database/user. Nếu cl_waiting tăng trong khi không có server rảnh, tìm transaction giữ backend lâu. So avg_wait_time giữa hai giai đoạn tải tương đương.

!!! warning "Lưu ý khi áp dụng"

    Trong transaction mode, đặt SET LOCAL bên trong BEGIN và tránh phụ thuộc temp table qua nhiều transaction. LISTEN cần phiên ổn định. Kiểm tra hỗ trợ prepared statements của driver và pool.

## Liên quan

- [Connection Pooling](index.md)
- [Tài liệu dự án · PgBouncer](https://www.pgbouncer.org/usage.html)
