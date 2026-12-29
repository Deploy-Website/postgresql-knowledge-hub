# Monitoring & Log

Theo dõi một sự cố từ dashboard tới log. Exporter đọc số liệu, Prometheus lưu chuỗi thời gian, Grafana hiển thị xu hướng. Dùng pgCenter để xem trực tiếp và pgBadger để đọc log lịch sử.

## Thực hành SQL

```sql
SELECT clock_timestamp(), datname, numbackends, deadlocks, stats_reset
FROM pg_stat_database
WHERE datname=current_database();
```

## Đọc kết quả

Ghi cùng múi giờ giữa dashboard và log. numbackends là mức tại thời điểm đo, deadlocks là số tích lũy cần tính chênh lệch giữa hai mẫu.

## Bài thực hành liên quan

- [Grafana](grafana.md)
- [pgBadger](pgbadger.md)
- [pgcenter](pgcenter.md)
- [postgres_exporter](postgres_exporter.md)
- [Prometheus](prometheus.md)

!!! tip "Bài tập tự kiểm tra"

    Thử ngắt exporter trong lab. Phân biệt dashboard mất dữ liệu với database ngừng phục vụ bằng kết nối trực tiếp từ cùng mạng ứng dụng.

## Liên quan

- [PostgreSQL Manual · Monitoring & Log](https://www.postgresql.org/docs/current/monitoring.html)
