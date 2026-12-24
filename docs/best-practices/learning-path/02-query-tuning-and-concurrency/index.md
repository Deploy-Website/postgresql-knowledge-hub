# Tối ưu truy vấn và kiểm soát đồng thời

!!! abstract "Mục tiêu"

    Hiểu cách PostgreSQL lựa chọn execution plan, tìm bottleneck bằng số liệu, thiết kế index theo workload và bảo vệ dữ liệu khi nhiều transaction chạy đồng thời. Các ví dụ sử dụng PostgreSQL 18 và mô hình Hotel Channel Manager giả lập.

## 1. Bản chất vấn đề

Query optimization giảm lượng công việc cần thực hiện để trả kết quả. Concurrency control đảm bảo nhiều tác vụ có thể đọc/ghi đồng thời mà vẫn duy trì invariant nghiệp vụ.

Ví dụ: API đặt phòng và batch đồng bộ PMS cùng cập nhật tồn kho. Một index tốt giúp tìm đúng dòng nhanh, nhưng không tự ngăn được việc hai transaction cùng bán phòng cuối cùng. Ngược lại, khóa đúng dòng giúp bảo vệ dữ liệu nhưng nếu giữ khóa trong lúc gọi API bên ngoài thì throughput có thể giảm mạnh.

```mermaid
flowchart TD
    A[API hoặc Batch] --> B[Connection Pool]
    B --> C[Parser và Planner]
    C --> D[Executor]
    D --> E[MVCC và Lock Manager]
    E --> F[Heap và Index]
    F --> G[Commit hoặc Rollback]
```

| Vấn đề | Dấu hiệu | Công cụ chẩn đoán |
| --- | --- | --- |
| Query tốn CPU | CPU cao, nhiều dòng xử lý | EXPLAIN, pg_stat_statements |
| I/O lớn | Đọc nhiều block, latency tăng | BUFFERS, pg_stat_io |
| Lock contention | CPU có thể thấp nhưng request chậm | pg_stat_activity, pg_blocking_pids |
| Connection saturation | Pool pending, timeout lấy connection | HikariCP metrics, pg_stat_activity |
| Transaction kéo dài | Dead tuples tăng, lock giữ lâu | xact_start, Autovacuum metrics |

!!! tip "Nguyên tắc"

    Đo trước, thay đổi một yếu tố, đo lại. Không mặc định rằng mọi slow query đều cần index hoặc tăng CPU/RAM.

## 2. Lab thực hành

Chỉ chạy phần khởi tạo trong database thử nghiệm. Các tên bảng và dữ liệu không đại diện cho schema production thực tế.

```sql
CREATE SCHEMA perf_lab;
SET search_path TO perf_lab, public;

CREATE TABLE booking (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    status text NOT NULL CHECK (status IN ('CONFIRMED', 'CANCELLED')),
    check_in date NOT NULL,
    total_amount numeric(12, 2) NOT NULL CHECK (total_amount >= 0),
    created_at timestamptz NOT NULL DEFAULT now()
);

INSERT INTO booking (property_id, status, check_in, total_amount, created_at)
SELECT 1 + g % 97,
       CASE WHEN g % 10 = 0 THEN 'CANCELLED' ELSE 'CONFIRMED' END,
       DATE '2026-01-01' + (g % 365),
       (100 + g % 5000)::numeric,
       TIMESTAMPTZ '2026-01-01 00:00:00+00' + g * INTERVAL '1 minute'
FROM generate_series(1, 300000) AS s(g);

CREATE TABLE inventory (
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    total_rooms integer NOT NULL CHECK (total_rooms >= 0),
    available_rooms integer NOT NULL,
    version bigint NOT NULL DEFAULT 0,
    PRIMARY KEY (property_id, room_type_id, stay_date),
    CHECK (available_rooms BETWEEN 0 AND total_rooms)
);

INSERT INTO inventory VALUES
    (1, 10, DATE '2026-12-25', 1, 1, 0),
    (1, 10, DATE '2026-12-26', 5, 5, 0);

ANALYZE booking;
ANALYZE inventory;
```

Mỗi session psql thực hành cần chạy `SET search_path TO perf_lab, public;`. Dữ liệu sinh có tính tuần hoàn, không mô phỏng đầy đủ skew và phân phối production.

## 3. Query Performance Optimization

### 3.1. Tìm truy vấn đáng tối ưu

`pg_stat_statements` tổng hợp số lần thực thi và thời gian của các nhóm câu SQL. Cần cấu hình module trong `shared_preload_libraries` (giữ lại các module hiện có), khởi động lại khi thay đổi preload và tạo extension trong database cần sử dụng. Với Aurora, kiểm tra parameter group và quyền phù hợp trước khi thay đổi.

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT queryid, calls,
       round(total_exec_time::numeric, 2) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       rows, shared_blks_read, temp_blks_written,
       left(query, 250) AS query
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database
              WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 20;
```

Ưu tiên theo tổng thời gian tiêu thụ, tần suất, độ quan trọng nghiệp vụ và SLA. Mean không phải p95/p99; lấy percentile từ APM hoặc telemetry có phân phối latency. Chụp số liệu đầu/cuối cùng một khoảng thời gian thay vì so sánh các bộ đếm tích lũy khác thời điểm reset. Không reset statistics production chỉ để thực hành.

### 3.2. Đọc execution plan

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS)
SELECT id, check_in, total_amount
FROM booking
WHERE property_id = 1
  AND check_in >= DATE '2026-06-01'
  AND check_in < DATE '2026-07-01'
ORDER BY check_in, id
LIMIT 50;
```

| Thành phần | Ý nghĩa / cách đọc |
| --- | --- |
| cost | Đơn vị chi phí ước tính, không phải ms |
| rows | So sánh số dòng ước tính với actual rows |
| actual time | Thời gian trung bình mỗi lần node chạy, ms |
| loops | Số lần node chạy; nhân với actual rows để ước lượng tổng số dòng |
| shared hit/read | Block có sẵn trong shared buffers / block cần đọc vào buffers; read không nhất thiết là I/O vật lý |
| temp read/written | I/O tạm, có thể do sort hoặc hash spill |
| Rows Removed by Filter | Dòng bị loại ở node tương ứng |
| Planning/Execution Time | Thời gian lập kế hoạch / thực thi |

Đọc cây từ node cung cấp dữ liệu lên node cha, chú ý node được lặp nhiều lần. Không cộng trực tiếp thời gian hoặc buffer của mọi node vì số liệu node cha bao gồm công việc của node con.

| Plan node | Khi phù hợp |
| --- | --- |
| Seq Scan | Đọc tỷ lệ lớn bảng hoặc bảng nhỏ |
| Index Scan | Lọc chọn lọc, hoặc lấy dữ liệu theo thứ tự index |
| Index Only Scan | Các cột cần thiết có trong index và visibility map hỗ trợ |
| Bitmap Heap Scan | Đọc nhiều dòng rải rác theo block |
| Nested Loop | Tập outer nhỏ, inner lookup hiệu quả |
| Hash Join | Equi-join, thường hữu ích với tập lớn |
| Merge Join | Hai đầu vào có thứ tự phù hợp |
| Sort / Incremental Sort | Cần sắp xếp toàn bộ hoặc từng nhóm đã có prefix order |

!!! danger "EXPLAIN ANALYZE thực thi câu lệnh"

    Không chạy tùy tiện với INSERT, UPDATE, DELETE hoặc SELECT có side effect. BEGIN/ROLLBACK không loại bỏ chi phí lock, WAL, sequence advancement hoặc side effect bên ngoài database. Trên production, ưu tiên EXPLAIN không ANALYZE trước, sau đó thử trên staging với dữ liệu đại diện.

### 3.3. Thiết kế index theo truy vấn

```sql
CREATE INDEX ix_booking_property_date_id
ON booking (property_id, check_in, id)
INCLUDE (total_amount);
```

Chạy lại EXPLAIN ở mục 3.2 và so sánh số block, execution time và số dòng. Index B-tree này hỗ trợ equality trên property_id, range trên check_in và thứ tự check_in, id. INCLUDE có thể giúp index-only scan nhưng làm index lớn hơn; không đảm bảo heap fetch bằng 0.

Về mặt mô hình, tìm kiếm B-tree có chi phí xấp xỉ O(log N + K) cho K mục phù hợp, chưa tính heap access, MVCC, cache, sort và đặc điểm phân phối. Seq Scan đọc O(N) dòng và đôi khi nhanh hơn nếu cần phần lớn bảng.

| Index | Use case |
| --- | --- |
| B-tree | Equality, range, ORDER BY |
| GIN | JSONB containment, full-text search |
| GiST | Range overlap, dữ liệu không gian |
| BRIN | Bảng lịch sử rất lớn, giá trị tương quan với thứ tự vật lý |
| Partial | Một tập con ổn định, ví dụ booking đang hoạt động |
| Expression | Điều kiện truy vấn trên biểu thức như lower(email) |

```sql
CREATE INDEX ix_booking_confirmed_property_date
ON booking (property_id, check_in)
WHERE status = 'CONFIRMED';
```

Index partial chỉ có ích nếu planner chứng minh predicate truy vấn kéo theo predicate index. Generic prepared plan với `status = $1` có thể không sử dụng được index này. Trong lab CONFIRMED chiếm 90% nên index partial minh họa cú pháp hơn là chứng minh lợi ích; hãy đo trên phân phối thực tế.

!!! warning "Chi phí index"

    Mỗi index tăng chi phí ghi, WAL, dung lượng và bảo trì. Không tạo index cho mọi cột. Kiểm tra index trùng lặp, constraint và lịch sử workload trước khi xóa index.

Production có thể dùng `CREATE INDEX CONCURRENTLY` để tránh chặn ghi thông thường trong suốt quá trình build, nhưng vẫn có lock, I/O, thời gian chờ transaction và khả năng để lại index INVALID khi thất bại. Lệnh không chạy trong transaction block.

### 3.4. Viết điều kiện lọc có thể sử dụng index

=== "Không tối ưu"

    ```sql
    SELECT id FROM booking
    WHERE property_id = 1
      AND to_char(check_in, 'YYYY-MM') = '2026-06';
    ```

=== "Khuyến nghị"

    ```sql
    SELECT id FROM booking
    WHERE property_id = 1
      AND check_in >= DATE '2026-06-01'
      AND check_in < DATE '2026-07-01';
    ```

Tránh hàm hoặc implicit cast trên cột được index nếu có thể viết điều kiện tương đương bằng range. Với timestamptz, tính biên ngày theo timezone nghiệp vụ; không giả định ngày luôn dài 24 giờ ở khu vực có DST.

### 3.5. Keyset pagination thay OFFSET lớn

=== "OFFSET"

    ```sql
    SELECT id, check_in FROM booking
    WHERE property_id = 1
    ORDER BY check_in, id
    LIMIT 50 OFFSET 1000;
    ```

=== "Keyset"

    ```sql
    SELECT id, check_in FROM booking
    WHERE property_id = 1
      AND (check_in, id) > (DATE '2026-06-15', 10000)
    ORDER BY check_in, id
    LIMIT 50;
    ```

Cursor phải lấy từ dòng cuối trang trước (giá trị trên chỉ minh họa). Cần thứ tự xác định, khóa tie-breaker duy nhất và index phù hợp. Keyset tránh duyệt bỏ qua nhiều dòng nhưng không bảo đảm snapshot nhất quán giữa các request khi dữ liệu thay đổi; không phù hợp nếu bắt buộc nhảy đến trang tùy ý.

### 3.6. Các lỗi thường gặp ở tầng ứng dụng

- N+1 query: lấy danh sách booking rồi gọi từng query lấy thông tin phòng. Dùng JOIN, projection hoặc batch fetching phù hợp; tránh fetch join collection kết hợp pagination không kiểm soát.
- SELECT *: truyền dữ liệu dư thừa và hạn chế cơ hội index-only scan.
- Transaction quá lớn: chia batch theo chunk có checkpoint nếu nghiệp vụ cho phép; không phá vỡ atomicity bắt buộc.
- Truy vấn lặp: dùng cache có TTL/invalidation nếu chấp nhận stale data; không dùng cache làm nguồn duy nhất quyết định tồn kho.
- SQL injection: bind parameter qua JDBC/JPA, không nối chuỗi từ input.

### 3.7. Statistics và bộ nhớ

```sql
SELECT relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

CREATE STATISTICS st_booking_property_status (dependencies, mcv)
ON property_id, status FROM booking;
ANALYZE booking;
```

Extended statistics có thể cải thiện cardinality estimate cho các điều kiện tương quan trên cùng bảng; không phải giải pháp tổng quát cho join estimation.

```sql
BEGIN;
SET LOCAL work_mem = '32MB';
EXPLAIN (ANALYZE, BUFFERS)
SELECT property_id, sum(total_amount)
FROM booking GROUP BY property_id;
ROLLBACK;
```

32 MB là giá trị thử nghiệm, không phải mặc định khuyến nghị. work_mem có thể được dùng cho nhiều sort/hash node, nhiều worker và nhiều session đồng thời; hash còn chịu hệ số hash_mem_multiplier. Không tăng toàn hệ thống chỉ vì một query spill. Theo dõi RAM, temp I/O và concurrency.

## 4. Concurrency Control

### 4.1. MVCC và transaction snapshot

MVCC cho phép nhiều phiên bản của một dòng tồn tại. Transaction đọc phiên bản phù hợp với snapshot; UPDATE tạo phiên bản mới, phiên bản cũ được dọn khi không còn cần cho snapshot liên quan. Đọc thông thường và ghi thường không chặn nhau ở cấp row, nhưng vẫn có xung đột table lock, DDL hoặc explicit row lock.

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant DB as PostgreSQL
    participant B as Transaction B
    A->>DB: UPDATE inventory
    B->>DB: SELECT thông thường
    DB-->>B: Phiên bản committed phù hợp snapshot
    A->>DB: COMMIT
    B->>DB: SELECT mới (Read Committed)
    DB-->>B: Phiên bản mới nếu đã commit trước statement
```

### 4.2. Isolation levels

| Level | Snapshot / đặc điểm | Use case |
| --- | --- | --- |
| READ UNCOMMITTED | PostgreSQL xử lý như READ COMMITTED | Không dùng để đọc dirty data |
| READ COMMITTED | Snapshot mới mỗi statement | CRUD thông thường, atomic update |
| REPEATABLE READ | Snapshot ổn định trong transaction; PostgreSQL ngăn phantom read nhưng vẫn có serialization anomaly | Báo cáo nhiều truy vấn cần nhất quán |
| SERIALIZABLE | Kiểm soát để kết quả tương đương một thứ tự tuần tự; có thể abort | Invariant nhiều dòng phức tạp |

Không chọn SERIALIZABLE cho toàn hệ thống một cách máy móc. REPEATABLE READ và SERIALIZABLE có thể trả SQLSTATE 40001; cần retry toàn bộ transaction. SERIALIZABLE chỉ bảo vệ đầy đủ invariant nếu các transaction liên quan tuân thủ chiến lược tương thích.

### 4.3. Lab: race condition khi bán phòng cuối cùng

Mở hai terminal psql, cùng đặt search_path như mục 2. Bắt đầu với available_rooms = 1 cho ngày 25/12.

=== "Session A"

    ```sql
    BEGIN;
    SELECT available_rooms FROM inventory
    WHERE property_id=1 AND room_type_id=10
      AND stay_date=DATE '2026-12-25';
    -- đọc 1
    UPDATE inventory SET available_rooms=0
    WHERE property_id=1 AND room_type_id=10
      AND stay_date=DATE '2026-12-25';
    -- chưa COMMIT
    ```

=== "Session B"

    ```sql
    BEGIN;
    SELECT available_rooms FROM inventory
    WHERE property_id=1 AND room_type_id=10
      AND stay_date=DATE '2026-12-25';
    -- vẫn đọc 1 nếu A chưa commit
    UPDATE inventory SET available_rooms=0
    WHERE property_id=1 AND room_type_id=10
      AND stay_date=DATE '2026-12-25';
    -- chờ A kết thúc
    ```

Sau khi B chờ, COMMIT A rồi COMMIT B. Cả hai UPDATE có thể thành công và ứng dụng có thể xác nhận hai booking nếu dùng kết quả đọc cũ. CHECK không ngăn được lỗi này vì giá trị cuối vẫn là 0.

### 4.4. Best practice: Atomic conditional UPDATE

Reset dữ liệu lab về 1 sau khi hai session đã kết thúc. Sau đó chạy câu sau ở cả hai session, mỗi session trong một transaction READ COMMITTED:

```sql
UPDATE inventory
SET available_rooms = available_rooms - 1,
    version = version + 1
WHERE property_id = 1
  AND room_type_id = 10
  AND stay_date = DATE '2026-12-25'
  AND available_rooms >= 1
RETURNING available_rooms, version;
```

Một session cập nhật thành công, session còn lại chờ nếu cần và đánh giá lại điều kiện sau khi transaction trước commit; kết quả là 0 dòng. Nếu transaction trước rollback, session sau có thể thành công. Ứng dụng phải kiểm tra affected row count hoặc RETURNING, không chỉ kiểm tra exception.

!!! success "Giải pháp ưu tiên cho tồn kho một dòng"

    Gộp kiểm tra và cập nhật thành một statement. Không cần SELECT FOR UPDATE riêng nếu toàn bộ invariant được thể hiện trong điều kiện UPDATE. Ghi booking và trừ tồn kho trong cùng transaction; nếu ghi booking lỗi, rollback cả hai. Với nhiều ngày lưu trú, phải kiểm tra đủ số dòng cập nhật và rollback nếu thiếu.

### 4.5. Pessimistic locking

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';
SELECT available_rooms FROM inventory
WHERE property_id = 1 AND room_type_id = 10
  AND stay_date = DATE '2026-12-26'
FOR UPDATE;
-- Kiểm tra nghiệp vụ và cập nhật ngay trong transaction này.
COMMIT;
```

Dùng khi cần đọc và thực hiện nhiều bước phụ thuộc vào dữ liệu đã khóa. SELECT FOR UPDATE không khóa dòng không tồn tại; dùng UNIQUE, EXCLUDE, khóa dòng cha hoặc SERIALIZABLE khi cần bảo vệ invariant tương ứng.

| Row lock | Ý nghĩa |
| --- | --- |
| FOR UPDATE | Khóa mạnh nhất trong các row lock modes |
| FOR NO KEY UPDATE | Khóa ghi yếu hơn, tương thích FOR KEY SHARE |
| FOR SHARE | Cho phép nhiều shared lock nhưng chặn cập nhật xung đột |
| FOR KEY SHARE | Bảo vệ key khỏi xóa hoặc cập nhật key xung đột |
| NOWAIT | Báo lỗi ngay nếu không lấy được row lock |
| SKIP LOCKED | Bỏ qua row đang bị khóa; phù hợp queue, không phải đọc tồn kho chính xác |

### 4.6. Optimistic locking

```sql
UPDATE inventory
SET available_rooms = 4,
    version = version + 1
WHERE property_id=1 AND room_type_id=10
  AND stay_date=DATE '2026-12-26'
  AND version=0;
```

Version phải lấy từ lần đọc trước; 0 dòng nghĩa là dữ liệu đã thay đổi hoặc không tồn tại. Trong JPA dùng `@Version` cho entity được quản lý. Bulk JPQL/native SQL không tự áp dụng mọi cơ chế version của entity; mọi đường ghi liên quan phải tuân thủ quy ước version. Không retry mù việc ghi đè tồn kho tuyệt đối từ PMS: cần xác định nguồn dữ liệu chuẩn, event sequence và xử lý event đến muộn.

| Chiến lược | Khi sử dụng | Trade-off |
| --- | --- | --- |
| Atomic UPDATE | Counter, tồn kho một dòng | Đơn giản, vẫn serialize ghi cùng dòng |
| Optimistic | Ít xung đột, chỉnh sửa entity | Retry hoặc báo conflict |
| Pessimistic | Nhiều bước, xung đột cao | Chờ lock, nguy cơ deadlock |
| Serializable | Invariant nhiều dòng khó khóa đúng | Serialization failure, cần retry |
| Constraint | Uniqueness, FK, miền giá trị | Không biểu diễn được mọi invariant |

### 4.7. Deadlock và thứ tự khóa

```mermaid
flowchart LR
    A[Transaction A] -->|giữ dòng 25| X[Inventory ngày 25]
    B[Transaction B] -->|giữ dòng 26| Y[Inventory ngày 26]
    A -. chờ .-> Y
    B -. chờ .-> X
```

Lab: A BEGIN rồi UPDATE dòng ngày 25; B BEGIN rồi UPDATE dòng ngày 26. A tiếp tục UPDATE ngày 26, sau đó B UPDATE ngày 25. Có thể dùng `SET version = version + 1` cho cả bốn lệnh với đầy đủ khóa chính. PostgreSQL phát hiện chu trình và hủy một transaction với 40P01. ROLLBACK session lỗi, COMMIT hoặc ROLLBACK session còn lại. Không giả định session nào bị chọn.

Khắc phục: mọi luồng lấy khóa theo cùng thứ tự (property_id, room_type_id, stay_date), giữ transaction ngắn và retry có giới hạn. Với multi-row UPDATE, không giả định thứ tự khóa tự động theo primary key; có thể khóa trước các dòng bằng SELECT ... ORDER BY ... FOR UPDATE với khóa sắp xếp ổn định, sau đó cập nhật trong cùng transaction.

## 5. Production pattern: Job queue với SKIP LOCKED

```sql
CREATE TABLE sync_job (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status text NOT NULL DEFAULT 'PENDING'
        CHECK (status IN ('PENDING','RUNNING','DONE','FAILED')),
    run_at timestamptz NOT NULL DEFAULT now(),
    claimed_at timestamptz,
    claim_version bigint NOT NULL DEFAULT 0,
    attempts integer NOT NULL DEFAULT 0
);
CREATE INDEX ix_sync_job_pending
ON sync_job (run_at, id) WHERE status = 'PENDING';

INSERT INTO sync_job DEFAULT VALUES;
INSERT INTO sync_job DEFAULT VALUES;

WITH picked AS (
    SELECT id FROM sync_job
    WHERE status='PENDING' AND run_at <= now()
    ORDER BY run_at, id
    LIMIT 10 FOR UPDATE SKIP LOCKED
)
UPDATE sync_job j
SET status='RUNNING', claimed_at=clock_timestamp(),
    attempts=j.attempts+1, claim_version=j.claim_version+1
FROM picked p WHERE j.id=p.id
RETURNING j.id, j.claim_version;
```

Commit ngay sau claim, gọi PMS ngoài transaction. Khi hoàn tất, cập nhật có điều kiện theo id, status RUNNING và claim_version nhận được. Nếu worker chết cần lease/heartbeat, requeue, giới hạn attempts và dead-letter handling. Token ngăn worker cũ ghi đè trạng thái job sau khi reclaim, nhưng không tự ngăn side effect bên ngoài. Cần idempotency key phía đích hoặc cơ chế deduplication; không cam kết exactly-once.

```sql
-- Ví dụ worker hoàn thành job 1 với claim_version 1
UPDATE sync_job SET status='DONE'
WHERE id=1 AND status='RUNNING' AND claim_version=1;
```

!!! warning "Phạm vi SKIP LOCKED"

    Kết quả có thể bỏ qua dòng hợp lệ đang bị khóa, không bảo đảm FIFO tuyệt đối và vẫn chịu table-level locks. Không dùng để kết luận rằng không còn phòng hoặc không còn dữ liệu cần đối soát.

## 6. Giám sát và xử lý sự cố

### 6.1. Session, wait event và transaction lâu

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       clock_timestamp()-xact_start AS xact_age,
       clock_timestamp()-query_start AS query_age,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE datname=current_database() AND pid<>pg_backend_pid()
  AND (state<>'idle' OR xact_start IS NOT NULL)
ORDER BY xact_start NULLS LAST;
```

`query_age` chỉ biểu thị tuổi query đang chạy khi state = active; với idle in transaction nó phản ánh thời điểm bắt đầu câu lệnh cuối, không phải CPU time. Một active session có wait_event vẫn có thể đang chờ. Cần quyền phù hợp (ví dụ pg_read_all_stats) để xem chi tiết session khác. Bảo vệ thông tin nhạy cảm trong query text.

### 6.2. Tìm blocker

```sql
SELECT w.pid AS waiting_pid, b.pid AS blocking_pid,
       w.wait_event_type, w.wait_event,
       clock_timestamp()-b.xact_start AS blocker_xact_age,
       left(w.query,150) AS waiting_query,
       left(b.query,150) AS blocker_query
FROM pg_stat_activity w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS p(pid)
LEFT JOIN pg_stat_activity b ON b.pid=p.pid
WHERE w.datname=current_database();
```

Blocker PID 0 có thể đại diện prepared transaction; kiểm tra `pg_prepared_xacts` nếu cần. Không poll pg_blocking_pids với tần suất cực cao vì có overhead lock manager.

```sql
SELECT locktype, mode, granted, count(*)
FROM pg_locks
GROUP BY locktype, mode, granted
ORDER BY granted, count(*) DESC;
```

Không suy luận toàn bộ row lock từ pg_locks: row-level locks thường lưu trên heap, session chờ có thể xuất hiện dưới dạng transactionid lock.

### 6.3. Timeout và can thiệp

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';
SET LOCAL statement_timeout = '15s';
-- thực thi nghiệp vụ ngắn
COMMIT;
```

Giá trị minh họa cho API, cần đo theo SLA. lock_timeout chỉ giới hạn mỗi lần chờ lock; statement_timeout giới hạn statement. `idle_in_transaction_session_timeout` bảo vệ khỏi session bỏ quên transaction, nhưng ngắt connection nên pool cần xử lý. Không dùng cùng timeout cho mọi báo cáo, migration và batch.

!!! danger "Không terminate tự động chỉ dựa trên tuổi query"

    Xác định blocker, nghiệp vụ và quyền trước khi gọi `pg_cancel_backend(pid)` hoặc `pg_terminate_backend(pid)`. Cancel chỉ yêu cầu dừng query hiện tại; terminate ngắt session và rollback transaction chưa commit. Thao tác có thể làm request/job lỗi; PID phải xác minh lại ngay trước khi thực hiện.

### 6.4. Runbook khi hệ thống chậm

```mermaid
flowchart TD
    A[Latency tăng] --> B{Pool pending hoặc lock wait?}
    B -->|Có| C[Kiểm tra blocker và transaction dài]
    B -->|Không| D[Top SQL và execution plan]
    D --> E{Estimate sai hoặc I/O lớn?}
    E -->|Có| F[Statistics, index, rewrite]
    E -->|Không| G[CPU, RAM, temp I/O, workload]
    C --> H[Giảm contention và thời gian giữ lock]
    F --> I[Đo lại cùng workload]
    G --> I
    H --> I
```

| Metric | Cách sử dụng |
| --- | --- |
| API p95/p99, error rate | SLO từ góc nhìn người dùng |
| DB load theo wait | Tách CPU, I/O, lock và wait khác |
| Pool active/pending/timeout | Phát hiện cạn connection |
| Deadlocks, rollback | Theo dõi tốc độ tăng theo thời gian |
| Long transactions, idle in transaction | Tìm nguyên nhân giữ lock/snapshot |
| Temp I/O, blocks read, WAL | Chi phí query và ghi |
| Autovacuum, dead tuples | Đánh giá bloat và khả năng dọn phiên bản cũ |

Với Aurora PostgreSQL, kết hợp CloudWatch Database Insights/metrics, pg_stat_activity và pg_stat_statements nếu được hỗ trợ và cấu hình. Đọc trên reader có thể bị lag; quyết định bán phòng và transaction cần read-after-write nhất quán phải dùng writer hoặc chiến lược consistency đã được kiểm chứng.

## 7. Spring Boot và AWS Batch

- Đặt transaction ở service boundary; không giữ transaction trong lúc gọi API PMS, Selenium hoặc sleep.
- Sử dụng atomic UPDATE với bind parameters, kiểm tra affected rows. Với JPA native update, cân nhắc flush/clear hoặc refresh persistence context để tránh entity stale.
- Nếu cần phát thông báo sau cập nhật, ghi outbox cùng transaction, rồi worker gửi sau commit; thiết kế consumer idempotent.
- Giới hạn concurrency của batch theo DB capacity. Tổng connection pool của mọi replica web và worker phải nằm trong ngân sách connection, có dự phòng quản trị và workload khác.
- HikariCP connectionTimeout là thời gian chờ lấy connection từ pool, không phải statement_timeout.
- `REQUIRES_NEW` có thể cần connection riêng trong khi outer transaction vẫn giữ connection; không dùng để chữa lock contention một cách tùy tiện.

### Retry theo SQLSTATE

| SQLSTATE | Ý nghĩa | Xử lý |
| --- | --- | --- |
| 40001 | serialization_failure | Retry toàn bộ transaction |
| 40P01 | deadlock_detected | Retry toàn bộ transaction |
| 55P03 | lock_not_available | Retry có giới hạn nếu phù hợp SLA |
| 57014 | query_canceled | Xác định timeout/cancel trước khi retry |
| 23505 | unique_violation | Xử lý duplicate/idempotency theo nghiệp vụ |
| 23514 | check_violation | Sửa dữ liệu hoặc logic, không retry mù |

Retry phải nằm ngoài transaction đã thất bại, dùng transaction mới, exponential backoff + jitter, giới hạn số lần và deadline. Không retry mọi exception hoặc external side effect không idempotent. Nếu mất kết nối ngay lúc commit, kết quả commit có thể không rõ: kiểm tra bằng business key trước khi gửi lại.

## 8. Benchmark và bài tập

Đo cùng dataset, tham số, concurrency, cache state và khoảng thời gian. Dùng `pgbench` custom script trên staging; không chạy benchmark ghi vào production. Ghi nhận throughput, p95/p99 (từ log từng transaction hoặc công cụ đo phù hợp), errors, lock waits, CPU, I/O và WAL. Không lấy một lần chạy đơn lẻ làm kết luận.

??? example "Bài tập 1 — Query plan"

    Chạy EXPLAIN ở mục 3.2 trước/sau index. So sánh estimated/actual rows, blocks, sort và execution time. Thử bỏ LIMIT và mở rộng date range. Nếu planner chọn Seq Scan, giải thích dựa trên selectivity và chi phí thay vì ép index.

??? example "Bài tập 2 — Tồn kho"

    Reset tồn kho lab về 1, chạy atomic UPDATE ở hai session, giữ A chưa commit rồi chạy B. Commit A. Kỳ vọng B cập nhật 0 dòng ở READ COMMITTED. Thử lại với A rollback để thấy B có thể thành công.

??? example "Bài tập 3 — Job queue"

    Thêm nhiều sync_job, chạy claim ở hai session. Giữ transaction đầu chưa commit để quan sát session sau bỏ qua các dòng đã khóa. Sau đó commit hoặc rollback cả hai; kiểm tra job không được claim trùng trong các transaction thành công.

## 9. Production Readiness Checklist

- [ ] Xác định SLO latency và baseline trước thay đổi.
- [ ] Top SQL được đánh giá theo tổng chi phí và nghiệp vụ.
- [ ] Execution plan được kiểm tra với tham số đại diện.
- [ ] Index có mục đích, không trùng lặp, đã đánh giá write amplification.
- [ ] Không tăng work_mem hoặc pool size khi chưa đo tải đồng thời.
- [ ] Invariant được bảo vệ bằng constraint và transaction phù hợp.
- [ ] Atomic UPDATE kiểm tra affected rows.
- [ ] Thứ tự khóa nhất quán giữa API và batch.
- [ ] Không gọi dịch vụ bên ngoài trong transaction dài.
- [ ] Retry có giới hạn, idempotency và xử lý commit không rõ kết quả.
- [ ] Có monitoring lock wait, pool, deadlock và Autovacuum.
- [ ] Migration index có kế hoạch rollback và kiểm tra INVALID index.
- [ ] Benchmark staging trước và theo dõi regression sau triển khai.

!!! tip "Dọn dẹp lab"

    Chỉ trong database thử nghiệm, sau khi đóng các transaction lab, có thể chạy `DROP SCHEMA perf_lab CASCADE;` để xóa toàn bộ dữ liệu thực hành. Không chạy trên schema chứa dữ liệu thật.

## 10. Cấu hình Material for MkDocs

Gộp các extension dưới đây vào cấu hình hiện có, tránh khai báo trùng khóa YAML hoặc ghi đè các tùy chọn khác.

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

Admonition và tab cần dòng trống sau khai báo, nội dung thụt 4 dấu cách (không dùng tab). Với code fence trong admonition/tab, thụt cả fence và nội dung.

## 11. Tài liệu tham khảo

- [PostgreSQL 18 — Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
- [PostgreSQL 18 — Indexes](https://www.postgresql.org/docs/18/indexes.html)
- [PostgreSQL 18 — Planner Statistics](https://www.postgresql.org/docs/18/planner-stats.html)
- [PostgreSQL 18 — pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [PostgreSQL 18 — Monitoring Statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 — Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — SELECT](https://www.postgresql.org/docs/18/sql-select.html)
- [PostgreSQL 18 — Client Connection Defaults](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [PostgreSQL 18 — Resource Consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [PostgreSQL 18 — Error Codes](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

!!! success "Takeaway"

    Query nhanh không đồng nghĩa với transaction an toàn. Hãy giảm dữ liệu cần xử lý bằng plan và index phù hợp, bảo vệ invariant bằng atomic statement hoặc locking đúng phạm vi, giữ transaction ngắn và xác minh bằng workload thực tế.

