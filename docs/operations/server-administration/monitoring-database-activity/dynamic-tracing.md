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

## Tìm probe trước khi thu sự kiện

Trên Linux lab có bpftrace và binary PostgreSQL có USDT, thay đường dẫn bằng file postgres đang chạy. Liệt kê trước khi chọn probe. Ví dụ chỉ đếm lần bắt đầu truy vấn trong 15 giây trên PID lab, không in câu SQL.

```bash
bpftrace -l 'usdt:/usr/lib/postgresql/16/bin/postgres:*'
timeout 15s bpftrace -p 12345 -e 'usdt:/usr/lib/postgresql/16/bin/postgres:postgresql:query__start { @calls = count(); }'
```

Chỉ chạy dòng thứ hai khi danh sách có đúng provider và tên đó, thay PID 12345 bằng PID đã đo. Một số build hiển thị query-start thay vì query__start. Trong phiên được theo dõi, gửi ba lệnh SELECT đơn giản qua simple query protocol rồi kiểm tra bộ đếm.

Nếu không có probe phù hợp, kiểm tra file binary, namespace và quyền tracing. Không nâng quyền ứng dụng hoặc thay binary production trong lúc điều tra. Dùng pg_stat_activity và log duration khi hệ thống không có USDT.

!!! warning "Lưu ý khi áp dụng"

    Công cụ và tên probe phụ thuộc hệ điều hành. Giới hạn thời gian thu, đo overhead với cùng workload trước và sau. Không thu tham số SQL nhạy cảm.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · Dynamic Tracing](https://www.postgresql.org/docs/current/dynamic-trace.html)
