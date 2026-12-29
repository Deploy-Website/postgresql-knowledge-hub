# Connection Pooling

Pool giữ một số kết nối server để nhiều client tái sử dụng. Tính ngân sách theo cặp database và user trên tất cả proxy trước khi chọn pool mode.

## Thực hành SQL

```sql
SHOW max_connections;
SHOW superuser_reserved_connections;
SELECT datname, usename, state, count(*)
FROM pg_stat_activity
WHERE backend_type='client backend'
GROUP BY 1,2,3;
```

## Đọc kết quả

Ví dụ 2 proxy, mỗi proxy có 3 pool tối đa 10 backend sẽ dùng tới 60 kết nối nếu cùng đạt trần. Cộng cả reserve pool, migration, monitoring và đường kết nối trực tiếp.

## Chọn bài theo lỗi quan sát ở ứng dụng

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [PgBouncer](pgbouncer.md) | Client chờ trong khi PostgreSQL chưa thấy câu SQL, đối chiếu số client đợi và backend bận theo pool |
| [Odyssey](odyssey.md) | Chỉ một tenant bị chậm, kiểm tra route, user ánh xạ và giới hạn kết nối theo database |
| [Pgpool-II](pgpool-ii.md) | Vừa ghi đã đọc ra giá trị cũ, xác minh đường đọc và độ trễ replay trên node được chọn |

!!! tip "Bài tập tự kiểm tra"

    Thử tải có transaction dài và ghi lại thời gian chờ pool. Khi backend bận vì khóa, tăng pool có thể làm tăng số phiên chờ cùng một blocker.

## Liên quan

- [PostgreSQL Manual · Connection Pooling](https://www.postgresql.org/docs/current/runtime-config-connection.html)
