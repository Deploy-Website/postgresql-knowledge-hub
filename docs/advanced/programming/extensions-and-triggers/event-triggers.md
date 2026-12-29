---
title: Event Triggers
description: DDL auditing, schema protection và migration governance trong PostgreSQL
tags:
  - PostgreSQL
  - Database Administration
  - Production
---

# Event Triggers

!!! abstract "Mục tiêu"

    Hiểu cơ chế Event Trigger, xây dựng DDL Audit, ngăn xóa đối tượng quan trọng, phát hiện table rewrite và quản lý migration an toàn trên production.

    Bài thực hành dùng PostgreSQL 16–18; phần login yêu cầu PostgreSQL 17 trở lên. Ví dụ sử dụng nghiệp vụ Hotel Channel Manager.

## 1. Bản chất vấn đề

Event Trigger là function được gọi tự động khi database phát sinh sự kiện được hỗ trợ. Trong hệ thống có nhiều đường triển khai (Flyway, DBA, script vận hành), nó giúp áp dụng chính sách thống nhất ngay tại database.

| Tiêu chí | Trigger | Event Trigger |
| --- | --- | --- |
| Phạm vi | Table/view | Database hiện tại |
| Sự kiện | DML, TRUNCATE | DDL được hỗ trợ, login từ PG17 |
| Return type | `trigger` | `event_trigger` |
| Biến | `NEW`, `OLD`, `TG_OP` | `TG_EVENT`, `TG_TAG` |
| Use case | Audit dữ liệu, outbox | Audit schema, migration guard |

!!! info "Phạm vi"

    Không phải mọi SQL đều kích hoạt Event Trigger. Các thao tác trên shared objects như role, database, tablespace và các lệnh quản lý Event Trigger không được DDL Event Trigger bao phủ. Kiểm tra firing matrix theo phiên bản engine.

## 2. Các loại sự kiện

| Event | Thời điểm | Helper function |
| --- | --- | --- |
| `ddl_command_start` | Trước DDL | `TG_TAG` |
| `ddl_command_end` | Sau DDL, trước commit | `pg_event_trigger_ddl_commands()` |
| `sql_drop` | Sau khi xóa khỏi catalog, trước command end | `pg_event_trigger_dropped_objects()` |
| `table_rewrite` | Trước rewrite do ALTER TABLE/TYPE được hỗ trợ | `pg_event_trigger_table_rewrite_oid()`, `pg_event_trigger_table_rewrite_reason()` |
| `login` | Khi đăng nhập, từ PG17 | Thông tin session |

```mermaid
flowchart TD
    A[DDL statement] --> B[ddl_command_start]
    B --> C[Execute DDL]
    C --> D{Rewrite needed?}
    D -->|Yes| E[table_rewrite before rewrite]
    D -->|No| F[Continue DDL]
    E --> F
    F --> G{Objects dropped?}
    G -->|Yes| H[sql_drop]
    G -->|No| I[ddl_command_end]
    H --> I
    I --> J[Transaction commit or rollback]
```

Sơ đồ mô tả các điểm hook, không phải thứ tự tuyệt đối của mọi subcommand phức tạp. Nhiều trigger cùng event chạy theo thứ tự tên. Nếu DDL thất bại, command-end không chạy; lỗi từ trigger có thể làm DDL thất bại.

!!! warning "Không phải AFTER COMMIT"

    DDL và dữ liệu audit ghi bởi Event Trigger nằm trong transaction. Nếu rollback, audit row cũng mất. Muốn ghi nhận cả thao tác thất bại cần log bên ngoài transaction.

## 3. Chuẩn bị môi trường lab

!!! danger "Chỉ thực hành trên database riêng"

    Event Trigger tác động toàn database. Không chạy nguyên bài trên production. Dùng PostgreSQL self-managed với tài khoản superuser; trên Aurora xác nhận quyền riêng của engine.

=== "Docker"

    ```bash
    docker run --name pg-event-lab --rm -e POSTGRES_PASSWORD=lab-only-password -p 127.0.0.1:55432:5432 -d postgres:18
    docker exec -it pg-event-lab psql -U postgres
    ```

=== "Linux / psql"

    ```bash
    sudo -u postgres psql
    ```

Tạo database mới, kết nối bằng psql:

```sql
CREATE DATABASE event_trigger_lab;
\c event_trigger_lab
SELECT version(), current_database(), current_user;

CREATE SCHEMA hotel;
CREATE SCHEMA governance;
REVOKE CREATE ON SCHEMA governance FROM PUBLIC;

CREATE TABLE hotel.room_inventory (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    stay_date date NOT NULL,
    available_rooms integer NOT NULL CHECK (available_rooms >= 0),
    UNIQUE (property_id, stay_date)
);
INSERT INTO hotel.room_inventory(property_id, stay_date, available_rooms)
VALUES (101, CURRENT_DATE, 20);
```

## 4. Lab 1 – DDL Audit

### 4.1. Thiết kế bảng audit

```sql
CREATE TABLE governance.ddl_audit (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    logged_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    login_role text NOT NULL,
    application_name text,
    backend_pid integer NOT NULL,
    event_name text NOT NULL,
    command_tag text NOT NULL,
    object_type text,
    schema_name text,
    object_identity text,
    in_extension boolean
);
CREATE INDEX ddl_audit_time_idx ON governance.ddl_audit(logged_at);
REVOKE ALL ON governance.ddl_audit FROM PUBLIC;
```

### 4.2. Function và Event Trigger

```sql
CREATE FUNCTION governance.audit_ddl()
RETURNS event_trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
    INSERT INTO governance.ddl_audit (
        login_role, application_name, backend_pid,
        event_name, command_tag, object_type,
        schema_name, object_identity, in_extension
    )
    SELECT session_user, current_setting('application_name', true),
           pg_backend_pid(), TG_EVENT, c.command_tag,
           c.object_type, c.schema_name, c.object_identity, c.in_extension
    FROM pg_event_trigger_ddl_commands() AS c;
END;
$$;
REVOKE ALL ON FUNCTION governance.audit_ddl() FROM PUBLIC;

CREATE EVENT TRIGGER et_ddl_audit
ON ddl_command_end
EXECUTE FUNCTION governance.audit_ddl();
```

`SECURITY DEFINER` cho phép ghi bảng audit bằng quyền owner. Trong lab owner là superuser; production nên dùng owner chuyên biệt có quyền tối thiểu đối với bảng audit, khóa schema và review quyền trước khi triển khai. `session_user` ghi nhận login role; không phản ánh role hiệu lực sau SET ROLE. `application_name` do client thiết lập, không phải bằng chứng xác thực.

### 4.3. Kiểm thử

```sql
SET application_name = 'flyway-lab';
ALTER TABLE hotel.room_inventory ADD COLUMN updated_at timestamptz;
CREATE INDEX inventory_date_idx ON hotel.room_inventory(stay_date);
COMMENT ON TABLE hotel.room_inventory IS 'Daily inventory';

SELECT logged_at, login_role, command_tag, object_identity
FROM governance.ddl_audit ORDER BY id;
```

Kỳ vọng thấy các object liên quan đến DDL. Một statement có thể sinh nhiều dòng. Không dùng số audit row làm số statement.

### 4.4. Kiểm chứng rollback

```sql
BEGIN;
CREATE TABLE hotel.rollback_test(id integer);
SELECT * FROM governance.ddl_audit
WHERE object_identity = 'hotel.rollback_test';
ROLLBACK;
SELECT to_regclass('hotel.rollback_test');
SELECT * FROM governance.ddl_audit
WHERE object_identity = 'hotel.rollback_test';
```

Kỳ vọng bảng không tồn tại và audit row không còn sau rollback.

??? info "Có nên lưu nguyên SQL?"

    Có thể lấy current_query() nhưng câu lệnh có thể chứa bí mật hoặc dữ liệu nhạy cảm. Không lưu mặc định. Nếu cần truy vết statement và lỗi, kết hợp PostgreSQL logging/pgAudit với phân quyền truy cập, retention và redaction thích hợp.

## 5. Lab 2 – Bảo vệ đối tượng quan trọng bằng sql_drop

Chặn xóa bảng `hotel.room_inventory`, kể cả khi bị xóa gián tiếp bởi DROP SCHEMA CASCADE. Bảo vệ thêm schema và bảng audit trong phạm vi lab.

```sql
CREATE FUNCTION governance.guard_drop()
RETURNS event_trigger
LANGUAGE plpgsql
SET search_path = pg_catalog, pg_temp
AS $$
DECLARE
    obj record;
BEGIN
    FOR obj IN SELECT * FROM pg_event_trigger_dropped_objects()
    LOOP
        IF (obj.object_type = 'table' AND
            ((obj.schema_name = 'hotel' AND obj.object_name = 'room_inventory')
             OR obj.schema_name = 'governance'))
           OR (obj.object_type = 'schema' AND
               obj.object_name IN ('hotel', 'governance')) THEN
            RAISE EXCEPTION USING
                ERRCODE = '42501',
                MESSAGE = format('Protected object: %s', obj.object_identity);
        END IF;
    END LOOP;
END;
$$;

CREATE EVENT TRIGGER et_guard_drop
ON sql_drop
EXECUTE FUNCTION governance.guard_drop();
```

=== "DROP trực tiếp"

    ```sql
    DROP TABLE hotel.room_inventory;
    -- Expected: ERROR: Protected object...
    ```

=== "DROP gián tiếp"

    ```sql
    DROP SCHEMA hotel CASCADE;
    -- Expected: ERROR: Protected object...
    ```

Xác nhận bảng vẫn tồn tại:

```sql
SELECT to_regclass('hotel.room_inventory');
SELECT * FROM hotel.room_inventory;
```

!!! warning "Giới hạn policy"

    Đây không phải lớp bảo mật tuyệt đối: không chặn TRUNCATE, DELETE, rename/move object hay mọi ALTER TABLE phá hủy dữ liệu. Không bảo vệ riêng từng column. Người có quyền quản trị có thể tắt trigger. Không filter chỉ DROP TABLE vì DROP SCHEMA hoặc ALTER TABLE cũng có thể làm mất object. Dùng owner role riêng và cấp DML tối thiểu cho ứng dụng.

## 6. Lab 3 – Audit đối tượng bị xóa

`ddl_command_end` không thay thế `sql_drop` khi cần danh sách object đã mất. Các object không còn trong catalog; sử dụng helper tại đúng event.

```sql
CREATE TABLE governance.drop_audit (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    logged_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    login_role text NOT NULL,
    command_tag text NOT NULL,
    object_identity text,
    object_type text,
    original boolean,
    normal boolean
);

CREATE FUNCTION governance.audit_drop()
RETURNS event_trigger
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
    INSERT INTO governance.drop_audit
        (login_role, command_tag, object_identity, object_type, original, normal)
    SELECT session_user, TG_TAG, d.object_identity, d.object_type,
           d.original, d.normal
    FROM pg_event_trigger_dropped_objects() AS d
    WHERE NOT d.is_temporary;
END;
$$;
REVOKE ALL ON FUNCTION governance.audit_drop() FROM PUBLIC;
CREATE EVENT TRIGGER et_audit_drop ON sql_drop
EXECUTE FUNCTION governance.audit_drop();

CREATE TABLE hotel.drop_test(id integer PRIMARY KEY);
CREATE VIEW hotel.drop_view AS SELECT id FROM hotel.drop_test;
DROP TABLE hotel.drop_test CASCADE;
SELECT * FROM governance.drop_audit ORDER BY id;
```

`original` phân biệt object gốc và object khác trong tập xóa; `normal` mô tả quan hệ dependency thông thường. Không suy luận `normal` là cờ CASCADE.

## 7. Lab 4 – Phát hiện table rewrite

Thay đổi kiểu dữ liệu có thể yêu cầu ghi lại toàn bộ heap và rebuild index liên quan, làm tăng I/O, WAL, disk usage và thời gian lock. Không phải ALTER TABLE nào cũng rewrite.

```sql
CREATE FUNCTION governance.warn_rewrite()
RETURNS event_trigger
LANGUAGE plpgsql
SET search_path = pg_catalog, pg_temp
AS $$
DECLARE
    target_oid oid := pg_event_trigger_table_rewrite_oid();
    reason integer := pg_event_trigger_table_rewrite_reason();
BEGIN
    RAISE WARNING 'Table rewrite: %, reason mask: %, bytes: %',
        target_oid::regclass, reason, pg_total_relation_size(target_oid::regclass);
END;
$$;
CREATE EVENT TRIGGER et_warn_rewrite ON table_rewrite
EXECUTE FUNCTION governance.warn_rewrite();

CREATE TABLE hotel.rewrite_test(id integer, amount integer);
INSERT INTO hotel.rewrite_test SELECT i, i FROM generate_series(1, 10000) i;
ALTER TABLE hotel.rewrite_test ALTER COLUMN amount TYPE text USING amount::text;
```

| Bit | Lý do rewrite (PG18) |
| --- | --- |
| 1 | Thay đổi persistence |
| 2 | Thay đổi default cần rewrite |
| 4 | Thay đổi kiểu dữ liệu |
| 8 | Thay đổi table access method |

Bitmask có thể kết hợp nhiều lý do. Ví dụ `reason & 4 <> 0` nhận diện bit thay đổi kiểu dữ liệu.

!!! tip "Chiến lược production"

    Bắt đầu bằng warning hoặc server log. Sau khi đánh giá false positive, có thể chặn rewrite đối với bảng được phân loại critical hoặc vượt ngưỡng dung lượng dựa trên policy đã duyệt. Không tự động cho rằng 1 GB hay 10 GB là ngưỡng an toàn.

    Event này không bắt mọi thao tác rewrite, ví dụ VACUUM FULL và CLUSTER không được bao phủ. Lock có thể đã được lấy trước khi hook chạy.

## 8. Lab 5 – Kiểm soát DDL trước thực thi

Ví dụ opt-in chỉ trên lab: ghi log các lệnh DROP TABLE và ALTER TABLE ngay khi bắt đầu.

```sql
CREATE FUNCTION governance.log_ddl_start()
RETURNS event_trigger LANGUAGE plpgsql
AS $$
BEGIN
    RAISE LOG 'DDL start: role=%, tag=%, pid=%',
        session_user, TG_TAG, pg_backend_pid();
END;
$$;
CREATE EVENT TRIGGER et_log_ddl_start ON ddl_command_start
WHEN TAG IN ('DROP TABLE', 'ALTER TABLE')
EXECUTE FUNCTION governance.log_ddl_start();
```

Server log có thể ghi nhận lần thử ngay cả nếu transaction rollback, tùy cấu hình log. Đây không phải audit toàn diện. Không dùng helper command-end trong command-start; không phân tích chuỗi SQL bằng regex để quyết định quyền. Tách quyền owner, migration role và application role là lớp chính.

## 9. Login Event Trigger (PostgreSQL 17+)

!!! danger "Nguy cơ lockout"

    Lỗi trong login trigger có thể ngăn kết nối. Không bật trong production nếu chưa kiểm thử recovery, connection pool và standby. Login trigger không phải xác thực mật khẩu hay MFA và không ghi nhận toàn bộ lần đăng nhập thất bại.

Ví dụ tùy chọn trên database lab PG17+:

```sql
CREATE FUNCTION governance.log_login()
RETURNS event_trigger LANGUAGE plpgsql
AS $$
BEGIN
    RAISE LOG 'Login: role=%, pid=%', session_user, pg_backend_pid();
END;
$$;
CREATE EVENT TRIGGER et_log_login ON login
EXECUTE FUNCTION governance.log_login();
-- Kết nối bằng phiên psql thứ hai để kiểm tra server log.
DROP EVENT TRIGGER et_log_login;
```

Login trigger có thể chạy trên standby; tránh thao tác ghi dữ liệu tại đó. Connection pool tái sử dụng backend nên login không tương ứng từng request HTTP.

## 10. Monitoring và quản trị

```sql
SELECT evtname, evtevent, evtenabled, evttags,
       pg_get_userbyid(evtowner) AS owner,
       evtfoid::regprocedure AS function_name
FROM pg_event_trigger ORDER BY evtevent, evtname;
```

| evtenabled | Ý nghĩa |
| --- | --- |
| O | origin/local (mặc định) |
| D | disabled |
| R | replica |
| A | always |

```sql
ALTER EVENT TRIGGER et_guard_drop DISABLE;
ALTER EVENT TRIGGER et_guard_drop ENABLE;
```

Không dùng ENABLE ALWAYS hoặc REPLICA nếu chưa hiểu tác động của session_replication_role. Không tắt guard trong migration thông thường.

Theo dõi lock trong phiên DBA riêng:

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       clock_timestamp() - query_start AS query_age,
       pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid()
  AND state <> 'idle';
```

Theo dõi dung lượng audit:

```sql
SELECT pg_size_pretty(pg_total_relation_size('governance.ddl_audit'));
```

Thiết lập retention theo compliance, archive trước khi purge; cân nhắc partition nếu lượng log thực tế đủ lớn. Hạn chế index không cần thiết.

## 11. Performance và benchmark

Audit set-based giảm số statement INSERT trong function: với K object metadata, xử lý vẫn phải đọc và ghi K dòng, chi phí thực tế còn phụ thuộc index, WAL, lock và I/O. Không dùng O(1) để mô tả toàn bộ trigger.

Trên lab, dùng psql `\\timing on` (gõ một dấu backslash) và chạy cùng workload nhiều lần, so sánh bật/tắt audit. Ví dụ workload:

```sql
DO $$
BEGIN
    FOR i IN 1..100 LOOP
        EXECUTE format('CREATE TABLE hotel.bench_%s (id integer)', i);
        EXECUTE format('DROP TABLE hotel.bench_%s', i);
    END LOOP;
END;
$$;
```

Tắt cả hai audit trigger để có baseline rồi bật lại; giữ các guard khác không đổi. Thực hiện warm-up, ghi median/p95 từ nhiều lần chạy độc lập, theo dõi WAL và kích thước log. Không so sánh một lần chạy duy nhất hay suy ra latency production từ lab. EXPLAIN ANALYZE không áp dụng trực tiếp cho DDL như ALTER TABLE.

## 12. Flyway và production architecture

```mermaid
flowchart LR
    A[Git migration] --> B[CI staging tests]
    B --> C[Migration role]
    C --> D[PostgreSQL writer]
    D --> E[DDL guard]
    D --> F[Transactional audit]
    D --> G[Server logs / pgAudit]
    G --> H[External log storage]
```

- Application role chỉ được cấp quyền DML cần thiết, không sở hữu bảng nghiệp vụ.
- Migration role riêng có quyền thay đổi schema cần thiết; không dùng superuser cho mọi migration.
- DBA quản lý Event Trigger bằng migration quản trị riêng có review.
- Audit transaction ghi nhận thay đổi đã commit; log bên ngoài bổ sung lịch sử lỗi và thao tác bị từ chối.
- Với DDL transactional, cấu hình lock_timeout và statement_timeout theo SLO; CREATE INDEX CONCURRENTLY cần quy trình riêng ngoài transaction block.
- Không thực hiện HTTP call trong Event Trigger; nếu cần thông báo, xử lý bất đồng bộ ngoài transaction.

## 13. Aurora PostgreSQL

Aurora không cấp native superuser cho khách hàng. AWS có ví dụ Event Trigger trong delegated extension support; khả năng tạo và quyền thực thi cần kiểm tra trên engine/version thực tế, không suy luận từ self-managed.

```sql
SELECT version();
SELECT current_user, rolsuper FROM pg_roles WHERE rolname = current_user;
SELECT pg_has_role(current_user, 'rds_superuser', 'MEMBER');
SELECT name, setting, context FROM pg_settings WHERE name = 'event_triggers';
```

Chỉ chạy truy vấn rds_superuser trên RDS/Aurora. Kiểm thử trên staging writer hoặc clone; kiểm tra hành vi failover và quyền trên từng database. Không giả định có thể truy cập host hoặc single-user mode. Với hệ thống Spring Boot và AWS Batch, tránh cấp quyền quản trị cho runtime role. Export PostgreSQL log sang CloudWatch nếu cần và thiết kế retention/cost phù hợp.

## 14. Runbook xử lý sự cố

| Hiện tượng | Kiểm tra | Hành động |
| --- | --- | --- |
| Migration báo protected object | SQLSTATE, object identity, trigger inventory | Review migration, không tắt guard tùy tiện |
| Permission denied trên audit table | Function owner, SECURITY DEFINER, ACL | Sửa least privilege |
| DDL chậm | pg_stat_activity, blockers, audit growth | Xác định lock và chi phí audit |
| Không thấy audit row | Rollback, event/tag, trigger enabled | Kiểm tra server log và transaction |
| Helper function báo lỗi | Event context | Gọi helper đúng event |
| Login thất bại | Login trigger, server logs | Dùng recovery đã kiểm thử |

!!! danger "Break-glass"

    Nếu trigger lỗi, dùng phiên DBA đang kết nối để disable đúng trigger hoặc DROP EVENT TRIGGER. Ghi lại lý do, thời gian và người phê duyệt. Với self-managed, kiểm tra `event_triggers` có được hỗ trợ và quyền đặt hay không; tùy phiên bản có thể kết nối với tham số này tắt hoặc dùng single-user mode để phục hồi. Với Aurora, dùng cơ chế được AWS hỗ trợ và liên hệ AWS Support nếu bị lockout. Không giả định có quyền restart với cấu hình tùy ý.

## 15. Production checklist

- [ ] Xác nhận version, firing matrix và quyền tạo trigger.
- [ ] Tách application, migration và governance owner roles.
- [ ] Khóa schema, định danh đầy đủ object, cố định search_path cho SECURITY DEFINER.
- [ ] Kiểm thử DDL thành công, lỗi, rollback, CASCADE, rename và các đường bypass.
- [ ] Kiểm thử extension upgrade, pg_restore, migration đồng thời.
- [ ] Đo overhead, lock wait, WAL, dung lượng và retention.
- [ ] Xác định fail-open/fail-closed theo policy; không nuốt lỗi audit tùy tiện.
- [ ] Có recovery plan và phiên DBA dự phòng.
- [ ] Kiểm thử trên staging trước production.

## 16. Cleanup

!!! danger "Chỉ dành cho database lab"

    Xóa trigger trước schema để guard không chặn cleanup. Không sử dụng CASCADE trên schema production chưa kiểm tra dependency.

```sql
DROP EVENT TRIGGER IF EXISTS et_log_login;
DROP EVENT TRIGGER IF EXISTS et_guard_drop;
DROP EVENT TRIGGER IF EXISTS et_audit_drop;
DROP EVENT TRIGGER IF EXISTS et_warn_rewrite;
DROP EVENT TRIGGER IF EXISTS et_log_ddl_start;
DROP EVENT TRIGGER IF EXISTS et_ddl_audit;
DROP SCHEMA governance CASCADE;
DROP SCHEMA hotel CASCADE;
\c postgres
DROP DATABASE event_trigger_lab;
```

## 17. Takeaway

!!! success "Ghi nhớ"

    Event Trigger phù hợp để quản trị DDL, không thay thế DML Trigger, phân quyền hoặc audit bên ngoài. Command-end không phải commit. sql_drop nhận diện object mất trực tiếp lẫn gián tiếp. table_rewrite giúp cảnh báo migration nhưng không bao phủ mọi rewrite. Login trigger cần kiểm soát đặc biệt vì nguy cơ lockout.

## 18. Cấu hình Material for MkDocs

Gộp các extension sau vào `mkdocs.yml` hiện tại (không tạo khóa markdown_extensions trùng):

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - tables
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

Admonition và content tab phải thụt 4 dấu cách, có dòng trống trước nội dung. Nếu cần nút tải trên website, copy bản Markdown vào `docs/downloads/postgresql-event-triggers.md` hoặc thư mục static được cấu hình và dùng link tương đối phù hợp; lưu ý MkDocs có thể render file .md thành HTML, nên cấu hình static download hoặc dùng file ZIP nếu cần tải nguyên bản.

## 19. Tài liệu tham khảo

- [PostgreSQL 18 – Event Triggers](https://www.postgresql.org/docs/18/event-triggers.html)
- [PostgreSQL 18 – Event Trigger Behavior](https://www.postgresql.org/docs/18/event-trigger-definition.html)
- [PostgreSQL 18 – CREATE EVENT TRIGGER](https://www.postgresql.org/docs/18/sql-createeventtrigger.html)
- [PostgreSQL 18 – Helper Functions](https://www.postgresql.org/docs/18/functions-event-triggers.html)
- [PostgreSQL 16 – Event Trigger Behavior](https://www.postgresql.org/docs/16/event-trigger-definition.html)
- [AWS – rds_superuser](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.Roles.rds_superuser.html)
- [AWS – Delegated Extension Support](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora_delegated_ext.html)
- [Material for MkDocs – Reference](https://squidfunk.github.io/mkdocs-material/reference/)

!!! note "Phạm vi kiểm chứng"

    Ví dụ dựa trên tài liệu chính thức; chưa chạy SQL trên PostgreSQL/Aurora. Kết quả mô tả là kỳ vọng của lab, không phải benchmark đã đo.
