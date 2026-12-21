# How Parallel Query Works — PostgreSQL chia việc như thế nào?

Báo cáo phòng vé tổng hợp 1,2 triệu vé theo 16 vùng. Gần như toàn bảng phải được đọc, nhưng ứng dụng chỉ nhận 16 dòng. Đây là tình huống phù hợp để thử **chia việc quét và tổng hợp**, rồi đo lượng dữ liệu mà tiến trình chính phải nhận lại.

Bài này so sánh cùng một truy vấn khi tắt và cho phép hai parallel worker, đối chiếu `Gather` với `Gather Merge` và kiểm tra kết quả bằng `EXCEPT ALL`.

## Đọc ranh giới song song trong plan

**Leader** là tiến trình phục vụ kết nối của bạn. Khi thực thi đến `Gather` hoặc `Gather Merge`, leader yêu cầu worker và nhận kết quả từ chúng. Leader cũng có thể tham gia xử lý nhánh dưới. Số worker không bao gồm leader.

| Node | Ai làm gì? |
| --- | --- |
| `Parallel Seq Scan` | Các tiến trình phối hợp lấy từng phần của bảng. Mỗi tiến trình có thể xử lý số block khác nhau |
| `Partial HashAggregate` | Mỗi tiến trình tạo trạng thái tổng hợp cục bộ theo nhóm mình đã gặp |
| `Gather` | Leader nhận dòng từ các nguồn mà không bảo toàn thứ tự giữa chúng |
| `Gather Merge` | Leader trộn các luồng đã sắp cùng thứ tự khóa, giữ thứ tự chung |
| `Finalize GroupAggregate` | Leader kết hợp trạng thái của cùng nhóm thành kết quả cuối |

Nhánh con của `Gather` hoặc `Gather Merge` là phần được lập kế hoạch để chạy song song. Các node phía trên vẫn do leader thực hiện. Nếu worker gửi lên hàng trăm nghìn dòng rộng, leader có thể dành hầu hết thời gian nhận dữ liệu. Nếu mỗi worker chỉ gửi vài chục trạng thái tổng hợp, chi phí trao đổi có thể thấp hơn.

## Thực hành trên 1,2 triệu vé

!!! warning "Dùng database thử nghiệm có quyền tạo bảng thường"
    Chạy hết bài trong cùng kết nối PostgreSQL 15 trở lên. Bảng `public.pt_parallel_tickets` phải chưa tồn tại. Nếu lệnh tạo thất bại, chạy `ROLLBACK` và dừng. Bài cố ý dùng bảng thường vì quét bảng tạm của phiên là thao tác parallel restricted. Transaction cuối cùng được rollback nhưng trong lúc chạy vẫn tiêu thụ đĩa, CPU, bộ nhớ và có thể sinh WAL.

### 1. Tạo dữ liệu và ghi nhận cấu hình

Cứ 5 vé có 4 vé đã bán. Trong lần thử PostgreSQL 16.15, `max_worker_processes` và `max_parallel_workers` đều bằng 8, `parallel_leader_participation` bật và `work_mem` bằng 4 MB. Bước đầu đặt riêng `max_parallel_workers_per_gather` về 0 để lấy mốc tuần tự.

```sql
BEGIN;
SET LOCAL jit = off;
SET LOCAL max_parallel_workers_per_gather = 0;
CREATE TABLE public.pt_parallel_tickets AS
SELECT n AS id, n % 16 AS region_id, 10000 + n % 7000 AS amount,
       n % 5 <> 0 AS sold
FROM generate_series(1, 1200000) AS g(n);
ANALYZE public.pt_parallel_tickets;

SELECT name, setting, unit FROM pg_settings
WHERE name IN ('max_worker_processes', 'max_parallel_workers',
               'max_parallel_workers_per_gather', 'parallel_leader_participation',
               'min_parallel_table_scan_size', 'parallel_setup_cost',
               'parallel_tuple_cost', 'work_mem');
```

Đọc cả cột `unit` trong `pg_settings`. Chẳng hạn `min_parallel_table_scan_size = 1024` với đơn vị `8kB` tương ứng 8 MiB. Đạt ngưỡng chỉ giúp một phương án được cân nhắc, chưa bảo đảm nó có chi phí thấp nhất.

### 2. Đo phương án tuần tự

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, TIMING OFF)
SELECT region_id, count(*) AS tickets, sum(amount) AS revenue
FROM public.pt_parallel_tickets
WHERE sold
GROUP BY region_id ORDER BY region_id;
```

```text
Sort                  actual rows=16     loops=1
  HashAggregate       actual rows=16     loops=1
    Seq Scan          actual rows=960000 loops=1
      Rows Removed by Filter: 240000
```

Một tiến trình xét đủ 1.200.000 dòng, đưa 960.000 vé đã bán vào bảng hash và sắp xếp 16 nhóm. Bước sort cuối chỉ cần 25 kB ở lần đo. Thay đổi bộ nhớ sort chưa giải quyết phần việc quét và tính tổng.

### 3. Cho phép tối đa hai worker mỗi Gather

```sql
SET LOCAL max_parallel_workers_per_gather = 2;
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, TIMING OFF)
SELECT region_id, count(*) AS tickets, sum(amount) AS revenue
FROM public.pt_parallel_tickets
WHERE sold
GROUP BY region_id ORDER BY region_id;
```

Plan rút gọn từ lần chạy có đủ hai worker.

```text
Finalize GroupAggregate         actual rows=16     loops=1
  Gather Merge                  actual rows=48     loops=1
    Workers Planned: 2
    Workers Launched: 2
    Sort                        actual rows=16     loops=3
      Partial HashAggregate     actual rows=16     loops=3
        Parallel Seq Scan       actual rows=320000 loops=3
          Rows Removed by Filter: 80000
          Worker 0: actual rows=240944 loops=1
          Worker 1: actual rows=215932 loops=1
```

Cách đối soát plan này trên PostgreSQL 16.15.

1. **Số dòng đã bán.** `320.000 × 3 = 960.000`. Có 3 lượt thực thi nhánh quét do hai worker và leader cùng tham gia. Phần loại bỏ là `80.000 × 3 = 240.000`. Đây là số trung bình theo vòng, không có nghĩa mỗi worker thực sự đọc đúng 320.000 dòng.
2. **Đóng góp của leader.** Hai worker trả 240.944 và 215.932 dòng tại scan. Phần còn lại của leader là `960.000 − 240.944 − 215.932 = 503.124` dòng. Không cộng thêm số của worker vào dòng tổng hợp phía trên.
3. **Số trạng thái trung gian.** Cả ba tiến trình đều gặp đủ 16 vùng. Mỗi bên tạo 16 trạng thái và sắp chúng cục bộ. `Gather Merge` đưa 48 dòng tới `Finalize GroupAggregate`, sau đó còn 16 dòng. Kết quả này phụ thuộc vào phân bố nhóm giữa các tiến trình.

### 4. So sánh công việc và thời gian

| Phép đo | Tuần tự | Cho phép 2 worker |
| --- | ---: | ---: |
| Lượt truy cập shared buffer ở node quét trong plan minh họa | 6.528 | 6.528 |
| Dòng vào phép tổng hợp đầu tiên trên toàn truy vấn | 960.000 | 960.000 |
| Kết quả cuối | 16 | 16 |
| Trung vị `Execution Time` của 5 lượt | 193,613 ms | 115,158 ms |
| Khoảng thấp nhất đến cao nhất | 192,384–197,552 ms | 107,204–117,940 ms |

Để lặp lại cách đo, chạy một lượt làm nóng mỗi phương án rồi chạy lại câu `EXPLAIN` theo thứ tự giới hạn worker **0, 2, 2, 0, 0, 2, 2, 0, 0, 2**. Trước mỗi lần đặt `SET LOCAL max_parallel_workers_per_gather` theo giá trị tương ứng. Giữ cùng phiên, dữ liệu và tùy chọn. Ghi riêng `Workers Launched` để tránh gộp các lần có số worker khác nhau.

Trung vị giảm khoảng 40,5% ở cụm thử nghiệm. Tổng số block truy cập tại scan giữ nguyên. Phép đo một báo cáo chưa cho biết server có phục vụ được nhiều báo cáo đồng thời hơn hay không. Kiểm tra CPU, băng thông bộ nhớ, I/O và p95 của tải giao dịch khi các báo cáo cùng chạy.

### 5. Có Parallel Seq Scan nhưng chỉ leader làm việc

Giữ `max_parallel_workers_per_gather = 2` ở bước 3 để planner vẫn có thể chọn phương án song song. Trong một savepoint, đặt `max_parallel_workers` về 0 để mô phỏng phiên không lấy được worker. Lệnh `ROLLBACK TO` cuối khối phục hồi thiết lập trước phép thử.

```sql
SAVEPOINT no_workers;
SET LOCAL max_parallel_workers = 0;
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, TIMING OFF)
SELECT region_id, count(*) AS tickets, sum(amount) AS revenue
FROM public.pt_parallel_tickets
WHERE sold
GROUP BY region_id ORDER BY region_id;

ROLLBACK TO SAVEPOINT no_workers;
```

| Cùng plan có `Gather Merge` trên PostgreSQL 16.15 | Đủ worker | Không có worker |
| --- | ---: | ---: |
| `Workers Planned / Launched` | 2 / 2 | 2 / 0 |
| `actual rows × loops` tại `Parallel Seq Scan` | 320.000 × 3 | 960.000 × 1 |
| Dòng đi qua `Gather Merge` | 48 | 16 |
| `Execution Time` trong một cặp đo riêng | 118,696 ms | 195,797 ms |

Khi không có worker, leader vẫn thực thi cây đã lập với `Partial HashAggregate` và `Finalize GroupAggregate`. Trường hợp này khác bước 2, nơi planner đã chọn cây tuần tự ngay từ đầu. Trên hệ thống thật, số worker khả dụng có thể thay đổi khi các báo cáo khác khởi chạy. Nếu thấy thời gian dao động, đối chiếu `Workers Launched` giữa các lần trước khi kết luận plan đã đổi.

### 6. Khi nào thấy Gather thay vì Gather Merge?

Giữ mức 2 worker. Bỏ yêu cầu phân vùng kết quả theo khu vực để tính một tổng chung. Đây là phép thử cơ chế, không dùng thời gian của nó để so với báo cáo 16 vùng.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT count(*), sum(amount) FROM public.pt_parallel_tickets WHERE sold;
```

Plan ghi nhận `Parallel Seq Scan → Partial Aggregate → Gather → Finalize Aggregate`. Mỗi tiến trình gửi một trạng thái, `Gather` trả 3 dòng cho leader kết hợp thành 1 dòng. Không cần giữ thứ tự giữa các vùng. Ngược lại, có `ORDER BY` cũng chưa buộc planner chọn `Gather Merge` vì nó còn có thể gom trước rồi sort ở leader.

### 7. Kiểm tra hai báo cáo trả cùng dữ liệu

Lưu riêng kết quả hai lượt vào bảng tạm để so sánh. `EXCEPT ALL` hai chiều giữ được khác biệt về số lần xuất hiện của dòng. Đây là bước kiểm tra giá trị, không đo thời gian của `CREATE TABLE AS` thay cho hai câu SELECT.

```sql
SET LOCAL max_parallel_workers_per_gather = 0;
CREATE TEMP TABLE pt_serial AS
SELECT region_id, count(*) AS tickets, sum(amount) AS revenue
FROM public.pt_parallel_tickets
WHERE sold
GROUP BY region_id ORDER BY region_id;

SET LOCAL max_parallel_workers_per_gather = 2;
CREATE TEMP TABLE pt_candidate AS
SELECT region_id, count(*) AS tickets, sum(amount) AS revenue
FROM public.pt_parallel_tickets
WHERE sold
GROUP BY region_id ORDER BY region_id;

SELECT * FROM (
    (TABLE pt_serial EXCEPT ALL TABLE pt_candidate)
    UNION ALL
    (TABLE pt_candidate EXCEPT ALL TABLE pt_serial)
) AS differences;

SELECT count(*) AS regions, sum(tickets) AS sold_tickets, sum(revenue) AS revenue
FROM pt_serial;
ROLLBACK;
```

Phần chênh lệch trả 0 dòng. Cả hai báo cáo có 16 vùng, 960.000 vé đã bán và tổng 12.955.200.000. Phép so sánh tập dòng chưa kiểm tra thứ tự hiển thị, vì vậy giữ `ORDER BY region_id` trong truy vấn gửi cho ứng dụng.

## Tại sao truy vấn không chạy song song?

| Quan sát | Kiểm tra | Quyết định |
| --- | --- | --- |
| Không có `Gather` | `max_parallel_workers_per_gather`, kích thước phần cần quét, chi phí khởi động và truyền dòng | Truy vấn điểm hoặc `LIMIT` nhỏ có thể phù hợp hơn với index tuần tự |
| Có `Gather` nhưng `Workers Launched < Workers Planned` | Số worker còn khả dụng khi thực thi, giới hạn `max_parallel_workers` và `max_worker_processes` | Đo lúc tải đồng thời. Nếu thiếu toàn bộ worker, leader có thể phải chạy nhánh đó một mình |
| Worker chạy nhưng thời gian không giảm | Dòng và độ rộng qua `Gather`, skew giữa worker, thao tác trên leader và temp I/O | Giảm dữ liệu truyền lên hoặc giảm số nhóm trước khi tăng số worker |
| Cùng SQL nhưng chạy khác khi đi qua ứng dụng | Kiểm tra cursor, prepared plan, kiểu tham số, cấu hình role và pool | Tái hiện đúng cách client gửi và nhận kết quả |

### Parallel safety và bộ nhớ

- **Parallel safe** cho phép thực hiện trong worker. **Parallel restricted** chỉ được thực hiện bởi leader, ví dụ quét bảng tạm. **Parallel unsafe** loại phương án song song cho cả truy vấn. Hàm tự tạo mặc định là `PARALLEL UNSAFE`. Phải kiểm tra tác động và mọi hàm được gọi trước khi đổi nhãn.
- Trên PostgreSQL 16, câu ghi dữ liệu hoặc khóa dòng như `SELECT … FOR UPDATE` không dùng parallel plan thông thường. Một số lệnh tạo bảng như `CREATE TABLE AS` có thể song song hóa phần `SELECT`.
- Với `Hash Join` thông thường trong nhánh song song, mỗi tiến trình có thể xây một bản hash riêng. `Parallel Hash` cho phép chia việc xây cấu trúc dùng chung. Xem đúng tên node trước khi ước lượng bộ nhớ.
- `work_mem` áp dụng theo thao tác. Nếu ba tiến trình mỗi bên chạy hai sort độc lập cùng lúc với mức 32 MB, riêng sáu sort có thể cần khoảng 192 MB. Đây là phép dự toán cho ví dụ, chưa tính hash, các truy vấn khác hoặc chi phí tiến trình.

## Câu hỏi phỏng vấn

??? question "Workers Planned bằng 2 có nghĩa server đã dùng hai CPU riêng cho câu này?"
    Không. Kiểm tra số worker đã khởi động, chi tiết từng worker và phần leader tham gia. Số process cũng không bảo đảm hệ điều hành cấp riêng từng CPU hoặc tất cả cùng bận trong suốt truy vấn.

??? question "Vì sao tăng từ 2 lên 4 worker có thể làm API khác chậm đi?"
    Một báo cáo có thể sử dụng thêm CPU, bộ nhớ, worker và băng thông I/O. Khi nhiều báo cáo chạy chung, phần tài nguyên còn lại cho API giảm. Đánh giá thông lượng hệ thống và độ trễ theo nhóm truy vấn cùng lúc.

??? question "GROUP BY khóa gần như duy nhất có còn lợi từ partial aggregation?"
    Khi mỗi dòng tạo một nhóm, số trạng thái gửi cho leader gần bằng số dòng đầu vào. Leader vẫn phải hợp nhất chúng. Đo tỷ lệ dòng qua `Gather` so với dòng scan và số batch của hash thay vì suy luận từ kích thước bảng.

## Liên quan

- [Đọc EXPLAIN](../explain.md) · [Trực quan hóa execution plan](visualizing-execution-plans.md) · [Quy trình tối ưu](../query-tuning.md)
- [PostgreSQL – How Parallel Query Works](https://www.postgresql.org/docs/current/how-parallel-query-works.html) · [Parallel Plans](https://www.postgresql.org/docs/current/parallel-plans.html)
- [Điều kiện chạy song song trên PostgreSQL 16](https://www.postgresql.org/docs/16/when-can-parallel-query-be-used.html) · [Parallel Safety](https://www.postgresql.org/docs/16/parallel-safety.html) · [Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html)
