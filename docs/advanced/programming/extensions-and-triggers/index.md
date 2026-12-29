---
title: Extending SQL, Triggers & Event Triggers
description: Mở rộng SQL, tự động hóa DML và giám sát DDL trong PostgreSQL production.
---

# Extending SQL, Triggers & Event Triggers

!!! abstract "Mục tiêu"

    - Phân biệt Function, Procedure, Extension, Trigger và Event Trigger.
    - Biết khi nào nên đưa logic xuống database thay vì Spring Boot.
    - Thực hành kiểm soát tồn phòng, audit log, transactional outbox và giám sát DDL.
    - Hiểu chi phí thực thi, transaction, bảo mật và triển khai production.

Phạm vi: PostgreSQL 16–18. Các ví dụ chạy trong database thử nghiệm riêng; quyền và tính năng trên Aurora PostgreSQL cần kiểm tra theo phiên bản engine. Kết quả minh họa là dự kiến, chưa benchmark trên database thực tế.

## 1. Bản chất của việc mở rộng SQL

PostgreSQL cho phép bổ sung hành vi mới ngay trong database: kiểu dữ liệu, toán tử, hàm, aggregate, phương thức truy cập index và extension. Trigger là cơ chế gắn hành vi tự động vào sự kiện; Event Trigger tập trung vào sự kiện DDL ở phạm vi database.

```mermaid
flowchart TD
    A[SQL từ ứng dụng] --> B{Loại thao tác}
    B -->|SELECT hoặc CALL| C[Function / Procedure]
    B -->|INSERT UPDATE DELETE TRUNCATE| D[Trigger]
    B -->|DDL được hỗ trợ| E[Event Trigger]
    C --> F[Database transaction]
    D --> F
    E --> F
```

| Thành phần | Cách kích hoạt | Ứng dụng production |
| --- | --- | --- |
| Function | Gọi trực tiếp trong SQL | Tính toán, tái sử dụng truy vấn |
| Procedure | `CALL` | Tác vụ quản trị, xử lý theo lô |
| Trigger | Sự kiện trên bảng hoặc view | Audit, cập nhật metadata, outbox |
| Event Trigger | Sự kiện DDL được hỗ trợ | Giám sát schema, kiểm soát migration |
| Extension | `CREATE EXTENSION` | Đóng gói tính năng như pg_trgm, pg_stat_statements |
| Constraint | Database kiểm tra tự động | Bảo vệ toàn vẹn dữ liệu |

!!! tip "Nguyên tắc thiết kế"

    Ưu tiên constraint cho invariant đơn giản, SQL trực tiếp cho thao tác nguyên tử, service cho workflow nghiệp vụ và trigger cho invariant hoặc side effect thực sự phải áp dụng cho mọi đường ghi dữ liệu.

## 2. Chuẩn bị môi trường thực hành

Chạy từng phần theo thứ tự trên database disposable. Không chạy script cleanup trên schema đang sử dụng.

```sql
CREATE SCHEMA trigger_lab;

CREATE TABLE trigger_lab.room_inventory (
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    available integer NOT NULL CHECK (available >= 0),
    updated_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (property_id, room_type_id, stay_date)
);

INSERT INTO trigger_lab.room_inventory
    (property_id, room_type_id, stay_date, available)
VALUES (101, 10, DATE '2027-01-01', 5),
       (101, 10, DATE '2027-01-02', 8);
```

## 3. Extending SQL: Function và Procedure

### 3.1. SQL Function: tái sử dụng phép tính

```sql
CREATE FUNCTION trigger_lab.booking_total(
    p_nightly_rate numeric,
    p_nights integer
)
RETURNS numeric
LANGUAGE sql
IMMUTABLE
STRICT
AS $$
    SELECT p_nightly_rate * p_nights;
$$;

SELECT trigger_lab.booking_total(12000, 3); -- 36000
```

`STRICT` trả NULL nếu bất kỳ đối số nào NULL. Kiểm tra số đêm dương và đơn giá hợp lệ bằng constraint hoặc validation phù hợp; phép nhân trên không tự đảm bảo các quy tắc đó.

### 3.2. PL/pgSQL Function: cập nhật tồn phòng nguyên tử

```sql
CREATE FUNCTION trigger_lab.reserve_inventory(
    p_property_id bigint,
    p_room_type_id bigint,
    p_stay_date date,
    p_quantity integer
)
RETURNS integer
LANGUAGE plpgsql
VOLATILE
AS $$
DECLARE
    v_remaining integer;
BEGIN
    IF p_quantity IS NULL OR p_quantity <= 0 THEN
        RAISE EXCEPTION 'quantity must be positive'
            USING ERRCODE = '22023';
    END IF;

    UPDATE trigger_lab.room_inventory
    SET available = available - p_quantity
    WHERE property_id = p_property_id
      AND room_type_id = p_room_type_id
      AND stay_date = p_stay_date
      AND available >= p_quantity
    RETURNING available INTO v_remaining;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Inventory missing or insufficient';
    END IF;
    RETURN v_remaining;
END;
$$;

BEGIN;
SELECT trigger_lab.reserve_inventory(101, 10, DATE '2027-01-01', 2);
ROLLBACK;
```

Ở isolation `READ COMMITTED`, UPDATE cạnh tranh trên cùng dòng sẽ chờ lock và đánh giá lại điều kiện khi cần. Cách này tránh race condition của quy trình SELECT rồi UPDATE bằng giá trị cũ. Ở isolation cao hơn có thể gặp serialization failure và cần retry toàn transaction. Nếu chỉ có một service sử dụng thao tác này, SQL UPDATE trực tiếp cũng là lựa chọn tốt, không nhất thiết tạo function.

### 3.3. Volatility và query planner

| Thuộc tính | Cam kết với planner | Ví dụ |
| --- | --- | --- |
| `IMMUTABLE` | Cùng input luôn cùng output | Phép tính thuần túy |
| `STABLE` | Kết quả ổn định trong một statement | Đọc dữ liệu theo snapshot, `now()` |
| `VOLATILE` | Có thể thay đổi giữa các lần gọi | UPDATE, `clock_timestamp()` |

!!! warning "Không khai báo IMMUTABLE để ép tăng hiệu năng"

    Hàm đọc bảng cấu hình, phụ thuộc timezone hoặc thời gian hiện tại có thể không immutable. Khai báo sai có thể dẫn đến kết quả cũ hoặc index biểu thức không chính xác.

### 3.4. Procedure và transaction boundary

```sql
CREATE PROCEDURE trigger_lab.reset_inventory(
    p_property_id bigint, p_available integer
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE trigger_lab.room_inventory
    SET available = p_available
    WHERE property_id = p_property_id;
END;
$$;

BEGIN;
CALL trigger_lab.reset_inventory(101, 10);
ROLLBACK;
```

=== "Function"

    ```sql
    SELECT trigger_lab.booking_total(12000, 3);
    ```

    Có thể trả scalar, composite hoặc tập bản ghi; không tự COMMIT/ROLLBACK.

=== "Procedure"

    ```sql
    CALL trigger_lab.reset_inventory(101, 10);
    ```

    Có thể kiểm soát transaction trong điều kiện CALL phù hợp (ví dụ top-level CALL không nằm trong transaction block); procedure SECURITY DEFINER hoặc có SET clause không được thực hiện transaction control.

!!! note "Spring Boot"

    Khi Spring quản lý transaction, thông thường không đưa COMMIT vào procedure. Để service quản lý ranh giới transaction và rollback nhất quán.

### 3.5. Extension, custom type, operator và aggregate

```sql
SELECT name, default_version, installed_version
FROM pg_available_extensions
WHERE name IN ('pg_trgm', 'pg_stat_statements', 'btree_gin');
```

Extension đóng gói các đối tượng và dependency. Kiểm tra danh sách được hỗ trợ, quyền cài đặt và phiên bản trước khi `CREATE EXTENSION`. Không tự viết C extension nếu SQL/PLpgSQL hoặc extension đã được hỗ trợ đáp ứng yêu cầu.

```sql
CREATE DOMAIN trigger_lab.nonnegative_amount AS numeric(14,2)
    CHECK (VALUE >= 0);

CREATE TYPE trigger_lab.sync_status AS ENUM
    ('PENDING', 'RUNNING', 'SUCCESS', 'FAILED');
```

Domain cho phép chia sẻ quy tắc kiểu dữ liệu, enum phù hợp danh sách tương đối ổn định. Custom operator và aggregate có thể mở rộng cú pháp truy vấn nhưng tăng chi phí bảo trì, đặc biệt khi cần operator class để hỗ trợ index. Không tạo operator chỉ để thay thế một function dễ đọc.

## 4. Trigger: cơ chế hoạt động

Trigger function được khai báo không có đối số SQL thông thường và trả `trigger`. Trigger có thể truyền tham số qua `TG_ARGV`.

| Timing | Level | Sự kiện thường dùng | Mục đích |
| --- | --- | --- | --- |
| BEFORE | ROW | INSERT, UPDATE, DELETE | Sửa NEW hoặc bỏ qua row |
| AFTER | ROW | INSERT, UPDATE, DELETE | Audit, outbox, side effect nội bộ |
| BEFORE / AFTER | STATEMENT | INSERT, UPDATE, DELETE, TRUNCATE | Xử lý theo câu lệnh |
| INSTEAD OF | ROW trên view | INSERT, UPDATE, DELETE | Ánh xạ thao tác ghi trên view |

`TRUNCATE` chỉ hỗ trợ statement-level trigger. Constraint trigger là AFTER ROW trên bảng thường và có thể được trì hoãn theo cấu hình constraint.

| Biến | Ý nghĩa |
| --- | --- |
| `NEW` | Dòng mới của INSERT/UPDATE |
| `OLD` | Dòng cũ của UPDATE/DELETE |
| `TG_OP` | Loại thao tác |
| `TG_TABLE_SCHEMA`, `TG_TABLE_NAME` | Bảng kích hoạt |
| `TG_WHEN`, `TG_LEVEL` | Timing và level |
| `TG_ARGV` | Tham số cấu hình trigger, bắt đầu từ 0 |

```mermaid
sequenceDiagram
    participant S as Spring / psql
    participant D as PostgreSQL
    participant T as Trigger function
    S->>D: UPDATE inventory
    D->>T: BEFORE ROW
    T-->>D: NEW
    D->>D: Update row
    D->>T: AFTER ROW
    T-->>D: Audit / outbox
    S->>D: COMMIT
    D-->>S: Success
```

BEFORE ROW trả NEW (INSERT/UPDATE), OLD (DELETE), hoặc NULL để bỏ qua row. Giá trị trả về của AFTER trigger và statement trigger bị bỏ qua. Trigger chạy trong transaction của thao tác gốc, không phải background job.

## 5. Use case 1: tự động cập nhật updated_at

```sql
CREATE FUNCTION trigger_lab.touch_updated_at()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at := clock_timestamp();
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_inventory_touch
BEFORE UPDATE ON trigger_lab.room_inventory
FOR EACH ROW
WHEN (OLD.available IS DISTINCT FROM NEW.available)
EXECUTE FUNCTION trigger_lab.touch_updated_at();
```

```sql
UPDATE trigger_lab.room_inventory
SET available = 4
WHERE property_id = 101 AND room_type_id = 10
  AND stay_date = DATE '2027-01-01'
RETURNING *;
```

`IS DISTINCT FROM` xử lý NULL an toàn. Trigger này chỉ cập nhật timestamp khi available thực sự thay đổi; nếu bảng có thêm trường nghiệp vụ cần mở rộng điều kiện. `now()` cố định theo transaction, `statement_timestamp()` theo statement, còn `clock_timestamp()` là thời gian thực lúc gọi.

!!! tip "Tránh UPDATE lại chính bảng trong trigger"

    Trong BEFORE ROW, sửa trực tiếp NEW thay vì phát sinh UPDATE thứ hai. Điều này tránh ghi thừa và nguy cơ đệ quy.

## 6. Use case 2: Audit log thay đổi tồn phòng

```sql
CREATE TABLE trigger_lab.inventory_audit (
    audit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    changed_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    operation text NOT NULL,
    db_session_user text NOT NULL,
    app_actor text,
    old_data jsonb,
    new_data jsonb
);

CREATE FUNCTION trigger_lab.audit_inventory()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND OLD IS NOT DISTINCT FROM NEW THEN
        RETURN NULL;
    END IF;

    INSERT INTO trigger_lab.inventory_audit
        (operation, db_session_user, app_actor, old_data, new_data)
    VALUES (
        TG_OP, session_user,
        nullif(current_setting('app.actor', true), ''),
        CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN to_jsonb(OLD) END,
        CASE WHEN TG_OP IN ('UPDATE', 'INSERT') THEN to_jsonb(NEW) END
    );
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_inventory_audit
AFTER INSERT OR UPDATE OR DELETE ON trigger_lab.room_inventory
FOR EACH ROW EXECUTE FUNCTION trigger_lab.audit_inventory();
```

```sql
BEGIN;
SELECT set_config('app.actor', 'batch-inventory-sync', true);
SELECT trigger_lab.reserve_inventory(101, 10, DATE '2027-01-01', 1);
COMMIT;

SELECT * FROM trigger_lab.inventory_audit ORDER BY audit_id DESC;
```

??? info "session_user và app.actor khác nhau thế nào?"

    `session_user` là danh tính phiên database, thường là tài khoản kết nối pool. `app.actor` do ứng dụng cung cấp và không phải bằng chứng danh tính chống giả mạo. Dùng transaction-local setting trên chính connection thực thi nghiệp vụ để tránh rò rỉ context giữa các request trong pool.

!!! warning "Audit log không đồng nghĩa audit bất biến"

    Audit cùng transaction sẽ rollback nếu nghiệp vụ rollback. Không ghi dữ liệu nhạy cảm hoặc toàn bộ payload nếu không cần. Role có quyền sửa audit hoặc tắt trigger có thể làm suy yếu audit. Với yêu cầu compliance, sử dụng phân quyền, lưu trữ độc lập, database logging hoặc pgAudit phù hợp.

### Kiểm tra rollback

```sql
BEGIN;
UPDATE trigger_lab.room_inventory SET available = available + 1;
SELECT * FROM trigger_lab.inventory_audit ORDER BY audit_id DESC;
ROLLBACK;
```

Các audit row mới không còn tồn tại sau rollback. Sequence identity có thể xuất hiện khoảng trống; đây không phải dấu hiệu mất audit row.

## 7. Use case 3: Statement trigger với transition tables

Row trigger được gọi N lần khi thay đổi N dòng. Statement trigger chỉ được gọi một lần cho mỗi statement tương ứng, kể cả khi không có row thay đổi; transition table cho phép xử lý tập hợp các dòng bị tác động.

```sql
CREATE TABLE trigger_lab.inventory_batch_audit (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    changed_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    affected_rows bigint NOT NULL
);

CREATE FUNCTION trigger_lab.audit_inventory_batch()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_lab.inventory_batch_audit (affected_rows)
    SELECT count(*) FROM new_rows HAVING count(*) > 0;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_inventory_batch_audit
AFTER UPDATE ON trigger_lab.room_inventory
REFERENCING NEW TABLE AS new_rows
FOR EACH STATEMENT
EXECUTE FUNCTION trigger_lab.audit_inventory_batch();

UPDATE trigger_lab.room_inventory SET available = available + 1;
SELECT * FROM trigger_lab.inventory_batch_audit;
```

Transition tables dùng với AFTER trigger trên bảng thường, không phải constraint trigger; khi sử dụng transition relations không kết hợp nhiều event trong cùng trigger và UPDATE không được có danh sách cột. `count(*)` ở đây đếm dòng bị UPDATE kể cả giá trị không đổi. Nếu cần đối chiếu OLD/NEW, khai báo cả hai bảng và ghép bằng khóa ổn định.

| Phương án | Số lần gọi trigger | Chi phí chính |
| --- | --- | --- |
| Row-level | N | N lần gọi, audit insert theo dòng |
| Statement-level | 1 | Quét tập N dòng, có thể dùng bộ nhớ/đĩa tạm |

Cả hai vẫn có thể có tổng công việc O(N); statement-level giảm overhead gọi hàm và thuận lợi cho SQL set-based, không biến toàn bộ công việc thành O(1).

## 8. Use case 4: Transactional Outbox

Không gọi HTTP tới PMS, OTA hoặc AWS EventBridge trực tiếp từ trigger. Giao dịch database và hệ thống bên ngoài không có cùng rollback boundary. Thay vào đó ghi event vào outbox cùng transaction, worker xử lý sau commit.

```mermaid
flowchart LR
    A[Inventory update] --> B[AFTER trigger]
    B --> C[(Outbox)]
    C --> D[Commit]
    D --> E[Worker / CDC]
    E --> F[EventBridge / PMS / OTA]
```

```sql
CREATE TABLE trigger_lab.outbox (
    event_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_type text NOT NULL,
    payload jsonb NOT NULL,
    created_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    published_at timestamptz
);

CREATE INDEX idx_outbox_pending ON trigger_lab.outbox (event_id)
WHERE published_at IS NULL;

CREATE FUNCTION trigger_lab.enqueue_inventory_change()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_lab.outbox (event_type, payload)
    VALUES ('InventoryChanged', jsonb_build_object(
        'property_id', NEW.property_id,
        'room_type_id', NEW.room_type_id,
        'stay_date', NEW.stay_date,
        'available', NEW.available
    ));
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_inventory_outbox
AFTER UPDATE ON trigger_lab.room_inventory
FOR EACH ROW
WHEN (OLD.available IS DISTINCT FROM NEW.available)
EXECUTE FUNCTION trigger_lab.enqueue_inventory_change();
```

Worker có thể dùng `FOR UPDATE SKIP LOCKED` để claim theo lô, kết hợp trạng thái/lease, retry và dead-letter handling. Không giữ transaction mở trong thời gian gọi HTTP nếu có thể tránh. Thiết kế at-least-once, consumer idempotent theo event_id trong phạm vi nguồn, và cơ chế version/order nếu OTA yêu cầu thứ tự cập nhật. Outbox identity không đảm bảo thứ tự commit toàn cục. Ví dụ trên chỉ tạo event UPDATE, không bao phủ INSERT/DELETE.

## 9. Event Trigger: giám sát thay đổi schema

Event Trigger gắn với database hiện tại, không phải toàn cluster, và không phải mọi DDL đều được hỗ trợ. Đặc biệt, thay đổi shared objects như database, role, tablespace và các lệnh trên chính event trigger không được giám sát như DDL thông thường.

| Event | Thời điểm | Ứng dụng |
| --- | --- | --- |
| `ddl_command_start` | Trước DDL | Kiểm soát command tag |
| `ddl_command_end` | Sau DDL thành công, trước commit | Audit đối tượng bị thay đổi |
| `sql_drop` | Sau khi đối tượng bị xóa khỏi catalog, trước ddl_command_end | Audit DROP và cascade |
| `table_rewrite` | Trước một số thao tác rewrite bảng | Nhận diện migration tốn tài nguyên |
| `login` | Khi đăng nhập | Có từ PostgreSQL 17; rủi ro ảnh hưởng kết nối |

!!! danger "Quyền và phạm vi ảnh hưởng"

    PostgreSQL tiêu chuẩn yêu cầu superuser để CREATE EVENT TRIGGER. Trên Aurora/RDS, kiểm tra quyền quản trị và hỗ trợ của engine; không giả định rds_superuser tương đương superuser thật. Chỉ thực hành trong database riêng, dùng quyền được cấp hợp lệ. Event trigger lỗi có thể làm DDL thất bại trên toàn database.

### 9.1. Audit DDL thành công

```sql
CREATE TABLE trigger_lab.ddl_audit (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    occurred_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    event_name text NOT NULL,
    command_tag text NOT NULL,
    object_type text,
    schema_name text,
    object_identity text,
    actor text NOT NULL
);

CREATE FUNCTION trigger_lab.audit_ddl()
RETURNS event_trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_lab.ddl_audit
        (event_name, command_tag, object_type,
         schema_name, object_identity, actor)
    SELECT TG_EVENT, command_tag, object_type,
           schema_name, object_identity, session_user
    FROM pg_event_trigger_ddl_commands()
    WHERE schema_name = 'trigger_lab';
END;
$$;

CREATE EVENT TRIGGER trigger_lab_ddl_audit
ON ddl_command_end
EXECUTE FUNCTION trigger_lab.audit_ddl();
```

```sql
CREATE TABLE trigger_lab.ddl_demo (id bigint PRIMARY KEY);
ALTER TABLE trigger_lab.ddl_demo ADD COLUMN note text;
SELECT * FROM trigger_lab.ddl_audit ORDER BY id DESC;
```

Một câu DDL có thể tạo nhiều entry. Hàm `pg_event_trigger_ddl_commands()` chỉ được gọi trong ngữ cảnh ddl_command_end. Audit này cố ý giới hạn schema lab; các đối tượng không có schema_name bị bỏ qua. Audit cùng transaction không lưu DDL thất bại hoặc rollback.

### 9.2. Audit DROP và CASCADE

```sql
CREATE FUNCTION trigger_lab.audit_drop()
RETURNS event_trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_lab.ddl_audit
        (event_name, command_tag, object_type,
         schema_name, object_identity, actor)
    SELECT TG_EVENT, TG_TAG, object_type,
           schema_name, object_identity, session_user
    FROM pg_event_trigger_dropped_objects()
    WHERE schema_name = 'trigger_lab';
END;
$$;

CREATE EVENT TRIGGER trigger_lab_drop_audit
ON sql_drop EXECUTE FUNCTION trigger_lab.audit_drop();

DROP TABLE trigger_lab.ddl_demo;
SELECT * FROM trigger_lab.ddl_audit ORDER BY id DESC;
```

Không truy vấn catalog để tìm object đã bị xóa; dùng helper function chuyên dụng. Không giới hạn DROP bằng TAG duy nhất nếu muốn quan sát cả đối tượng bị xóa do ALTER/CASCADE.

### 9.3. DDL guard: chặn DROP bảng được bảo vệ

Ví dụ chỉ bảo vệ đúng bảng tồn phòng trong lab; không chặn mọi DROP trên database.

```sql
CREATE FUNCTION trigger_lab.guard_inventory_drop()
RETURNS event_trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF EXISTS (
        SELECT 1 FROM pg_event_trigger_dropped_objects()
        WHERE schema_name = 'trigger_lab'
          AND object_name = 'room_inventory'
          AND object_type = 'table'
    ) THEN
        RAISE EXCEPTION 'Protected inventory table cannot be dropped';
    END IF;
END;
$$;

CREATE EVENT TRIGGER trigger_lab_guard_drop
ON sql_drop EXECUTE FUNCTION trigger_lab.guard_inventory_drop();
```

```sql
-- Lab: dự kiến báo lỗi, DROP bị rollback.
DROP TABLE trigger_lab.room_inventory;
```

Dùng sql_drop để nhận diện object cụ thể kể cả DROP CASCADE. Đây chỉ là guard bổ sung, không thay thế phân quyền DDL, backup/PITR hoặc quy trình migration. Không bảo vệ khỏi TRUNCATE hay DELETE.

??? warning "table_rewrite và login event"

    Với table_rewrite, có thể lấy OID bảng bằng `pg_event_trigger_table_rewrite_oid()` và nguyên nhân bằng `pg_event_trigger_table_rewrite_reason()`. Không phải mọi rewrite đều được event này bao phủ. Login event từ PostgreSQL 17 có phạm vi nhạy cảm; không triển khai trong lab này để tránh ảnh hưởng kết nối.

## 10. Security và quyền thực thi

Function mặc định chạy với quyền invoker. `SECURITY DEFINER` chạy với quyền chủ sở hữu function, hữu ích khi app chỉ được ghi audit qua trigger, nhưng phải kiểm soát search_path và privilege.

```sql
-- Mẫu hardening cho audit function đã tạo; thực hiện bởi owner/DBA.
BEGIN;
ALTER FUNCTION trigger_lab.audit_inventory() SECURITY DEFINER;
ALTER FUNCTION trigger_lab.audit_inventory()
    SET search_path = pg_catalog, pg_temp;
REVOKE ALL ON FUNCTION trigger_lab.audit_inventory() FROM PUBLIC;
COMMIT;
```

Audit function đã dùng tên bảng đầy đủ schema. Owner nên là role riêng có quyền tối thiểu, schema không được cho role không tin cậy CREATE object. Cấp quyền EXECUTE/TRIGGER cần thiết cho role triển khai khi tạo trigger. Tách role ứng dụng khỏi owner bảng; không cho app ALTER bảng hoặc sửa audit log. Với event audit, triển khai tương tự bằng role phù hợp nếu các role migration không có quyền ghi bảng audit; nếu không, DDL có thể lỗi permission denied.

!!! danger "Dynamic SQL"

    Không nối input của người dùng trực tiếp vào câu SQL. Dùng `format('%I', identifier)` cho identifier đã được kiểm soát và `EXECUTE ... USING` cho giá trị trong dynamic SQL hỗ trợ parameter. Kiểm tra tenant/schema theo allowlist.

## 11. Monitoring và performance

### 11.1. Kiểm kê trigger

```sql
SELECT n.nspname AS schema_name, c.relname AS table_name,
       t.tgname, t.tgenabled, pg_get_triggerdef(t.oid) AS definition
FROM pg_trigger t
JOIN pg_class c ON c.oid = t.tgrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE NOT t.tgisinternal AND n.nspname = 'trigger_lab'
ORDER BY c.relname, t.tgname;

SELECT evtname, evtevent, evtenabled, evttags,
       evtfoid::regprocedure AS function_name
FROM pg_event_trigger;
```

### 11.2. EXPLAIN ANALYZE

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS, WAL)
UPDATE trigger_lab.room_inventory
SET available = available + 1
WHERE property_id = 101;
ROLLBACK;
```

Đọc các dòng `Trigger ... time=... calls=...` khi xuất hiện, thời gian tổng, buffer và WAL. Deferred constraint triggers không được tính nếu chỉ chạy cuối transaction. Rollback vẫn không loại bỏ toàn bộ chi phí, WAL hoặc sequence side effects; dùng database test. Không chạy EXPLAIN ANALYZE cho DML production chỉ để xem plan.

### 11.3. Function statistics

```sql
SHOW track_functions;

SELECT schemaname, funcname, calls, total_time, self_time,
       round((total_time / nullif(calls, 0))::numeric, 3) AS avg_ms
FROM pg_stat_user_functions
WHERE schemaname = 'trigger_lab'
ORDER BY total_time DESC;
```

`track_functions = pl` theo dõi PL functions; `all` thêm SQL/C functions có thể theo dõi, nhưng SQL function bị inline không xuất hiện. Cần quyền cấu hình phù hợp, và Aurora có thể yêu cầu parameter group. Statistics tích lũy, không phải latency percentile; dùng delta giữa hai thời điểm.

### 11.4. Benchmark đúng cách

Tạo dữ liệu riêng quy mô 10 nghìn, 100 nghìn và 1 triệu row; so sánh cùng DML với baseline không trigger, row audit và statement audit. Giữ nguyên index, dữ liệu, số connection, cache warmup và concurrency. Đo p95/p99 latency, TPS, WAL, CPU, lock waits và dung lượng audit/outbox. Không suy luận tỷ lệ nhanh chậm cố định nếu chưa đo.

## 12. Lỗi thường gặp và runbook

| Hiện tượng | Nguyên nhân có thể | Xử lý |
| --- | --- | --- |
| UPDATE chậm đột ngột | Row trigger thực thi N lần | EXPLAIN, chuyển sang set-based nếu phù hợp |
| Stack depth exceeded | Trigger đệ quy | Loại bỏ vòng ghi, sửa NEW trực tiếp |
| Deadlock | Trigger khóa thêm bảng theo thứ tự khác | Thống nhất lock ordering, retry toàn transaction |
| Audit không ghi | Trigger disabled hoặc transaction rollback | Kiểm tra catalog và transaction |
| DDL permission denied | Event trigger không có quyền ghi audit | Kiểm tra invoker/definer và quyền schema |
| DDL bị chặn | Guard hoặc event function lỗi | Xác định event trigger, disable có kiểm soát |

Trigger cùng loại trên cùng sự kiện được gọi theo thứ tự tên; không phụ thuộc vào thứ tự tạo. Tránh thiết kế nhiều trigger ngầm phụ thuộc lẫn nhau. Với logical replication, trigger thông thường có thể không chạy ở replica apply; kiểm tra `session_replication_role` và chế độ ENABLE REPLICA/ALWAYS. Không đổi session_replication_role để tăng tốc ghi một cách tùy tiện vì có thể bỏ qua kiểm tra foreign key.

### Runbook khi event trigger gây gián đoạn DDL

```sql
SELECT evtname, evtevent, evtenabled FROM pg_event_trigger;
-- Chỉ thực hiện sau khi được phê duyệt:
ALTER EVENT TRIGGER trigger_lab_guard_drop DISABLE;
-- Sau khi sửa và kiểm thử:
ALTER EVENT TRIGGER trigger_lab_guard_drop ENABLE;
```

Nếu lỗi ngăn cả thao tác khắc phục, PostgreSQL 17+ có cơ chế `event_triggers = false` theo quyền phù hợp; PostgreSQL tự quản lý còn có single-user mode. Trên managed database cần xác minh phương án recovery với nhà cung cấp trước triển khai, không giả định có quyền truy cập host.

## 13. Triển khai với Spring Boot, Flyway và Aurora

- Đưa function/trigger vào migration versioned, schema-qualified; review dependency và quyền.
- Dùng `CREATE OR REPLACE FUNCTION` cho thay đổi tương thích chữ ký; thay đổi return type/chữ ký cần kế hoạch riêng.
- CREATE TRIGGER lấy lock trên bảng (SHARE ROW EXCLUSIVE); có thể chặn concurrent writer. Đặt lock_timeout thích hợp cho migration và chọn khung tải thấp.
- Không triển khai event trigger đồng thời với migration chưa kiểm thử; xác định chính sách với DDL của Flyway và extension.
- JPA entity có thể giữ giá trị cũ sau trigger; dùng RETURNING hoặc refresh khi cần.
- Aurora: kiểm tra engine version, extension allowlist, quyền rds_superuser và parameter group; thử trên staging trước.
- Với multi-tenant schema, kiểm kê trigger từng schema và đảm bảo migration nhất quán; không tin tưởng tenant identifier do client cung cấp.

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
SET LOCAL statement_timeout = '30s';
-- Migration đã review đặt tại đây.
COMMIT;
```

Giá trị timeout chỉ minh họa, cần hiệu chỉnh theo workload. Với migration không chạy được trong transaction block, áp dụng cấu hình và rollback plan riêng.

## 14. Checklist production

- [ ] Constraint không đủ để giải quyết yêu cầu, hoặc trigger có lý do rõ ràng.
- [ ] Kiểm thử INSERT/UPDATE/DELETE, NULL, no-op, rollback và bulk DML.
- [ ] Kiểm thử concurrent writers, deadlock và retry.
- [ ] Kiểm tra quyền app, owner, search_path và dữ liệu nhạy cảm.
- [ ] Đo latency, WAL, storage và tác động đến replica.
- [ ] Có retention/partitioning phù hợp cho audit và outbox.
- [ ] Có migration rollback và quy trình disable/re-enable được phê duyệt.
- [ ] Kiểm tra khả năng recovery event trigger trên Aurora.

## 15. Cleanup lab

!!! danger "Chỉ chạy trên database thử nghiệm"

    Xóa event trigger trước schema vì event trigger có phạm vi database và phụ thuộc function trong schema. Lệnh CASCADE xóa mọi đối tượng phụ thuộc; kiểm tra kỹ trước khi chạy.

```sql
DROP EVENT TRIGGER IF EXISTS trigger_lab_guard_drop;
DROP EVENT TRIGGER IF EXISTS trigger_lab_drop_audit;
DROP EVENT TRIGGER IF EXISTS trigger_lab_ddl_audit;
DROP SCHEMA trigger_lab CASCADE;
```

## 16. Cấu hình Material for MkDocs

Gộp các extension dưới đây vào cấu hình hiện tại; không tạo hai khóa `markdown_extensions`.

```yaml
theme:
  name: material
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

!!! success "Ghi nhớ"

    Function mở rộng khả năng biểu đạt SQL; Trigger tự động hóa hành vi DML; Event Trigger quản trị sự kiện DDL. Cả ba đều cần transaction design, kiểm soát quyền và đo hiệu năng. Không chuyển toàn bộ nghiệp vụ ứng dụng vào trigger chỉ vì có thể.

## 17. Tài liệu chính thức

- [PostgreSQL 18 — Extending SQL](https://www.postgresql.org/docs/18/extend.html)
- [CREATE FUNCTION](https://www.postgresql.org/docs/18/sql-createfunction.html)
- [CREATE PROCEDURE](https://www.postgresql.org/docs/18/sql-createprocedure.html)
- [PL/pgSQL transaction management](https://www.postgresql.org/docs/18/plpgsql-transactions.html)
- [Trigger behavior](https://www.postgresql.org/docs/18/trigger-definition.html)
- [CREATE TRIGGER](https://www.postgresql.org/docs/18/sql-createtrigger.html)
- [PL/pgSQL trigger functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [Event trigger behavior](https://www.postgresql.org/docs/18/event-trigger-definition.html)
- [Event trigger firing matrix](https://www.postgresql.org/docs/18/event-trigger-matrix.html)
- [CREATE EVENT TRIGGER](https://www.postgresql.org/docs/18/sql-createeventtrigger.html)
- [Event trigger helper functions](https://www.postgresql.org/docs/18/functions-event-triggers.html)
- [Monitoring statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)
