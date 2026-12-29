# Dynamic Tracing

Dynamic tracing gắn probe vào tiến trình để đo sự kiện ngắn mà truy vấn lấy mẫu có thể bỏ sót. Bắt đầu bằng một backend lab và một giả thuyết như thời gian thực thi tăng khi đọc đĩa.

## Thực hành SQL

```sql
SELECT pg_backend_pid(), backend_start, application_name
FROM pg_stat_activity
WHERE pid=pg_backend_pid();
SELECT setting
FROM pg_config
WHERE name='CONFIGURE';
```

## Đọc kết quả

Giữ nguyên phiên SQL. Trên máy server kiểm tra tùy chọn --enable-dtrace và danh sách probe do bản build cung cấp. Đối chiếu PID theo namespace container. Ghép sự kiện bắt đầu và kết thúc cùng PID để tính thời lượng.

!!! warning "Lưu ý khi áp dụng"

    Công cụ và tên probe phụ thuộc hệ điều hành. Giới hạn thời gian thu, đo overhead với cùng workload trước và sau. Không thu tham số SQL nhạy cảm.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · Dynamic Tracing](https://www.postgresql.org/docs/current/dynamic-trace.html)
