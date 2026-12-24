---
title: Quan sát lock và deadlock qua hai phiên
description: Thực hành PostgreSQL concurrency, blocking, deadlock và xử lý sự cố production.
tags:
  - PostgreSQL
  - Concurrency
  - Production
---

# Quan sát lock và deadlock qua hai phiên

## 1. Bản chất vấn đề

**Lock** bảo vệ tính nhất quán của dữ liệu khi nhiều transaction truy cập đồng thời. **Blocking** xảy ra khi một transaction phải chờ lock không tương thích. **Deadlock** xảy ra khi các transaction tạo thành vòng chờ lẫn nhau, không thể tự tiếp tục.

!!! abstract "Mục tiêu thực hành"

    - Tạo hai phiên `psql` độc lập và tái hiện row-level blocking.
    - Xác định waiting PID, blocking PID và thời gian chờ.
    - Tái hiện deadlock và nhận diện SQLSTATE `40P01`.
    - Áp dụng thứ tự khóa nhất quán, timeout và retry transaction.

Ví dụ thực tế: hệ thống Hotel Channel Manager có nhiều job đồng bộ tồn phòng. Hai job cùng cập nhật tồn kho của một khách sạn có thể phải chờ nhau; nếu cập nhật nhiều dòng theo thứ tự ngược nhau, chúng có thể deadlock.

| Khái niệm | Đặc điểm | PostgreSQL xử lý |
| --- | --- | --- |
| Lock | Cơ chế bảo vệ tài nguyên | Cấp hoặc chờ tùy tính tương thích |
| Blocking | Một hoặc nhiều phiên chờ phiên khác | Chờ release lock hoặc timeout |
| Deadlock | Vòng phụ thuộc giữa các transaction | Hủy một transaction để phá vòng chờ |

## 2. Cơ chế hoạt động

PostgreSQL sử dụng MVCC để truy vấn đọc thông thường có thể đọc phiên bản dữ liệu phù hợp với snapshot mà không phải chờ một row lock do UPDATE giữ. Tuy nhiên, các thao tác ghi lên cùng dòng hoặc locking read không tương thích vẫn phải chờ.

```mermaid
flowchart LR
    A[Transaction A] -->|Giữ| R1[Dòng tồn kho 101]
    B[Transaction B] -->|Chờ| R1
```

| Thao tác | Lock cấp bảng điển hình | Ý nghĩa |
| --- | --- | --- |
| SELECT thông thường | ACCESS SHARE | Tương thích với ghi DML thông thường |
| SELECT FOR UPDATE | ROW SHARE | Đồng thời khóa các dòng được chọn |
| INSERT / UPDATE / DELETE | ROW EXCLUSIVE | Có thể phát sinh xung đột cấp dòng |
| TRUNCATE / DROP TABLE | ACCESS EXCLUSIVE | Xung đột với cả SELECT thông thường |

Tên lock cấp bảng có chữ ROW không có nghĩa đó là row-level lock. UPDATE thường lấy FOR NO KEY UPDATE ở cấp dòng, hoặc FOR UPDATE khi thay đổi các cột khóa thuộc trường hợp PostgreSQL quy định.

!!! note "Thời gian giữ lock"

    Lock giao dịch thông thường được giữ đến COMMIT hoặc ROLLBACK. Lock lấy sau savepoint có thể được giải phóng khi rollback về savepoint đó. Không nên giữ transaction mở trong lúc gọi API hoặc chờ người dùng.

## 3. Chuẩn bị môi trường

Sử dụng PostgreSQL 16–18 hoặc Aurora PostgreSQL tương thích; hai kết nối độc lập đến cùng database và cùng writer. Dùng database thử nghiệm, tài khoản có quyền tạo schema.

!!! danger "Không chạy bài lab trên production"

    Bài lab cố ý tạo transaction giữ lock, blocking và deadlock. Chỉ chạy trong database thử nghiệm. Không dùng bảng nghiệp vụ thật.

Mở hai terminal và kết nối:

=== "Session A"

    ```bash
    psql -h localhost -U postgres -d postgres
    ```

    ```sql
    SET application_name = 'lock-lab-A';
    SELECT pg_backend_pid();
    ```

=== "Session B"

    ```bash
    psql -h localhost -U postgres -d postgres
    ```

    ```sql
    SET application_name = 'lock-lab-B';
    SELECT pg_backend_pid();
    ```

Trong mỗi phiên, bật thông báo lỗi chi tiết và đo thời gian:

```text
\set VERBOSITY verbose
\timing on
```

Trong A, tạo dữ liệu. Dùng tên schema mới nếu tên dưới đây đã tồn tại; không xóa schema có sẵn để chạy lại.

```sql
CREATE SCHEMA lock_lab;
CREATE TABLE lock_lab.room_inventory (
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    available_rooms integer NOT NULL CHECK (available_rooms >= 0),
    PRIMARY KEY (property_id, room_type_id, stay_date)
);
INSERT INTO lock_lab.room_inventory VALUES
    (1, 101, DATE '2027-01-01', 20),
    (1, 102, DATE '2027-01-01', 30);
```

## 4. Lab 1 — Quan sát blocking

Thực hiện theo đúng thứ tự A → B → A. Giữ nguyên phiên A sau bước đầu tiên.

### Bước 1: A giữ lock

```sql title="Session A"
BEGIN ISOLATION LEVEL READ COMMITTED;
UPDATE lock_lab.room_inventory
SET available_rooms = available_rooms - 1
WHERE property_id = 1 AND room_type_id = 101
  AND stay_date = DATE '2027-01-01';
-- Chưa COMMIT hoặc ROLLBACK.
```

### Bước 2: B đọc và thử cập nhật cùng dòng

```sql title="Session B"
SELECT * FROM lock_lab.room_inventory WHERE room_type_id = 101;
-- Dự kiến thấy 20 do thay đổi của A chưa commit.
BEGIN ISOLATION LEVEL READ COMMITTED;
SET LOCAL lock_timeout = '0';
SET LOCAL statement_timeout = '0';
UPDATE lock_lab.room_inventory
SET available_rooms = available_rooms - 2
WHERE property_id = 1 AND room_type_id = 101
  AND stay_date = DATE '2027-01-01';
-- Câu UPDATE chờ A; terminal B chưa trả prompt.
```

### Bước 3: Quan sát từ A khi B đang chờ

A vẫn có thể thực thi SQL vì A không bị block. Không cần phiên thứ ba cho bài này.

```sql title="Session A"
SELECT pg_stat_clear_snapshot();
SELECT pid, application_name, state, wait_event_type, wait_event,
       pg_blocking_pids(pid) AS blocked_by,
       clock_timestamp() - xact_start AS transaction_age,
       query
FROM pg_stat_activity
WHERE application_name IN ('lock-lab-A', 'lock-lab-B');
```

Kết quả minh họa (PID chỉ là ví dụ):

| PID | Application | State | Wait type | Wait event | Blocked by |
| --- | --- | --- | --- | --- | --- |
| 12001 | lock-lab-A | active | NULL | NULL | {} |
| 12002 | lock-lab-B | active | Lock | transactionid | {12001} |

A có trạng thái active trong lúc chạy chính truy vấn giám sát. Nếu quan sát từ kết nối khác khi A đang ở prompt, A thường là `idle in transaction`.

```sql title="Session A — kiểm tra lock"
SELECT l.pid, l.locktype, l.mode, l.granted,
       l.relation::regclass AS relation,
       l.transactionid, l.waitstart
FROM pg_locks l
JOIN pg_stat_activity a ON a.pid = l.pid
WHERE a.application_name IN ('lock-lab-A', 'lock-lab-B')
ORDER BY l.granted, l.pid, l.locktype;
```

!!! tip "Đọc kết quả"

    `granted = false` là yêu cầu lock đang chờ. Row lock thường được lưu trên chính tuple, không xuất hiện đầy đủ trong pg_locks; phiên chờ thường biểu hiện bằng lock `transactionid`. Không kết luận rằng không có row lock chỉ vì thiếu dòng `tuple`.

### Bước 4: Giải phóng lock

```sql title="Session A"
COMMIT;
```

B hoàn thành UPDATE. Sau khi B trả prompt:

```sql title="Session B"
COMMIT;
SELECT available_rooms FROM lock_lab.room_inventory
WHERE property_id = 1 AND room_type_id = 101
  AND stay_date = DATE '2027-01-01';
-- Dự kiến: 17
```

Ở READ COMMITTED, B cập nhật phiên bản dòng mới sau khi A commit; phép trừ trực tiếp trong UPDATE tránh kiểu ghi đè giá trị cũ do đọc rồi tính bên ngoài database.

## 5. Lab 2 — Quan sát deadlock

```mermaid
flowchart LR
    A[Transaction A] -->|Chờ dòng 102| B[Transaction B]
    B -->|Chờ dòng 101| A
```

Thực hiện từng bước xen kẽ, không chạy toàn bộ một tab cùng lúc.

| Bước | Session A | Session B |
| --- | --- | --- |
| 1 | BEGIN; khóa dòng 101 | |
| 2 | | BEGIN; khóa dòng 102 |
| 3 | Yêu cầu dòng 102, bị block | |
| 4 | | Yêu cầu dòng 101, tạo vòng chờ |
| 5 | Một bên được chọn làm nạn nhân | Bên còn lại có thể tiếp tục |

=== "Bước 1 — A"

    ```sql
    BEGIN;
    SET LOCAL lock_timeout = '0';
    SET LOCAL statement_timeout = '0';
    SELECT * FROM lock_lab.room_inventory
    WHERE property_id = 1 AND room_type_id = 101
      AND stay_date = DATE '2027-01-01'
    FOR UPDATE;
    ```

=== "Bước 2 — B"

    ```sql
    BEGIN;
    SET LOCAL lock_timeout = '0';
    SET LOCAL statement_timeout = '0';
    SELECT * FROM lock_lab.room_inventory
    WHERE property_id = 1 AND room_type_id = 102
      AND stay_date = DATE '2027-01-01'
    FOR UPDATE;
    ```

=== "Bước 3 — A"

    ```sql
    SELECT * FROM lock_lab.room_inventory
    WHERE property_id = 1 AND room_type_id = 102
      AND stay_date = DATE '2027-01-01'
    FOR UPDATE;
    -- A bị block. Chuyển sang B ngay.
    ```

=== "Bước 4 — B"

    ```sql
    SELECT * FROM lock_lab.room_inventory
    WHERE property_id = 1 AND room_type_id = 101
      AND stay_date = DATE '2027-01-01'
    FOR UPDATE;
    ```

Sau khi PostgreSQL phát hiện vòng chờ, một phiên nhận lỗi tương tự:

```text
ERROR:  40P01: deadlock detected
DETAIL: Process ... waits for ...; blocked by process ...
```

PostgreSQL không đảm bảo phiên nào sẽ bị chọn làm nạn nhân. Khi cả hai terminal đã trả prompt, chạy `ROLLBACK;` ở cả hai phiên để kết thúc bài lab. Phiên bị lỗi cần rollback trước khi thực hiện câu lệnh nghiệp vụ mới.

??? info "Tại sao không nhìn thấy vòng deadlock trong pg_stat_activity?"

    Khi cả hai phiên đang bị block, không thể gửi truy vấn giám sát trên chính hai phiên đó. PostgreSQL phá deadlock nhanh nên snapshot sau sự cố thường không còn vòng chờ. Dùng log database hoặc tùy chọn mở một phiên quan sát thứ ba nếu muốn lấy snapshot trong thời gian ngắn trước khi deadlock được xử lý.

Kiểm tra bộ đếm trước và sau bài lab:

```sql
SELECT datname, deadlocks, stats_reset
FROM pg_stat_database
WHERE datname = current_database();
SHOW deadlock_timeout;
```

Bộ đếm tích lũy theo database, có thể cập nhật trễ và bao gồm cả deadlock của workload khác. `deadlock_timeout` mặc định upstream thường là 1 giây, là thời gian chờ trước khi kiểm tra deadlock, không phải giới hạn tổng thời gian chờ lock.

## 6. Lab 3 — NOWAIT và lock_timeout

A chạy `BEGIN;` và khóa dòng 101 bằng câu SELECT FOR UPDATE ở Lab 2. B thử hai trường hợp sau, mỗi trường hợp là transaction riêng.

=== "NOWAIT"

    ```sql
    BEGIN;
    SELECT * FROM lock_lab.room_inventory
    WHERE property_id = 1 AND room_type_id = 101
      AND stay_date = DATE '2027-01-01'
    FOR UPDATE NOWAIT;
    -- SQLSTATE 55P03 nếu dòng đang bị khóa.
    ROLLBACK;
    ```

=== "lock_timeout"

    ```sql
    BEGIN;
    SET LOCAL lock_timeout = '2s';
    SET LOCAL statement_timeout = '10s';
    UPDATE lock_lab.room_inventory
    SET available_rooms = available_rooms - 1
    WHERE property_id = 1 AND room_type_id = 101
      AND stay_date = DATE '2027-01-01';
    -- Dự kiến 55P03 sau khoảng 2 giây chờ lock.
    ROLLBACK;
    ```

Cuối cùng A chạy `ROLLBACK;`.

| Cơ chế | Công dụng | SQLSTATE khi lỗi |
| --- | --- | --- |
| NOWAIT | Không chờ row lock | 55P03 |
| lock_timeout | Giới hạn mỗi lần yêu cầu lock | 55P03 |
| statement_timeout | Giới hạn thời gian statement | 57014 |
| deadlock detection | Phá vòng chờ | 40P01 |
| idle_in_transaction_session_timeout | Ngắt phiên idle trong transaction quá lâu | 25P03 |

NOWAIT áp dụng cho row lock của locking SELECT; table lock cần thiết vẫn có thể chờ. Timeout không thay thế việc tối ưu thiết kế transaction.

## 7. Runbook xử lý blocking trên production

### 7.1. Xác định blocker trực tiếp

Chạy từ kết nối giám sát riêng, ưu tiên autocommit. Tài khoản monitoring cần quyền phù hợp, chẳng hạn `pg_read_all_stats` để xem đầy đủ thông tin phiên khác.

```sql
SELECT w.pid AS waiting_pid,
       w.application_name AS waiting_app,
       w.wait_event,
       clock_timestamp() - wl.waitstart AS lock_wait_age,
       w.query AS waiting_query,
       p.blocker_pid,
       b.application_name AS blocker_app,
       b.state AS blocker_state,
       clock_timestamp() - b.xact_start AS blocker_xact_age,
       b.query AS blocker_last_query
FROM pg_stat_activity w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS p(blocker_pid)
LEFT JOIN pg_stat_activity b ON b.pid = p.blocker_pid
LEFT JOIN LATERAL (
    SELECT min(waitstart) AS waitstart
    FROM pg_locks
    WHERE pid = w.pid AND NOT granted
) wl ON true
WHERE w.datname = current_database()
  AND w.wait_event_type = 'Lock'
ORDER BY lock_wait_age DESC NULLS LAST;
```

`waitstart` là thời điểm bắt đầu chờ lock hiện tại; `query_start` là thời điểm bắt đầu truy vấn, không phải thời gian chờ lock chính xác. PID blocker bằng 0 có thể đại diện prepared transaction; kiểm tra `pg_prepared_xacts`. Kết quả là snapshot tức thời, có thể thay đổi trong lúc đọc.

### 7.2. Tìm root blocker và số phiên bị ảnh hưởng

```sql
WITH RECURSIVE edges AS MATERIALIZED (
    SELECT DISTINCT a.pid AS waiter, p.pid AS blocker
    FROM pg_stat_activity a
    CROSS JOIN LATERAL unnest(pg_blocking_pids(a.pid)) p(pid)
    WHERE a.wait_event_type = 'Lock'
), chain AS (
    SELECT waiter AS origin, blocker AS current_pid,
           ARRAY[waiter, blocker] AS path
    FROM edges
    UNION ALL
    SELECT c.origin, e.blocker, c.path || e.blocker
    FROM chain c JOIN edges e ON e.waiter = c.current_pid
    WHERE NOT e.blocker = ANY(c.path)
)
SELECT current_pid AS root_blocker,
       count(DISTINCT origin) AS affected_sessions
FROM chain c
WHERE NOT EXISTS (SELECT 1 FROM edges e WHERE e.waiter = c.current_pid)
GROUP BY current_pid
ORDER BY affected_sessions DESC;
```

Truy vấn tìm đầu cuối chuỗi chờ, không phải thuật toán lưu lịch sử deadlock. Không gọi liên tục với tần suất quá cao vì `pg_blocking_pids` phải truy cập trạng thái lock manager.

### 7.3. Xử lý theo mức độ

```mermaid
flowchart TD
    A[Phát hiện Lock wait] --> B[Xác định root blocker]
    B --> C{Transaction có thể kết thúc an toàn?}
    C -->|Có| D[Yêu cầu ứng dụng commit hoặc rollback đúng nghiệp vụ]
    C -->|Chưa rõ| E[Đánh giá tác động và liên hệ owner]
    E --> F{Cần can thiệp khẩn cấp?}
    F -->|Có| G[Cancel hoặc terminate theo phê duyệt]
    F -->|Không| H[Theo dõi và tối ưu]
    G --> I[Kiểm tra lại lock và trạng thái ứng dụng]
    D --> I
```

| Lệnh | Tác động |
| --- | --- |
| `pg_cancel_backend(pid)` | Gửi tín hiệu hủy statement đang chạy; không ngắt kết nối |
| `pg_terminate_backend(pid)` | Gửi tín hiệu kết thúc phiên, transaction chưa commit bị rollback |

!!! danger "Không terminate hàng loạt"

    Xác minh PID, backend_start, application_name, user, transaction và tác động nghiệp vụ ngay trước khi can thiệp. PID có thể được tái sử dụng. Cancel một phiên idle in transaction không giải quyết transaction đang mở. Các thao tác này cần quyền phù hợp; không tự động terminate writer session chỉ vì transaction lâu. Không giả định rằng tín hiệu gửi thành công đồng nghĩa mọi lock đã được giải phóng.

## 8. Best practices cho ứng dụng production

### 8.1. Khóa theo thứ tự nhất quán

Mọi luồng cập nhật tồn kho nhiều dòng phải dùng cùng thứ tự khóa theo khóa chính bất biến.

```sql
BEGIN;
SELECT property_id, room_type_id, stay_date
FROM lock_lab.room_inventory
WHERE property_id = 1 AND room_type_id IN (101, 102)
  AND stay_date = DATE '2027-01-01'
ORDER BY property_id, room_type_id, stay_date
FOR UPDATE;
UPDATE lock_lab.room_inventory
SET available_rooms = available_rooms - 1
WHERE property_id = 1 AND room_type_id IN (101, 102)
  AND stay_date = DATE '2027-01-01';
COMMIT;
```

Tất cả code path, kể cả batch, phải tuân thủ cùng quy ước. Thứ tự khóa giúp tránh vòng chờ trong nhóm tài nguyên này, không đảm bảo loại bỏ mọi deadlock do trigger, FK hoặc bảng khác.

### 8.2. Cập nhật nguyên tử thay cho read-modify-write

```sql
UPDATE lock_lab.room_inventory
SET available_rooms = available_rooms - 1
WHERE property_id = 1 AND room_type_id = 101
  AND stay_date = DATE '2027-01-01'
  AND available_rooms >= 1
RETURNING available_rooms;
```

Không có dòng trả về nghĩa là không thỏa điều kiện (hoặc không tồn tại dòng). Ứng dụng cần xử lý kết quả này. Câu lệnh vẫn lấy lock nhưng giảm round trip và cửa sổ cạnh tranh.

### 8.3. Job queue với SKIP LOCKED

Ví dụ độc lập, giả định bảng `sync_job` có các cột id, status và started_at:

```sql
WITH picked AS (
    SELECT id FROM sync_job
    WHERE status = 'PENDING'
    ORDER BY id
    LIMIT 10
    FOR UPDATE SKIP LOCKED
)
UPDATE sync_job j
SET status = 'RUNNING', started_at = clock_timestamp()
FROM picked p WHERE j.id = p.id
RETURNING j.*;
```

Commit claim job trước khi gọi API bên ngoài; cần lease/heartbeat hoặc cơ chế phục hồi job bị bỏ dở, idempotency và index hỗ trợ điều kiện chọn. SKIP LOCKED phù hợp queue nhiều worker, không phù hợp báo cáo yêu cầu snapshot đầy đủ.

### 8.4. Retry transaction trong Spring Boot

Retry toàn bộ transaction khi gặp `40P01` hoặc `40001`, không retry statement trong transaction đã lỗi. Ví dụ Java dùng TransactionTemplate; giả định template và JDBC cùng datasource/transaction manager, phương thức được gọi ngoài transaction bao quanh.

```java
public void syncWithRetry(Runnable databaseWork) {
    final int maxAttempts = 3;
    for (int attempt = 1; ; attempt++) {
        try {
            transactionTemplate.executeWithoutResult(status -> databaseWork.run());
            return;
        } catch (RuntimeException ex) {
            if (attempt >= maxAttempts || !isRetryable(ex)) {
                throw ex;
            }
            try {
                Thread.sleep(java.util.concurrent.ThreadLocalRandom.current()
                    .nextLong(50L, 100L * (1L << attempt)));
            } catch (InterruptedException interrupted) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException("Retry interrupted", interrupted);
            }
        }
    }
}

private boolean isRetryable(Throwable error) {
    for (Throwable cause = error; cause != null; cause = cause.getCause()) {
        if (cause instanceof java.sql.SQLException sql) {
            for (java.sql.SQLException e = sql; e != null; e = e.getNextException()) {
                if ("40P01".equals(e.getSQLState()) || "40001".equals(e.getSQLState())) {
                    return true;
                }
            }
        }
    }
    return false;
}
```

Đây là đoạn tích hợp minh họa Java 17+, không phải class hoàn chỉnh. TransactionTemplate mặc định REQUIRED nên phải bảo đảm không có transaction bên ngoài; nếu không, retry có thể tham gia transaction đã lỗi. Không đặt HTTP call hoặc side effect không idempotent trong callback. Backoff diễn ra sau rollback, không giữ connection của transaction vừa thất bại. Giới hạn retry theo latency budget; ghi metric số retry và lỗi cuối cùng.

### 8.5. Timeout, logging và monitoring

```sql
SHOW lock_timeout;
SHOW statement_timeout;
SHOW idle_in_transaction_session_timeout;
SHOW deadlock_timeout;
SHOW log_lock_waits;
```

| Tham số | Khuyến nghị |
| --- | --- |
| lock_timeout | Thiết lập theo workload, ví dụ 2 giây cho API cần phản hồi nhanh |
| statement_timeout | Lớn hơn lock_timeout nếu muốn phân biệt lỗi chờ lock; ví dụ 10 giây |
| idle_in_transaction_session_timeout | Ví dụ 60 giây, kiểm tra connection pool và nghiệp vụ trước |
| log_lock_waits | Bật khi cần quan sát lock wait vượt deadlock_timeout |
| deadlock_timeout | Giữ mặc định ban đầu, tránh hạ quá thấp vì tăng chi phí kiểm tra |

Các giá trị trên chỉ là điểm khởi đầu, không phải chuẩn bắt buộc. Trên Aurora, kiểm tra parameter group, apply type, quyền và phiên bản engine trước khi thay đổi. Với AWS Database Insights, theo dõi DB load phân nhóm wait event, đối chiếu log PostgreSQL và metric ứng dụng. Export log sang CloudWatch nếu cần tra cứu tập trung; lưu ý chi phí và dữ liệu nhạy cảm trong SQL.

Theo dõi số phiên chờ lock, tuổi transaction, tuổi lock wait, delta của `pg_stat_database.deadlocks`, HikariCP pending connections và p95/p99 API latency. Không đánh giá deadlock từ bộ đếm tích lũy tuyệt đối. Cảnh báo dựa trên SLO và baseline thực tế.

## 9. Dọn dẹp và checklist

Kết thúc transaction ở cả hai phiên bằng `ROLLBACK;` nếu còn mở. Chỉ chạy lệnh sau trong database thử nghiệm, sau khi xác minh schema do chính bài lab tạo:

```sql
DROP TABLE lock_lab.room_inventory;
DROP SCHEMA lock_lab;
```

- [ ] Tái hiện blocking và xác định đúng blocker PID.
- [ ] Phân biệt `idle in transaction` và `active` đang chờ lock.
- [ ] Tái hiện deadlock với SQLSTATE 40P01.
- [ ] Kiểm tra NOWAIT và lock_timeout.
- [ ] Thiết kế thứ tự lock thống nhất giữa các luồng.
- [ ] Không giữ transaction khi thực hiện network I/O.
- [ ] Retry có giới hạn và idempotency.
- [ ] Có runbook, quyền monitoring và cảnh báo production.

!!! success "Ghi nhớ"

    Lock là bình thường; blocking kéo dài là dấu hiệu cần phân tích; deadlock là vòng chờ mà PostgreSQL phải phá bằng cách hủy một transaction. Ưu tiên transaction ngắn, thứ tự lock nhất quán và quan sát bằng pg_blocking_pids thay vì chỉ nhìn CPU.

## 10. Cấu hình Material for MkDocs

Hợp nhất các mục dưới đây vào `mkdocs.yml` hiện có, không tạo hai khóa `markdown_extensions` hoặc ghi đè cấu hình đang dùng.

```yaml
markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
  - pymdownx.tasklist:
      custom_checkbox: true
  - tables
```

Các block admonition, details và content tabs có dòng trống sau tiêu đề và nội dung thụt 4 dấu cách. Không dùng tab ký tự để indent. Kiểm tra bằng `mkdocs serve` hoặc `mkdocs build --strict`.

## 11. Tài liệu tham khảo

- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [pg_locks](https://www.postgresql.org/docs/18/view-pg-locks.html)
- [System Information Functions](https://www.postgresql.org/docs/18/functions-info.html)
- [Monitoring Database Activity](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [Client Connection Defaults](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [Lock Management](https://www.postgresql.org/docs/18/runtime-config-locks.html)
- [Error Codes](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [Spring — Programmatic Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

*Phạm vi kiểm chứng: ví dụ và kết quả dự kiến được xây dựng theo cơ chế PostgreSQL; chưa chạy trực tiếp trên database hoặc build MkDocs trong môi trường này.*

