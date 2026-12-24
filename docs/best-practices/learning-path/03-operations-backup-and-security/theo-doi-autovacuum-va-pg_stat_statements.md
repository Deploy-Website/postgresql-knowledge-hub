---
title: "Theo dõi Autovacuum và pg_stat_statements"
description: "Production handbook về giám sát Autovacuum, dead tuples, transaction ID wraparound và phân tích SQL bằng pg_stat_statements trong PostgreSQL."
tags:
  - PostgreSQL
  - Autovacuum
  - pg_stat_statements
  - Performance Monitoring
  - Aurora PostgreSQL
---

# Theo dõi Autovacuum và pg_stat_statements

!!! abstract "Mục tiêu"
    Hướng dẫn theo dõi sức khỏe PostgreSQL và tìm nguyên nhân gây suy giảm hiệu năng bằng hai công cụ quan trọng: **Autovacuum** và **pg_stat_statements**. Nội dung tập trung vào truy vấn giám sát, cách đọc chỉ số, cảnh báo, xử lý sự cố và tối ưu trên production.

!!! tip "Phạm vi"
    Các ví dụ lấy PostgreSQL 18 làm phiên bản tham chiếu. Phần AWS đề cập Aurora PostgreSQL. Một số view/column hoặc tính năng có thể khác giữa các major version và phiên bản Aurora; hãy kiểm tra tài liệu đúng engine version trước khi áp dụng.

## 1. Bản chất vấn đề

### 1.1. Vì sao cần theo dõi Autovacuum?

PostgreSQL sử dụng cơ chế MVCC (Multi-Version Concurrency Control). Khi một row được `UPDATE` hoặc `DELETE`, PostgreSQL không đơn giản ghi đè hoặc xóa ngay phiên bản row cũ. Phiên bản cũ có thể vẫn cần thiết cho transaction đang đọc snapshot trước đó.

Các phiên bản row không còn transaction nào cần đến được gọi là **dead tuples**. Nếu không được dọn dẹp, chúng có thể làm tăng dung lượng table/index, tăng I/O và khiến truy vấn phải đọc qua nhiều dữ liệu không còn hữu ích.

Autovacuum tự động thực hiện hai công việc chính:

- **VACUUM:** đánh dấu vùng chứa dead tuples có thể tái sử dụng và thực hiện freeze khi cần.
- **ANALYZE:** cập nhật statistics để query planner lựa chọn execution plan phù hợp.

### 1.2. Vì sao cần pg_stat_statements?

Một hệ thống có thể có hàng trăm hoặc hàng nghìn câu SQL được gọi liên tục từ Spring Boot, API và Batch Job. Khi database chậm, chỉ nhìn CPU hoặc RAM thường không đủ để biết câu SQL nào gây tải.

`pg_stat_statements` gom các câu SQL có cùng cấu trúc thành nhóm và thống kê:

- Số lần thực thi (`calls`).
- Tổng và trung bình thời gian thực thi.
- Số row trả về hoặc xử lý.
- Số block đọc từ shared buffers hoặc cache miss.
- Temporary blocks phát sinh.
- Planning time nếu bật thu thập planning statistics.

Nhờ đó có thể ưu tiên tối ưu SQL dựa trên dữ liệu thực tế thay vì phỏng đoán.

### 1.3. Mối quan hệ giữa hai thành phần

```mermaid
flowchart TD
    A["Application / Spring Boot / Batch"] --> B["SQL workload"]
    B --> C["PostgreSQL"]
    C --> D["pg_stat_statements"]
    D --> E["Tìm SQL tốn thời gian, I/O, temp blocks"]
    C --> F["MVCC: dead tuples"]
    F --> G["Autovacuum / Autoanalyze"]
    G --> H["Thu hồi vùng dữ liệu có thể tái sử dụng"]
    G --> I["Cập nhật planner statistics"]
    E --> J["Tối ưu SQL / Index / Transaction"]
    H --> K["Duy trì sức khỏe database"]
    I --> K
    J --> K
```

| Thành phần | Câu hỏi cần trả lời |
|---|---|
| Autovacuum | Table nào tích tụ dead tuples? Vacuum có chạy không? Có bị chặn không? |
| Autoanalyze | Statistics có đủ mới để planner chọn execution plan phù hợp không? |
| pg_stat_statements | SQL nào tiêu tốn nhiều tổng thời gian, thời gian trung bình hoặc I/O? |
| Kết hợp | Query chậm do SQL/index, do statistics cũ, hay do vacuum bị trì hoãn? |

## 2. Autovacuum hoạt động như thế nào?

### 2.1. Cơ chế tổng quan

Autovacuum gồm một tiến trình launcher và các worker. Launcher theo dõi statistics của các database/table, sau đó phân công worker thực hiện vacuum hoặc analyze khi đạt ngưỡng.

```mermaid
flowchart TD
    A["Autovacuum Launcher"] --> B["Đọc table statistics"]
    B --> C{"Đạt ngưỡng VACUUM?"}
    C -- "Có" --> D["Autovacuum Worker: VACUUM"]
    C -- "Không" --> E{"Đạt ngưỡng ANALYZE?"}
    E -- "Có" --> F["Autovacuum Worker: ANALYZE"]
    E -- "Không" --> G["Tiếp tục theo dõi"]
    D --> H["Cập nhật trạng thái / statistics"]
    F --> H
    H --> A
```

Autovacuum cần statistics collection hoạt động (`track_counts = on`). Trong cấu hình PostgreSQL thông thường, `autovacuum` được bật mặc định. Không nên tắt autovacuum trên production.

### 2.2. Dead tuples hình thành như thế nào?

Ví dụ:

```sql
UPDATE public.orders
SET status = 'CONFIRMED'
WHERE id = 1001;
```

Với MVCC, PostgreSQL tạo phiên bản row mới và phiên bản cũ trở thành phiên bản cần được dọn dẹp khi không còn snapshot nào cần nó.

```mermaid
flowchart LR
    A["UPDATE row"] --> B["Tuple version cũ"]
    A --> C["Tuple version mới"]
    B --> D["Dead tuple khi không còn snapshot cần"]
    D --> E["VACUUM"]
    E --> F["Space có thể tái sử dụng"]
```

Lưu ý: `VACUUM` thông thường chủ yếu làm cho không gian bên trong relation có thể được tái sử dụng; nó không đảm bảo file table giảm kích thước trên filesystem. `VACUUM FULL` mới rewrite table để thu hồi dung lượng về hệ điều hành, nhưng cần lock mạnh và thêm không gian đĩa tạm thời.

### 2.3. Ngưỡng kích hoạt Autovacuum

Ngưỡng vacuum dựa trên số tuple ước lượng của table:

```text
vacuum threshold =
    autovacuum_vacuum_threshold
    + autovacuum_vacuum_scale_factor * reltuples
```

Ngưỡng analyze:

```text
analyze threshold =
    autovacuum_analyze_threshold
    + autovacuum_analyze_scale_factor * reltuples
```

Trong đó:

- `autovacuum_vacuum_threshold`: số dead tuples tối thiểu.
- `autovacuum_vacuum_scale_factor`: tỷ lệ trên số row ước lượng của table.
- `autovacuum_analyze_threshold`: số thay đổi tối thiểu trước khi analyze.
- `autovacuum_analyze_scale_factor`: tỷ lệ thay đổi trên quy mô table.

Ví dụ minh họa: table có khoảng 10 triệu row, `autovacuum_vacuum_threshold = 50` và `autovacuum_vacuum_scale_factor = 0.2`.

```text
vacuum threshold = 50 + (0.2 * 10,000,000)
                 = 2,000,050 dead tuples
```

Với table rất lớn, scale factor mặc định có thể khiến ngưỡng tuyệt đối quá cao. Vì vậy, workload có tần suất UPDATE/DELETE lớn thường cần đánh giá lại ngưỡng theo từng table.

!!! warning "Không áp dụng một scale factor cho mọi table"
    Table nhỏ, table lớn, table có tỷ lệ cập nhật cao và table gần như chỉ append dữ liệu có đặc tính khác nhau. Hãy điều chỉnh dựa trên tốc độ phát sinh dead tuples, thời gian vacuum và dung lượng index, không chỉ dựa trên kích thước table.

### 2.4. Các tham số Autovacuum quan trọng

| Parameter | Ý nghĩa | Điều cần lưu ý |
|---|---|---|
| `autovacuum` | Bật/tắt launcher | Nên bật trên production |
| `track_counts` | Thu thập tuple statistics | Autovacuum cần tham số này |
| `autovacuum_naptime` | Khoảng thời gian launcher kiểm tra | Không phải chu kỳ vacuum cố định của từng table |
| `autovacuum_max_workers` | Số worker tối đa chạy đồng thời | Tăng worker làm tăng cạnh tranh I/O/CPU |
| `autovacuum_work_mem` | Memory cho mỗi autovacuum worker | Cân đối với số worker và RAM |
| `autovacuum_vacuum_threshold` | Ngưỡng dead tuples tối thiểu | Kết hợp scale factor |
| `autovacuum_vacuum_scale_factor` | Tỷ lệ dead tuples theo table size | Table lớn có thể cần giá trị thấp hơn |
| `autovacuum_analyze_threshold` | Ngưỡng thay đổi tối thiểu để analyze | Quan trọng với table thay đổi liên tục |
| `autovacuum_analyze_scale_factor` | Tỷ lệ thay đổi để analyze | Ảnh hưởng độ mới của planner statistics |
| `autovacuum_vacuum_cost_limit` | Ngân sách cost cho vacuum | Tác động tốc độ và I/O |
| `autovacuum_vacuum_cost_delay` | Thời gian nghỉ theo cost-based delay | Tăng delay có thể làm vacuum lâu hơn |
| `autovacuum_freeze_max_age` | Ngưỡng tuổi XID để vacuum freeze | Liên quan trực tiếp đến wraparound |
| `log_autovacuum_min_duration` | Ghi log hoạt động vacuum đủ lâu | Hữu ích cho troubleshooting |

Có thể kiểm tra giá trị hiện tại:

```sql
SELECT
    name,
    setting,
    unit,
    source,
    pending_restart
FROM pg_settings
WHERE name LIKE 'autovacuum%'
   OR name IN ('track_counts', 'log_autovacuum_min_duration')
ORDER BY name;
```

## 3. Theo dõi Autovacuum bằng system views

### 3.1. Xác định table có nhiều dead tuples

View `pg_stat_user_tables` cung cấp statistics ở cấp table.

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup,
    n_dead_tup,
    ROUND(
        100.0 * n_dead_tup
        / NULLIF(n_live_tup + n_dead_tup, 0),
        2
    ) AS dead_tuple_pct,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze,
    vacuum_count,
    autovacuum_count,
    analyze_count,
    autoanalyze_count,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 30;
```

Cách đọc:

| Column | Ý nghĩa |
|---|---|
| `n_live_tup` | Số live tuples ước lượng |
| `n_dead_tup` | Số dead tuples ước lượng |
| `dead_tuple_pct` | Tỷ lệ dead tuples ước lượng |
| `last_autovacuum` | Thời điểm autovacuum gần nhất |
| `last_autoanalyze` | Thời điểm autoanalyze gần nhất |
| `autovacuum_count` | Số lần autovacuum được ghi nhận |
| `total_size` | Kích thước table, index và TOAST liên quan |

!!! info "Statistics là giá trị ước lượng"
    `n_live_tup` và `n_dead_tup` không phải phép đếm chính xác tại thời điểm query. Không nên kết luận table bị bloat chỉ dựa trên `n_dead_tup`; cần xem xu hướng qua nhiều lần lấy mẫu, kích thước relation, tốc độ phát sinh dữ liệu và hiệu quả vacuum.

### 3.2. Xác định table đang đạt ngưỡng vacuum

Query dưới đây ước lượng ngưỡng autovacuum dựa trên parameter hiện hành và `reltuples`:

```sql
WITH settings AS (
    SELECT
        current_setting('autovacuum_vacuum_threshold')::numeric AS vacuum_threshold,
        current_setting('autovacuum_vacuum_scale_factor')::numeric AS vacuum_scale_factor
),
table_stats AS (
    SELECT
        s.relid,
        s.schemaname,
        s.relname,
        s.n_live_tup,
        s.n_dead_tup,
        GREATEST(c.reltuples, 0) AS estimated_rows,
        s.last_autovacuum
    FROM pg_stat_user_tables s
    JOIN pg_class c ON c.oid = s.relid
)
SELECT
    t.schemaname,
    t.relname,
    t.n_dead_tup,
    t.estimated_rows,
    ROUND(
        st.vacuum_threshold
        + st.vacuum_scale_factor * t.estimated_rows
    ) AS estimated_vacuum_threshold,
    t.last_autovacuum,
    t.n_dead_tup >= (
        st.vacuum_threshold
        + st.vacuum_scale_factor * t.estimated_rows
    ) AS appears_over_threshold
FROM table_stats t
CROSS JOIN settings st
ORDER BY t.n_dead_tup DESC;
```

Đây là phép ước lượng theo ngưỡng cơ bản. Nó chưa tính đầy đủ các trường hợp như insert-triggered vacuum, per-table reloptions, freeze-triggered vacuum và các thay đổi theo phiên bản PostgreSQL.

Kiểm tra cấu hình riêng của table:

```sql
SELECT
    n.nspname AS schema_name,
    c.relname AS table_name,
    c.reloptions
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'm')
  AND c.reloptions IS NOT NULL
ORDER BY n.nspname, c.relname;
```

### 3.3. Theo dõi vacuum đang chạy

`pg_stat_progress_vacuum` cho biết tiến độ của các tiến trình VACUUM đang hoạt động.

```sql
SELECT
    p.pid,
    p.datname,
    p.relid::regclass AS table_name,
    p.phase,
    p.heap_blks_total,
    p.heap_blks_scanned,
    p.heap_blks_vacuumed,
    ROUND(
        100.0 * p.heap_blks_scanned
        / NULLIF(p.heap_blks_total, 0),
        2
    ) AS heap_scan_pct,
    NOW() - a.query_start AS duration,
    a.wait_event_type,
    a.wait_event,
    a.query
FROM pg_stat_progress_vacuum p
LEFT JOIN pg_stat_activity a ON a.pid = p.pid
ORDER BY a.query_start;
```

Các phase thường gặp gồm:

- `initializing`
- `scanning heap`
- `vacuuming indexes`
- `vacuuming heap`
- `cleaning up indexes`
- `truncating heap`
- `performing final cleanup`

Không phải mọi phase đều xuất hiện trong mọi lần vacuum. Phần trăm `heap_scan_pct` chỉ phản ánh tiến độ scan heap, không phải phần trăm tổng thời gian vacuum đã hoàn thành.

### 3.4. Xác định autovacuum worker và thời gian chạy

```sql
SELECT
    pid,
    datname,
    usename,
    application_name,
    backend_type,
    state,
    NOW() - query_start AS running_duration,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE backend_type = 'autovacuum worker'
ORDER BY query_start;
```

Nếu không có worker tại thời điểm query, không đồng nghĩa autovacuum bị lỗi. Launcher chỉ tạo worker khi có công việc cần xử lý và có worker slot phù hợp.

### 3.5. Tìm transaction có thể cản trở vacuum

Transaction tồn tại lâu hoặc session `idle in transaction` có thể giữ snapshot cũ, khiến PostgreSQL chưa thể loại bỏ một số tuple cũ.

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    xact_start,
    NOW() - xact_start AS transaction_age,
    backend_xmin,
    wait_event_type,
    wait_event,
    LEFT(query, 1000) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Tập trung kiểm tra:

- Transaction chạy lâu bất thường.
- Session `idle in transaction`.
- `backend_xmin` giữ một snapshot cũ trong thời gian dài.
- Batch Job mở transaction trong lúc xử lý dữ liệu lớn.
- Application giữ transaction trong khi chờ gọi API hoặc xử lý tác vụ bên ngoài.

Không kết thúc session chỉ dựa trên thời gian chạy. Xác minh owner, nghiệp vụ, lock và khả năng rollback trước khi cân nhắc `pg_cancel_backend` hoặc `pg_terminate_backend`.

### 3.6. Theo dõi transaction ID wraparound

PostgreSQL sử dụng transaction ID (XID) có phạm vi hữu hạn. VACUUM freeze giúp ngăn dữ liệu cũ gây ra transaction ID wraparound.

Kiểm tra tuổi XID ở cấp database:

```sql
SELECT
    datname,
    age(datfrozenxid) AS xid_age,
    current_setting('autovacuum_freeze_max_age')::bigint AS freeze_max_age,
    ROUND(
        100.0 * age(datfrozenxid)
        / NULLIF(
            current_setting('autovacuum_freeze_max_age')::bigint,
            0
        ),
        2
    ) AS freeze_age_pct
FROM pg_database
WHERE datallowconn
ORDER BY xid_age DESC;
```

Kiểm tra relation có `relfrozenxid` cũ:

```sql
SELECT
    n.nspname AS schema_name,
    c.relname AS table_name,
    age(c.relfrozenxid) AS xid_age,
    pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'm')
ORDER BY age(c.relfrozenxid) DESC
LIMIT 30;
```

!!! danger "Transaction ID wraparound"
    Đây là rủi ro nghiêm trọng. Khi database tiến gần giới hạn an toàn, PostgreSQL có thể buộc thực hiện aggressive vacuum và cuối cùng từ chối một số thao tác ghi để bảo vệ dữ liệu. Không tắt autovacuum hoặc trì hoãn xử lý freeze-age cảnh báo.

Ngay cả khi `autovacuum = off`, PostgreSQL vẫn có thể khởi chạy các worker vacuum bắt buộc để ngăn transaction ID wraparound. Đây không phải lý do để tắt autovacuum: các lần vacuum bắt buộc có thể diễn ra trong tình huống khẩn cấp và gây ảnh hưởng lớn đến workload.

### 3.7. Kiểm tra replication slot có giữ WAL

Replication slot bị bỏ quên có thể giữ WAL lâu, làm tăng dung lượng WAL cần lưu. Đây là vấn đề khác với dead tuples nhưng thường cần kiểm tra cùng lúc khi điều tra dung lượng tăng.

```sql
SELECT
    slot_name,
    slot_type,
    database,
    active,
    restart_lsn,
    CASE
        WHEN restart_lsn IS NOT NULL
        THEN pg_size_pretty(
            pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)::bigint
        )
    END AS retained_wal
FROM pg_replication_slots
ORDER BY restart_lsn NULLS LAST;
```

Query trên áp dụng cho PostgreSQL self-managed có quyền đọc view và hàm tương ứng. Với Aurora, cách tính/ý nghĩa WAL retention và quyền truy cập có thể khác; cần đối chiếu tài liệu engine và chỉ số AWS.

## 4. Tối ưu Autovacuum trên production

### 4.1. Không nên chỉ tăng autovacuum_max_workers

Tăng worker có thể giúp xử lý nhiều table đồng thời, nhưng cũng tăng cạnh tranh CPU, memory và I/O. Trước khi thay đổi cần xác định:

1. Có nhiều table cùng vượt ngưỡng hay không?
2. Worker có thường xuyên chạy hết thời gian chờ?
3. Vacuum có bị chặn bởi transaction cũ?
4. Worker có thiếu memory để xử lý index cleanup?
5. I/O hoặc CPU đã ở mức cao hay chưa?

Tối ưu đúng nguyên nhân thường hiệu quả hơn tăng đồng loạt worker.

### 4.2. Điều chỉnh riêng cho table có workload ghi lớn

Ví dụ table `public.orders` có tốc độ UPDATE/DELETE cao:

```sql
ALTER TABLE public.orders SET (
    autovacuum_vacuum_threshold = 5000,
    autovacuum_vacuum_scale_factor = 0.02,
    autovacuum_analyze_threshold = 5000,
    autovacuum_analyze_scale_factor = 0.01
);
```

Các con số trên chỉ là giá trị minh họa để giải thích cách cấu hình theo table, không phải preset production. Cần benchmark và theo dõi sau thay đổi.

Kiểm tra lại:

```sql
SELECT
    c.relname,
    c.reloptions
FROM pg_class c
WHERE c.oid = 'public.orders'::regclass;
```

Khôi phục về cấu hình kế thừa từ cấp database/server:

```sql
ALTER TABLE public.orders RESET (
    autovacuum_vacuum_threshold,
    autovacuum_vacuum_scale_factor,
    autovacuum_analyze_threshold,
    autovacuum_analyze_scale_factor
);
```

### 4.3. Bật log Autovacuum

Cấu hình minh họa trong `postgresql.conf`:

```ini
log_autovacuum_min_duration = 1000
```

Giá trị `1000` tương đương 1 giây. Thiết lập này ghi log các hoạt động autovacuum có thời gian bằng hoặc lớn hơn ngưỡng; giá trị `0` ghi tất cả hoạt động, còn `-1` tắt ghi log autovacuum theo tham số này.

Cần cân nhắc lượng log phát sinh, retention và chi phí lưu trữ/ingestion trên production.

## 5. pg_stat_statements là gì?

### 5.1. Cơ chế hoạt động

`pg_stat_statements` là extension chính thức của PostgreSQL, thu thập thống kê planning và execution của SQL statement.

Ví dụ hai query:

```sql
SELECT * FROM orders WHERE id = 1001;
SELECT * FROM orders WHERE id = 1002;
```

Các giá trị literal được chuẩn hóa thành tham số, vì vậy hai câu lệnh có thể được gom vào cùng một query entry:

```sql
SELECT * FROM orders WHERE id = $1;
```

Điều này giúp phân tích workload theo cấu trúc query thay vì từng giá trị đầu vào.

### 5.2. Những chỉ số quan trọng

| Column | Ý nghĩa |
|---|---|
| `queryid` | Định danh query |
| `calls` | Số lần thực thi |
| `total_exec_time` | Tổng execution time (ms) |
| `mean_exec_time` | Execution time trung bình (ms) |
| `min_exec_time` | Execution time nhỏ nhất (ms) |
| `max_exec_time` | Execution time lớn nhất (ms) |
| `stddev_exec_time` | Độ lệch chuẩn execution time |
| `rows` | Tổng số row được trả về/ảnh hưởng |
| `shared_blks_hit` | Số shared buffer block hit |
| `shared_blks_read` | Số shared buffer block phải đọc vào |
| `temp_blks_read` | Số temporary block đọc |
| `temp_blks_written` | Số temporary block ghi |
| `blk_read_time` | Thời gian đọc block nếu bật I/O timing |
| `blk_write_time` | Thời gian ghi block nếu bật I/O timing |
| `total_plan_time` | Tổng planning time nếu bật track planning |

`shared_blks_read` không đồng nghĩa chắc chắn phải đọc vật lý từ storage: block có thể được phục vụ từ OS cache. Hãy kết hợp với I/O timing, OS/CloudWatch metrics và đặc tính storage để kết luận.

## 6. Cài đặt pg_stat_statements

### 6.1. Kiểm tra extension đã được preload chưa

```sql
SHOW shared_preload_libraries;
SHOW compute_query_id;
SHOW pg_stat_statements.track;
SHOW pg_stat_statements.max;
```

`pg_stat_statements` cần được nạp qua `shared_preload_libraries` vì sử dụng shared memory. Việc thêm hoặc gỡ module này yêu cầu restart PostgreSQL. Query identifier phải được bật; `compute_query_id = auto` hoặc `on` đáp ứng yêu cầu trong cấu hình thông thường.

!!! warning "Không ghi đè danh sách shared_preload_libraries"
    Nếu đã có extension khác như `auto_explain` hoặc module giám sát, phải giữ lại các giá trị hiện tại và bổ sung `pg_stat_statements`, không thay thế toàn bộ danh sách một cách thiếu kiểm tra.

### 6.2. Cấu hình PostgreSQL self-managed

Ví dụ:

```ini
shared_preload_libraries = 'pg_stat_statements'
compute_query_id = auto

pg_stat_statements.max = 10000
pg_stat_statements.track = top
pg_stat_statements.track_utility = on
pg_stat_statements.track_planning = off
pg_stat_statements.save = on
```

Giải thích:

- `shared_preload_libraries`: nạp extension lúc server khởi động.
- `compute_query_id`: bật query identifier.
- `pg_stat_statements.max`: số statement entry tối đa được theo dõi.
- `track = top`: chỉ theo dõi statement cấp cao nhất.
- `track_utility`: có theo dõi utility commands hay không.
- `track_planning`: có thu thập planning statistics hay không.
- `save`: lưu thống kê qua server shutdown theo cơ chế extension.

`track_planning` mặc định tắt. Bật nó có thể gây overhead đáng kể trong workload có nhiều session đồng thời thực thi cùng cấu trúc query; chỉ bật khi cần phân tích planning time và đã đánh giá tác động.

Sau khi cập nhật `shared_preload_libraries`, restart PostgreSQL theo maintenance procedure.

### 6.3. Tạo extension trong database

Sau khi module đã được preload và server khởi động lại:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Extension được tạo trong từng database cần truy vấn view. Module được preload ở cấp server; view/function của extension cần được cài trong database tương ứng.

Kiểm tra:

```sql
SELECT extname, extversion
FROM pg_extension
WHERE extname = 'pg_stat_statements';
```

### 6.4. Phân quyền cho tài khoản monitoring

Có thể cấp quyền đọc statistics thông qua predefined role phù hợp:

```sql
GRANT pg_monitor TO monitoring_user;
```

Hoặc cân nhắc `pg_read_all_stats` nếu chỉ cần quyền đọc thống kê phù hợp. Kiểm tra chính sách bảo mật trước khi cấp role.

!!! warning "Bảo vệ query text"
    Query text có thể tiết lộ tên bảng, cấu trúc dữ liệu hoặc thông tin nhạy cảm trong một số loại statement. Hạn chế quyền đọc, export và chia sẻ dữ liệu thống kê theo nguyên tắc least privilege.

## 7. Phân tích SQL bằng pg_stat_statements

### 7.1. Top SQL theo tổng execution time

Đây thường là truy vấn đầu tiên khi điều tra database load:

```sql
SELECT
    queryid,
    calls,
    ROUND(total_exec_time::numeric, 2) AS total_exec_ms,
    ROUND(mean_exec_time::numeric, 2) AS avg_exec_ms,
    ROUND(max_exec_time::numeric, 2) AS max_exec_ms,
    rows,
    shared_blks_hit,
    shared_blks_read,
    temp_blks_written,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
ORDER BY total_exec_time DESC
LIMIT 20;
```

Cách đọc:

- `total_exec_time` cao: query tiêu tốn nhiều thời gian cộng dồn, thường đáng ưu tiên nếu xuất hiện thường xuyên.
- `avg_exec_ms` cao: mỗi lần chạy chậm; kiểm tra execution plan và dữ liệu đầu vào.
- `calls` cao: query được gọi quá thường xuyên có thể tạo tổng tải lớn dù mỗi lần nhanh.
- `shared_blks_read` cao: cần điều tra truy cập dữ liệu, cache và I/O.
- `temp_blks_written` cao: có thể có sort/hash spill ra temporary files.

Không nên chỉ sắp xếp theo `max_exec_time`: một lần chạy bất thường chưa chắc gây ra phần lớn tải database.

### 7.2. Top query theo thời gian trung bình

```sql
SELECT
    queryid,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS avg_exec_ms,
    ROUND(max_exec_time::numeric, 2) AS max_exec_ms,
    rows,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
  AND calls >= 10
ORDER BY mean_exec_time DESC
LIMIT 20;
```

`calls >= 10` chỉ là điều kiện lọc minh họa để giảm ảnh hưởng của query mới chạy một lần. Điều chỉnh theo workload.

### 7.3. Top query theo số lần gọi

```sql
SELECT
    queryid,
    calls,
    ROUND(total_exec_time::numeric, 2) AS total_exec_ms,
    ROUND(mean_exec_time::numeric, 3) AS avg_exec_ms,
    rows,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
ORDER BY calls DESC
LIMIT 20;
```

Query có latency nhỏ nhưng `calls` rất lớn có thể tạo tải đáng kể. Trong ứng dụng Spring Boot, kiểm tra N+1 queries, vòng lặp gọi database, polling quá thường xuyên và việc gọi cùng một query nhiều lần trong một request.

### 7.4. Top query theo shared block read

```sql
SELECT
    queryid,
    calls,
    shared_blks_hit,
    shared_blks_read,
    ROUND(
        100.0 * shared_blks_hit
        / NULLIF(shared_blks_hit + shared_blks_read, 0),
        2
    ) AS shared_buffer_hit_pct,
    ROUND(total_exec_time::numeric, 2) AS total_exec_ms,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
ORDER BY shared_blks_read DESC
LIMIT 20;
```

Tỷ lệ trên là tỷ lệ hit trong shared buffer của riêng query entry, không phải cache hit ratio tổng thể của database. `shared_blks_read` không nhất thiết là physical disk read.

### 7.5. Tìm query tạo temporary blocks

```sql
SELECT
    queryid,
    calls,
    temp_blks_read,
    temp_blks_written,
    ROUND(total_exec_time::numeric, 2) AS total_exec_ms,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
ORDER BY temp_blks_written DESC
LIMIT 20;
```

Temporary blocks có thể phát sinh từ sort, hash join, hash aggregate hoặc các thao tác cần spill ra disk khi memory không đủ. Kiểm tra execution plan, cardinality estimate, `work_mem` và số operation đồng thời trước khi tăng memory.

### 7.6. Phân tích planning time

Nếu đã bật `pg_stat_statements.track_planning`:

```sql
SELECT
    queryid,
    calls,
    ROUND(total_plan_time::numeric, 2) AS total_plan_ms,
    ROUND(mean_plan_time::numeric, 3) AS avg_plan_ms,
    ROUND(total_exec_time::numeric, 2) AS total_exec_ms,
    ROUND(mean_exec_time::numeric, 3) AS avg_exec_ms,
    LEFT(query, 1000) AS query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = current_database()
)
ORDER BY total_plan_time DESC
LIMIT 20;
```

Nếu không bật planning tracking, các planning statistics không có giá trị hữu ích để so sánh. Không bật chỉ để thu thập mọi thứ nếu chưa đánh giá overhead.

### 7.7. Hiểu đúng phạm vi thời gian của statistics

Các counter trong `pg_stat_statements` là số liệu tích lũy kể từ lần reset gần nhất hoặc từ khi entry được tạo lại. Vì vậy, `total_exec_time` không mặc định là thời gian tiêu tốn trong 5 phút gần nhất hay trong ngày hôm nay.

Để phân tích theo thời gian:

1. Lưu snapshot kết quả vào một kho monitoring riêng theo chu kỳ.
2. Ghi lại `stats_reset` và thời điểm lấy mẫu.
3. Tính chênh lệch counter giữa hai snapshot cho cùng `dbid`, `userid`, `queryid` và `toplevel` nếu có.
4. Xử lý trường hợp reset hoặc entry bị deallocate/recreate; không lấy delta âm làm số liệu workload hợp lệ.

Nếu không có hệ thống snapshot, hãy đọc các counter như số liệu tích lũy từ mốc reset hiện tại, không diễn giải chúng thành rate theo phút/giờ.

### 7.8. Kiểm tra thời điểm reset và entry bị loại bỏ

```sql
SELECT
    dealloc,
    stats_reset
FROM pg_stat_statements_info;
```

- `stats_reset`: thời điểm thống kê được reset gần nhất.
- `dealloc`: số lần entry bị loại khỏi bảng theo dõi do giới hạn entry.

Nếu `dealloc` tăng nhanh, có thể cần xem lại `pg_stat_statements.max` và mức độ đa dạng query. Tăng `max` làm tăng shared memory sử dụng; không nên tăng vô hạn.

### 7.9. Reset statistics có kiểm soát

```sql
SELECT pg_stat_statements_reset();
```

Lệnh này reset statistics của extension theo phạm vi hàm được gọi. Không chạy định kỳ một cách tùy tiện vì sẽ mất baseline để phân tích xu hướng.

Khuyến nghị:

1. Export hoặc snapshot thống kê trước khi reset.
2. Ghi lại thời điểm reset.
3. Chỉ reset khi bắt đầu một đợt benchmark hoặc điều tra có chủ đích.
4. Không reset trong lúc cần giữ bằng chứng sự cố production.

## 8. Kết hợp Autovacuum và pg_stat_statements để điều tra chậm

### 8.1. Tình huống: Query chậm dần theo thời gian

Quy trình điều tra:

1. Dùng `pg_stat_statements` xác định query có tổng/mean execution time tăng.
2. Kiểm tra `n_dead_tup`, `last_autovacuum`, `last_autoanalyze` của các table liên quan.
3. Kiểm tra autovacuum worker có chạy và có bị chặn không.
4. Kiểm tra transaction dài, `idle in transaction` và replication slot.
5. Kiểm tra execution plan và statistics.
6. Sau khi xử lý, theo dõi lại cùng query trong một khoảng thời gian tương đương.

Không kết luận query chậm là do thiếu vacuum chỉ vì dead tuples cao. Cần xác minh bằng execution plan, buffer reads, wait events và trạng thái vacuum.

### 8.2. Tình huống: Batch Job làm database tăng tải

Đối với hệ thống Spring Batch/AWS Batch:

- So sánh `calls` và `total_exec_time` trước/sau khi batch chạy.
- Tìm query có `temp_blks_written` cao.
- Kiểm tra các table bị UPDATE/DELETE nhiều.
- Theo dõi autovacuum workers và I/O trong cùng khoảng thời gian.
- Kiểm tra transaction batch có giữ snapshot quá lâu không.
- Tránh chạy nhiều batch ghi dữ liệu lớn đồng thời nếu gây tranh chấp tài nguyên.

### 8.3. Tình huống: Table tăng dung lượng liên tục

Cần phân biệt:

- Dead tuples đang chờ vacuum.
- Không gian trống bên trong relation có thể tái sử dụng.
- Index bloat hoặc table bloat.
- WAL bị giữ bởi replication slot.
- Dữ liệu nghiệp vụ thực tế tăng.

`VACUUM` thông thường không đảm bảo giảm kích thước file trên filesystem. Không sử dụng `VACUUM FULL` như biện pháp định kỳ nếu chưa đánh giá lock, thời gian rewrite và dung lượng đĩa.

## 9. Giám sát trên AWS Aurora PostgreSQL

### 9.1. Parameter Group

Trên Aurora, cấu hình engine được quản lý thông qua DB cluster parameter group và DB parameter group. Phạm vi của từng parameter cần được xác định theo tài liệu Aurora và engine version.

Với `pg_stat_statements`:

1. Kiểm tra `shared_preload_libraries` trong DB parameter group.
2. Giữ nguyên các extension đã có và xác nhận `pg_stat_statements` nằm trong danh sách.
3. Kiểm tra `compute_query_id`.
4. Áp dụng thay đổi theo trạng thái apply type.
5. Reboot DB instance nếu thay đổi yêu cầu restart.
6. Kết nối vào database cần giám sát và chạy `CREATE EXTENSION`.

Không copy nguyên cấu hình parameter group từ một engine version sang version khác mà chưa đối chiếu compatibility.

### 9.2. Kiểm tra parameter trên Aurora

```sql
SHOW shared_preload_libraries;
SHOW compute_query_id;
SHOW autovacuum;
SHOW autovacuum_max_workers;
SHOW autovacuum_vacuum_scale_factor;
SHOW log_autovacuum_min_duration;
```

Kiểm tra trạng thái parameter trên AWS Console/CLI vì `SHOW` phản ánh giá trị đang được engine sử dụng, không thay thế việc kiểm tra cấu hình mong muốn và trạng thái apply/reboot pending trong Parameter Group.

### 9.3. Kết hợp CloudWatch và database views

| Nguồn | Chỉ số nên theo dõi |
|---|---|
| CloudWatch | CPUUtilization |
| CloudWatch | FreeableMemory |
| CloudWatch | DatabaseConnections |
| CloudWatch | ReadIOPS / WriteIOPS |
| CloudWatch | ReadLatency / WriteLatency |
| CloudWatch | FreeLocalStorage nếu metric được hỗ trợ |
| PostgreSQL | `n_dead_tup`, `last_autovacuum` |
| PostgreSQL | `pg_stat_progress_vacuum` |
| PostgreSQL | `age(datfrozenxid)` |
| PostgreSQL | Top SQL từ `pg_stat_statements` |
| PostgreSQL | Temporary blocks và block read/write time |

Tên metric và khả năng hỗ trợ phụ thuộc loại Aurora, engine version và cấu hình. Không phải metric EC2/EBS nào cũng có cùng ý nghĩa trên Aurora.

### 9.4. Aurora-specific query statistics

Một số phiên bản Aurora PostgreSQL cung cấp hàm mở rộng `aurora_stat_statements`, bổ sung các thống kê liên quan đến Aurora storage/cache và peak memory so với view chuẩn.

Ví dụ tham khảo:

```sql
SELECT *
FROM aurora_stat_statements(true)
WHERE query LIKE 'SELECT%';
```

Đây là API riêng của Aurora, không phải PostgreSQL core. Kiểm tra engine version, chữ ký hàm và danh sách column được hỗ trợ trước khi tích hợp vào dashboard.

## 10. Thiết kế monitoring và cảnh báo production

### 10.1. Các tín hiệu cần cảnh báo

| Nhóm | Warning | Critical / Điều tra ngay |
|---|---|---|
| Dead tuples | Tỷ lệ hoặc số lượng tăng liên tục qua nhiều lần lấy mẫu | Dead tuples tăng nhanh, table lớn và vacuum không theo kịp |
| Autovacuum | Table quan trọng lâu chưa vacuum theo workload | Worker không chạy, bị block hoặc vacuum backlog tăng |
| Autoanalyze | Statistics cũ sau đợt thay đổi dữ liệu lớn | Query plan suy giảm rõ rệt do estimate không phù hợp |
| XID age | Tiến gần ngưỡng vận hành đã đặt | Tiến gần `autovacuum_freeze_max_age` hoặc xuất hiện cảnh báo wraparound |
| Long transaction | Transaction vượt SLA thông thường | Transaction giữ snapshot lâu, cản trở cleanup |
| Query latency | Mean/total execution time tăng | SQL quan trọng vượt SLO hoặc gây database load cao |
| Temp blocks | Tăng so với baseline | Temporary I/O tăng mạnh và ảnh hưởng workload |
| Statement entries | `dealloc` tăng dần | Entry churn cao làm mất khả năng quan sát query |

### 10.2. Gợi ý ngưỡng ban đầu

Không có một ngưỡng dead tuple hoặc query latency phù hợp cho mọi database. Có thể bắt đầu bằng quy tắc vận hành sau, sau đó hiệu chỉnh theo baseline:

- Dead tuple ratio: cảnh báo khi vượt 20–30% **và** số lượng dead tuples đủ lớn, kéo dài qua nhiều lần lấy mẫu.
- Autovacuum: cảnh báo nếu table quan trọng không được vacuum theo chu kỳ thay đổi dữ liệu dự kiến.
- XID age: đặt warning/critical theo tỷ lệ so với `autovacuum_freeze_max_age`, ví dụ 50% và 75% làm mốc khởi đầu để đánh giá.
- Query latency: cảnh báo theo SLO của từng nhóm SQL/API, không dùng một ngưỡng chung.
- Temporary blocks: cảnh báo khi tăng đột biến so với baseline cùng khung giờ.
- Long transaction: cảnh báo theo SLA transaction của ứng dụng và khả năng giữ snapshot.

!!! warning "Ngưỡng chỉ là điểm khởi đầu"
    Các tỷ lệ trên không phải ngưỡng mặc định hay bảo đảm an toàn của PostgreSQL. Cần kiểm tra phiên bản, workload, table size, transaction age, retention và khả năng phục hồi trước khi đưa vào alarm production.

### 10.3. Lấy mẫu định kỳ

Có thể chạy các query monitoring qua công cụ giám sát hoặc job DBA theo chu kỳ phù hợp. Nên lưu kết quả theo timestamp ở hệ thống monitoring riêng để xem trend.

Không nên chỉ dựa vào một lần chạy query vì các statistics là counter tích lũy hoặc estimate. Cần so sánh delta giữa các khoảng thời gian và lưu lại mốc reset.

## 11. Production Runbook Checklist

### Autovacuum

- [ ] Xác nhận `autovacuum = on`.
- [ ] Xác nhận `track_counts = on`.
- [ ] Theo dõi `n_dead_tup` và dead tuple ratio theo table.
- [ ] Theo dõi `last_autovacuum` và `last_autoanalyze`.
- [ ] Kiểm tra `pg_stat_progress_vacuum`.
- [ ] Kiểm tra transaction dài và `idle in transaction`.
- [ ] Theo dõi `age(datfrozenxid)` và relation `relfrozenxid`.
- [ ] Kiểm tra per-table reloptions.
- [ ] Bật log autovacuum với mức phù hợp.
- [ ] Không tắt autovacuum để xử lý vấn đề hiệu năng ngắn hạn.

### pg_stat_statements

- [ ] Kiểm tra `shared_preload_libraries`.
- [ ] Kiểm tra query identifier calculation.
- [ ] Tạo extension trong database cần giám sát.
- [ ] Cấp quyền monitoring theo least privilege.
- [ ] Theo dõi top SQL theo total execution time.
- [ ] Theo dõi mean/max latency và calls.
- [ ] Theo dõi shared block reads và temporary blocks.
- [ ] Kiểm tra `pg_stat_statements_info`.
- [ ] Lưu baseline trước khi reset statistics.
- [ ] Đánh giá overhead nếu bật planning tracking hoặc track all.

### Aurora PostgreSQL

- [ ] Kiểm tra DB cluster/instance parameter group.
- [ ] Xác nhận apply type và pending reboot.
- [ ] Xác nhận writer/reader instance có cấu hình mong muốn.
- [ ] Đối chiếu CloudWatch metrics với PostgreSQL statistics.
- [ ] Kiểm tra Aurora-specific views/functions theo engine version.
- [ ] Đánh giá chi phí log và monitoring retention.

## 12. Tóm tắt và Best Practices

!!! success "Mô hình giám sát khuyến nghị"
    **Autovacuum monitoring + pg_stat_statements + CloudWatch metrics + Query Plan analysis**

| Công cụ | Vai trò |
|---|---|
| `pg_stat_user_tables` | Theo dõi live/dead tuples và lịch sử vacuum/analyze |
| `pg_stat_progress_vacuum` | Theo dõi tiến độ vacuum đang chạy |
| `pg_stat_activity` | Tìm transaction dài, worker và wait event |
| `pg_database` / `pg_class` | Theo dõi XID age và freeze age |
| `pg_stat_statements` | Tìm SQL tiêu tốn thời gian và I/O |
| `pg_stat_statements_info` | Theo dõi reset và entry deallocation |
| CloudWatch | Theo dõi tài nguyên instance/storage ở cấp AWS |

**Kết luận:**

- Không đợi database chậm mới kiểm tra Autovacuum.
- Không tối ưu SQL dựa trên cảm giác; hãy bắt đầu từ `pg_stat_statements`.
- Không tăng worker, memory hoặc `work_mem` đồng loạt khi chưa xác định bottleneck.
- Luôn theo dõi XID age để tránh rủi ro wraparound.
- Lưu snapshot statistics theo thời gian để phân tích xu hướng và đo hiệu quả sau tối ưu.

## 13. Tài liệu tham khảo chính thức

- [PostgreSQL 18 – Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- [PostgreSQL 18 – Autovacuum Configuration](https://www.postgresql.org/docs/18/runtime-config-vacuum.html)
- [PostgreSQL 18 – Monitoring Statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 – Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html)
- [PostgreSQL 18 – pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [PostgreSQL 18 – CREATE EXTENSION](https://www.postgresql.org/docs/18/sql-createextension.html)
- [AWS – Working with Autovacuum on Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.Autovacuum.html)
- [AWS – Aurora PostgreSQL Parameters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Reference.ParameterGroups.html)
- [AWS – aurora_stat_statements](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora_stat_statements.html)
- [AWS – Monitoring Query Plans and Peak Memory](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Monitoring.Query.Plans.html)
- [Material for MkDocs – Reference](https://squidfunk.github.io/mkdocs-material/reference/)

