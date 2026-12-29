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

## Từ khoảng trống trên dashboard đến nguyên nhân

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Grafana](grafana.md) | Kiểm tra múi giờ, khoảng truy vấn và selector sau khi thay biến instance trong panel |
| [Prometheus](prometheus.md) | Dùng up và absent_over_time để tách mất target khỏi lỗi thu thập đang tiếp diễn |
| [postgres_exporter](postgres_exporter.md) | Truy cập metrics từ cùng mạng Prometheus, so trạng thái HTTP và kết nối của exporter tới PostgreSQL |

### Đọc thêm

- [pgBadger](pgbadger.md)
- [pgcenter](pgcenter.md)

!!! tip "Bài tập tự kiểm tra"

    Thử ngắt exporter trong lab. Phân biệt dashboard mất dữ liệu với database ngừng phục vụ bằng kết nối trực tiếp từ cùng mạng ứng dụng.

## Liên quan

- [PostgreSQL Manual · Monitoring & Log](https://www.postgresql.org/docs/current/monitoring.html)
