# Truy vấn chờ lock

Khi một truy vấn chờ lâu, kiểm tra xem nó có bị session khác chặn hay không.

```sql
SELECT a.pid, a.state, a.wait_event_type, a.wait_event,
       pg_blocking_pids(a.pid) AS blocking_pids,
       now() - a.query_start AS duration,
       left(a.query, 120) AS query
FROM pg_stat_activity AS a
WHERE cardinality(pg_blocking_pids(a.pid)) > 0
ORDER BY duration DESC NULLS LAST;
```

## Xử lý an toàn

- Xác định transaction block, owner và nghiệp vụ liên quan.
- Kiểm tra transaction đang `idle in transaction`.
- Ưu tiên xử lý logic ứng dụng; chỉ hủy query/session khi đã đánh giá tác động.

## Tái hiện với hai phiên và một cửa sổ quan sát

Trong lab, mở ba phiên psql tới cùng database. Ở A, tạo dữ liệu trong autocommit trước khi mở transaction giữ khóa.

```sql
CREATE TABLE public.lock_lab(id int PRIMARY KEY, qty int);
INSERT INTO public.lock_lab VALUES (1, 10);
BEGIN;
UPDATE public.lock_lab SET qty = qty - 1 WHERE id = 1;
```

Ở B, đặt giới hạn chờ để bài thử tự kết thúc nếu quên đóng A.

```sql
SET lock_timeout = '45s';
UPDATE public.lock_lab SET qty = qty - 2 WHERE id = 1;
```

Trong lúc B chờ, chạy truy vấn đầu bài ở C. PID trong blocking_pids trỏ tới A dù A có thể ở trạng thái idle in transaction. Chạy ROLLBACK tại A trước khi hết 45 giây. Khi B báo UPDATE 1, đọc lại qty từ C sẽ thấy 8. Nếu B đã timeout, qty vẫn là 10 sau khi A rollback.

## Phân biệt chờ khóa với deadlock

Ở đây chỉ B chờ A. Deadlock cần chu trình phụ thuộc, chẳng hạn A chờ hàng B giữ và B cũng chờ hàng A giữ. Với SQLSTATE 40P01, rollback và thử lại toàn bộ giao dịch khi nghiệp vụ cho phép. Thống nhất thứ tự lấy khóa giữa các luồng để giảm nguy cơ lặp lại.

## Tìm người giữ khóa trong phiên C

```sql
SELECT a.pid AS waiting_pid, b.pid AS blocker_pid, b.backend_start,
       b.usename, b.application_name, b.state, b.xact_start,
       clock_timestamp()-b.state_change AS time_in_state
FROM pg_stat_activity a
CROSS JOIN LATERAL unnest(pg_blocking_pids(a.pid)) AS x(pid)
LEFT JOIN pg_stat_activity b ON b.pid=x.pid
WHERE a.datname=current_database() AND a.wait_event_type='Lock';
```

Nếu A đang idle in transaction, ứng dụng phải kết thúc transaction đó bằng COMMIT hoặc ROLLBACK theo kết quả nghiệp vụ. Hủy câu lệnh đã chạy xong không giải phóng khóa. Sau thử nghiệm, chạy `RESET lock_timeout;` ở B và xác nhận truy vấn trên không còn cặp A, B.

Tham khảo: [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html), [Monitoring](https://www.postgresql.org/docs/current/monitoring-stats.html).
