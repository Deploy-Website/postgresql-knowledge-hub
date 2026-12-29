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

## Ghép phiên chờ và phiên giữ khóa

Mở riêng cửa sổ quản trị khi tái hiện một UPDATE đang chờ. Mỗi PID bị chặn có thể liên quan tới nhiều blocker, nên tách mảng PID thành từng hàng trước khi nối.

```sql
SELECT a.pid AS waiting, x.pid AS blocking, b.state,
       b.application_name, b.xact_start
FROM pg_stat_activity a
CROSS JOIN LATERAL unnest(pg_blocking_pids(a.pid)) x(pid)
LEFT JOIN pg_stat_activity b ON b.pid=x.pid
WHERE a.wait_event_type='Lock';
```

Chọn PID xuất hiện nhiều lần ở cột blocking rồi kiểm tra xem chính nó có nằm trong cột waiting không. Nếu có, lần theo chuỗi tới điểm đầu. LEFT JOIN giữ lại PID chưa tra được, kể cả trường hợp blocker là prepared transaction với PID 0.

Kết quả có thể thay đổi ngay trong lúc quan sát. Lấy thêm mẫu trước khi hành động. Nếu blocker đang idle in transaction, hủy một câu query đã kết thúc không giải phóng transaction đó.

!!! warning "Lưu ý khi áp dụng"

    Thông tin của role khác có thể bị ẩn. Lấy mẫu ở các transaction riêng và giới hạn người đọc nội dung query vì có thể chứa dữ liệu khách hàng.

## Liên quan

- [Internals Overview, System Catalogs & Views](index.md)
- [PostgreSQL Manual · System Views](https://www.postgresql.org/docs/current/monitoring-stats.html)
