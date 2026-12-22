# Connections

Khi pool hết chỗ, tăng `max_connections` có thể tạo thêm hàng chờ trên cùng một khóa. Hãy tính số kết nối ở thời điểm rolling deploy và tái hiện một phiên giữ khóa dù không chạy SQL.

## Tính ngân sách phía PostgreSQL

Ví dụ cho PostgreSQL 16 trở lên. Lấy thông số trên từng node nhận traffic.

```sql
SELECT current_setting('max_connections')::int AS total,
       current_setting('reserved_connections')::int AS reserved,
       current_setting('superuser_reserved_connections')::int AS superuser_only;
SELECT datname, usename, application_name, state, count(*) AS sessions
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY 1, 2, 3, 4 ORDER BY sessions DESC;
```

Giả sử có 100 slot, 3 dành riêng cho superuser, 2 cho nhóm được dùng kết nối dự phòng. Còn 95 cho kết nối thông thường. Dành 15 cho batch, giám sát và công việc khác. API còn 80.

| Kịch bản | Phép tính | Kết luận |
| --- | ---: | --- |
| 6 pod, mỗi pod 2 process có pool riêng, mỗi pool tối đa 6 | 6 × 2 × 6 = 72 | Còn 8 slot trong ngân sách API |
| Rolling deploy thêm 2 pod | 8 × 2 × 6 = 96 | Vượt ngân sách 16 slot |
| Giữ 8 pod, mỗi pool tối đa 5 | 8 × 2 × 5 = 80 | Vừa chạm trần, chưa có biên cho retry |

Đây là cận trên, cần đo số kết nối bận, thời gian mượn và thời gian xếp hàng. Tính thêm overflow của thư viện, job định kỳ và kịch bản failover dồn tải về một node. Với pooler trung gian, tính số **server connection** theo từng cặp database/user và từng instance pooler.

## Lab ba phiên — Backend active đang chờ gì?

Mở ba psql trực tiếp vào cùng database lab. Dùng advisory lock cấp transaction để tránh khóa bảng nghiệp vụ. Chạy theo thứ tự A, B, C. Chuẩn bị sẵn truy vấn C để chạy trong 30 giây.

### Phiên A giữ khóa rồi chờ client

```sql
BEGIN;
SET LOCAL application_name = 'ops-holder';
SELECT pg_advisory_xact_lock(56439);
SELECT pg_backend_pid();
```

### Phiên B xin cùng khóa

```sql
BEGIN;
SET LOCAL application_name = 'ops-waiter';
SET LOCAL lock_timeout = '30s';
SELECT pg_advisory_xact_lock(56439);
```

### Phiên C quan sát trong khi B chờ

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       clock_timestamp() - xact_start AS xact_age,
       clock_timestamp() - state_change AS state_age,
       pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE application_name IN ('ops-holder', 'ops-waiter');
```

| Phiên | State | Wait | Blockers |
| --- | --- | --- | --- |
| A | `idle in transaction` | `Client / ClientRead` | `{}` |
| B | `active` | `Lock / advisory` | PID của A |

Chạy `ROLLBACK;` ở A. B nhận khóa nếu vẫn trong thời hạn. Nếu hết hạn, B báo `canceling statement due to lock timeout` và transaction ở trạng thái lỗi. **Chạy `ROLLBACK;` ở B trong cả hai trường hợp.** Chạy lại C, hai tên tạm sẽ biến mất. Để thử nhánh timeout, lặp lại với `2s` ở B và giữ A đến khi B báo lỗi.

## Xử lý khi API báo timeout

1. So thời gian chờ mượn connection với thời gian query ở server. Nếu pool bận hết nhưng server còn slot, tìm chỗ quên trả connection hoặc giữ transaction trong lúc gọi HTTP.
2. Nếu có blocker, xác minh `pid`, `backend_start`, role, nghiệp vụ và tuổi transaction. Trường `query` của phiên idle chỉ là câu gần nhất. Ưu tiên để ứng dụng kết thúc transaction.
3. `pg_cancel_backend` hủy truy vấn đang chạy. Với A đang idle, lệnh đó không khép transaction. Chỉ cân nhắc ngắt session sau khi xác nhận tác động rollback và kiểm soát reconnect.
4. Sau xử lý, kiểm tra hàng chờ hết, thời gian mượn hồi phục và không có đợt retry đồng loạt. Đặt timeout theo ngân sách request, thử `idle_in_transaction_session_timeout` riêng cho role sau khi kiểm tra cách pool xử lý kết nối bị đóng.

!!! tip "Hàng chờ có thể nằm trước PostgreSQL"
    Nếu API hết hạn trong 2 giây nhưng pool đợi 3 giây mới cấp connection, giảm `statement_timeout` trên server không giới hạn được 3 giây đó. Thiết kế timeout mượn, chạy SQL và trả kết quả trong cùng ngân sách đầu cuối.

## Câu hỏi phỏng vấn

??? question "100 active backend có tương đương 100 tiến trình đang dùng CPU?"
    Không. B đang active nhưng chờ khóa. Phân loại wait event, đo CPU và kiểm tra chuỗi blocker trước khi tăng số core.

??? question "Tại sao giữ slot quản trị mà DBA vẫn không vào được?"
    Kiểm tra role có quyền dùng slot dự phòng, giới hạn database và role, HBA, cùng đường qua pool. Một pool đã đầy có thể chặn DBA trước khi yêu cầu tới server.

## Liên quan

- [PostgreSQL – Connections](https://www.postgresql.org/docs/current/runtime-config-connection.html) · [Activity và wait events](https://www.postgresql.org/docs/current/monitoring-stats.html) · [Advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
- [Thực hành khóa trên bảng](../../../guide/sql/concurrency-control/explicit-locking.md) · [Resource Consumption](resource-consumption.md)
