# System Views

Dùng pg_stat_activity để phân biệt session đang chạy với session đang đợi tài nguyên. Một backend active vẫn có thể chờ khóa.

## Thực hành SQL

```sql
SELECT pid, state, wait_event_type, wait_event, clock_timestamp()-query_start AS elapsed, pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname=current_database() AND state='active'
ORDER BY query_start;
```

## Đọc kết quả

Chính câu giám sát cũng xuất hiện. Nếu wait_event_type là Lock, tra các PID trong blockers rồi xem xact_start của phiên giữ khóa. Với IO, đối chiếu độ trễ đĩa cùng thời điểm.

## Tìm giao dịch mở nhưng không chạy lệnh

Một request kết thúc mà thiếu COMMIT có thể để lại transaction trong pool. Kiểm tra thời gian từ lần đổi trạng thái gần nhất bên cạnh tuổi của transaction.

```sql
SELECT pid, application_name, now()-xact_start AS age, now()-state_change AS idle_for, backend_xmin
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
ORDER BY xact_start;
```

Nếu idle_for gần bằng age, tìm đoạn code chờ dịch vụ khác trong transaction. Trước khi can thiệp, xác nhận phiên có đang giữ khóa hoặc snapshot gây ảnh hưởng hay không.

!!! warning "Lưu ý khi áp dụng"

    Thông tin của role khác có thể bị ẩn. Lấy mẫu ở các transaction riêng và giới hạn người đọc nội dung query vì có thể chứa dữ liệu khách hàng.

## Liên quan

- [Internals Overview, System Catalogs & Views](index.md)
- [PostgreSQL Manual · System Views](https://www.postgresql.org/docs/current/monitoring-stats.html)
