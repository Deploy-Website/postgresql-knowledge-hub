# Internals Overview, System Catalogs & Views

Điều tra truy vấn chậm theo ba bước. Xác định phiên và trạng thái chờ, tra cấu trúc đối tượng trong catalog rồi phân tích đường đi truy vấn.

## Thực hành SQL

```sql
SELECT pid, backend_type, state, wait_event_type
FROM pg_stat_activity
WHERE pid=pg_backend_pid();
```

## Đọc kết quả

Phiên đang chạy câu kiểm tra thường active. Dùng phiên thứ hai để quan sát khi phiên đầu chạy SELECT pg_sleep(5) và tìm wait event PgSleep.

## Bài thực hành liên quan

- [Query Path](query-path.md)
- [System Catalogs](system-catalogs.md)
- [System Views](system-views.md)

!!! tip "Bài tập tự kiểm tra"

    Ghi lại PID và thời điểm lấy mẫu. Nếu không còn wait event sau khi truy vấn kết thúc, cần log hoặc hệ thống lấy mẫu lịch sử để kết luận.

## Liên quan

- [PostgreSQL Manual · Internals Overview, System Catalogs & Views](https://www.postgresql.org/docs/current/catalogs.html)
