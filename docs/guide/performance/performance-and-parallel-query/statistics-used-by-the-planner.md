# Statistics Used by the Planner

Một cửa hàng có 50% giao dịch đến từ web và 50% thanh toán bằng tiền mặt. Nếu nhân hai tỷ lệ, planner dự đoán 25% giao dịch vừa qua web vừa dùng tiền mặt. Thực tế chỉ có **0,1%**. Một index đúng cột có thể vẫn đi kèm ước lượng sai 250 lần.

Bài này dùng `pg_stats`, `pg_stats_ext` và hai loại extended statistics để sửa ước lượng cho `WHERE` và `GROUP BY`. Mục tiêu là kiểm tra riêng độ chính xác của dự đoán và lượng công việc thật sự thay đổi.

## Planner lấy thông tin ở đâu?

Planner cần ước lượng số dòng đi qua mỗi node, còn gọi là *cardinality*. Con số này ảnh hưởng đến thứ tự join, thuật toán join, kích thước bảng hash và lựa chọn giữa quét tuần tự với dùng index.

| Nguồn | Trường nên đọc | Ý nghĩa |
| --- | --- | --- |
| `pg_class` | `reltuples`, `relpages` | Số dòng và số trang ước tính. Planner có thể điều chỉnh theo kích thước hiện tại |
| `pg_stats` | `null_frac`, `avg_width` | Tỷ lệ `NULL` và độ rộng trung bình của giá trị |
| `pg_stats` | `n_distinct` | Số dương là số giá trị phân biệt ước tính. Số âm biểu diễn tỷ lệ theo số dòng, ví dụ `-0.5` tương ứng khoảng nửa số dòng |
| `pg_stats` | `most_common_vals`, `most_common_freqs` | Các giá trị thường gặp và tần suất tương ứng theo vị trí |
| `pg_stats` | `histogram_bounds` | Các biên chia phần dữ liệu ngoài danh sách phổ biến thành những khoảng có số dòng xấp xỉ nhau |
| `pg_stats` | `correlation` | Tương quan giữa thứ tự vật lý của dòng và thứ tự giá trị một cột. Ảnh hưởng chi phí lấy dòng theo index |
| `pg_stats_ext` | `most_common_vals`, `dependencies`, `n_distinct` | Thông tin kết hợp nhiều cột trên cùng bảng |

`correlation` gần 1 hoặc −1 không cho biết hai cột có phụ thuộc nhau hay không. Đó là quan hệ giữa thứ tự vật lý và thứ tự logic của **một cột**. Cần một đối tượng thống kê mở rộng để mô tả phân bố chung.

## Thực hành 1 — Tìm tổ hợp hiếm trong hai giá trị phổ biến

Dùng một phiên thử nghiệm PostgreSQL 15 trở lên. Các số đo lấy từ PostgreSQL 16.15. Chạy theo thứ tự, `ROLLBACK` ở cuối. Index và thống kê chỉ tồn tại trong thí nghiệm.

### 1. Xác nhận phân bố thật

`channel` là kênh bán, `method` là hình thức thanh toán. Cửa hàng cho phép tạo đơn trên web rồi trả tiền mặt khi nhận hàng. Nhóm này hiếm hơn nhóm thanh toán thẻ trên web.

```sql
BEGIN;
CREATE TEMP TABLE pt_sales AS
SELECT n AS id,
       CASE WHEN n % 2 = 0 THEN 'web' ELSE 'store' END AS channel,
       CASE WHEN n % 1000 = 0 OR (n % 2 = 1 AND n % 1000 <> 1)
            THEN 'cash' ELSE 'card' END AS method,
       1 + n % 200 AS branch_id, 1 + n % 20 AS area_id,
       5000 + n % 4000 AS amount
FROM generate_series(1, 100000) AS g(n);

CREATE INDEX pt_sale_pair ON pt_sales (channel, method);
ALTER TABLE pt_sales ALTER COLUMN channel SET STATISTICS 500;
ANALYZE pt_sales;

SELECT channel, method, count(*) FROM pt_sales
GROUP BY channel, method ORDER BY channel, method;
```

| Kênh | Tiền mặt | Thẻ | Tổng |
| --- | ---: | ---: | ---: |
| `store` | 49.900 | 100 | 50.000 |
| `web` | 100 | 49.900 | 50.000 |
| Tổng | 50.000 | 50.000 | 100.000 |

Statistics target 500 tăng cỡ mẫu được yêu cầu cho `ANALYZE` trong bài để kết quả trên bảng 100.000 dòng có thể tái lập. Tăng độ chi tiết của thống kê đơn cột vẫn chưa mô tả được **cặp** giá trị.

### 2. So thống kê đơn cột với plan

```sql
SELECT attname, n_distinct, most_common_vals, most_common_freqs, correlation
FROM pg_stats
WHERE schemaname = (SELECT nspname FROM pg_namespace
                    WHERE oid = pg_my_temp_schema())
  AND tablename = 'pt_sales' AND attname IN ('channel', 'method');

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(amount) FROM pt_sales WHERE channel = 'web' AND method = 'cash';
```

Hai cột đều có `n_distinct = 2` và tần suất `{0.5,0.5}`. Khi chưa có thông tin chung, phép tính gần đúng là `100.000 × 0,5 × 0,5 = 25.000`. Đọc node quét bên dưới `Aggregate`.

```text
Bitmap Heap Scan on pt_sales   (rows=25000) (actual rows=100 loops=1)
  Heap Blocks: exact=100
  -> Bitmap Index Scan on pt_sale_pair  (rows=25000) (actual rows=100 loops=1)
```

Đã có index, đã chạy `ANALYZE`, tần suất riêng từng cột cũng đúng. Đây là lúc kiểm tra giả định độc lập thay vì thêm một index giống hệt.

### 3. Ghi nhận tần suất chung bằng MCV

`CREATE STATISTICS` khai báo dữ liệu cần thu thập. Phải chạy `ANALYZE` sau đó để điền thông tin. `mcv` lưu các tổ hợp giá trị và tần suất quan sát được.

```sql
CREATE STATISTICS pt_pair (mcv) ON channel, method FROM pt_sales;
ANALYZE pt_sales;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(amount) FROM pt_sales WHERE channel = 'web' AND method = 'cash';

SELECT most_common_vals, most_common_freqs, most_common_base_freqs
FROM pg_stats_ext
WHERE schemaname = (SELECT nspname FROM pg_namespace
                    WHERE oid = pg_my_temp_schema())
  AND tablename = 'pt_sales' AND statistics_name = 'pt_pair';
```

Trong kết quả `pg_stats_ext`, tìm vị trí của cặp `{web,cash}`. Đọc cùng vị trí trong `most_common_freqs` và `most_common_base_freqs`. Lần đo cho `0.001` và `0.25`. Cột thứ hai là tần suất dự kiến nếu coi hai giá trị độc lập.

| Chỉ số của cùng truy vấn | Trước MCV | Sau MCV |
| --- | ---: | ---: |
| Ước lượng tại `Bitmap Heap Scan` | 25.000 | 100 |
| Số dòng thực | 100 | 100 |
| Trang heap chính xác | 100 | 100 |
| Lượt truy cập buffer cục bộ tại gốc | 102 | 102 |

**Ước lượng đã đúng nhưng chưa giảm số trang cần đọc.** Cả hai kế hoạch đều dùng bitmap trên `pt_sale_pair`. Nếu tập này là đầu vào của một phép join, sai số có thể khiến planner chọn nhầm bên xây hash hoặc dự đoán sai số lượt tra cứu. Hãy đo lại truy vấn đầy đủ để biết có thay đổi đường thực thi không.

## Thực hành 2 — Ước lượng số nhóm

Mỗi chi nhánh chỉ thuộc một vùng. Có 200 giá trị `branch_id` và 20 giá trị `area_id`, nhưng chỉ có 200 cặp hợp lệ. Ước lượng số nhóm cần một loại thống kê khác.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT branch_id, area_id, sum(amount) FROM pt_sales GROUP BY branch_id, area_id;

CREATE STATISTICS pt_groups (ndistinct) ON branch_id, area_id FROM pt_sales;
ANALYZE pt_sales;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT branch_id, area_id, sum(amount) FROM pt_sales GROUP BY branch_id, area_id;

ROLLBACK;
```

| Quan sát tại `HashAggregate` | Trước `ndistinct` | Sau `ndistinct` |
| --- | ---: | ---: |
| Số nhóm ước lượng | 4.000 | 200 |
| Số nhóm thực | 200 | 200 |
| `Memory Usage` | 225 kB | 48 kB |
| `Batches` | 1 | 1 |
| Dòng đầu vào | 100.000 | 100.000 |

Cùng một thuật toán, cùng tập dữ liệu nhưng kích thước bộ nhớ ghi nhận cho node hash đã thay đổi. Cả hai vẫn đọc 768 buffer cục bộ và chỉ dùng một batch. Không có căn cứ để suy ra thời gian giảm cùng tỷ lệ với bộ nhớ.

## Chọn loại thống kê và chi phí duy trì

| Dấu hiệu | Nên thử | Giới hạn |
| --- | --- | --- |
| Sau backfill, phân bố một cột đã đổi | `ANALYZE` bảng hoặc nhóm cột liên quan | Kiểm tra tác động I/O của việc lấy mẫu |
| Giá trị quan trọng không được mô tả đủ trong MCV hoặc histogram | Tăng `SET STATISTICS` riêng cho cột rồi phân tích lại | Tăng chi phí lấy mẫu, lưu trữ và lập kế hoạch |
| Một cột gần như quyết định cột khác khi lọc bằng hằng | `dependencies` | Không dùng để suy ra mọi điều kiện khoảng hoặc phát hiện mọi cặp bất khả thi |
| Một số tổ hợp xuất hiện lệch so với tích xác suất | `mcv` | Danh sách có giới hạn, cần kiểm tra tổ hợp cần tìm có được lưu |
| Sai số nhóm khi `GROUP BY` nhiều cột | `ndistinct` | Không cung cấp đường tìm kiếm như index |

Trên PostgreSQL 16, không kỳ vọng extended statistics giải quyết trực tiếp ước lượng selectivity của điều kiện join giữa hai bảng. Khi số dòng bắt đầu lệch ở join, xem cả khóa, số bản ghi trùng và bộ lọc ở từng nhánh.

!!! tip "Sau một đợt nhập dữ liệu"
    Kiểm tra `last_analyze`, `last_autoanalyze` và `n_mod_since_analyze` trong `pg_stat_user_tables`. Nếu báo cáo chạy ngay sau đợt nạp lớn, có thể chủ động `ANALYZE` trước khi mở tải. Autovacuum không xử lý bảng tạm của phiên khác. Theo dõi thời gian phân tích và đo lại sau khi dữ liệu thay đổi.

## Câu hỏi phỏng vấn

??? question "Chỉ số nào cho thấy nên tạo extended statistics thay vì tăng target?"
    Nếu ước lượng cho từng điều kiện riêng đã sát thực tế nhưng lệch mạnh khi kết hợp chúng, kiểm tra phân bố chung. Nếu từng điều kiện đơn đã sai, kiểm tra tuổi thống kê, MCV và histogram trước.

??? question "Vì sao CREATE STATISTICS chưa làm plan thay đổi?"
    Có thể chưa chạy `ANALYZE`, điều kiện không thuộc loại thống kê hỗ trợ, giá trị không nằm trong mẫu hoặc phương án cũ vẫn có chi phí thấp nhất. So ước lượng tại node liên quan trước khi kết luận.

??? question "Sai số 250 lần có nghĩa truy vấn sẽ chậm 250 lần?"
    Không. Tỷ lệ đó so số dòng dự kiến với số dòng thật. Trong bài, đường đọc và số buffer không đổi. Độ trễ còn phụ thuộc thuật toán, I/O, mức đồng thời và phần việc thực sự được thực hiện.

## Liên quan

- [Using EXPLAIN](../explain.md) · [Thử nghiệm dependencies](../indexes/examining-index-usage.md) · [Nạp dữ liệu với COPY](populating-a-database-with-copy.md)
- [PostgreSQL – Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html) · [CREATE STATISTICS](https://www.postgresql.org/docs/16/sql-createstatistics.html) · [ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html)
- [pg_stats](https://www.postgresql.org/docs/current/view-pg-stats.html) · [pg_stats_ext](https://www.postgresql.org/docs/current/view-pg-stats-ext.html)
