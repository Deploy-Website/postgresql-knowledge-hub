# Examining Index Usage — Kiểm tra cách PostgreSQL sử dụng index

Khi một báo cáo chậm, DBA thấy `Seq Scan` trong plan và `idx_scan = 0` trong bảng thống kê. Có nên tạo index mới, sửa truy vấn hay gỡ index đang có? Bài này dùng một bảng vận đơn để kiểm chứng từng giả thuyết và đưa ra quy trình đánh giá trên production.

## Chọn đúng nguồn bằng chứng

| Câu hỏi | Công cụ | Điều cần kiểm tra |
| --- | --- | --- |
| Truy vấn nào đáng ưu tiên? | Log ứng dụng, APM, `pg_stat_statements` nếu đã bật | Tần suất, tổng thời gian, p95 từ các mẫu độ trễ, giờ cao điểm |
| Lần chạy này đọc dữ liệu thế nào? | `EXPLAIN (ANALYZE, BUFFERS)` | Node scan, số dòng, bộ lọc, buffer, bước sắp xếp |
| Vì sao planner chọn đường đọc đó? | `EXPLAIN`, `pg_stats` và thống kê mở rộng | Chênh lệch giữa ước lượng và thực tế ở node đầu tiên bị sai |
| Index có được dùng trong cả chu kỳ nghiệp vụ? | `pg_stat_user_indexes` trên từng máy phục vụ đọc | Chênh lệch bộ đếm giữa hai mốc, lần reset và thay đổi DDL |
| Index có thể gỡ an toàn không? | `pg_index`, `pg_constraint`, `pg_get_indexdef` và lịch tác vụ | Ràng buộc, replica identity, truy vấn hiếm nhưng quan trọng |

Ghi lại SQL do ứng dụng gửi, kiểu và giá trị tham số đại diện, phiên bản server, database, role, máy đang đọc và cấu hình phiên có liên quan. Nếu dùng prepared statement, so cả [custom plan và generic plan](partial-indexes.md). Giá trị trung bình của `pg_stat_statements` không cho biết p95.

!!! warning "EXPLAIN ANALYZE thực sự chạy câu lệnh"
    Bắt đầu bằng `EXPLAIN` nếu chưa biết chi phí. Với ghi dữ liệu, ưu tiên bản sao thử nghiệm. `ROLLBACK` không hoàn tác mọi tác dụng phụ như cấp số sequence hay gọi dịch vụ ngoài. Ngay cả một `SELECT` cũng có thể tiêu thụ I/O hoặc giữ khóa trong lúc đo.

## Thí nghiệm 1 — Cùng index, hai cách đọc hợp lý

### Chuẩn bị dữ liệu

Chạy các khối SQL theo thứ tự trong một phiên thử nghiệm PostgreSQL 15 trở lên. Số đo lấy từ PostgreSQL 16.15 với `track_counts` bật. Cuối bài có `ROLLBACK` để dọn bảng tạm và các đối tượng phụ thuộc.

Có 100 vận đơn thất lạc và 99.900 vận đơn đã giao. Mỗi kho phục vụ đúng một vùng. Đặt statistics target của `state` ở mức 500 để tăng mẫu `ANALYZE` cho bảng thử và giúp tái lập phép đo. Không suy rộng giá trị này thành cấu hình mặc định cho hệ thống.

```sql
BEGIN;
CREATE TEMP TABLE iu_parcels AS
SELECT n AS id, 1 + n % 20 AS depot_id, 101 + n % 20 AS zone_id,
       CASE WHEN n % 1000 = 0 THEN 'lost' ELSE 'delivered' END AS state,
       10000 + n % 8000 AS fee
FROM generate_series(1, 100000) AS g(n);

CREATE INDEX iu_state ON iu_parcels (state);
CREATE INDEX iu_route ON iu_parcels (depot_id, zone_id);
ALTER TABLE iu_parcels ALTER COLUMN state SET STATISTICS 500;
ANALYZE iu_parcels;
```

### Đổi duy nhất giá trị lọc

Báo cáo cần tổng phí nên phải lấy `fee` từ heap. Hãy đọc node ngay dưới `Aggregate`, vì cả hai báo cáo đều trả một dòng tổng.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(fee) FROM iu_parcels WHERE state = 'lost';

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(fee) FROM iu_parcels WHERE state = 'delivered';
```

| Điều kiện | Node đọc | Dòng ước lượng | Dòng thực | `local hit + read` tại node gốc |
| --- | --- | ---: | ---: | ---: |
| `lost` | `Index Scan` trên `iu_state` | 100 | 100 | 102 |
| `delivered` | `Seq Scan` | 99.900 | 99.900 | 768 |

Với `lost`, index xác định đúng 100 vị trí. Với `delivered`, gần như mọi dòng đều cần lấy `fee`. Quét bảng một lượt tránh duyệt thêm các mục index rồi quay về cùng các trang heap. Ước lượng sát thực tế ở cả hai lần. Chưa có bằng chứng cần sửa thống kê hay tắt `enable_seqscan`.

Hai truy vấn phục vụ hai tập dữ liệu khác nhau. Muốn đo **lợi ích của index** cho `lost`, hãy so cùng truy vấn `lost` trước và sau khi thêm index trên bản sao dữ liệu. Không chia 768 cho 102 để kết luận mức tăng tốc.

## Thí nghiệm 2 — Có index đúng cột nhưng ước lượng sai 20 lần

Với dữ liệu thử, biết `depot_id = 7` là đã biết `zone_id = 107`. Mỗi điều kiện riêng khớp 1/20 bảng. Nếu coi chúng độc lập, planner dự đoán `100.000 × 1/20 × 1/20 = 250` dòng. Thực tế cả hai cùng khớp 5.000 dòng.

Giữ nguyên index và chạy hai lần, ở giữa chỉ bổ sung thống kê **functional dependencies** rồi thu thập lại dữ liệu.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(fee) FROM iu_parcels
WHERE depot_id = 7 AND zone_id = 107;

CREATE STATISTICS iu_dep (dependencies) ON depot_id, zone_id FROM iu_parcels;
ANALYZE iu_parcels;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(fee) FROM iu_parcels
WHERE depot_id = 7 AND zone_id = 107;
```

| Quan sát ở `Bitmap Heap Scan` | Trước | Sau |
| --- | ---: | ---: |
| `rows` ước lượng | 250 | 5.000 |
| `actual rows` | 5.000 | 5.000 |
| `Heap Blocks: exact` | 736 | 736 |
| Lượt truy cập buffer cục bộ ở node gốc | 742 | 742 |

Kế hoạch vẫn dùng `Bitmap Index Scan` trên `iu_route` rồi `Bitmap Heap Scan`. Thống kê sửa được ước lượng nhưng không giảm lượng dữ liệu cần đọc. Trong truy vấn có join, sai số đầu vào có thể ảnh hưởng thứ tự join, số lần lặp hoặc lựa chọn thuật toán. Hãy đo lại **toàn bộ câu SQL** trước khi tuyên bố đã cải thiện hiệu năng.

!!! note "Giới hạn của dependencies"
    Dùng khi có quan hệ phụ thuộc giữa các cột của cùng bảng, đặc biệt với điều kiện bằng hằng số hoặc `IN` chứa hằng số. Thống kê này không bảo đảm phát hiện cặp vô lý như kho 7 và vùng 108, cũng không áp dụng chung cho điều kiện khoảng hay ước lượng join. Với các tổ hợp có tần suất đặc biệt cao, xem thêm thống kê `mcv`.

## Đọc plan khi kết quả khác dự đoán

Đi từ node quét lên trên và tìm nơi phát sinh công việc dư đầu tiên.

| Dấu hiệu | Cách kiểm tra tiếp |
| --- | --- |
| `Index Cond` chỉ có một phần điều kiện | So kiểu tham số, toán tử, biểu thức và thứ tự khóa. Xem [Expression Indexes](expression-indexes.md) |
| `Rows Removed by Filter` cao ngay dưới `Limit` | Kiểm tra executor phải đi qua bao nhiêu ứng viên để gặp đủ kết quả. Thử [đổi thứ tự khóa](multicolumn-indexes.md) |
| `Recheck Cond` ở `Bitmap Heap Scan` | Xem `Heap Blocks: exact/lossy` và `Rows Removed by Index Recheck`. Riêng dòng `Recheck Cond` chưa chứng minh có ứng viên sai |
| `Index Only Scan` vẫn có `Heap Fetches` | Xem vùng dữ liệu vừa cập nhật và [visibility map](covering-indexes.md) |
| Ước lượng lệch sau đợt nạp dữ liệu | Kiểm tra `last_analyze`, `last_autoanalyze`, `n_mod_since_analyze` trong `pg_stat_user_tables`. Đánh giá lại sau `ANALYZE` trước khi thêm index |
| `Sort Method: external merge` kèm `Disk` | Kiểm tra tập đầu vào, thứ tự có sẵn và temp I/O. Cân nhắc bộ nhớ theo từng phép sort và số truy vấn đồng thời |

**Đừng bỏ qua `loops`.** Nếu node phía trong nested loop có `actual rows=3 loops=20000`, nó trả tổng cộng khoảng 60.000 dòng. `actual rows` và thời gian node là trung bình mỗi lần lặp. Số buffer đã tính cho các lần thực thi, không nhân tiếp với `loops`. Node cha bao gồm hoạt động của con, nên không cộng buffer dọc toàn cây. `TIMING OFF` ở bài này bỏ đo thời gian từng node nhưng vẫn có thời gian thực thi tổng.

## Kiểm kê index trên một bảng

### 1. Chụp định nghĩa và bộ đếm

Truy vấn sau chỉ đọc catalog và thống kê. Trong bài, giữ nguyên tên bảng tạm. Khi kiểm tra hệ thống thật, chạy riêng câu `SELECT` này và thay `'pg_temp.iu_parcels'` bằng tên đủ schema của bảng cần xem, ví dụ `'logistics.parcels'`. Với bảng partitioned, kiểm tra cả index vật lý của các partition phục vụ truy vấn.

```sql
SELECT now() AS sampled_at, d.stats_reset, s.schemaname, s.relname,
       s.indexrelid, s.indexrelname, s.idx_scan, s.idx_tup_read, s.idx_tup_fetch,
       pg_relation_size(s.indexrelid) AS bytes,
       i.indisprimary, i.indisunique, i.indisexclusion, i.indisreplident,
       i.indisvalid, i.indisready,
       EXISTS (SELECT 1 FROM pg_constraint AS c
               WHERE c.conindid = s.indexrelid) AS has_constraint,
       pg_get_indexdef(s.indexrelid) AS ddl
FROM pg_stat_user_indexes AS s
JOIN pg_index AS i ON i.indexrelid = s.indexrelid
JOIN pg_stat_database AS d ON d.datname = current_database()
WHERE s.relid = 'pg_temp.iu_parcels'::regclass
ORDER BY bytes DESC;
```

Trong lần thử, cả `iu_state` lẫn `iu_route` đều có `idx_scan = 0` dù các plan phía trên vừa dùng chúng. Thử xem thống kê của chính transaction ở cấp bảng khi chưa kết thúc phiên.

```sql
SELECT relname, seq_scan, idx_scan, idx_tup_fetch
FROM pg_stat_xact_user_tables
WHERE relid = 'pg_temp.iu_parcels'::regclass;
```

Lần đo cho thấy `idx_scan = 3` và `idx_tup_fetch = 10100` ở cấp **bảng**. Một lượt tra cứu lấy 100 vận đơn thất lạc, hai lượt bitmap lấy mỗi lượt 5.000 vận đơn theo tuyến. Thống kê tích lũy có độ trễ khi backend chưa công bố số liệu và có thể được cache trong transaction đang đọc. Muốn xác định chính xác index nào phục vụ từng câu, quay lại plan. Bảng tạm sắp bị rollback chỉ dùng để học cách đọc các trường.

| Trường | Ý nghĩa khi đánh giá |
| --- | --- |
| `idx_scan` | Số lượt bắt đầu quét index. Một câu có thể dùng index nhiều lần, chẳng hạn phía trong nested loop |
| `idx_tup_read` | Số mục index trả về qua các lần quét, chưa phải số dòng ứng dụng nhận |
| `idx_tup_fetch` ở cấp index | Số dòng sống được lấy từ heap qua các lần quét index đơn giản. Bitmap heap fetch được tính ở cấp bảng. Index-only scan có thể tránh heap |
| `indisvalid` và `indisready` | Index có hợp lệ để truy vấn và đã sẵn sàng nhận thay đổi từ ghi dữ liệu hay chưa |
| `indisunique`, `indisprimary`, `indisexclusion`, `has_constraint` | Kiểm tra chức năng bảo vệ dữ liệu. Một unique index độc lập vẫn có thể bảo đảm quy tắc nghiệp vụ dù `has_constraint` là false |
| `indisreplident` | Index được chỉ định làm replica identity bằng `USING INDEX`. Với replica identity mặc định, vẫn cần xét primary key |

### 2. Đo trong hai khoảng thời gian có thể so sánh

Chụp cùng truy vấn tại hai mốc bằng **hai transaction riêng** trên cùng instance và database. Nếu dùng PostgreSQL 16 trở lên, có thể thêm `s.last_idx_scan` để xem lần quét gần nhất. Kiểm tra `track_counts`, lịch reset riêng từng đối tượng, failover và thay đổi OID. `stats_reset` cấp database không phản ánh mọi lần reset đơn lẻ.

Ví dụ giả định, index có `idx_scan` tăng từ 120 lên 123 trong một tuần. Ba lượt này có thể thuộc báo cáo quyết toán. Trước khi gỡ, kiểm tra log hoặc plan của báo cáo, cả máy standby phục vụ đọc và chu kỳ chốt tháng. Nếu bộ đếm giảm hoặc index được tạo lại, bắt đầu khoảng đo mới. Không reset bộ đếm dùng chung chỉ để phục vụ một lần điều tra.

### 3. Phân biệt index đang xây với index lỗi

Nếu `indisvalid = false`, kiểm tra tiến độ trong đúng database trước khi can thiệp. Trên hệ thống thật, thay tên bảng như ở bước 1. Khối dưới kết thúc luôn transaction thử nghiệm.

```sql
SELECT pid, command, phase, blocks_done, blocks_total,
       lockers_done, lockers_total, current_locker_pid
FROM pg_stat_progress_create_index
WHERE datname = current_database()
  AND relid = 'pg_temp.iu_parcels'::regclass;

ROLLBACK;
```

Trong bài không có tiến trình tạo index đang chạy nên kết quả trống. Trên bảng thật, đọc `phase` và `current_locker_pid` khi có chờ khóa. `blocks_done / blocks_total` chỉ có ý nghĩa ở pha tương ứng và khi mẫu số khác 0. Nếu không thấy tiến trình, kiểm tra quyền xem thống kê, log DDL và trạng thái index cha/con trước khi kết luận.

!!! warning "Tạo đồng thời thất bại"
    `CREATE INDEX CONCURRENTLY` có thể để lại index không hợp lệ vẫn tốn chi phí ghi. Unique index lỗi ở giai đoạn sau còn có thể tiếp tục kiểm tra duy nhất. Tìm nguyên nhân, kiểm tra ràng buộc và dữ liệu trùng, rồi chọn cách xây lại phù hợp. Chạy lại với `IF NOT EXISTS` chỉ kiểm tra tên, không sửa index lỗi.

## Quyết định giữ, thay hay gỡ trên production

1. **Xác nhận vai trò.** Đối chiếu DDL gồm thứ tự, chiều sắp xếp, collation, operator class, biểu thức, predicate và `INCLUDE`. Hai index cùng bắt đầu bằng một cột có thể khác chức năng. Kiểm tra cả truy vấn kiểm tra khóa ngoại khi xóa hoặc cập nhật bảng cha.
2. **Đo trên bản sao.** Chạy cùng tập tham số và mức đồng thời có và không có ứng viên. Xác nhận kết quả, p95 đọc và ghi, thông lượng, buffer, dung lượng và WAL. Đánh giá cả các tác vụ theo lịch. Kết quả trên bảng tạm không đo được tải này.
3. **Triển khai từng thay đổi.** Nếu thay thế, tạo index mới trước, xác minh `indisvalid` và plan rồi mới xét gỡ bản cũ. Trên bảng thường cần tiếp tục nhận ghi, cân nhắc `CREATE INDEX CONCURRENTLY`, dự trù dung lượng cho cả hai index, theo dõi khóa và replication lag.
4. **Chuẩn bị khôi phục.** Lưu DDL cùng thông tin phụ thuộc, thời gian và dung lượng cần để tạo lại. `DROP INDEX CONCURRENTLY` chỉ nhận một index mỗi lần, không hỗ trợ `CASCADE` hay index trên bảng partitioned. Cả lệnh tạo và gỡ với `CONCURRENTLY` đều phải chạy ngoài transaction block. Việc tạo lại có thể kéo dài hơn mức gián đoạn cho phép.
5. **Đối chiếu sau triển khai.** So cùng khung giờ và cơ cấu truy vấn. Nếu vượt ngưỡng độ trễ đã thống nhất, kiểm tra plan bị ảnh hưởng và thực hiện phương án khôi phục đã thử. Chỉ đóng thay đổi sau khi các tác vụ định kỳ liên quan đã chạy.

## Câu hỏi phỏng vấn

??? question "Một unique index không có lượt quét trong 90 ngày có thể gỡ không?"
    Chưa đủ bằng chứng. Kiểm tra quy tắc duy nhất kể cả partial unique index, ràng buộc phụ thuộc, replica identity và đích `ON CONFLICT`. Lượt đọc thấp không đo được giá trị của việc chặn dữ liệu trùng.

??? question "idx_tup_read lớn hơn idx_tup_fetch có chứng minh index bị bloat?"
    Không. Bitmap scan, index-only scan hoặc dòng không hiển thị đều có thể tạo chênh lệch. Xem plan, lịch cập nhật và sự thay đổi dung lượng so với lượng dữ liệu trước khi điều tra bloat hoặc đề xuất `REINDEX`.

??? question "Sau khi thêm thống kê, chi phí ước lượng tăng. Có phải truy vấn chậm hơn?"
    Trong thí nghiệm 2, planner đã tính đến 5.000 dòng thay vì 250. Cost là đơn vị tương đối của mô hình ước lượng. So thời gian thực, lượng công việc và độ trễ ứng dụng qua các lần chạy tương đương để kết luận.

## Liên quan

- [Tổng quan Indexes](overview.md) · [Đọc EXPLAIN ANALYZE](../explain.md) · [Bài tự kiểm tra về PostgreSQL Indexing của Markus Winand](https://use-the-index-luke.com/3-minute-quiz/postgresql)
- [PostgreSQL – Examining Index Usage](https://www.postgresql.org/docs/current/indexes-examine.html) · [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
- [Cumulative Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html) · [pg_index](https://www.postgresql.org/docs/current/catalog-pg-index.html) · [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · [Progress Reporting](https://www.postgresql.org/docs/current/progress-reporting.html#CREATE-INDEX-PROGRESS-REPORTING) · [DROP INDEX](https://www.postgresql.org/docs/current/sql-dropindex.html)
