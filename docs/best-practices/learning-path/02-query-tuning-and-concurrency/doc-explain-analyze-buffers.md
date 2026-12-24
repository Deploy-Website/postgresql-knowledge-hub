# Đọc EXPLAIN (ANALYZE, BUFFERS)

!!! abstract "Mục tiêu"

    - Hiểu cách PostgreSQL lựa chọn và thực thi Execution Plan.
    - Phân biệt chi phí ước tính, thời gian thực tế, số dòng và Buffer I/O.
    - Xác định bottleneck bằng bằng chứng thay vì tạo index theo cảm tính.
    - Thực hành tối ưu truy vấn booking và tồn kho trên môi trường thử nghiệm.

## 1. Bản chất vấn đề

SQL mô tả **cần lấy dữ liệu gì**, còn Execution Plan mô tả **database sẽ lấy dữ liệu bằng cách nào**. Hai truy vấn trả cùng kết quả có thể tiêu thụ tài nguyên rất khác nhau.

```mermaid
flowchart TD
    A[SQL] --> B[Parser và Rewriter]
    B --> C[Planner]
    D[Statistics và Index] --> C
    C --> E[Execution Plan]
    E --> F[Executor]
    F --> G[Rows, Time, Buffers]
```

=== "EXPLAIN"

    ```sql
    EXPLAIN SELECT * FROM booking WHERE id = 100;
    ```

    Chỉ lập kế hoạch, không thực thi truy vấn chính. Vẫn có thể cần khóa và tài nguyên để lập kế hoạch.

=== "EXPLAIN ANALYZE"

    ```sql
    EXPLAIN (ANALYZE) SELECT * FROM booking WHERE id = 100;
    ```

    Thực thi truy vấn và thu thập thống kê thực tế.

=== "ANALYZE + BUFFERS"

    ```sql
    EXPLAIN (ANALYZE, BUFFERS)
    SELECT * FROM booking WHERE id = 100;
    ```

    Bổ sung số lần truy cập block. PostgreSQL 18 tự bật BUFFERS khi dùng ANALYZE; khai báo rõ giúp tài liệu dễ đọc và tương thích với các phiên bản cũ.

!!! danger "ANALYZE thực sự chạy câu lệnh"

    Không chạy tùy tiện trên production, kể cả SELECT có thể tốn CPU, I/O, giữ snapshot, khóa hoặc gọi hàm có side effect. Với UPDATE, DELETE, INSERT, dữ liệu thực sự bị thay đổi nếu commit. Ưu tiên staging có dữ liệu đại diện.

## 2. Đọc một Execution Plan

Ví dụ minh họa (số liệu giả định, không phải benchmark):

```text title="Execution Plan mẫu" hl_lines="1 2 3 4 5"
Index Scan using booking_pkey on booking
  (cost=0.42..8.44 rows=1 width=48)
  (actual time=0.025..0.027 rows=1 loops=1)
  Index Cond: (id = 100)
  Buffers: shared hit=3 read=1
Planning Time: 0.150 ms
Execution Time: 0.045 ms
```

| Trường | Ý nghĩa | Cách đọc |
| --- | --- | --- |
| `cost=0.42..8.44` | Startup cost và total cost ước tính | Đơn vị chi phí planner, không phải ms |
| `rows=1` trong cost | Số dòng đầu ra ước tính mỗi lần chạy node | Không phải số dòng đã quét |
| `width=48` | Kích thước trung bình ước tính của dòng đầu ra (byte) | Hữu ích khi đánh giá Sort/Hash |
| `actual time=0.025..0.027` | Thời gian đến dòng đầu tiên và hoàn thành node, ms | Trung bình mỗi loop |
| `actual rows=1` | Số dòng đầu ra thực tế trung bình mỗi loop | So với estimated rows |
| `loops=1` | Số lần node được thực thi | Quan trọng với Nested Loop |
| `Index Cond` | Điều kiện được áp dụng trong truy cập index | Không đồng nghĩa mọi điều kiện đều được index hỗ trợ |
| `Buffers` | Lượt truy cập block | Không phải số block duy nhất |
| `Planning Time` | Thời gian lập kế hoạch | Không phải toàn bộ latency của ứng dụng |
| `Execution Time` | Thời gian thực thi phía server được EXPLAIN đo | Không bao gồm truyền kết quả qua mạng |

### Startup cost và total cost

Startup cost phản ánh công việc trước khi có thể trả dòng đầu tiên; total cost giả định node được chạy đến hết. `LIMIT` có thể khiến executor dừng sớm. Vì vậy, estimated rows và actual rows có thể khác nhau mà không phải lỗi statistics.

### Đọc cây plan

```text
Limit
  -> Sort
       -> Hash Join
            -> Seq Scan on booking
            -> Hash
                 -> Seq Scan on property
```

Đọc từ các node lá để hiểu dữ liệu đến từ đâu, sau đó theo đường lên node cha. Đây là cây phụ thuộc, không phải timeline tuyệt đối; executor có thể lấy dữ liệu theo nhu cầu, xen kẽ hoặc chạy song song.

!!! warning "Không cộng thời gian và buffers của tất cả node"

    Các chỉ số của node cha bao gồm công việc của node con. Với node có nhiều loop, thời gian và rows thực tế là trung bình mỗi lần chạy; buffers là tổng lượt truy cập, không nhân thêm loops. Parallel plan cần xem thêm thống kê worker, không suy diễn thời gian wall-clock từ phép cộng các worker.

??? example "Bài tập: Nested Loop thực hiện bao nhiêu công việc?"

    ```text
    Index Scan on booking (actual time=0.010..0.040 rows=5 loops=10000)
      Buffers: shared hit=40000
    ```

    Node trả khoảng 50.000 dòng cộng dồn; tổng thời gian node xấp xỉ 400 ms trong trường hợp tuần tự. 40.000 là tổng lượt buffer hit, không nhân với 10.000. Số liệu có thể đã được làm tròn.

## 3. BUFFERS: hiểu đúng I/O

| Chỉ số | Ý nghĩa |
| --- | --- |
| `shared hit` | Block đã có trong PostgreSQL shared buffers |
| `shared read` | Block được đọc vào shared buffers; có thể đến từ cache hệ điều hành hoặc storage |
| `shared dirtied` | Block sạch trước đó bị sửa đổi trong quá trình xử lý |
| `shared written` | Block bẩn được backend ghi trong quá trình xử lý |
| `local hit/read/...` | Block của temporary relation sử dụng local buffers |
| `temp read/written` | Block I/O của dữ liệu làm việc tạm, ví dụ Sort/Hash spill |

```sql
SHOW block_size;
SHOW track_io_timing;
```

Với block 8192 byte (mặc định phổ biến), `shared read=10000` tương đương khoảng 78,125 MiB lượt đọc block. Không thể kết luận đó là 78,125 MiB đọc vật lý từ EBS hoặc Aurora storage.

Buffer hit ratio của một plan có thể tính bằng `hit / (hit + read)` khi mẫu số khác 0. Chỉ số này không phải tỷ lệ block duy nhất và không chứng minh truy vấn nhanh: CPU, lock, số lần truy cập lặp lại vẫn có thể rất lớn.

!!! tip "I/O timing"

    Khi `track_io_timing` được bật, EXPLAIN với BUFFERS có thể hiển thị thời gian I/O. Kiểm tra quyền và overhead trước khi bật, đặc biệt với RDS/Aurora. Không bật global chỉ để thử một truy vấn. Thời gian I/O không phải toàn bộ thời gian thực thi.

## 4. Các Plan Node thường gặp

| Node | Cơ chế | Khi nào hợp lý / cần điều tra |
| --- | --- | --- |
| Seq Scan | Duyệt bảng | Tốt khi đọc phần lớn bảng hoặc bảng nhỏ |
| Index Scan | Dùng index tìm tuple trong heap | Tốt khi chọn ít dòng; kiểm tra truy cập heap |
| Index Only Scan | Lấy dữ liệu từ index khi đủ cột | `Heap Fetches` vẫn có thể > 0 do visibility map |
| Bitmap Index Scan + Bitmap Heap Scan | Gom vị trí tuple rồi truy cập heap | Phù hợp nhiều dòng rải rác; xem exact/lossy blocks |
| Nested Loop | Lặp inner theo outer | Tốt khi outer nhỏ và inner có index; chú ý loops |
| Hash Join | Tạo hash table rồi dò khóa join | Phù hợp equi-join; kiểm tra Batches và temp I/O |
| Merge Join | Join hai luồng có thứ tự | Hữu ích khi đã có thứ tự hoặc sort phù hợp |
| Sort / Incremental Sort | Sắp xếp toàn bộ hoặc theo nhóm đã có prefix thứ tự | Kiểm tra Sort Method và spill |
| HashAggregate / GroupAggregate | Tổng hợp dữ liệu | Kiểm tra số nhóm, bộ nhớ và sort |
| Gather / Gather Merge | Thu kết quả từ parallel workers | So sánh Workers Planned và Launched |
| Memoize | Cache kết quả inner theo tham số | Kiểm tra Hits, Misses, Evictions |

!!! info "Index Cond, Filter và Recheck Cond"

    `Index Cond` giới hạn truy cập index; `Filter` loại dòng sau khi node đã lấy được ứng viên. `Recheck Cond` kiểm tra lại điều kiện khi cần, thường gặp với bitmap scan. Sự xuất hiện của Filter hoặc Recheck Cond không tự động là lỗi. Xem Rows Removed by Filter, Rows Removed by Index Recheck và Heap Blocks.

## 5. Lab: tạo dữ liệu một triệu booking

Chạy trong database thử nghiệm riêng. Ví dụ độc lập với schema của các bài trước. Dữ liệu được tạo xác định theo ID để có thể tái lập; không dùng dữ liệu khách hàng thật.

```sql title="01-init.sql"
CREATE SCHEMA explain_lab;
SET search_path = explain_lab, public;

CREATE TABLE property (
    id integer PRIMARY KEY,
    name text NOT NULL
);
INSERT INTO property
SELECT i, 'Hotel ' || i FROM generate_series(1, 100) AS g(i);

CREATE TABLE booking (
    id bigint PRIMARY KEY,
    property_id integer NOT NULL REFERENCES property(id),
    check_in date NOT NULL,
    status text NOT NULL CHECK (status IN ('CONFIRMED','CANCELLED')),
    amount numeric(12,2) NOT NULL CHECK (amount >= 0),
    note text NOT NULL
);

INSERT INTO booking
SELECT i,
       CASE WHEN i % 10 < 7 THEN 1 + (i / 10 % 10)
            ELSE 11 + (i / 10 % 90) END,
       DATE '2026-01-01' + (i / 100 % 365)::int,
       CASE WHEN i % 13 = 0 THEN 'CANCELLED' ELSE 'CONFIRMED' END,
       (5000 + i % 50000)::numeric,
       repeat('x', 80)
FROM generate_series(1, 1000000) AS g(i);

ANALYZE booking;
ANALYZE property;
```

```sql
SELECT property_id, count(*)
FROM explain_lab.booking GROUP BY property_id ORDER BY count(*) DESC;
SELECT pg_size_pretty(pg_total_relation_size('explain_lab.booking'));
```

!!! note "Chuẩn bị session"

    Các ví dụ dưới đây dùng `SET search_path = explain_lab, public;` trong cùng session. Nếu mở session mới cần thiết lập lại. Không tạo schema này trên production.

## 6. Case study: tối ưu danh sách booking

=== "Baseline"

    ```sql
    EXPLAIN (ANALYZE, BUFFERS)
    SELECT id, check_in, amount
    FROM booking
    WHERE property_id = 25 AND status = 'CONFIRMED'
      AND check_in >= DATE '2026-06-01'
      AND check_in < DATE '2026-07-01'
    ORDER BY check_in DESC, id DESC LIMIT 50;
    ```

    Kiểm tra có Seq Scan, Filter và Sort không. Ghi lại execution time, buffers, rows removed và estimated/actual rows.

=== "Composite partial index"

    ```sql
    CREATE INDEX ix_booking_confirmed_date
    ON booking (property_id, check_in DESC, id DESC)
    INCLUDE (amount)
    WHERE status = 'CONFIRMED';
    ANALYZE booking;
    ```

    Chạy lại truy vấn baseline. Index có thể hỗ trợ điều kiện property, khoảng ngày, thứ tự và LIMIT; INCLUDE giúp truy vấn đủ cột cho Index Only Scan nếu visibility cho phép.

=== "Kiểm tra visibility"

    ```sql
    VACUUM (ANALYZE) booking;
    ```

    Chạy ngoài transaction block, chỉ trong lab. Chạy lại EXPLAIN để quan sát Heap Fetches. VACUUM không bảo đảm mọi page sẽ all-visible trong mọi workload.

Ví dụ so sánh **giả định** để luyện đọc, không phải kết quả từ lab:

| Metric | Trước | Sau |
| --- | ---: | ---: |
| Execution Time | 80 ms | 0,8 ms |
| Shared hit | 8.000 | 8 |
| Shared read | 10.000 | 2 |
| Output rows | 50 | 50 |

Mức giảm thời gian trong ví dụ là 100 lần, nhưng không được dùng để cam kết hiệu năng production. Chi phí index gồm storage, WAL, cập nhật index và vacuum. Partial index chỉ được dùng nếu planner chứng minh điều kiện truy vấn suy ra predicate của index; generic prepared plan có thể không chứng minh được điều kiện tham số hóa.

### Điều kiện lọc ngày (SARGability)

=== "Khó tận dụng index ngày thông thường"

    ```sql
    SELECT id FROM booking
    WHERE date_trunc('month', check_in::timestamp) = TIMESTAMP '2026-06-01';
    ```

=== "Khoảng ngày rõ ràng"

    ```sql
    SELECT id FROM booking
    WHERE check_in >= DATE '2026-06-01'
      AND check_in < DATE '2026-07-01';
    ```

    Cho phép planner cân nhắc index trên check_in nếu có. Index ở case trước có cột dẫn đầu property_id, do đó không mặc định tối ưu cho truy vấn chỉ lọc ngày. Expression index cũng là phương án nếu workload cần biểu thức đó.

## 7. Cardinality Estimation: estimated rows khác actual rows

Nếu node ước tính 10 dòng nhưng trả 10.000 dòng (cùng một loop), sai lệch là 1.000 lần. Planner có thể chọn Nested Loop hoặc chiến lược cấp bộ nhớ không phù hợp.

Các nguyên nhân: statistics cũ, data skew, tương quan giữa cột, biểu thức hoặc tham số. Không kết luận sai statistics nếu node bị LIMIT dừng sớm hoặc có hành vi thực thi đặc biệt.

```sql
SELECT attname, n_distinct, null_frac, most_common_vals,
       most_common_freqs, correlation
FROM pg_stats
WHERE schemaname = 'explain_lab' AND tablename = 'booking';

ANALYZE explain_lab.booking;
```

Nếu thống kê chưa đủ, có thể thử tăng statistics target có chọn lọc:

```sql
ALTER TABLE explain_lab.booking ALTER COLUMN property_id SET STATISTICS 500;
ANALYZE explain_lab.booking;
```

Với điều kiện nhiều cột tương quan, thử extended statistics:

```sql
CREATE STATISTICS explain_lab.st_booking_property_status (mcv, dependencies)
ON property_id, status FROM explain_lab.booking;
ANALYZE explain_lab.booking;
```

Đo lại trước/sau. Extended statistics không giải quyết mọi loại tương quan và không phải giải pháp tổng quát cho join selectivity.

## 8. Sort, Hash và work_mem

```sql
BEGIN;
SET LOCAL work_mem = '1MB';
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, amount, note FROM booking ORDER BY amount, id;
ROLLBACK;
```

Quan sát `Sort Method: external merge`, `Disk`, `temp read/written` nếu có. Thử lại với mức 32MB trong lab, giữ các điều kiện khác tương đương. Không đảm bảo 32MB đủ cho một triệu dòng.

```text
Sort Method: external merge  Disk: 45000kB
Buffers: shared hit=1200 read=17000, temp read=5600 written=5700
```

Các số trên chỉ minh họa. `Disk` là không gian tạm của sort, không nhất thiết bằng tổng số byte I/O tạm. Hash Join có `Batches > 1` thường cho thấy chia batch và có thể phát sinh I/O tạm; xác nhận bằng temp buffers.

!!! warning "Không tăng work_mem toàn hệ thống theo cảm tính"

    work_mem áp dụng cho từng thao tác đủ điều kiện, không phải giới hạn RAM của một connection. Nhiều node, session, parallel worker có thể cấp phát đồng thời; hash còn chịu hash_mem_multiplier. Ưu tiên giảm số dòng, index hỗ trợ thứ tự hoặc cấu hình session có kiểm soát.

## 9. Join và số vòng lặp

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT p.name, count(*)
FROM property p JOIN booking b ON b.property_id = p.id
WHERE b.check_in >= DATE '2026-06-01'
  AND b.check_in < DATE '2026-07-01'
GROUP BY p.name;
```

Đọc số dòng vào/ra của mỗi nhánh, thuật toán join, số loops, buffer và estimated rows. Một Hash Join có thể là lựa chọn tối ưu dù có index; Nested Loop có thể rất tốt với ít outer rows. Không dùng `enable_seqscan=off` hay `enable_nestloop=off` như giải pháp lâu dài; chỉ dùng để đối chiếu giả thuyết trong lab nếu cần.

## 10. EXPLAIN trong Spring Boot và Prepared Statement

Truy vấn từ JDBC có thể dùng prepared statement. Khi server sử dụng generic plan, giá trị tham số cụ thể không được sử dụng để tối ưu như custom plan. Với tenant có data skew, cần kiểm tra cả tenant lớn và nhỏ.

```sql
PREPARE booking_by_property(int) AS
SELECT id, check_in FROM booking
WHERE property_id = $1 AND status = 'CONFIRMED'
ORDER BY check_in DESC, id DESC LIMIT 50;

BEGIN;
SET LOCAL plan_cache_mode = force_custom_plan;
EXPLAIN (ANALYZE, BUFFERS) EXECUTE booking_by_property(1);
EXPLAIN (ANALYZE, BUFFERS) EXECUTE booking_by_property(25);
COMMIT;

BEGIN;
SET LOCAL plan_cache_mode = force_generic_plan;
EXPLAIN (ANALYZE, BUFFERS) EXECUTE booking_by_property(1);
COMMIT;
DEALLOCATE booking_by_property;
```

Chỉ ép plan để chẩn đoán. Hành vi JDBC còn phụ thuộc driver, prepareThreshold, connection pool và query thực tế. Không nội suy dữ liệu nhạy cảm vào log SQL.

## 11. Phân tích DML và WAL an toàn

```sql
BEGIN;
SET LOCAL lock_timeout = '1s';
SET LOCAL statement_timeout = '15s';
EXPLAIN (ANALYZE, BUFFERS, WAL)
UPDATE booking SET amount = amount + 100 WHERE id = 100;
ROLLBACK;
```

!!! danger "ROLLBACK không loại bỏ mọi tác động"

    DML vẫn tạo WAL, khóa, phiên bản tuple và tải hệ thống. Sequence và side effect ngoài transaction có thể không hoàn tác. Chỉ thực hành trên lab; nếu gặp lỗi timeout cần rollback transaction. WAL records, fpi và bytes phản ánh WAL được ghi nhận trong thực thi, không phải toàn bộ chi phí hệ thống.

## 12. Thu thập plan phục vụ production

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS, FORMAT JSON)
SELECT id FROM booking WHERE id = 100;
```

`SETTINGS` hiển thị các thiết lập ảnh hưởng planning khác giá trị mặc định tích hợp. JSON phù hợp lưu trữ và phân tích tự động. Với truy vấn nhiều node và overhead đo thời gian, thử `TIMING OFF` để giữ actual rows, buffers và tổng execution time nhưng không có timing riêng từng node.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT count(*) FROM booking;
```

PostgreSQL 18 hỗ trợ `SERIALIZE TEXT` để đo chi phí chuyển đổi đầu ra, nhưng không truyền kết quả đến client. Vì thế EXPLAIN không thay thế đo latency API, JDBC mapping, network hay HikariCP connection acquisition.

### Tìm truy vấn đáng tối ưu

Nếu pg_stat_statements đã được cài đặt và cấu hình đúng:

```sql
SELECT queryid, calls, total_exec_time, mean_exec_time,
       rows, shared_blks_hit, shared_blks_read, temp_blks_written
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 20;
```

Đây là số liệu tích lũy theo khoảng thống kê, không phải P95/P99. So sánh delta trong khoảng quan sát, kiểm tra reset và chọn query theo tác động SLA.

### Phân biệt query chậm do execution với lock wait

```sql
SELECT pid, state, wait_event_type, wait_event,
       now() - query_start AS query_age,
       pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database() AND state = 'active'
  AND pid <> pg_backend_pid();
```

Nếu đang chờ lock, ưu tiên xác định transaction chặn thay vì tạo index ngay. Trên Aurora, đối chiếu database load, wait events, CPU, I/O và connection metrics trong CloudWatch Database Insights. PostgreSQL buffer read không ánh xạ trực tiếp 1:1 sang hóa đơn I/O Aurora.

## 13. Runbook phân tích bottleneck

```mermaid
flowchart TD
    A[Query chậm] --> B{Có lock wait?}
    B -->|Có| C[Điều tra blocking transaction]
    B -->|Không| D[Thu plan an toàn]
    D --> E{Rows estimate sai lớn?}
    E -->|Có| F[Kiểm tra statistics và skew]
    E -->|Không| G{Temp spill hoặc nhiều buffers?}
    G -->|Có| H[Giảm dữ liệu, index, memory có kiểm soát]
    G -->|Không| I[Kiểm tra CPU, loops, network, pool]
    C --> J[Đo lại và theo dõi]
    F --> J
    H --> J
    I --> J
```

| Dấu hiệu | Giả thuyết | Hành động xác minh |
| --- | --- | --- |
| Seq Scan + nhiều rows removed | Predicate chọn ít dữ liệu | Kiểm tra selectivity, index, biểu thức |
| Estimated rows lệch lớn | Statistics/skew | ANALYZE, pg_stats, tham số |
| Nested Loop loops lớn | Outer nhiều dòng | Kiểm tra estimate và index inner |
| Sort external merge | Spill | Temp buffers, giảm input, work_mem session |
| Index Only Scan heap fetches lớn | Visibility map chưa thuận lợi | Kiểm tra vacuum và update churn |
| Shared hit rất lớn, read thấp | Truy cập lặp / CPU | Kiểm tra loops và tổng thời gian |
| Workers Launched thấp hơn Planned | Thiếu parallel workers khả dụng | Kiểm tra tải và cấu hình |
| Execution nhanh, API chậm | Pool, mạng, mapping, N+1 | Đo tracing và application metrics |

## 14. Benchmark trước và sau tối ưu

1. Giữ cùng SQL, tham số, dữ liệu, phiên bản, instance và cấu hình trừ yếu tố cần kiểm thử.
2. Chạy nhiều lần, tách warm-up; ghi nhận cache state, concurrency và tải nền. Không xóa cache hay restart production để tạo cold cache.
3. Kiểm tra kết quả nghiệp vụ giống nhau; ghi execution time, buffers, rows, plan shape, WAL và temp I/O.
4. Đo median và tail latency bằng workload đại diện; EXPLAIN một lần không cung cấp P95/P99.
5. Đánh giá chi phí index đối với ghi, storage, vacuum và replica lag trước khi rollout.

??? example "Bài tập thực hành"

    **Bài 1:** Chạy case booking với property_id 1 và 25. So sánh plan, số dòng và buffer.

    **Bài 2:** Chạy truy vấn sort ở hai mức work_mem. Xác định spill bằng Sort Method và temp buffers.

    **Bài 3:** Bỏ LIMIT trong truy vấn danh sách. Quan sát planner có đổi chiến lược không. Không mặc định index scan luôn thắng.

    **Bài 4:** So sánh generic và custom plan. Ghi nhận khác biệt nếu có, không ép kết quả phải khác.

## 15. Production checklist

- [ ] Xác định query và SLA bị ảnh hưởng.
- [ ] Kiểm tra blocking session trước khi tối ưu SQL.
- [ ] Thu plan với tham số đại diện, không lộ dữ liệu nhạy cảm.
- [ ] Hiểu rows, loops, cost và inclusive timing.
- [ ] Không nhầm buffer read với physical disk read.
- [ ] Kiểm tra statistics, index predicate và selectivity.
- [ ] Đánh giá temp spill và tổng memory theo concurrency.
- [ ] Benchmark trước/sau và kiểm tra tính đúng đắn.
- [ ] Có phương án migration, rollback và monitoring.
- [ ] Không chạy DML ANALYZE tùy tiện trên production.

!!! success "Ghi nhớ"

    Đọc plan để hiểu nguyên nhân, không để tìm một node bị coi là xấu. Ưu tiên giảm công việc thực tế và cải thiện latency/throughput của workload, thay vì chỉ giảm cost hoặc tăng cache hit ratio.

## 16. Dọn dẹp lab

!!! danger "Chỉ chạy trong database thử nghiệm"

    Lệnh sau xóa toàn bộ object trong schema lab và có thể xóa object phụ thuộc. Kiểm tra database và dependencies trước khi chạy.

    ```sql
    SELECT current_database();
    DROP SCHEMA explain_lab CASCADE;
    ```

## 17. Tài liệu tham khảo

- [PostgreSQL 18 – Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
- [PostgreSQL 18 – EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)
- [PostgreSQL 18 – ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html)
- [Planner Statistics](https://www.postgresql.org/docs/18/planner-stats.html)
- [Index-only Scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)
- [Resource Consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [Material for MkDocs – Reference](https://squidfunk.github.io/mkdocs-material/reference/)

Phạm vi: PostgreSQL 18. Các plan và timing minh họa được ghi rõ là giả định; script chưa được chạy trên PostgreSQL thực tế hoặc build trong dự án MkDocs của người đọc.

