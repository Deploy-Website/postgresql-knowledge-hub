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

## Bài thực hành liên quan

- [Odyssey](odyssey.md)
- [PgBouncer](pgbouncer.md)
- [Pgpool-II](pgpool-ii.md)

!!! tip "Bài tập tự kiểm tra"

    Thử tải có transaction dài và ghi lại thời gian chờ pool. Khi backend bận vì khóa, tăng pool có thể làm tăng số phiên chờ cùng một blocker.

## Liên quan

- [PostgreSQL Manual · Connection Pooling](https://www.postgresql.org/docs/current/runtime-config-connection.html)
