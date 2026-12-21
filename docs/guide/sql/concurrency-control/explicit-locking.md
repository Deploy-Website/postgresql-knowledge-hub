# Explicit Locking trong PostgreSQL

Hai worker cùng tìm công việc đầu tiên ở trạng thái `ready`. Nếu cả hai chỉ đọc mã rồi gửi yêu cầu xử lý, chúng có thể chọn trùng việc. Bài này thử ba chính sách khi gặp khóa, sau đó so sánh khóa dòng với advisory lock cho một tác vụ không có dòng đại diện.

## Chọn phạm vi và mức khóa

PostgreSQL tự lấy khóa khi đọc và ghi. Khóa tường minh hữu ích khi ứng dụng cần giữ quyền quyết định từ lúc đọc đến khi cập nhật. Nếu diễn đạt được toàn bộ điều kiện trong một `UPDATE … WHERE … RETURNING` thì có thể bỏ lượt đọc khóa riêng.

### Khóa bảng

| Thao tác thường gặp | Khóa bảng | Ảnh hưởng đáng chú ý |
| --- | --- | --- |
| `SELECT` thường | `ACCESS SHARE` | Chỉ xung đột trực tiếp với `ACCESS EXCLUSIVE` |
| `SELECT … FOR UPDATE` và các biến thể khóa dòng | `ROW SHARE` trên bảng được khóa | Xung đột với `EXCLUSIVE` và `ACCESS EXCLUSIVE` |
| `INSERT`, `UPDATE`, `DELETE` | `ROW EXCLUSIVE` trên bảng đích | Hai writer vẫn có thể cùng giữ mức này, nhưng có thể tranh cùng dòng |
| `CREATE INDEX` thông thường | `SHARE` | Chặn `ROW EXCLUSIVE` của lệnh ghi |
| `TRUNCATE`, `DROP TABLE` và nhiều dạng `ALTER TABLE` | `ACCESS EXCLUSIVE` | Chặn cả đọc thường |

`ROW SHARE` và `ROW EXCLUSIVE` trong bảng trên là tên **khóa cấp bảng**. `LOCK TABLE` cho phép xin khóa bảng tường minh trong transaction. Nếu chỉ cần bảo vệ vài dòng hiện hữu, xem các chế độ sau trước khi chọn khóa cả bảng.

### Khóa dòng

Dấu **×** nghĩa là xung đột khi hai transaction khác nhau khóa **cùng dòng**. Ô trống nghĩa là hai mức có thể cùng tồn tại.

| Đang giữ ↓ / Xin thêm → | `KEY SHARE` | `SHARE` | `NO KEY UPDATE` | `UPDATE` |
| --- | :---: | :---: | :---: | :---: |
| `FOR KEY SHARE` | | | | × |
| `FOR SHARE` | | | × | × |
| `FOR NO KEY UPDATE` | | × | × | × |
| `FOR UPDATE` | × | × | × | × |

`DELETE` và cập nhật khóa thuộc loại được PostgreSQL xét cho tham chiếu khóa ngoại lấy khóa dòng mạnh tương đương `FOR UPDATE`. Cập nhật thông thường như đổi trạng thái trong bài lấy `FOR NO KEY UPDATE`. Một `SELECT` thường vẫn có thể đọc phiên bản hiển thị qua MVCC.

## Thực hành 1 — Hai worker nhận việc

Dùng A và B theo [hướng dẫn chung](index.md), bật autocommit và giữ nguyên từng kết nối. Kết quả đo ở PostgreSQL 16.15. Bước 3 và 7 cố ý gây lỗi, gửi riêng câu phục hồi ở bước kế tiếp.

**Bước 1 · Phiên A — tạo ba việc**

```sql
CREATE TABLE public.cc_tasks (
    id integer PRIMARY KEY,
    state text NOT NULL,
    worker text,
    attempt integer NOT NULL DEFAULT 0
);
INSERT INTO public.cc_tasks (id, state) VALUES (1, 'ready'), (2, 'ready'), (3, 'ready');
```

**Bước 2 · Phiên A — giữ khóa việc số 1**

```sql
BEGIN;
SELECT id FROM public.cc_tasks WHERE id = 1 FOR UPDATE;
```

### Từ chối chờ bằng NOWAIT

**Bước 3 · Phiên B — thử lấy đúng việc số 1**

```sql
BEGIN;
SELECT id FROM public.cc_tasks WHERE id = 1 FOR UPDATE NOWAIT;
```

B nhận `55P03 — could not obtain lock on row` ngay khi gặp khóa xung đột. B đang ở trong transaction đã lỗi. Ứng dụng có thể trả thông báo việc đang bận hoặc chọn công việc khác sau khi phục hồi transaction.

### Bỏ qua việc đang bận bằng SKIP LOCKED

**Bước 4 · Phiên B — hủy transaction lỗi, lấy và đổi trạng thái trong một câu**

```sql
ROLLBACK;
BEGIN ISOLATION LEVEL READ COMMITTED;
WITH picked AS (
    SELECT id FROM public.cc_tasks
    WHERE state = 'ready'
    ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED
)
UPDATE public.cc_tasks AS t
SET state = 'running', worker = 'B', attempt = t.attempt + 1
FROM picked
WHERE t.id = picked.id
RETURNING t.id, t.worker, t.attempt;
COMMIT;
```

B nhận `id = 2`, `worker = B`, `attempt = 1` và commit. Phần `picked` khóa một ứng viên trước khi `UPDATE` thay đổi trạng thái. Sau commit, worker khác lọc theo `ready` sẽ không chọn việc 2 nữa.

**Bước 5 · Phiên A — bỏ giữ việc 1 và xem kết quả**

```sql
ROLLBACK;
SELECT * FROM public.cc_tasks ORDER BY id;
```

| id | state | worker | attempt |
| ---: | --- | --- | ---: |
| 1 | ready | `NULL` | 0 |
| 2 | running | B | 1 |
| 3 | ready | `NULL` | 0 |

Việc 2 được nhận trước việc 1. `SKIP LOCKED` phù hợp khi các việc độc lập và cho phép xử lý lệch thứ tự. Nếu kết quả rỗng, có thể mọi việc đủ điều kiện đều đang bị khóa. Cả `NOWAIT` lẫn `SKIP LOCKED` ở đây chỉ đổi cách lấy row lock, truy vấn vẫn có thể chờ khóa bảng.

!!! tip "Nếu worker chết sau khi nhận việc"
    Commit bước nhận rồi mới gọi dịch vụ ngoài. Lưu thời điểm hết hạn, mã worker và số lần nhận việc. Khi thu hồi việc quá hạn, tăng `attempt`. Chỉ cho phép ghi hoàn tất nếu `id`, `worker`, `attempt` và trạng thái vẫn khớp. Dùng khóa idempotency ổn định cho tác dụng bên ngoài vì dịch vụ có thể đã xử lý trước khi worker chết.

Nếu bảng chủ yếu chứa việc đã xong, thử [partial index](../../performance/indexes/partial-indexes.md) trên `(id) WHERE state = 'ready'`. Đo cả chi phí đổi trạng thái và số ứng viên phải bỏ qua lúc có cạnh tranh. Truy vấn khóa dòng phải truy cập heap.

## Thực hành 2 — Giữ khóa tham chiếu nhưng cho phép đổi trạng thái

Một giao dịch muốn bảo đảm việc 1 không bị xóa hoặc đổi khóa trong lúc kiểm tra. Nó vẫn cho phép giao dịch khác cập nhật cột `state`.

**Bước 6 · Phiên A**

```sql
BEGIN;
SELECT id FROM public.cc_tasks WHERE id = 1 FOR KEY SHARE;
```

**Bước 7 · Phiên B — cập nhật được, sau đó DELETE hết thời gian chờ**

```sql
BEGIN;
SET LOCAL lock_timeout = '500ms';
SET LOCAL statement_timeout = '3s';
UPDATE public.cc_tasks SET state = 'paused' WHERE id = 1 RETURNING state;
SAVEPOINT before_delete;
DELETE FROM public.cc_tasks WHERE id = 1;
```

Lệnh `UPDATE` trả `paused`. `FOR KEY SHARE` tương thích với khóa dòng của lần cập nhật này. Sau savepoint, `DELETE` cần mức mạnh hơn và nhận `55P03 — canceling statement due to lock timeout`. Giữ nguyên A cho đến khi B hoàn tất bước 8.

**Bước 8 · Phiên B — phục hồi phần sau savepoint**

```sql
ROLLBACK TO SAVEPOINT before_delete;
SELECT state FROM public.cc_tasks WHERE id = 1;
COMMIT;
```

B đọc được `paused` và commit thay đổi đó. `ROLLBACK TO SAVEPOINT` hoàn tác phần sau mốc và giải phóng các khóa lấy sau mốc đó. Khóa và thay đổi trước savepoint vẫn thuộc transaction bên ngoài.

| Cơ chế | Phạm vi | Cách nhận diện |
| --- | --- | --- |
| Chờ mặc định | Đợi khóa đến khi được cấp, bị hủy hoặc gặp giới hạn khác | Xem `pg_blocking_pids` |
| `NOWAIT` | Báo bận ngay nếu không lấy được khóa dòng yêu cầu | `55P03` |
| `lock_timeout` | Giới hạn mỗi lần chờ lấy khóa | `55P03` kèm thông báo lock timeout |
| `statement_timeout` | Giới hạn thời gian câu lệnh, gồm cả chờ | Hủy câu lệnh với `57014`, mã này cũng có thể do hủy thủ công |

Các mốc 500 ms và 3 giây chỉ để quan sát. Khi triển khai, phân bổ từ thời hạn request và để đủ thời gian rollback. `SET LOCAL` hết hiệu lực khi kết thúc transaction, phù hợp với kết nối mượn từ pool.

## Thực hành 3 — Chỉ một phiên chốt sổ một kỳ

Một job chốt sổ chưa có dòng để khóa. Hai bên quy ước cặp số `(8401, 202601)` đại diện cho loại tác vụ và kỳ tháng 01/2026. Dùng `pg_try_advisory_xact_lock` để thử chiếm quyền chạy mà không chờ.

**Bước 9 · Phiên A — đóng phần trước rồi lấy khóa cho kỳ này**

```sql
COMMIT;
BEGIN;
SELECT pg_try_advisory_xact_lock(8401, 202601);
```

**Bước 10 · Phiên B — thử cùng khóa khi A chưa kết thúc**

```sql
SELECT pg_try_advisory_xact_lock(8401, 202601);
```

**Bước 11 · Phiên A — nhả khóa cùng transaction**

```sql
COMMIT;
```

**Bước 12 · Phiên B — thử lại sau khi A xong**

```sql
BEGIN;
SELECT pg_try_advisory_xact_lock(8401, 202601);
COMMIT;
```

Kết quả lần lượt là `true`, `false`, `true`. Khi lấy được khóa, thực hiện phần nghiệp vụ **trong cùng transaction trước commit**. Bước 10 chỉ thăm dò. Nếu một câu autocommit lấy được khóa cấp transaction thì khóa cũng hết hiệu lực khi câu đó kết thúc.

**Bước 13 · Phiên A**

```sql
DROP TABLE public.cc_tasks;
```

!!! warning "Giới hạn của quy ước ứng dụng"
    SQL khác vẫn có thể sửa dữ liệu nếu bỏ qua advisory lock. Khóa chỉ ngăn chạy đồng thời, không ngăn job chạy lại sau commit. Để bảo đảm mỗi kỳ chỉ chốt thành công một lần, lưu kết quả dưới unique constraint theo kỳ. Khóa cấp session như `pg_advisory_lock` còn tồn tại sau rollback và có thể theo kết nối trở về pool.

## Câu hỏi phỏng vấn

??? question "SELECT FOR UPDATE trong autocommit rồi UPDATE ở câu tiếp có bảo vệ quyết định không?"
    Không. Sau câu đọc, transaction tự kết thúc và khóa được nhả. Dùng transaction tường minh trên cùng kết nối hoặc gộp việc chọn và cập nhật như bước 4.

??? question "Khi join bảng việc với bảng khách hàng, khóa thế nào để tránh giữ cả hai?"
    Nếu chỉ cần khóa bảng việc với bí danh `t`, dùng `FOR UPDATE OF t` trên truy vấn cho phép khóa dòng. Xác minh điều kiện phụ thuộc vào khách hàng có cần bảo vệ riêng không. Nếu không chỉ định `OF`, khóa có thể áp dụng cho cả các bảng khác tham gia kết quả.

??? question "Có thể dùng SKIP LOCKED cho báo cáo tổng số việc còn lại không?"
    Việc bỏ qua dòng đang bị khóa cho góc nhìn không đầy đủ. Báo cáo cần thấy các phiên bản đã commit theo snapshot thì dùng truy vấn đọc thường. Chọn isolation level theo yêu cầu nhất quán giữa các câu báo cáo.

## Liên quan

- [Chuỗi chờ DDL](index.md) · [Deadlocks](deadlocks.md) · [Data Consistency](data-consistency.md)
- [PostgreSQL – Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) · [SELECT và Locking Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Advisory Lock Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS) · [Timeout trong phiên](https://www.postgresql.org/docs/current/runtime-config-client.html)
