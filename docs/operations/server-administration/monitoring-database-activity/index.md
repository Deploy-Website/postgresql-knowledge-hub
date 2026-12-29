# Monitoring Database Activity

Khi người dùng báo chậm, bắt đầu từ khoảng thời gian, endpoint và tỷ lệ lỗi. Xác định nhóm session bị ảnh hưởng rồi đối chiếu với tài nguyên hệ điều hành.

## Thực hành SQL

```sql
SELECT state, wait_event_type, count(*)
FROM pg_stat_activity
WHERE backend_type='client backend'
GROUP BY 1,2
ORDER BY 3 DESC;
```

## Đọc kết quả

Active chờ Lock cần tra blocker. Idle với ClientRead thường đang đợi lệnh từ client. Active không có wait event cần kiểm tra cả CPU và kế hoạch truy vấn.

## Triage khi API tăng thời gian phản hồi

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [USE, RED & Golden Signals](use-red-golden-signals.md) | Chọn một endpoint, ghi tốc độ, lỗi, p95 và độ dài hàng đợi cùng một cửa sổ |
| [Standard Unix Tools](standard-unix-tools.md) | Tìm PID và thiết bị thực, đối chiếu CPU, I/O với wait event để đặt giả thuyết có thể kiểm tra |
| [Dynamic Tracing](dynamic-tracing.md) | Chỉ thu probe của PID lab khi mẫu định kỳ không giải thích được sự kiện ngắn, giới hạn thời lượng và chi phí |

!!! tip "Bài tập tự kiểm tra"

    Lặp lại theo cùng chu kỳ trong và ngoài giờ cao điểm. Chỉ bật tracing chuyên sâu sau khi thu hẹp được PID và khoảng thời gian.

## Liên quan

- [PostgreSQL Manual · Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
