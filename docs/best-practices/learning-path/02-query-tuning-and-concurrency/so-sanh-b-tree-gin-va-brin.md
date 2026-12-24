---
title: So sánh B-Tree, GIN và BRIN
description: Lựa chọn index PostgreSQL theo workload production, thực hành SQL và đo hiệu năng.
---

# So sánh B-Tree, GIN và BRIN

## 1. Tổng quan

Index không phải là bản sao toàn bộ bảng mà là cấu trúc truy cập phụ trợ giúp PostgreSQL giảm lượng dữ liệu cần đọc. Mỗi loại index tối ưu cho một dạng truy vấn và phân bố dữ liệu khác nhau.

!!! abstract "Kiến thức trọng tâm"

    - **B-Tree:** tìm kiếm giá trị, khoảng giá trị, sắp xếp và ràng buộc duy nhất.
    - **GIN (Generalized Inverted Index):** tìm thành phần bên trong JSONB, array, văn bản và chuỗi với `pg_trgm`.
    - **BRIN (Block Range Index):** loại bỏ các vùng block không liên quan trên bảng lớn có tương quan giữa giá trị và vị trí vật lý.

Ví dụ trong hệ thống Hotel Channel Manager: tìm booking theo mã sử dụng B-Tree; tìm thuộc tính trong payload OTA sử dụng GIN; truy vấn lịch sử đồng bộ nhiều tháng có thể sử dụng BRIN.

## 2. Bảng so sánh

| Tiêu chí | B-Tree | GIN | BRIN |
| --- | --- | --- | --- |
| Cấu trúc | Cây cân bằng nhiều tầng | Chỉ mục đảo theo key | Tóm tắt nhóm block |
| Truy vấn điển hình | `=`, `<`, `>`, `BETWEEN`, `IN` | `@>`, `?`, `&&`, `@@` tùy operator class | Khoảng giá trị với operator class phù hợp |
| `ORDER BY` trực tiếp | Có, nếu phù hợp thứ tự index | Không | Không |
| Unique index | Có | Không | Không |
| Index-only scan | Có điều kiện | Không | Không |
| Dung lượng | Thường tăng theo số dòng | Phụ thuộc số key và posting list | Thường rất nhỏ |
| Chi phí ghi | Thường vừa phải | Có thể cao khi mỗi dòng chứa nhiều key | Thường thấp với dữ liệu append-only |
| Tương quan vật lý | Không bắt buộc | Không bắt buộc | Quan trọng với minmax |
| Scan phổ biến | Index Scan, Index Only Scan, Bitmap | Bitmap Index Scan | Bitmap Index Scan (lossy) |
| Workload | OLTP | Search, JSONB | Log, audit, time series |

!!! note "Không có index nhanh nhất cho mọi trường hợp"

    Planner có thể chọn Sequential Scan ngay cả khi tồn tại index. Quyết định phụ thuộc selectivity, thống kê, chi phí I/O, dữ liệu trong cache và số dòng cần trả về.

## 3. B-Tree — lựa chọn mặc định cho OLTP

### 3.1. Cơ chế hoạt động

```mermaid
flowchart TD
    R[Root page] --> A[Internal page: key nhỏ]
    R --> B[Internal page: key lớn]
    A --> L1[Leaf page: 1001, 1002]
    A --> L2[Leaf page: 1003, 1004]
    B --> L3[Leaf page: 2001, 2002]
    L2 --> H[Heap tuple references]
```

Các page lá lưu key theo thứ tự và tham chiếu đến tuple trong heap. Việc tìm một key có chi phí lý thuyết xấp xỉ O(log N); truy vấn trả về K kết quả còn phải đọc các mục phù hợp và có thể truy cập heap. Không thể suy ra latency thực tế chỉ từ Big-O.

### 3.2. Ứng dụng production: booking theo khách sạn

```sql title="Schema minh họa"
CREATE TABLE bookings (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    external_booking_id text NOT NULL,
    check_in date NOT NULL,
    status text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    UNIQUE (property_id, external_booking_id)
);
```

Primary key và unique constraint đã tự tạo index B-Tree; không tạo lại index trùng lặp.

=== "Composite index"

    ```sql
    CREATE INDEX CONCURRENTLY idx_bookings_property_checkin
        ON bookings (property_id, check_in);

    SELECT id, check_in, status
    FROM bookings
    WHERE property_id = 42
      AND check_in >= DATE '2027-01-01'
      AND check_in < DATE '2027-02-01'
    ORDER BY check_in;
    ```

    Đặt cột lọc bằng trước cột lọc khoảng là lựa chọn phù hợp với truy vấn này. Không áp dụng máy móc cho mọi workload.

=== "Top-N và covering index"

    ```sql
    CREATE INDEX CONCURRENTLY idx_bookings_recent
        ON bookings (property_id, created_at DESC, id DESC)
        INCLUDE (status);

    SELECT id, created_at, status
    FROM bookings
    WHERE property_id = 42
    ORDER BY created_at DESC, id DESC
    LIMIT 50;
    ```

    `INCLUDE` hỗ trợ khả năng index-only scan; PostgreSQL vẫn có thể phải đọc heap nếu visibility map chưa đánh dấu page all-visible.

=== "Partial index"

    ```sql
    CREATE INDEX CONCURRENTLY idx_bookings_pending
        ON bookings (property_id, created_at)
        WHERE status = 'PENDING';

    SELECT id
    FROM bookings
    WHERE property_id = 42 AND status = 'PENDING'
    ORDER BY created_at;
    ```

    Hữu ích nếu booking PENDING chỉ chiếm phần nhỏ. Predicate truy vấn phải suy ra được predicate index tại thời điểm lập kế hoạch; generic prepared plan có tham số status có thể không dùng được index này.

!!! tip "Best practice"

    Ưu tiên B-Tree cho khóa ngoại thường dùng khi JOIN hoặc khi xóa/cập nhật bản ghi được tham chiếu. PostgreSQL không tự tạo index trên cột tham chiếu của foreign key.

## 4. GIN — tìm kiếm bên trong dữ liệu phức hợp

### 4.1. Cơ chế hoạt động

```mermaid
flowchart LR
    A[Row 101: wifi, pool] --> W[wifi]
    B[Row 102: wifi, parking] --> W
    A --> P[pool]
    B --> K[parking]
    W --> L[Posting list: 101, 102]
    P --> M[Posting list: 101]
    K --> N[Posting list: 102]
```

GIN trích xuất nhiều key từ một giá trị và lưu danh sách tham chiếu đến các tuple chứa key đó. Posting tree có thể được dùng khi danh sách lớn. Chi phí phụ thuộc số key, số kết quả và phép kết hợp posting list, không có một công thức Big-O đơn giản đại diện mọi truy vấn GIN.

### 4.2. JSONB: payload đồng bộ OTA/PMS

```sql
CREATE TABLE ota_events (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload jsonb NOT NULL
);
```

=== "jsonb_ops — linh hoạt"

    ```sql
    CREATE INDEX CONCURRENTLY idx_ota_payload_ops
        ON ota_events USING gin (payload);

    SELECT id FROM ota_events
    WHERE payload ? 'errorCode';

    SELECT id FROM ota_events
    WHERE payload @> '{"provider":"BOOKING"}';
    ```

=== "jsonb_path_ops — chuyên biệt"

    ```sql
    CREATE INDEX CONCURRENTLY idx_ota_payload_path
        ON ota_events USING gin (payload jsonb_path_ops);

    SELECT id FROM ota_events
    WHERE payload @> '{"provider":"BOOKING"}';
    ```

    Thường nhỏ hơn và hiệu quả hơn cho containment có tính chọn lọc; không hỗ trợ các toán tử kiểm tra tồn tại key `?`, `?|`, `?&`.

| Operator | jsonb_ops | jsonb_path_ops |
| --- | --- | --- |
| `@>` | Có | Có |
| `?`, `?|`, `?&` | Có | Không |
| `@?`, `@@` | Có | Có |

!!! warning "Không tạo cả hai theo mặc định"

    Hai index trên là các phương án lựa chọn. `jsonb_path_ops` cũng không tạo entry cho cấu trúc không chứa giá trị như `{"a": {}}`; truy vấn containment dạng này có thể phải scan toàn index.

Nếu chỉ lọc một thuộc tính scalar cố định, expression B-Tree có thể tốt hơn GIN toàn payload:

```sql
CREATE INDEX CONCURRENTLY idx_ota_provider
    ON ota_events ((payload ->> 'provider'));

SELECT id FROM ota_events
WHERE payload ->> 'provider' = 'BOOKING';
```

### 4.3. Full-text search và tìm kiếm tên khách sạn

=== "Full-text search"

    ```sql
    CREATE TABLE hotels (
        id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
        name text NOT NULL,
        description text NOT NULL DEFAULT '',
        search_vector tsvector GENERATED ALWAYS AS (
            to_tsvector('simple', name || ' ' || description)
        ) STORED
    );
    CREATE INDEX idx_hotels_fts ON hotels USING gin (search_vector);

    SELECT id, name FROM hotels
    WHERE search_vector @@ plainto_tsquery('simple', 'hotel pool');
    ```

    `simple` là cấu hình minh họa, không phải bộ phân tích ngôn ngữ tối ưu cho tiếng Nhật hoặc tiếng Việt. Cần đánh giá tokenization theo ngôn ngữ thực tế.

=== "Substring search với pg_trgm"

    ```sql
    CREATE EXTENSION IF NOT EXISTS pg_trgm;
    CREATE INDEX CONCURRENTLY idx_hotels_name_trgm
        ON hotels USING gin (name gin_trgm_ops);

    SELECT id, name FROM hotels
    WHERE name ILIKE '%tokyo%';
    ```

    Trigram phù hợp tìm kiếm chuỗi con. Pattern quá ngắn hoặc không trích xuất được trigram hữu ích có thể dẫn đến scan kém hiệu quả. Kiểm tra quyền và hỗ trợ extension trên Aurora trước khi cài.

=== "Array"

    ```sql
    ALTER TABLE hotels ADD COLUMN amenities text[] NOT NULL DEFAULT '{}';
    CREATE INDEX CONCURRENTLY idx_hotels_amenities
        ON hotels USING gin (amenities);

    SELECT id, name FROM hotels
    WHERE amenities @> ARRAY['wifi', 'parking']::text[];
    ```

### 4.4. Chi phí ghi và pending list

GIN mặc định sử dụng `fastupdate = on`, gom các entry vào pending list trước khi hợp nhất vào cấu trúc chính. Điều này có thể giảm chi phí ghi trung bình nhưng truy vấn phải xét cả pending list và việc flush có thể gây latency spike.

```sql
SELECT relname, reloptions
FROM pg_class
WHERE oid = 'idx_ota_payload_ops'::regclass;

-- Tùy chọn chẩn đoán, cần extension và quyền thích hợp
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT * FROM pgstatginindex('idx_ota_payload_ops');
```

!!! caution "Tuning GIN"

    Theo dõi `pending_pages`, `pending_tuples`, autovacuum, WAL và p95/p99 latency. Không tắt fastupdate hoặc tăng gin_pending_list_limit một cách đại trà. Tắt fastupdate không tự dọn pending list cũ; `VACUUM` hoặc `gin_clean_pending_list` có thể thực hiện việc đó. Thực hiện bảo trì có kiểm soát.

## 5. BRIN — tối ưu bảng lịch sử quy mô lớn

### 5.1. Cơ chế hoạt động

```mermaid
flowchart TD
    Q[Query: ngày 10 đến 12] --> R1[Range 1: ngày 1 đến 5]
    Q --> R2[Range 2: ngày 6 đến 12]
    Q --> R3[Range 3: ngày 13 đến 20]
    R1 --> S1[Bỏ qua]
    R2 --> S2[Đọc heap và recheck]
    R3 --> S3[Bỏ qua]
```

BRIN minmax lưu min/max cho mỗi range của heap page. Nếu range có thể chứa giá trị cần tìm, toàn bộ page thuộc range đó được đưa vào bitmap để kiểm tra lại. Đây là cơ chế lossy, không phải tra cứu chính xác từng dòng.

Với P heap page và R = `pages_per_range`, số range xấp xỉ ceil(P/R). Ví dụ 1.280.000 page, R=128 tạo khoảng 10.000 range; đây là số range, không phải số byte index. BRIN không bảo đảm truy vấn O(log N).

### 5.2. Ứng dụng production: lịch sử đồng bộ tồn kho

```sql
CREATE TABLE sync_history (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    event_time timestamptz NOT NULL,
    status text NOT NULL,
    detail jsonb NOT NULL DEFAULT '{}'
);

CREATE INDEX CONCURRENTLY idx_sync_history_time_brin
    ON sync_history USING brin (event_time)
    WITH (pages_per_range = 128, autosummarize = on);

SELECT count(*)
FROM sync_history
WHERE event_time >= TIMESTAMPTZ '2026-12-01 00:00:00+09'
  AND event_time < TIMESTAMPTZ '2026-12-02 00:00:00+09';
```

Dùng khoảng nửa mở `[start, end)` để tránh trùng dữ liệu tại biên. Chọn timezone nghiệp vụ rõ ràng.

### 5.3. Kiểm tra tương quan vật lý

```sql
ANALYZE sync_history;
SELECT schemaname, tablename, attname, correlation
FROM pg_stats
WHERE schemaname = 'public'
  AND tablename = 'sync_history'
  AND attname = 'event_time';
```

| correlation | Nhận định sơ bộ |
| --- | --- |
| Gần +1 hoặc -1 | Tương quan mạnh, BRIN minmax đáng thử |
| Gần 0 | Dữ liệu vật lý xáo trộn, khả năng loại block thường thấp |

Không có ngưỡng correlation chính thức bảo đảm hiệu quả. Late-arriving events, backfill và outlier có thể làm rộng min/max của range.

### 5.4. Tuning pages_per_range

| Giá trị thử nghiệm | Đánh đổi |
| --- | --- |
| 32 | Nhiều summary hơn, có thể loại block chính xác hơn |
| 128 (mặc định) | Điểm bắt đầu hợp lý |
| 512 | Ít summary hơn, có thể đọc dư nhiều block |

```sql
-- Tổng hợp các range chưa được summarize; trả về số range xử lý
SELECT brin_summarize_new_values('idx_sync_history_time_brin'::regclass);
```

!!! note "BRIN không thay thế partitioning"

    Partitioning hỗ trợ pruning và quản lý vòng đời dữ liệu (drop/detach partition). BRIN hỗ trợ giảm đọc block trong bảng hoặc partition. Có thể phối hợp cả hai. Với truy vấn lấy 20 sự kiện mới nhất của một property, B-Tree `(property_id, event_time DESC)` thường phù hợp hơn.

## 6. Quy trình lựa chọn index

```mermaid
flowchart TD
    A[Phân tích WHERE và ORDER BY] --> B{Tìm phần tử hoặc văn bản?}
    B -->|Có| G[GIN với operator class phù hợp]
    B -->|Không| C{Cần unique, point lookup hoặc top-N?}
    C -->|Có| T[B-Tree]
    C -->|Không| D{Bảng lớn và giá trị tương quan vật lý?}
    D -->|Có| R[Thử BRIN và so sánh B-Tree]
    D -->|Không| T
    G --> E[EXPLAIN ANALYZE BUFFERS]
    T --> E
    R --> E
```

| Nghiệp vụ | Index đề xuất |
| --- | --- |
| Booking theo mã OTA và property | Unique B-Tree composite |
| Danh sách booking theo ngày | B-Tree `(property_id, check_in)` |
| Job pending | Partial B-Tree |
| JSONB metadata linh hoạt | GIN jsonb_ops |
| JSONB containment chủ yếu | GIN jsonb_path_ops |
| Tìm kiếm tên chứa chuỗi | GIN pg_trgm |
| Audit log theo thời gian | BRIN nếu tương quan tốt |
| Lịch sử sự kiện mới nhất từng property | B-Tree composite |

## 7. Lab: benchmark có thể tái lập

!!! danger "Chỉ chạy trên môi trường thử nghiệm"

    Lab tạo 1 triệu dòng và nhiều index, tiêu thụ CPU, RAM, disk và WAL. Không chạy trên production. Dùng database riêng và bảo đảm đủ dung lượng.

### 7.1. Tạo dữ liệu

```sql
CREATE SCHEMA index_lab;
CREATE TABLE index_lab.events (
    id bigint PRIMARY KEY,
    event_time timestamptz NOT NULL,
    payload jsonb NOT NULL
);

INSERT INTO index_lab.events
SELECT g,
       TIMESTAMPTZ '2026-01-01 00:00:00+00' + g * INTERVAL '1 minute',
       jsonb_build_object('provider', CASE WHEN g % 100 = 0
           THEN 'BOOKING' ELSE 'OTHER' END, 'property_id', g % 997)
FROM generate_series(1, 1000000) AS g;

VACUUM (ANALYZE) index_lab.events;
```

Dữ liệu được chèn theo thứ tự thời gian, tạo điều kiện thuận lợi cho BRIN. Không đại diện tất cả workload production.

### 7.2. Đo baseline

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM index_lab.events
WHERE event_time >= TIMESTAMPTZ '2026-06-01 00:00:00+00'
  AND event_time < TIMESTAMPTZ '2026-06-02 00:00:00+00';

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM index_lab.events
WHERE payload @> '{"provider":"BOOKING"}';
```

### 7.3. So sánh B-Tree và BRIN trên cùng truy vấn thời gian

=== "B-Tree"

    ```sql
    CREATE INDEX events_time_btree ON index_lab.events (event_time);
    EXPLAIN (ANALYZE, BUFFERS)
    SELECT count(*) FROM index_lab.events
    WHERE event_time >= TIMESTAMPTZ '2026-06-01 00:00:00+00'
      AND event_time < TIMESTAMPTZ '2026-06-02 00:00:00+00';
    SELECT pg_size_pretty(pg_relation_size('index_lab.events_time_btree'));
    DROP INDEX index_lab.events_time_btree;
    ```

=== "BRIN"

    ```sql
    CREATE INDEX events_time_brin ON index_lab.events USING brin (event_time);
    EXPLAIN (ANALYZE, BUFFERS)
    SELECT count(*) FROM index_lab.events
    WHERE event_time >= TIMESTAMPTZ '2026-06-01 00:00:00+00'
      AND event_time < TIMESTAMPTZ '2026-06-02 00:00:00+00';
    SELECT pg_size_pretty(pg_relation_size('index_lab.events_time_brin'));
    ```

### 7.4. Đo GIN trên truy vấn JSONB

```sql
CREATE INDEX events_payload_gin ON index_lab.events
USING gin (payload jsonb_path_ops);
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM index_lab.events
WHERE payload @> '{"provider":"BOOKING"}';
```

GIN được so sánh với baseline JSONB, không so sánh latency trực tiếp với hai truy vấn thời gian khác nghiệp vụ.

### 7.5. Đọc kết quả

| Metric | Ý nghĩa |
| --- | --- |
| Execution Time | Thời gian thực thi phía server |
| shared hit/read | Block lấy từ shared buffers / block phải đọc vào shared buffers (không đồng nghĩa physical disk I/O) |
| Heap Fetches | Lần truy cập heap trong Index Only Scan |
| Heap Blocks: lossy | Heap page cần recheck, thường gặp với BRIN |
| Rows Removed by Index Recheck | Dòng bị loại sau kiểm tra lại |
| Index size | Dung lượng lưu trữ index |

Chạy mỗi truy vấn nhiều lần, ghi median và tail latency, kiểm soát điều kiện cache và thử nhiều khoảng thời gian. Đo thêm insert/update throughput với và không có index. Thử dữ liệu nhập không theo thứ tự để đánh giá độ nhạy BRIN. Không tắt `enable_seqscan` để ép planner trong benchmark chính.

??? info "Mẫu bảng ghi kết quả (điền sau khi chạy)"

    | Case | Median ms | Buffers hit/read | Index size |
    | --- | --- | --- | --- |
    | Time baseline | — | — | — |
    | Time B-Tree | — | — | — |
    | Time BRIN | — | — | — |
    | JSONB baseline | — | — | — |
    | JSONB GIN | — | — | — |

```sql title="Dọn dữ liệu thử nghiệm"
-- Chỉ xóa schema do lab này tạo ra.
DROP SCHEMA index_lab CASCADE;
```

## 8. Triển khai và vận hành production

### 8.1. Tạo index an toàn hơn

```sql
-- Chạy ngoài transaction block; ví dụ qua psql autocommit
SET lock_timeout = '5s';
CREATE INDEX CONCURRENTLY idx_sync_property_time
    ON sync_history (property_id, event_time DESC);
RESET lock_timeout;
```

`CONCURRENTLY` cho phép DML thông thường tiếp tục nhưng vẫn tốn tài nguyên, chờ transaction và có các lock cần thiết. Có thể lâu hơn tạo index thường; không bảo đảm zero downtime. Không chạy trong migration transaction tự động. Trên bảng partitioned, cần kiểm tra hạn chế tạo index concurrent ở parent theo phiên bản.

```sql
SELECT pid, relid::regclass AS table_name, index_relid::regclass AS index_name,
       phase, blocks_done, blocks_total
FROM pg_stat_progress_create_index;
```

Kiểm tra index invalid sau khi lỗi hoặc hủy:

```sql
SELECT indexrelid::regclass AS index_name, indisvalid, indisready
FROM pg_index WHERE NOT indisvalid;
```

### 8.2. Giám sát mức sử dụng và dung lượng

```sql
SELECT schemaname, relname, indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

!!! warning "idx_scan = 0 không đồng nghĩa index thừa"

    Thống kê có thể bị reset, workload hiếm có thể chưa xuất hiện và index có thể phục vụ unique constraint. Trên Aurora cần xem xét workload và thống kê từng instance phục vụ truy vấn, không chỉ writer. Kiểm tra dependencies và kế hoạch truy vấn trước khi xóa.

### 8.3. Checklist trước và sau deployment

- [ ] Xác định truy vấn tốn tài nguyên từ `pg_stat_statements` hoặc hệ thống giám sát.
- [ ] Kiểm tra operator class, thứ tự cột, selectivity và index trùng lặp.
- [ ] Benchmark trên staging với dữ liệu gần production.
- [ ] Kiểm tra CPU, free storage phù hợp với nền tảng, WAL, I/O và replica lag.
- [ ] Chọn thời điểm tải thấp và kiểm tra transaction kéo dài.
- [ ] Tạo index ngoài transaction nếu sử dụng `CONCURRENTLY`.
- [ ] Xác nhận index valid và so sánh execution plan trước/sau.
- [ ] Theo dõi p95/p99 query latency, write throughput và autovacuum.
- [ ] Chuẩn bị rollback nếu index không hiệu quả (DROP INDEX CONCURRENTLY với index độc lập phù hợp, ngoài transaction).

## 9. Các lỗi thường gặp

??? failure "Tạo B-Tree nhưng truy vấn sử dụng hàm trên cột"

    `WHERE event_time::date = DATE '2026-12-01'` thường không tận dụng B-Tree thông thường thành điều kiện tìm kiếm khoảng. Với timestamptz, phép cast còn phụ thuộc timezone session. Viết khoảng nửa mở với timezone nghiệp vụ rõ ràng.

??? failure "Tạo GIN nhưng dùng operator không phù hợp"

    GIN trên payload không tự tối ưu mọi biểu thức `payload ->> 'key' = 'value'`. Dùng containment phù hợp ngữ nghĩa hoặc expression B-Tree. Cần kiểm tra kiểu JSON: số 42 khác chuỗi "42".

??? failure "Dùng BRIN cho dữ liệu phân bố ngẫu nhiên"

    Min/max của mỗi range có thể chồng lấn quá rộng. Kiểm tra correlation và actual heap blocks; thử B-Tree thay thế hoặc đánh giá operator class BRIN khác nếu phù hợp.

## 10. Tổng kết

!!! success "Quy tắc lựa chọn"

    Bắt đầu với B-Tree cho OLTP; dùng GIN khi truy vấn thực sự tìm các thành phần bên trong dữ liệu; thử BRIN khi bảng lớn có tương quan vật lý tốt. Luôn xác nhận bằng workload, execution plan và chi phí ghi thực tế.

## 11. Tài liệu tham khảo

Ví dụ hướng đến PostgreSQL 16–18; kiểm tra phiên bản engine và extension được hỗ trợ nếu dùng Aurora PostgreSQL. Các ví dụ và benchmark chưa được thực thi trên database thực tế; không có số liệu hiệu năng giả định được trình bày như kết quả đo.

- [PostgreSQL 18 — Index Types](https://www.postgresql.org/docs/18/indexes-types.html)
- [PostgreSQL 18 — Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)
- [PostgreSQL 18 — GIN](https://www.postgresql.org/docs/18/gin.html)
- [PostgreSQL 18 — BRIN](https://www.postgresql.org/docs/18/brin.html)
- [PostgreSQL 18 — JSONB indexing](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING)
- [PostgreSQL 18 — pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html)
- [PostgreSQL 18 — CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html)
- [PostgreSQL 18 — Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)
- [Material for MkDocs — Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
- [Material for MkDocs — Content tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)

