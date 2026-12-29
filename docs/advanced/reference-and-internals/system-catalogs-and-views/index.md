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

## Điều tra phiên chạy báo cáo

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [System Views](system-views.md) | Chụp PID, database, trạng thái chờ cùng mốc backend_start để tránh ghép nhầm phiên |
| [System Catalogs](system-catalogs.md) | Tra OID bảng, schema và những ràng buộc liên quan thay vì tìm theo tên ngắn |
| [Query Path](query-path.md) | Trên dữ liệu thử có cùng phân bố, đọc plan từ nút lá và nhân actual rows với loops |

!!! tip "Bài tập tự kiểm tra"

    Ghi lại PID và thời điểm lấy mẫu. Nếu không còn wait event sau khi truy vấn kết thúc, cần log hoặc hệ thống lấy mẫu lịch sử để kết luận.

## Liên quan

- [PostgreSQL Manual · Internals Overview, System Catalogs & Views](https://www.postgresql.org/docs/current/catalogs.html)
