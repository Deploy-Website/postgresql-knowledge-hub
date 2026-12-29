---
title: Triggers trong PostgreSQL
description: Thiết kế, kiểm thử, tối ưu và vận hành DML Trigger trên production.
---

# Triggers

!!! abstract "Mục tiêu"

    Hiểu vòng đời Trigger, sử dụng `OLD` / `NEW`, xây dựng audit log và transactional outbox, tối ưu bulk update bằng transition tables, kiểm thử và vận hành an toàn trên PostgreSQL 16–18.

## 1. Bản chất vấn đề

Trigger là cơ chế để PostgreSQL tự gọi một trigger function khi một sự kiện được khai báo xảy ra trên bảng hoặc view. Khác với service Spring Boot, trigger vẫn hoạt động khi dữ liệu được ghi qua batch, psql hoặc công cụ migration, miễn là sự kiện và trạng thái trigger phù hợp.

Ví dụ: hệ thống Hotel Channel Manager nhận tồn phòng từ PMS, OTA và thao tác thủ công. Mọi thay đổi số phòng cần được lưu lịch sử, không phụ thuộc đường ghi dữ liệu.

```mermaid
flowchart LR
    A[Spring Boot] --> D[UPDATE inventory]
    B[AWS Batch] --> D
    C[psql] --> D
    D --> E[Trigger function]
    E --> F[Audit table]
```

!!! tip "Khi nào nên dùng?"

    Dùng trigger cho hành vi cần nhất quán ở tầng database. Ưu tiên constraint cho ràng buộc đơn giản, SQL nguyên tử cho cập nhật đồng thời, application service cho điều phối nghiệp vụ và tích hợp HTTP.

## 2. Phân loại và cơ chế hoạt động

| Timing | ROW | STATEMENT | Ứng dụng |
| --- | --- | --- | --- |
| BEFORE | Có | Có | Chuẩn hóa, kiểm tra, bỏ qua dòng |
| AFTER | Có | Có | Audit, outbox, tổng hợp |
| INSTEAD OF | Chỉ trên view | Không | Ghi dữ liệu qua view |

Bảng trên áp dụng cho INSERT, UPDATE, DELETE trên bảng thông thường hoặc view theo giới hạn tương ứng: BEFORE/AFTER trên view chỉ hỗ trợ statement-level; INSTEAD OF chỉ hỗ trợ row-level trên view. TRUNCATE chỉ có statement-level trigger trên bảng.

| Sự kiện | OLD (ROW) | NEW (ROW) |
| --- | --- | --- |
| INSERT | Không | Có |
| UPDATE | Có | Có |
| DELETE | Có | Không |
| TRUNCATE | Không áp dụng | Không áp dụng |

```mermaid
flowchart TD
    A[SQL statement] --> B[BEFORE STATEMENT]
    B --> C[BEFORE ROW]
    C --> D[Thay đổi dòng và kiểm tra ràng buộc]
    D --> E{Còn dòng?}
    E -->|Có| C
    E -->|Không| F[AFTER ROW events]
    F --> G[AFTER STATEMENT]
    G --> H[COMMIT hoặc ROLLBACK]
```

Sơ đồ giản lược cho DML thông thường; constraint trigger có thể được hoãn, foreign key cascade và UPSERT có thể tạo thêm sự kiện. Statement trigger vẫn chạy khi không có dòng bị tác động.

!!! warning "AFTER không phải AFTER COMMIT"

    Trigger chạy trong transaction của câu lệnh gây ra nó. Nếu trigger phát sinh lỗi không được xử lý, câu lệnh thất bại; rollback cũng hủy dữ liệu audit/outbox được ghi trong transaction đó. Không dùng AFTER trigger để giả định dữ liệu đã commit.

### 2.1. Cú pháp

```sql
CREATE TRIGGER trigger_name
AFTER UPDATE ON schema_name.table_name
FOR EACH ROW
WHEN (OLD.column_name IS DISTINCT FROM NEW.column_name)
EXECUTE FUNCTION schema_name.trigger_function();
```

Trigger function khai báo không có tham số SQL và trả về `trigger`. Tham số khai báo ở CREATE TRIGGER được truy cập bằng `TG_ARGV`.

| Biến | Ý nghĩa |
| --- | --- |
| TG_OP | INSERT, UPDATE, DELETE hoặc TRUNCATE |
| TG_NAME | Tên trigger |
| TG_WHEN | BEFORE, AFTER, INSTEAD OF |
| TG_LEVEL | ROW hoặc STATEMENT |
| TG_TABLE_SCHEMA / TG_TABLE_NAME | Schema và bảng |
| TG_RELID | OID của relation |
| TG_NARGS / TG_ARGV | Số và danh sách đối số (chỉ số từ 0) |

### 2.2. Giá trị trả về

| Loại | Giá trị trả về |
| --- | --- |
| BEFORE ROW INSERT/UPDATE | NEW (có thể sửa) hoặc NULL để bỏ qua dòng |
| BEFORE ROW DELETE | OLD hoặc NULL để bỏ qua dòng |
| AFTER ROW / STATEMENT | Bị bỏ qua, thường RETURN NULL |
| INSTEAD OF ROW | NEW/OLD nếu đã xử lý, NULL nếu bỏ qua |

??? info "Thứ tự trigger"

    Các trigger cùng loại cho cùng sự kiện được chạy theo thứ tự tên. Có thể dùng tiền tố `trg_10_`, `trg_20_` khi thực sự có dependency, nhưng tốt hơn là giảm phụ thuộc giữa trigger.

## 3. Lab: khởi tạo dữ liệu

!!! danger "Chỉ chạy trên database thử nghiệm"

    Các ví dụ tạo schema riêng `trigger_lab`. Không chạy cleanup hoặc benchmark trên bảng nghiệp vụ production. Dùng database mới nếu schema đã tồn tại.

```sql
CREATE SCHEMA trigger_lab;
CREATE TABLE trigger_lab.room_inventory (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    available integer NOT NULL CHECK (available >= 0),
    updated_at timestamptz NOT NULL DEFAULT statement_timestamp(),
    UNIQUE (property_id, room_type_id, stay_date)
);

INSERT INTO trigger_lab.room_inventory
    (property_id, room_type_id, stay_date, available)
VALUES (101, 1, DATE '2027-01-01', 10),
       (101, 1, DATE '2027-01-02', 8);
```

## 4. BEFORE ROW: tự động cập nhật updated_at

=== "Trigger function"

    ```sql
    CREATE FUNCTION trigger_lab.touch_inventory()
    RETURNS trigger LANGUAGE plpgsql AS $$
    BEGIN
        NEW.updated_at := statement_timestamp();
        RETURN NEW;
    END;
    $$;
    ```

=== "Trigger"

    ```sql
    CREATE TRIGGER trg_10_touch_inventory
    BEFORE UPDATE ON trigger_lab.room_inventory
    FOR EACH ROW
    WHEN (OLD.available IS DISTINCT FROM NEW.available)
    EXECUTE FUNCTION trigger_lab.touch_inventory();
    ```

=== "Kiểm thử"

    ```sql
    UPDATE trigger_lab.room_inventory
    SET available = 9 WHERE id = 1
    RETURNING id, available, updated_at;
    ```

Ví dụ chủ ý chỉ cập nhật timestamp khi tồn phòng đổi. Nếu muốn theo dõi mọi thay đổi nghiệp vụ, mở rộng điều kiện WHEN tương ứng. `statement_timestamp()` cố định trong một statement; `now()` cố định từ đầu transaction; `clock_timestamp()` phản ánh thời điểm gọi thực tế.

!!! tip "Tránh ghi lại chính bảng trong BEFORE trigger"

    Gán trực tiếp `NEW.updated_at` thay vì chạy UPDATE lần nữa. Cách này không tạo thêm phiên bản dòng chỉ để cập nhật timestamp và tránh đệ quy do trigger tự kích hoạt.

## 5. AFTER ROW: Audit Log

```sql
CREATE TABLE trigger_lab.inventory_audit (
    audit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    inventory_id bigint NOT NULL,
    operation text NOT NULL CHECK (operation IN ('INSERT','UPDATE','DELETE')),
    old_available integer,
    new_available integer,
    actor text NOT NULL,
    changed_at timestamptz NOT NULL DEFAULT statement_timestamp()
);
CREATE INDEX ON trigger_lab.inventory_audit (inventory_id, changed_at DESC);

CREATE FUNCTION trigger_lab.audit_inventory()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO trigger_lab.inventory_audit
        (inventory_id, operation, old_available, new_available, actor)
    VALUES (
        CASE WHEN TG_OP = 'DELETE' THEN OLD.id ELSE NEW.id END,
        TG_OP,
        CASE WHEN TG_OP <> 'INSERT' THEN OLD.available END,
        CASE WHEN TG_OP <> 'DELETE' THEN NEW.available END,
        session_user::text
    );
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_audit_insert_delete
AFTER INSERT OR DELETE ON trigger_lab.room_inventory
FOR EACH ROW EXECUTE FUNCTION trigger_lab.audit_inventory();

CREATE TRIGGER trg_audit_update
AFTER UPDATE ON trigger_lab.room_inventory
FOR EACH ROW
WHEN (OLD.available IS DISTINCT FROM NEW.available)
EXECUTE FUNCTION trigger_lab.audit_inventory();
```

Không đặt foreign key từ audit sang bản ghi gốc nếu muốn giữ lịch sử sau DELETE. Ví dụ audit chỉ theo dõi tồn phòng, không phải toàn bộ cột. `session_user` là tài khoản kết nối database, không phải người dùng cuối trên web.

### 5.1. Kiểm thử tính nguyên tử và no-op

```sql
BEGIN;
UPDATE trigger_lab.room_inventory SET available = 7 WHERE id = 1;
SELECT * FROM trigger_lab.inventory_audit ORDER BY audit_id;
ROLLBACK;
SELECT * FROM trigger_lab.inventory_audit ORDER BY audit_id;

UPDATE trigger_lab.room_inventory SET available = available WHERE id = 1;
-- Không có audit mới vì giá trị không thay đổi.
```

Kết quả dự kiến: audit xuất hiện trong transaction đầu tiên rồi biến mất khi rollback. Identity sequence có thể có khoảng trống; không coi đó là mất dữ liệu.

!!! warning "UPDATE OF không đồng nghĩa với thay đổi giá trị"

    `AFTER UPDATE OF available` kiểm tra cột có nằm trong danh sách SET hay không. `WHEN (OLD.available IS DISTINCT FROM NEW.available)` kiểm tra sự thay đổi thực tế và xử lý NULL an toàn. BEFORE trigger khác có thể sửa giá trị ngay cả khi cột không nằm trong SET.

## 6. Tối ưu bulk update bằng Transition Tables

Đồng bộ PMS có thể cập nhật hàng nghìn dòng trong một statement. Row trigger gọi function theo từng dòng; statement trigger có thể dùng tập dữ liệu cũ và mới để ghi audit bằng một INSERT SELECT.

```mermaid
flowchart LR
    A[UPDATE N rows] --> B[ROW: N function calls]
    A --> C[STATEMENT: transition tables]
    C --> D[One INSERT SELECT]
```

Thay thế riêng trigger audit UPDATE ở lab trước, giữ nguyên INSERT/DELETE và timestamp trigger.

```sql
BEGIN;
DROP TRIGGER trg_audit_update ON trigger_lab.room_inventory;

CREATE FUNCTION trigger_lab.audit_inventory_bulk()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO trigger_lab.inventory_audit
        (inventory_id, operation, old_available, new_available, actor)
    SELECT n.id, 'UPDATE', o.available, n.available, session_user::text
    FROM old_rows AS o
    JOIN new_rows AS n USING (id)
    WHERE o.available IS DISTINCT FROM n.available;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_audit_update_bulk
AFTER UPDATE ON trigger_lab.room_inventory
REFERENCING OLD TABLE AS old_rows NEW TABLE AS new_rows
FOR EACH STATEMENT
EXECUTE FUNCTION trigger_lab.audit_inventory_bulk();
COMMIT;
```

!!! warning "Điều kiện áp dụng"

    JOIN dựa trên ID bất biến; thiết kế này không đúng nếu khóa có thể thay đổi. Cần giới hạn quyền UPDATE ID hoặc có cơ chế đảm bảo ID bất biến. Transition tables chỉ được dùng với AFTER trigger trên bảng phù hợp, không phải constraint trigger; UPDATE không được khai báo danh sách cột, và trigger yêu cầu transition relations không được gộp nhiều loại sự kiện. Kiểm tra hạn chế riêng của bảng partitioned và phiên bản PostgreSQL.

| Tiêu chí | Row-level | Statement-level + transition tables |
| --- | --- | --- |
| Lời gọi function cho N dòng | N | Thường 1 cho sự kiện statement thông thường |
| Audit records | O(N) | O(N) |
| Bộ nhớ / temporary I/O | Phụ thuộc function | Có thể tăng do lưu tập dòng |
| Phù hợp | Ghi lẻ, logic riêng từng dòng | Batch, set-based SQL |

Không khẳng định statement trigger luôn nhanh hơn: vẫn có chi phí ghi WAL, index, join và lưu transition relations. Đo thực tế trước khi đổi.

## 7. Transactional Outbox: đồng bộ OTA/PMS

Không gọi HTTP từ trigger. Ghi sự kiện cùng transaction với dữ liệu tồn phòng, sau đó worker đọc các sự kiện đã commit.

```sql
CREATE TABLE trigger_lab.inventory_outbox (
    event_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    inventory_id bigint NOT NULL,
    payload jsonb NOT NULL,
    created_at timestamptz NOT NULL DEFAULT statement_timestamp(),
    published_at timestamptz,
    lease_until timestamptz,
    claim_token uuid
);
CREATE INDEX ON trigger_lab.inventory_outbox (event_id)
WHERE published_at IS NULL;

CREATE FUNCTION trigger_lab.enqueue_inventory()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO trigger_lab.inventory_outbox (inventory_id, payload)
    VALUES (NEW.id, jsonb_build_object(
        'property_id', NEW.property_id,
        'room_type_id', NEW.room_type_id,
        'stay_date', NEW.stay_date,
        'available', NEW.available
    ));
    RETURN NULL;
END;
$$;
CREATE TRIGGER trg_outbox_update
AFTER UPDATE ON trigger_lab.room_inventory
FOR EACH ROW WHEN (OLD.available IS DISTINCT FROM NEW.available)
EXECUTE FUNCTION trigger_lab.enqueue_inventory();
```

Worker claim một batch trong transaction ngắn:

```sql
WITH picked AS (
    SELECT event_id FROM trigger_lab.inventory_outbox
    WHERE published_at IS NULL
      AND (lease_until IS NULL OR lease_until < clock_timestamp())
    ORDER BY event_id LIMIT 100
    FOR UPDATE SKIP LOCKED
)
UPDATE trigger_lab.inventory_outbox AS o
SET lease_until = clock_timestamp() + interval '2 minutes',
    claim_token = gen_random_uuid()
FROM picked
WHERE o.event_id = picked.event_id
RETURNING o.event_id, o.payload, o.claim_token;
```

Sau khi commit claim, gửi HTTP bên ngoài transaction. Khi gửi thành công, đánh dấu published bằng câu lệnh tham số hóa (ví dụ prepared statement):

```sql
PREPARE mark_published(bigint, uuid) AS
UPDATE trigger_lab.inventory_outbox
SET published_at = clock_timestamp(), lease_until = NULL, claim_token = NULL
WHERE event_id = $1 AND claim_token = $2 AND published_at IS NULL;
```

```mermaid
sequenceDiagram
    participant A as Application
    participant D as PostgreSQL
    participant W as Worker
    participant O as OTA API
    A->>D: UPDATE inventory
    D->>D: INSERT outbox
    A->>D: COMMIT
    W->>D: Claim batch and commit
    W->>O: Publish with idempotency key
    O-->>W: Success
    W->>D: Mark published
```

!!! danger "At-least-once delivery"

    Worker có thể gửi thành công rồi chết trước khi đánh dấu published. Dùng idempotency key ổn định, retry/backoff, dead-letter và lease phù hợp. Token bảo vệ việc đánh dấu của worker cũ nhưng không ngăn gửi trùng. event_id không đảm bảo thứ tự commit; nếu cập nhật tồn phòng cần đúng thứ tự, dùng version theo aggregate và kiểm tra version phía nhận hoặc đọc trạng thái mới nhất. Ví dụ chỉ phát sự kiện UPDATE, không bao phủ INSERT/DELETE.

## 8. Concurrent update: không dùng trigger thay constraint

Để giảm tồn phòng, dùng một câu lệnh nguyên tử (ví dụ giảm 2 phòng):

```sql
UPDATE trigger_lab.room_inventory
SET available = available - 2
WHERE id = 1 AND available >= 2
RETURNING available;
```

Ở READ COMMITTED, concurrent UPDATE cùng dòng được PostgreSQL điều phối bằng row lock và điều kiện được đánh giá lại trên phiên bản dòng thích hợp. Không có dòng trả về nghĩa là không đủ tồn hoặc không tìm thấy ID. Ở isolation cao hơn có thể phải retry transaction khi gặp serialization failure.

Tránh trigger đọc tồn rồi ghi lại bằng giá trị tính từ SELECT không khóa. CHECK là lớp bảo vệ cuối cho giá trị không âm; constraint UNIQUE đảm bảo khóa nghiệp vụ không trùng.

## 9. INSTEAD OF và Constraint Trigger

INSTEAD OF phù hợp khi view không tự cập nhật được, ví dụ view kết hợp nhiều bảng cần định nghĩa cách phân phối thao tác ghi. Không cần trigger cho view đơn giản đã tự updatable.

Constraint trigger là AFTER ROW trên bảng thường, có thể hoãn đến cuối transaction. Dùng khi cần kiểm tra điều kiện nhiều dòng mà constraint native không biểu diễn được. Việc hoãn không tự giải quyết race condition giữa các transaction; cần chiến lược lock hoặc SERIALIZABLE với retry. Ưu tiên UNIQUE, FOREIGN KEY, EXCLUDE nếu biểu diễn được quy tắc.

## 10. UPSERT, partitioning và replication

| Trường hợp | Điều cần kiểm tra |
| --- | --- |
| INSERT ON CONFLICT DO UPDATE | BEFORE INSERT và BEFORE UPDATE có thể cùng chạy; tránh side effect không idempotent |
| MERGE | Statement triggers theo các action được khai báo; row triggers theo action thực sự xảy ra |
| TRUNCATE | Không chạy DELETE ROW trigger; audit riêng nếu cần |
| Partitioned table | Row trigger trên parent được clone xuống partitions; statement trigger theo bảng đích được nêu |
| UPDATE chuyển partition | Có thể phát sinh DELETE/INSERT row events; không giả định giống UPDATE tại chỗ |
| Logical replication | Apply worker thường chạy ở replica mode; trigger mặc định không chạy ở subscriber |
| COPY FROM | INSERT triggers và CHECK constraints vẫn có thể chạy |

Không dùng `session_replication_role = replica` để tăng tốc tùy tiện: có thể vô hiệu cả foreign key checks. Kiểm tra hành vi publisher/subscriber để tránh bỏ sót hoặc nhân đôi audit/outbox.

## 11. Bảo mật và quyền hạn

Trigger function mặc định SECURITY INVOKER. Lab giả định tài khoản thực thi có quyền ghi audit/outbox. Production nên tách owner/migration role và application role.

Nếu cần application không có quyền ghi trực tiếp audit, cân nhắc SECURITY DEFINER với owner chuyên dụng, quyền tối thiểu và schema tin cậy. Ví dụ thay đổi function audit đã tạo (chỉ sau khi xác nhận owner phù hợp):

```sql
ALTER FUNCTION trigger_lab.audit_inventory() SECURITY DEFINER;
ALTER FUNCTION trigger_lab.audit_inventory()
SET search_path = pg_catalog, pg_temp;
REVOKE ALL ON FUNCTION trigger_lab.audit_inventory() FROM PUBLIC;
```

Function đã dùng tên bảng đầy đủ schema. Không cho role không tin cậy CREATE trong schema được dùng bởi definer function. Cấp quyền EXECUTE/TRIGGER phù hợp cho migration role khi tạo trigger. Với bulk audit và outbox, áp dụng tương tự nếu cần. `session_user` vẫn phản ánh tài khoản đăng nhập; `current_user` trong SECURITY DEFINER là owner function.

Có thể truyền actor ứng dụng qua `set_config('app.actor', ..., true)` trong transaction và đọc `current_setting('app.actor', true)`, nhưng đây là metadata do client khai báo, không phải bằng chứng chống giả mạo. Không ghi password, token hay toàn bộ PII vào audit.

## 12. Quản lý và giám sát

```sql
SELECT n.nspname AS schema_name, c.relname AS table_name,
       t.tgname, t.tgenabled, t.tgisinternal,
       pg_get_triggerdef(t.oid) AS definition
FROM pg_trigger t
JOIN pg_class c ON c.oid = t.tgrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'trigger_lab'
ORDER BY c.relname, t.tgname;
```

`tgenabled`: O = origin/local, D = disabled, R = replica, A = always. Internal triggers thường phục vụ constraint; không vô hiệu tùy tiện.

```sql
SHOW track_functions;
SELECT schemaname, funcname, calls, total_time, self_time
FROM pg_stat_user_functions
WHERE schemaname = 'trigger_lab'
ORDER BY total_time DESC;
```

Cần `track_functions = pl` hoặc `all` và quyền/cấu hình phù hợp để thu thập PL/pgSQL function stats. Số liệu tích lũy, nên đo delta trong khoảng thời gian; không reset thống kê chung trên production chỉ để benchmark.

### 12.1. EXPLAIN ANALYZE

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS, WAL)
UPDATE trigger_lab.room_inventory SET available = available + 1;
ROLLBACK;
```

Quan sát execution time, trigger time/calls, buffers, WAL. Deferred constraint triggers chạy cuối transaction có thể không xuất hiện trong thời gian EXPLAIN. ROLLBACK không xóa chi phí đã phát sinh hoặc hoàn lại sequence; chỉ chạy trên môi trường thử nghiệm.

## 13. Benchmark có thể tái lập

Dùng bảng riêng để cô lập row audit và bulk audit khỏi timestamp/outbox.

```sql
CREATE TABLE trigger_lab.bench_inventory (
    id bigint PRIMARY KEY, available integer NOT NULL
);
INSERT INTO trigger_lab.bench_inventory
SELECT i, 10 FROM generate_series(1, 100000) AS i;
ANALYZE trigger_lab.bench_inventory;
```

=== "Baseline"

    ```sql
    BEGIN;
    EXPLAIN (ANALYZE, BUFFERS, WAL)
    UPDATE trigger_lab.bench_inventory SET available = available + 1;
    ROLLBACK;
    ```

=== "Row audit"

    ```sql
    CREATE TRIGGER bench_audit
    AFTER UPDATE ON trigger_lab.bench_inventory
    FOR EACH ROW WHEN (OLD.available IS DISTINCT FROM NEW.available)
    EXECUTE FUNCTION trigger_lab.audit_inventory();
    -- Lặp lại câu EXPLAIN ở tab Baseline.
    DROP TRIGGER bench_audit ON trigger_lab.bench_inventory;
    ```

=== "Bulk audit"

    ```sql
    CREATE TRIGGER bench_audit
    AFTER UPDATE ON trigger_lab.bench_inventory
    REFERENCING OLD TABLE AS old_rows NEW TABLE AS new_rows
    FOR EACH STATEMENT
    EXECUTE FUNCTION trigger_lab.audit_inventory_bulk();
    -- Lặp lại câu EXPLAIN ở tab Baseline.
    DROP TRIGGER bench_audit ON trigger_lab.bench_inventory;
    ```

Chạy EXPLAIN trước DROP; có thể tách từng câu lệnh để thực hiện đúng thứ tự. Tốt nhất dựng lại dữ liệu và audit table trên database benchmark độc lập cho từng lượt, vì rollback vẫn để lại dead tuples, WAL và thay đổi trạng thái cache. Đo nhiều lượt, lấy median và p95 từ số mẫu đủ lớn, giữ cấu hình và tải đồng thời tương đương. Không đưa kết quả giả định thành số đo.

| Phương án | Median ms | p95 ms | WAL bytes | Trigger calls |
| --- | --- | --- | --- | --- |
| Baseline | Đo thực tế | Đo thực tế | Đo thực tế | 0 |
| Row audit | Đo thực tế | Đo thực tế | Đo thực tế | 100000 dự kiến |
| Bulk audit | Đo thực tế | Đo thực tế | Đo thực tế | 1 dự kiến |

## 14. Production runbook và migration

```mermaid
flowchart TD
    A[Latency hoặc lỗi tăng] --> B[Kiểm tra pg_stat_activity và blockers]
    B --> C[Kiểm tra trigger definition và function stats]
    C --> D[Đối chiếu migration gần nhất]
    D --> E[Thử nghiệm bản sửa trên staging]
    E --> F[Deploy với lock timeout]
    F --> G[Kiểm tra audit, outbox, latency]
```

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
SET LOCAL statement_timeout = '30s';
-- Đặt CREATE OR REPLACE FUNCTION / TRIGGER đã kiểm thử tại đây.
COMMIT;
```

Timeout chỉ là ví dụ, điều chỉnh theo SLA. `CREATE TRIGGER` cần SHARE ROW EXCLUSIVE lock, có thể xung đột với ghi đang diễn ra. ALTER TABLE quản lý trigger cũng cần lock; xác nhận loại lock với phiên bản và thao tác cụ thể. Flyway nên quản lý function và trigger như migration có version; tránh tự thay đổi trên từng môi trường.

```sql
-- Chỉ khi có phê duyệt và kế hoạch đối soát dữ liệu:
ALTER TABLE trigger_lab.room_inventory DISABLE TRIGGER trg_outbox_update;
ALTER TABLE trigger_lab.room_inventory ENABLE TRIGGER trg_outbox_update;
```

!!! danger "Disable không phải rollback nghiệp vụ"

    Khi trigger bị tắt, dữ liệu audit/outbox bị thiếu sẽ không tự xuất hiện khi bật lại. Cần kế hoạch backfill, reconciliation và xử lý dữ liệu đang đồng bộ. Không dùng DISABLE TRIGGER ALL trên production tùy tiện.

### 14.1. Aurora PostgreSQL và Spring Boot

- Trigger thông thường không yêu cầu extension riêng; xác nhận quyền owner và engine version.
- Mọi DML ghi qua writer, kể cả side effects của trigger; reader không dùng để thực thi DML.
- Trigger làm tăng thời gian giữ row lock, WAL/I/O và độ trễ transaction; theo dõi database load, lock waits, commit latency và outbox backlog.
- Spring `@Transactional` bao gồm cả side effect trong database; rollback theo quy tắc transaction của Spring. Retry deadlock/serialization phải chạy lại toàn transaction với idempotency.
- Nếu trigger thay đổi cột đã được ORM cache, refresh hoặc dùng RETURNING/cơ chế generated properties phù hợp để tránh stale entity.
- Tách audit retention, partitioning nếu có nhu cầu và theo dõi autovacuum; không tạo quá nhiều index trên bảng ghi liên tục.

## 15. Các lỗi thường gặp

| Triệu chứng | Nguyên nhân / giải pháp |
| --- | --- |
| UPDATE không thay đổi dòng | BEFORE ROW trả NULL; kiểm tra return |
| Audit ghi dù giá trị giống nhau | Dùng WHEN IS DISTINCT FROM |
| Stack depth limit exceeded | Trigger cập nhật lại bảng gây đệ quy; sửa NEW hoặc thiết kế lại luồng |
| Permission denied | Kiểm tra quyền của invoker/definer và schema |
| Deadlock 40P01 | Thứ tự lock không đồng nhất; giữ transaction ngắn, retry |
| Audit biến mất | Transaction rollback; đây là hành vi dự kiến |
| Batch chậm | N lần gọi trigger, query thiếu index hoặc ghi quá nhiều audit |
| Outbox gửi trùng | At-least-once; consumer idempotent |

Không dùng `pg_trigger_depth()` như biện pháp chung để chặn mọi recursion: có thể vô tình bỏ qua cascade hoặc trigger hợp lệ. Thiết kế đồ thị phụ thuộc không vòng lặp và điều kiện kích hoạt rõ ràng.

## 16. Production checklist

- [ ] Constraint native được ưu tiên trước trigger.
- [ ] Có test INSERT/UPDATE/DELETE, zero-row, no-op, NULL và rollback.
- [ ] Có test UPSERT, bulk update, concurrency và partition nếu dùng.
- [ ] Không thực hiện network I/O trong trigger.
- [ ] Trigger/function được version hóa, dùng tên schema đầy đủ.
- [ ] Kiểm tra quyền, search_path và dữ liệu nhạy cảm.
- [ ] Benchmark trước/sau với tải tương đương production.
- [ ] Có timeout migration, kế hoạch khôi phục và đối soát audit/outbox.
- [ ] Có monitoring latency, lock waits, audit growth và outbox backlog.

!!! success "Takeaway"

    BEFORE để sửa NEW; AFTER để ghi side effect trong cùng transaction; STATEMENT + transition tables để xử lý tập dữ liệu khi phù hợp. Trigger nên ngắn, xác định rõ side effect và không thay thế toàn bộ application service.

## 17. Cleanup

```sql
-- Chỉ dành cho schema lab do chính bạn tạo.
DROP SCHEMA trigger_lab CASCADE;
```

## 18. Cấu hình Material for MkDocs

Hợp nhất các extension sau vào `mkdocs.yml` hiện có, không khai báo trùng khóa `markdown_extensions`.

```yaml
markdown_extensions:
  - admonition
  - attr_list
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
```

Admonition và content tabs cần nội dung thụt đúng 4 spaces, có dòng trống sau tiêu đề. Nếu website muốn có nút tải bản Markdown, đặt một bản sao trong `docs/assets/downloads/postgresql-triggers.md` và dùng đường dẫn tương đối phù hợp với vị trí trang. Ví dụ với trang nằm trực tiếp trong `docs/`:

```markdown
[Tải file Markdown](assets/downloads/postgresql-triggers.md){ .md-button .md-button--primary download="postgresql-triggers.md" }
```

## 19. Tài liệu chính thức

- [Overview of Trigger Behavior](https://www.postgresql.org/docs/18/trigger-definition.html)
- [CREATE TRIGGER](https://www.postgresql.org/docs/18/sql-createtrigger.html)
- [PL/pgSQL Trigger Functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html)
- [Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [Monitoring Database Activity](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)
- [Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [Material for MkDocs – Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
- [Material for MkDocs – Content tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)
- [Material for MkDocs – Buttons](https://squidfunk.github.io/mkdocs-material/reference/buttons/)

!!! note "Phạm vi kiểm chứng"

    Ví dụ được biên soạn theo tài liệu PostgreSQL 18, hướng tới PostgreSQL 16–18. Chưa thực thi SQL trên database trong môi trường biên soạn. Các kết quả lab là kỳ vọng cần xác nhận trên phiên bản thực tế.
