# Monitoring PostgreSQL

## Session đang hoạt động

```sql
SELECT pid, usename, datname, state, wait_event_type, wait_event,
       now() - query_start AS duration,
       left(query, 120) AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC NULLS LAST;
```

## Các kết nối theo trạng thái

```sql
SELECT state, count(*)
FROM pg_stat_activity
GROUP BY state
ORDER BY count(*) DESC;
```

Các cột nhạy cảm có thể bị ẩn hoặc trả `NULL` tùy quyền người xem. Để tổng hợp truy vấn theo thời gian, có thể cân nhắc extension `pg_stat_statements` nếu môi trường được cấu hình phù hợp.

## Từ số lượng phiên đến hành động
Chỉ nhìn số kết nối chưa cho biết có bao nhiêu truy vấn thực sự chạy. Phân nhóm theo ứng dụng và loại chờ trong database hiện tại.

```sql
SELECT application_name, state, wait_event_type,
       count(*) AS sessions, min(xact_start) AS oldest_transaction
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND pid <> pg_backend_pid()
GROUP BY 1, 2, 3
ORDER BY sessions DESC;
```

- Nếu chủ yếu là idle và ClientRead, so số phiên với cấu hình pool. Một backend đang chờ lệnh chưa chắc chiếm CPU.
- Nếu active kèm Lock, dùng [quy trình tìm blocker](../troubleshooting/locking.md).
- Nếu idle in transaction có thời điểm bắt đầu cũ, tra luồng xử lý thiếu commit hoặc rollback.

Lấy lại mẫu trong autocommit. Với phiên đã idle, query_start là lúc bắt đầu câu lệnh gần nhất. Dùng state_change để tính thời gian ở trạng thái hiện tại.

Tham khảo: [Monitoring database activity](https://www.postgresql.org/docs/current/monitoring-stats.html).