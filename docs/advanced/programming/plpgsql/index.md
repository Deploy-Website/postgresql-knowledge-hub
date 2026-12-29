---
title: Procedural Languages & PL/pgSQL
description: Lập trình thủ tục PostgreSQL, transaction, dynamic SQL, bảo mật và tối ưu production.
---

# Procedural Languages & PL/pgSQL

!!! abstract "Mục tiêu"

    Hiểu cơ chế PL/pgSQL, viết function và procedure an toàn, xử lý lỗi và transaction đúng cách, tối ưu SQL theo tập dữ liệu và quản lý triển khai trong Spring Boot, Flyway, Aurora PostgreSQL.

## 1. Bản chất và kiến trúc

SQL mô tả **kết quả cần đạt**; PL/pgSQL bổ sung khả năng mô tả **trình tự xử lý** như khai báo biến, rẽ nhánh, vòng lặp và xử lý lỗi. PL/pgSQL có sẵn mặc định trong PostgreSQL. Các procedural language khác cần được cài đặt và cấp quyền phù hợp.

| Ngôn ngữ | Vai trò | Ứng dụng |
| --- | --- | --- |
| SQL | Khai báo | Query, aggregation, set-based DML |
| PL/pgSQL | Thủ tục | Function, procedure, trigger |
| PL/Python | Thủ tục không trusted trong bản phân phối chuẩn | Logic Python chuyên biệt |
| PL/Perl, PL/Tcl | Thủ tục | Xử lý văn bản, tích hợp chuyên biệt |
| C | Native code, không phải PL thông thường | Extension cấp thấp |

```sql
SELECT lanname, lanpltrusted
FROM pg_catalog.pg_language
WHERE lanispl;
```

```mermaid
flowchart TD
    A[Application] --> B[SELECT function hoặc CALL procedure]
    B --> C[PL/pgSQL handler]
    C --> D[Control flow và biến]
    D --> E[SQL executor qua SPI]
    E --> F[Tables và indexes]
    F --> D
    D --> G[Result hoặc exception]
```

SQL tĩnh bên trong PL/pgSQL có thể tái sử dụng prepared statement và execution plan. Dynamic SQL dùng `EXECUTE` được lập kế hoạch lại mỗi lần. Giảm network round-trip không đồng nghĩa với giảm số câu SQL thực thi hoặc thời gian giữ lock.

## 2. Function, Procedure và DO

| Tiêu chí | Function | Procedure | DO |
| --- | --- | --- | --- |
| Khởi tạo | CREATE FUNCTION | CREATE PROCEDURE | Anonymous block |
| Gọi | SELECT hoặc biểu thức SQL | CALL | DO |
| Kết quả | Scalar, record, tập dòng, void | OUT/INOUT nếu khai báo | Không |
| COMMIT/ROLLBACK | Không | Có điều kiện | Có điều kiện |
| Tái sử dụng | Có | Có | Không |

=== "SQL Function"

    ```sql
    CREATE FUNCTION public.lab_double(p_value integer)
    RETURNS bigint LANGUAGE sql IMMUTABLE STRICT
    AS $$ SELECT p_value::bigint * 2 $$;
    ```

=== "PL/pgSQL Function"

    ```sql
    CREATE FUNCTION public.lab_double_pl(p_value integer)
    RETURNS bigint LANGUAGE plpgsql IMMUTABLE STRICT
    AS $$
    BEGIN
        RETURN p_value::bigint * 2;
    END;
    $$;
    ```

=== "DO Block"

    ```sql
    DO $$
    BEGIN
        RAISE NOTICE 'Database: %', current_database();
    END;
    $$;
    ```

!!! tip "Chọn công cụ đơn giản nhất"

    Nếu một biểu thức hoặc một câu SQL đã đáp ứng yêu cầu, ưu tiên SQL trực tiếp hoặc LANGUAGE sql. Dùng PL/pgSQL khi cần control flow thật sự. DO phù hợp với tác vụ quản trị một lần, không phải API nghiệp vụ lâu dài.

## 3. Chuẩn bị bài lab Hotel Channel Manager

!!! danger "Chỉ thực hành trong database riêng"

    Tạo database thử nghiệm mới. Không chạy cleanup hoặc benchmark trên production. Các ví dụ dùng PostgreSQL 16–18 và role có quyền tạo schema. Không cần superuser cho phần nghiệp vụ chính.

```sql
CREATE SCHEMA pl_lab;

CREATE TABLE pl_lab.inventory (
    hotel_id bigint NOT NULL,
    stay_date date NOT NULL,
    available integer NOT NULL CHECK (available >= 0),
    updated_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (hotel_id, stay_date)
);

CREATE TABLE pl_lab.inventory_audit (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    hotel_id bigint NOT NULL,
    stay_date date NOT NULL,
    quantity integer NOT NULL CHECK (quantity > 0),
    remaining integer NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);

INSERT INTO pl_lab.inventory (hotel_id, stay_date, available)
VALUES (101, DATE '2027-01-01', 10),
       (101, DATE '2027-01-02', 20);
```

## 4. Cấu trúc block, biến và kiểu dữ liệu

```sql
DO $$
DECLARE
    v_hotel_id bigint := 101;
    v_available pl_lab.inventory.available%TYPE;
    v_inventory pl_lab.inventory%ROWTYPE;
    v_record record;
BEGIN
    SELECT i.* INTO STRICT v_inventory
    FROM pl_lab.inventory AS i
    WHERE i.hotel_id = v_hotel_id
      AND i.stay_date = DATE '2027-01-01';

    v_available := v_inventory.available;
    SELECT count(*) AS total INTO v_record FROM pl_lab.inventory;
    RAISE NOTICE 'Available: %, total: %', v_available, v_record.total;
END;
$$;
```

| Thành phần | Ý nghĩa |
| --- | --- |
| DECLARE | Khai báo biến, constant, cursor |
| BEGIN / END | Nhóm statement; không mở transaction |
| := | Gán giá trị |
| %TYPE | Kiểu dữ liệu theo cột hoặc biến |
| %ROWTYPE | Kiểu composite theo bảng |
| record | Kiểu dòng linh hoạt, được xác định khi gán |
| EXCEPTION | Xử lý lỗi trong block |

Dùng `p_` cho parameter, `v_` cho local variable và alias cho cột để tránh tên mơ hồ. Không dựa vào việc thay đổi `plpgsql.variable_conflict` toàn server để sửa code.

## 5. SELECT INTO, FOUND và GET DIAGNOSTICS

```sql
DO $$
DECLARE
    v_available integer;
    v_count bigint;
BEGIN
    SELECT i.available INTO v_available
    FROM pl_lab.inventory i
    WHERE i.hotel_id = 999 AND i.stay_date = DATE '2027-01-01';

    IF NOT FOUND THEN
        RAISE NOTICE 'Inventory not found';
    END IF;

    UPDATE pl_lab.inventory SET updated_at = now()
    WHERE hotel_id = 101;
    GET DIAGNOSTICS v_count = ROW_COUNT;
    RAISE NOTICE 'Updated rows: %', v_count;
END;
$$;
```

`SELECT INTO` không STRICT lấy dòng đầu tiên (không xác định nếu thiếu ORDER BY) hoặc gán NULL nếu không có dòng. `INTO STRICT` yêu cầu chính xác một dòng: `NO_DATA_FOUND` (P0002), `TOO_MANY_ROWS` (P0003). Trong PL/pgSQL, SELECT INTO gán biến, không tạo bảng; dùng CREATE TABLE AS nếu cần tạo bảng.

!!! warning "FOUND có thể bị ghi đè"

    Kiểm tra FOUND ngay sau statement liên quan. Dynamic EXECUTE không cập nhật FOUND; dùng GET DIAGNOSTICS ... ROW_COUNT. SELECT count(*) luôn trả về một dòng kể cả khi không có bản ghi khớp.

Dùng `PERFORM` khi gọi function hoặc chạy query mà không cần kết quả; SELECT trả dòng phải có đích nhận dữ liệu trong PL/pgSQL.

## 6. Control flow và trả kết quả

```sql
CREATE FUNCTION pl_lab.stock_status(p_quantity integer)
RETURNS text LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
    IF p_quantity IS NULL THEN
        RETURN 'UNKNOWN';
    ELSIF p_quantity <= 0 THEN
        RETURN 'SOLD_OUT';
    ELSIF p_quantity <= 3 THEN
        RETURN 'LOW';
    ELSE
        RETURN 'AVAILABLE';
    END IF;
END;
$$;
```

Các cấu trúc khác: CASE, LOOP, WHILE, FOR theo khoảng số, FOR theo query, FOREACH theo array, EXIT và CONTINUE. Dùng vòng lặp cho orchestration theo schema hoặc chunk, không dùng cho DML từng dòng nếu SQL theo tập xử lý được.

```sql
CREATE FUNCTION pl_lab.list_inventory(p_hotel_id bigint)
RETURNS TABLE (stay_date date, available integer)
LANGUAGE plpgsql STABLE AS $$
BEGIN
    RETURN QUERY
    SELECT i.stay_date, i.available
    FROM pl_lab.inventory i
    WHERE i.hotel_id = p_hotel_id;
END;
$$;

SELECT * FROM pl_lab.list_inventory(101) ORDER BY stay_date;
```

`RETURN NEXT` thêm dòng, `RETURN QUERY` thêm tập dòng vào kết quả; không thoát function ngay. PL/pgSQL hiện materialize tập kết quả trước khi trả về, có thể spill ra đĩa theo work_mem. Với export rất lớn, cân nhắc query trực tiếp và streaming phía client.

## 7. Production use case: đặt tồn phòng nguyên tử

Không đọc available về Java rồi ghi lại số lượng mới vì hai request có thể đọc cùng giá trị và gây lost update. Dùng UPDATE có điều kiện và RETURNING.

```sql title="reserve_inventory.sql"
CREATE FUNCTION pl_lab.reserve_inventory(
    p_hotel_id bigint,
    p_stay_date date,
    p_quantity integer
)
RETURNS integer
LANGUAGE plpgsql VOLATILE SECURITY INVOKER
AS $$
DECLARE
    v_remaining integer;
BEGIN
    IF p_hotel_id IS NULL OR p_stay_date IS NULL
       OR p_quantity IS NULL OR p_quantity <= 0 THEN
        RAISE EXCEPTION USING
            ERRCODE = '22023',
            MESSAGE = 'Invalid reservation input';
    END IF;

    UPDATE pl_lab.inventory AS i
    SET available = i.available - p_quantity,
        updated_at = clock_timestamp()
    WHERE i.hotel_id = p_hotel_id
      AND i.stay_date = p_stay_date
      AND i.available >= p_quantity
    RETURNING i.available INTO v_remaining;

    IF NOT FOUND THEN
        RAISE EXCEPTION USING
            ERRCODE = 'P1001',
            MESSAGE = 'Inventory unavailable';
    END IF;

    INSERT INTO pl_lab.inventory_audit
        (hotel_id, stay_date, quantity, remaining)
    VALUES (p_hotel_id, p_stay_date, p_quantity, v_remaining);

    RETURN v_remaining;
END;
$$;
```

```sql
BEGIN;
SELECT pl_lab.reserve_inventory(101, DATE '2027-01-01', 3);
-- Dự kiến: 7
SELECT * FROM pl_lab.inventory_audit;
ROLLBACK;
-- Tồn phòng trở về 10; audit cũng rollback.
```

```mermaid
flowchart TD
    A[Validate input] --> B[Conditional UPDATE RETURNING]
    B --> C{Updated one row?}
    C -- No --> D[Raise P1001]
    C -- Yes --> E[Insert audit]
    E --> F[Return remaining]
    F --> G[Caller commits or rolls back]
```

### Kiểm thử concurrency qua hai phiên

=== "Session A"

    ```sql
    BEGIN ISOLATION LEVEL READ COMMITTED;
    SELECT pl_lab.reserve_inventory(101, DATE '2027-01-01', 7);
    -- Giữ transaction mở, còn 3 phòng.
    -- Sau khi Session B bắt đầu chờ:
    COMMIT;
    ```

=== "Session B"

    ```sql
    BEGIN ISOLATION LEVEL READ COMMITTED;
    SELECT pl_lab.reserve_inventory(101, DATE '2027-01-01', 5);
    -- Chờ Session A, sau đó dự kiến lỗi P1001.
    ROLLBACK;
    ```

Sau khi A commit, UPDATE của B ở READ COMMITTED đánh giá lại điều kiện trên phiên bản dòng mới. Với REPEATABLE READ hoặc SERIALIZABLE có thể phát sinh 40001 và cần retry transaction. Khôi phục dữ liệu lab nếu cần chạy lại:

```sql
UPDATE pl_lab.inventory SET available = 10
WHERE hotel_id = 101 AND stay_date = DATE '2027-01-01';
```

Với khóa chính B-tree, tìm một dòng thường có chi phí tìm kiếm logarithmic theo số entry, cộng chi phí ghi heap/index/WAL và chờ lock. Không thể khẳng định latency O(1). Atomic UPDATE không đảm bảo idempotency: nếu client retry sau khi mất phản hồi commit, cần request ID duy nhất và cơ chế ghi nhận kết quả trong cùng transaction để tránh trừ tồn hai lần.

## 8. Exception và SQLSTATE

```sql
DO $$
DECLARE
    v_state text;
    v_message text;
BEGIN
    BEGIN
        PERFORM pl_lab.reserve_inventory(101, DATE '2027-01-01', 999);
    EXCEPTION WHEN SQLSTATE 'P1001' THEN
        GET STACKED DIAGNOSTICS
            v_state = RETURNED_SQLSTATE,
            v_message = MESSAGE_TEXT;
        RAISE NOTICE 'Expected business error: % %', v_state, v_message;
    END;
END;
$$;
```

| SQLSTATE | Ý nghĩa | Xử lý |
| --- | --- | --- |
| 23505 | Unique violation | Kiểm tra idempotency hoặc conflict |
| 23503 | Foreign key violation | Sửa tham chiếu |
| 22023 | Invalid parameter | Không retry vô điều kiện |
| 40001 | Serialization failure | Retry toàn transaction |
| 40P01 | Deadlock detected | Retry toàn transaction với backoff |
| 55P03 | Lock not available | Đánh giá timeout và retry policy |
| P1001 | Mã nghiệp vụ minh họa | Trả lỗi hết tồn/không có tồn |

Block có EXCEPTION tạo subtransaction: thay đổi database trong block bị rollback khi lỗi được bắt, còn biến local giữ giá trị tại thời điểm lỗi. Không dùng EXCEPTION cho control flow phổ biến nếu có ON CONFLICT hoặc điều kiện SQL thay thế. `RAISE;` trong handler ném lại lỗi gốc. Không nuốt lỗi bằng WHEN OTHERS THEN NULL; OTHERS cũng không bắt QUERY_CANCELED và ASSERT_FAILURE theo mặc định.

!!! warning "Audit lỗi không tự tồn tại sau rollback"

    INSERT log trong cùng transaction có thể bị rollback. Dùng server logging hoặc observability bên ngoài transaction khi cần lưu vết thất bại; tránh ghi dữ liệu nhạy cảm.

## 9. Procedure và Transaction Management

```sql
CREATE TABLE pl_lab.sync_log (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE PROCEDURE pl_lab.purge_sync_log(p_cutoff timestamptz, p_batch integer)
LANGUAGE plpgsql AS $$
DECLARE
    v_count bigint;
BEGIN
    IF p_cutoff IS NULL OR p_batch IS NULL OR p_batch <= 0 THEN
        RAISE EXCEPTION USING ERRCODE = '22023', MESSAGE = 'Invalid purge parameters';
    END IF;
    LOOP
        WITH candidates AS (
            SELECT id FROM pl_lab.sync_log
            WHERE created_at < p_cutoff
            ORDER BY id LIMIT p_batch
            FOR UPDATE
        )
        DELETE FROM pl_lab.sync_log l USING candidates c
        WHERE l.id = c.id;
        GET DIAGNOSTICS v_count = ROW_COUNT;
        COMMIT;
        EXIT WHEN v_count = 0;
    END LOOP;
END;
$$;

INSERT INTO pl_lab.sync_log(created_at)
SELECT now() - interval '90 days' FROM generate_series(1, 1000);
-- psql autocommit, không BEGIN bao quanh CALL:
CALL pl_lab.purge_sync_log(now() - interval '30 days', 100);
```

COMMIT/ROLLBACK chỉ khả dụng trong CALL/DO ở ngữ cảnh cho phép transaction control (top-level hoặc chuỗi CALL/DO không có lời gọi SQL trung gian). Không dùng bên trong block có EXCEPTION, procedure SECURITY DEFINER hoặc procedure có SET clause. PostgreSQL tự bắt đầu transaction mới sau COMMIT trong procedure. Không chạy CALL này bên trong Spring @Transactional hoặc migration có transaction bao quanh.

!!! danger "Partial commit"

    Mỗi batch đã commit sẽ không thể rollback bằng lỗi của batch tiếp theo. Cần checkpoint, khả năng chạy lại, giám sát tiến độ, cutoff cố định và giới hạn thời gian chạy. Nếu cần tính nguyên tử toàn bộ, để caller quản lý transaction và không COMMIT trong procedure. Với bảng rất lớn, benchmark index phục vụ cutoff và cân nhắc partition retention thay vì DELETE hàng loạt.

## 10. Dynamic SQL và multi-tenant schema

```sql
CREATE FUNCTION pl_lab.count_inventory(
    p_schema text, p_hotel_id bigint
) RETURNS bigint LANGUAGE plpgsql STABLE SECURITY INVOKER AS $$
DECLARE
    v_count bigint;
BEGIN
    -- Allowlist minh họa; production cần kiểm tra tenant authorization.
    IF p_schema IS DISTINCT FROM 'pl_lab' THEN
        RAISE EXCEPTION USING ERRCODE = '22023', MESSAGE = 'Schema not allowed';
    END IF;
    EXECUTE format('SELECT count(*) FROM %I.inventory WHERE hotel_id = $1', p_schema)
        INTO v_count USING p_hotel_id;
    RETURN v_count;
END;
$$;

SELECT pl_lab.count_inventory('pl_lab', 101);
```

| Cơ chế | Sử dụng |
| --- | --- |
| format('%I', identifier) | Tên schema, table, column |
| format('%L', value) | Literal khi không thể bind parameter |
| EXECUTE ... USING | Giá trị trong câu SQL hỗ trợ parameter |
| %s | Chèn text thô, chỉ dùng với chuỗi đã kiểm soát |

!!! danger "SQL injection và tenant isolation"

    Không nối trực tiếp input vào SQL. Quote identifier chỉ ngăn lỗi cú pháp/injection, không chứng minh quyền truy cập tenant. Kiểm tra authorization độc lập. Không dùng SECURITY DEFINER để cho phép caller chọn tùy ý schema/table. Utility DDL thường cần format identifier/literal thay vì USING.

## 11. Function volatility và execution plan

| Thuộc tính | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| IMMUTABLE | Kết quả chỉ phụ thuộc input | Tính toán thuần túy |
| STABLE | Kết quả ổn định trong một statement, không ghi DB | Đọc cấu hình/bảng |
| VOLATILE | Có thể thay đổi mỗi lần, có thể ghi DB | reserve_inventory |

Không khai báo IMMUTABLE cho function đọc dữ liệu thay đổi hoặc phụ thuộc timezone/configuration. Planner có thể tính trước IMMUTABLE expression và tái sử dụng kết quả. `STRICT` khiến function không chạy khi có input NULL; không dùng nếu cần chủ động báo lỗi NULL. `PARALLEL SAFE` chỉ khai báo khi đã xác minh mọi thao tác an toàn; mặc định function do người dùng định nghĩa là PARALLEL UNSAFE.

SQL tĩnh có thể dùng custom hoặc generic plan. Nếu tenant lớn và nhỏ có phân bố dữ liệu khác nhau, generic plan có thể không phù hợp với một số tenant. Đo bằng EXPLAIN và nested statement monitoring; thử `SET LOCAL plan_cache_mode = force_custom_plan` trong transaction kiểm thử, không áp dụng global theo cảm tính. EXECUTE luôn replanning, có lợi khi plan nhạy với input nhưng tăng planning overhead.

## 12. Security: INVOKER và DEFINER

Mặc định SECURITY INVOKER chạy với quyền caller. SECURITY DEFINER chạy với quyền owner function. Chỉ dùng khi cần cấp API hạn chế thay cho quyền trực tiếp trên bảng.

```sql
BEGIN;
CREATE FUNCTION pl_lab.inventory_total()
RETURNS bigint LANGUAGE sql STABLE SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$ SELECT count(*) FROM pl_lab.inventory $$;
REVOKE ALL ON FUNCTION pl_lab.inventory_total() FROM PUBLIC;
-- Sau khi DBA tạo role inventory_reader:
-- GRANT EXECUTE ON FUNCTION pl_lab.inventory_total() TO inventory_reader;
COMMIT;
```

Owner nên là role chuyên biệt có quyền tối thiểu, không phải superuser. Schema chứa object phải không cho untrusted users tạo object; luôn qualify tên bảng. Tạo function và revoke PUBLIC trong cùng transaction để tránh khoảng thời gian quyền mở. Kiểm tra RLS: owner có thể bypass RLS trừ trường hợp phù hợp với FORCE RLS; role BYPASSRLS cũng là rủi ro. Không tin caller-controlled GUC như chứng cứ nhận dạng tenant.

## 13. Tối ưu bulk processing: set-based trước loop

```sql
CREATE TABLE pl_lab.bulk_demo (
    id bigint PRIMARY KEY,
    value integer NOT NULL
);
INSERT INTO pl_lab.bulk_demo SELECT i, 0 FROM generate_series(1, 100000) i;
ANALYZE pl_lab.bulk_demo;
```

=== "Row-by-row (baseline)"

    ```sql
    BEGIN;
    DO $$
    DECLARE v_id bigint;
    BEGIN
        FOR v_id IN SELECT id FROM pl_lab.bulk_demo LOOP
            UPDATE pl_lab.bulk_demo SET value = value + 1 WHERE id = v_id;
        END LOOP;
    END;
    $$;
    ROLLBACK;
    ```

=== "Set-based (ưu tiên)"

    ```sql
    BEGIN;
    EXPLAIN (ANALYZE, BUFFERS, WAL)
    UPDATE pl_lab.bulk_demo SET value = value + 1;
    ROLLBACK;
    ```

Bật `\timing on` trong psql để đo cả hai phương án. Loop thực thi N câu UPDATE và thường N lần tìm index; set-based dùng một statement và có thể scan tuần tự, nhưng vẫn sửa N dòng và tạo WAL. Không so sánh trực tiếp thời gian EXPLAIN với timing của DO mà bỏ qua instrumentation. Lặp nhiều lần trên dữ liệu tương đương, đổi thứ tự chạy, ghi nhận cache, bloat và WAL; tốt nhất reset bảng giữa các lượt. ROLLBACK không xóa chi phí WAL, I/O hay dead tuples đã tạo.

| Chỉ số cần ghi nhận | Row-by-row | Set-based |
| --- | --- | --- |
| Số UPDATE | 100000 | 1 |
| Wall time | Tự đo | Tự đo |
| WAL bytes | Tự đo | Tự đo |
| Buffer hits/reads | Tự đo | Tự đo |
| CPU, lock duration | Tự đo | Tự đo |

## 14. Monitoring và troubleshooting

```sql
SHOW track_functions;
SELECT schemaname, funcname, calls, total_time, self_time
FROM pg_stat_user_functions
ORDER BY total_time DESC;
```

`track_functions = pl` theo dõi procedural functions; cấu hình quyền/parameter group tùy môi trường. total_time bao gồm thời gian function gọi function khác, self_time loại phần đó. Các SQL function được inline có thể không xuất hiện. `pg_stat_statements.track = all` hỗ trợ thống kê nested statements nếu module đã được cấu hình. auto_explain có `log_nested_statements` để xem plan bên trong function; dùng sampling và threshold hợp lý, tránh log quá mức hoặc lộ parameter.

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       clock_timestamp() - xact_start AS xact_age,
       pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database() AND xact_start IS NOT NULL;
```

??? info "Các lỗi thường gặp"

    | Lỗi | Nguyên nhân / xử lý |
    | --- | --- |
    | query has no destination for result data | Dùng INTO, PERFORM hoặc RETURN QUERY |
    | column reference is ambiguous | Alias cột, prefix biến |
    | invalid transaction termination | Kiểm tra CALL, transaction của caller và EXCEPTION |
    | permission denied | Kiểm tra EXECUTE, schema USAGE, table privileges và role |
    | cached plan must not change result type | Kiểm tra thay đổi kiểu kết quả và prepared statement phía client; reconnect/reprepare khi phù hợp |
    | latency tăng | Kiểm tra nested plan, lock, input skew, loop và I/O |

## 15. Spring Boot, Flyway và Aurora

Spring service nên giữ orchestration, gọi HTTP, authorization và workflow bên ngoài database. Function thực hiện thao tác dữ liệu ngắn và nguyên tử. Ví dụ Spring JDBC (giả định JdbcTemplate đã inject):

```java
@Transactional
public int reserve(long hotelId, LocalDate stayDate, int quantity) {
    return jdbcTemplate.queryForObject(
        "select pl_lab.reserve_inventory(?, ?, ?)",
        Integer.class, hotelId, java.sql.Date.valueOf(stayDate), quantity);
}
```

Không bắt rồi bỏ qua DataAccessException trong cùng transaction. Map SQLSTATE nghiệp vụ sang response phù hợp ở tầng ngoài transaction. Retry 40001/40P01 từ ngoài transaction đã thất bại, có backoff/jitter và idempotency. Không dùng HTTP bên trong function; nếu cần phát sự kiện, dùng transactional outbox và worker idempotent.

Flyway: quản lý CREATE OR REPLACE FUNCTION qua versioned migration hoặc repeatable migration có chủ đích. Không thể đổi kiểu return hay kiểu input signature của function hiện hữu bằng CREATE OR REPLACE theo cách thay thế signature cũ; dùng API phiên bản mới hoặc migration dependency cẩn thận. Kiểm tra grants và owner sau deploy; tránh DROP CASCADE. Procedure tự COMMIT không được gọi trong migration transactional.

Aurora: PL/pgSQL có sẵn; kiểm tra procedural languages/extension khả dụng theo engine và quyền thực tế. Không giả định có quyền superuser hay truy cập filesystem. Gọi function ghi dữ liệu qua writer endpoint, theo dõi Database Insights/CloudWatch, lock waits và transaction duration. Không nhầm function chỉ đọc với quyền ghi; reader không phù hợp cho DML. Kiểm tra parameter group trước khi bật monitoring.

## 16. Production checklist

- [ ] Ưu tiên constraint, atomic SQL và set-based DML.
- [ ] Kiểm thử NULL, boundary, empty result và nhiều dòng.
- [ ] Kiểm thử concurrent requests và deadlock/serialization retry.
- [ ] Có idempotency cho tác vụ có thể retry sau commit không rõ kết quả.
- [ ] Không COMMIT trong function; xác định transaction owner rõ ràng.
- [ ] Dynamic SQL dùng format %I và USING; kiểm tra tenant authorization.
- [ ] Volatility, STRICT, parallel safety khai báo đúng.
- [ ] Kiểm soát EXECUTE, owner, search_path và RLS.
- [ ] Không gọi network service hoặc thực hiện loop DML không cần thiết.
- [ ] Benchmark staging, kiểm tra nested plan, WAL, lock và latency.
- [ ] Migration có version, dependency và rollback/forward-fix plan.
- [ ] Kiểm tra Aurora engine và parameter group thực tế.

## 17. Cleanup

!!! danger "Chỉ xóa đối tượng lab"

    Kiểm tra current_database() trước khi chạy. CASCADE sẽ xóa cả dependency liên quan.

```sql
DROP FUNCTION IF EXISTS public.lab_double(integer);
DROP FUNCTION IF EXISTS public.lab_double_pl(integer);
DROP SCHEMA pl_lab CASCADE;
```

!!! success "Takeaway"

    PL/pgSQL hữu ích nhất cho logic dữ liệu ngắn, nguyên tử và dùng chung. Hiệu năng phụ thuộc SQL bên trong, index, concurrency và execution plan; không chuyển toàn bộ business workflow từ application vào database.

## 18. Tài liệu tham khảo chính thức

- [PostgreSQL 18 — Procedural Languages](https://www.postgresql.org/docs/18/xplang.html)
- [PL/pgSQL Overview](https://www.postgresql.org/docs/18/plpgsql-overview.html)
- [Block Structure](https://www.postgresql.org/docs/18/plpgsql-structure.html)
- [Basic Statements](https://www.postgresql.org/docs/18/plpgsql-statements.html)
- [Control Structures](https://www.postgresql.org/docs/18/plpgsql-control-structures.html)
- [Transaction Management](https://www.postgresql.org/docs/18/plpgsql-transactions.html)
- [PL/pgSQL under the Hood](https://www.postgresql.org/docs/18/plpgsql-implementation.html)
- [CREATE FUNCTION](https://www.postgresql.org/docs/18/sql-createfunction.html)
- [auto_explain](https://www.postgresql.org/docs/18/auto-explain.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

Phạm vi: PostgreSQL 16–18. Các bài lab là kịch bản dự kiến, chưa chạy trên PostgreSQL; không có số liệu benchmark giả định.
