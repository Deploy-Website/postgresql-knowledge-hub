# Architectural Fundamentals

Một API lấy 20 đơn hàng gần nhất của khách. Cùng lúc đó, một worker cập nhật trạng thái đơn hàng. Kiến trúc PostgreSQL giải thích vì sao truy vấn đọc vẫn có thể trả về dữ liệu trong khi một lệnh ghi đang chờ khóa, và vì sao cùng một câu SQL có thể nhanh ở môi trường test nhưng chậm khi chạy với dữ liệu thật.

## Từ ứng dụng đến phiên PostgreSQL

**Instance** là máy chủ PostgreSQL đang chạy cùng các tiến trình của nó. **Database cluster** là tập hợp database do máy chủ quản lý trong cùng một vùng dữ liệu. Một cluster theo nghĩa này có thể chạy trên một máy. Mỗi kết nối chọn một **database** và truy cập các đối tượng như bảng, view và index qua các **schema** trong database đó. Chẳng hạn, với `sales.orders`, `sales` là schema và `orders` là bảng. Đọc thêm về [kiến trúc client/server](https://www.postgresql.org/docs/current/tutorial-arch.html) và [schema](https://www.postgresql.org/docs/current/ddl-schemas.html).

Ứng dụng kết nối bằng driver, còn người vận hành có thể dùng `psql`. Tiến trình chính `postgres` lắng nghe kết nối. Mỗi kết nối trực tiếp vào PostgreSQL có một tiến trình **backend** phục vụ phiên đó. Backend giữ trạng thái của phiên, thực thi câu lệnh và trả kết quả. Một câu truy vấn song song có thể dùng thêm các worker. [Kiến trúc client/server](https://www.postgresql.org/docs/current/tutorial-arch.html).

```mermaid
flowchart TD
    App["Ứng dụng hoặc psql"] --> |"Mở kết nối"| Server["Tiến trình chính postgres"]
    Server --> |"Khởi tạo"| Backend["Backend của phiên"]
    App <-->|"SQL và kết quả"| Backend
    Backend --> Plan["Parse và rewrite → Plan → Execute"]
    Plan <--> Cache["Shared buffers"]
    Cache <--> Files["Tệp dữ liệu bảng và index"]
    Plan --> |"Sinh bản ghi khi thay đổi dữ liệu"| WAL["Write-Ahead Log"]
```

Dùng truy vấn sau trong hai kết nối `psql` trực tiếp đến cùng database. Xác nhận hai phiên có PID khác nhau và kiểm tra database, schema mặc định trước khi chạy SQL.

```sql
SELECT pg_backend_pid() AS backend_pid,
       current_database() AS database_name,
       current_schema() AS default_schema;
```

Khi ứng dụng dùng **connection pool**, mỗi request mượn một kết nối đã mở. Tám bản sao ứng dụng, mỗi pool cho phép 20 kết nối, có thể mở đến 160 phiên nếu các pool kết nối trực tiếp vào PostgreSQL. Khi API chậm, đo thời gian **chờ mượn kết nối** và thời gian **thực thi SQL** riêng. Hàng đợi có thể nằm trong pool dù các truy vấn đang chạy trên PostgreSQL đều nhanh.

## Một câu SELECT được thực thi thế nào?

Với truy vấn lọc đơn hàng theo `customer_id`, sắp xếp theo `created_at` và lấy 20 dòng, backend đi qua các bước sau. [The Path of a Query](https://www.postgresql.org/docs/current/query-path.html).

| Giai đoạn | Việc PostgreSQL thực hiện | Điều cần quan sát |
| --- | --- | --- |
| **Parse và phân tích** | Kiểm tra cú pháp, phân giải tên bảng, cột và kiểu dữ liệu để tạo cây truy vấn. | Nếu truy vấn chạy trên một schema nhưng lỗi ở schema khác, đối chiếu tên đối tượng và `search_path` của phiên. |
| **Rewrite** | Áp dụng các quy tắc biến đổi. Với view thông thường, PostgreSQL mở rộng định nghĩa view vào truy vấn. | Khi điều tra truy vấn qua view, đọc plan để xem các bảng thực sự được truy cập. |
| **Plan** | So sánh các cách đọc, nối và sắp xếp dữ liệu. Planner dùng thống kê để ước lượng số hàng và chi phí. | So sánh số hàng `rows` ước lượng và thực tế tại cùng một node. Sai lệch lớn là lý do để kiểm tra thống kê và phân bố dữ liệu. |
| **Execute** | Chạy các node của plan, đọc trang dữ liệu, lọc và trả kết quả. | Xem `actual rows`, `loops`, thời gian và `Buffers` để biết node nào tốn công nhất. |

Planner có thể chọn **Sequential Scan** khi truy vấn cần phần lớn dữ liệu của bảng. Với một khách có ít đơn, index `(customer_id, created_at DESC)` có thể tìm đúng nhóm đơn và trả chúng theo thứ tự có sẵn. Khi đó truy vấn có thể dừng sớm ở `LIMIT 20`.

Trong `EXPLAIN`, `cost` là đơn vị chi phí ước tính của planner. `EXPLAIN ANALYZE` thực thi câu lệnh và đo thời gian thực tế. Nếu một node có `actual rows=10 loops=50`, nó trả trung bình 10 dòng mỗi lượt, tức khoảng 500 dòng qua tất cả các lượt. [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html).

## PostgreSQL đọc dữ liệu từ đâu?

Bảng thông thường lưu các phiên bản hàng trong các trang của **heap**. Index cũng có các trang riêng giúp tìm dữ liệu theo khóa. PostgreSQL dùng **shared buffers** để giữ các trang thường được truy cập trong bộ nhớ dùng chung giữa các backend. Khi trang vắng mặt trong bộ đệm này, thao tác đọc có thể được phục vụ từ bộ đệm của hệ điều hành hoặc từ thiết bị lưu trữ. [Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html) · [Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html).

| Dấu hiệu trong execution plan | Cách đọc |
| --- | --- |
| `Buffers: shared hit` | Trang đã có trong bộ đệm dùng chung. Một plan chạm nhiều trang vẫn có thể chậm dù phần lớn là `hit`. |
| `Buffers: shared read` | PostgreSQL phải nạp trang vào bộ đệm dùng chung. Đối chiếu với độ trễ và số liệu I/O của máy chủ để xác định vai trò của thiết bị lưu trữ. |
| `temp read` hoặc `temp written` | Plan sử dụng tệp tạm, chẳng hạn khi sort hoặc hash vượt phần bộ nhớ được cấp. Kiểm tra kích thước dữ liệu trung gian và plan trước khi điều chỉnh `work_mem`. |

`shared_buffers` tác động đến bộ đệm dùng chung. `work_mem` là mức bộ nhớ cơ sở dành cho từng thao tác như sort hoặc hash trước khi có thể dùng tệp tạm. Một query có thể có nhiều thao tác như vậy, và nhiều phiên hoặc worker có thể thực hiện chúng đồng thời. Khi thay đổi `work_mem`, đánh giá mức dùng bộ nhớ dưới tải đồng thời của ứng dụng. [Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html).

## Khi hai phiên cùng truy cập một hàng

**MVCC** cho phép lưu nhiều phiên bản của một hàng. Khi worker chạy `UPDATE`, PostgreSQL tạo phiên bản mới. Snapshot xác định phiên bản nào được nhìn thấy. Ở mức cô lập mặc định `READ COMMITTED`, mỗi câu `SELECT` thông thường lấy snapshot khi câu lệnh bắt đầu. Nếu phiên ghi chưa commit, phiên đọc vẫn có thể thấy phiên bản đã commit trước đó. Một `UPDATE` thứ hai trên cùng hàng phải đợi giao dịch ghi đầu tiên kết thúc. [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html).

Ứng dụng có thể trả kết nối về pool muộn vì đang chờ HTTP hoặc xử lý dữ liệu giữa `BEGIN` và `COMMIT`. Trong thời gian đó backend có thể ở trạng thái `idle in transaction` mà vẫn giữ khóa. Các giao dịch duy trì phiên bản cũ cần thiết cũng có thể làm chậm việc dọn dẹp của VACUUM. Để chẩn đoán, đọc `xact_start` cùng `state`, `wait_event_type` và PID của phiên chặn. [Theo dõi session](../../operations/monitoring.md) · [Cơ chế MVCC](../../operations/high-level-database-concepts/co-che-mvcc.md) · [Xử lý idle in transaction](../../best-practices/issues/xu-ly-bay-idle-in-transaction.md).

## Khi một lệnh ghi được commit

Khi worker thay đổi dữ liệu trên bảng thông thường, PostgreSQL sửa trang trong bộ đệm và tạo bản ghi **WAL** mô tả thay đổi. Một trang đã sửa trong bộ đệm được gọi là *dirty page*. Nguyên tắc ghi trước yêu cầu WAL liên quan được đồng bộ tới thiết bị lưu trữ trước khi ghi trang dữ liệu tương ứng. Với `fsync` bật và chế độ commit đồng bộ mặc định, PostgreSQL chờ bản ghi commit trong WAL được lưu bền trên máy chủ trước khi xác nhận giao dịch ghi. Nếu máy chủ gặp sự cố trước khi các trang dữ liệu tương ứng được ghi xong, crash recovery có thể phát lại WAL. [Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html) · [Cơ chế WAL](../../operations/high-level-database-concepts/co-che-write-ahead-log-wal.md).

| Tiến trình nền | Vai trò trong vận hành |
| --- | --- |
| **Checkpointer** | Điều phối ghi và đồng bộ các trang cần thiết tại checkpoint. Tần suất checkpoint ảnh hưởng đến tải ghi và lượng WAL cần phát lại sau sự cố. |
| **Background writer** | Ghi dần một số dirty buffers để backend có sẵn bộ đệm tái sử dụng với ít lần tự ghi hơn. |
| **WAL writer** | Định kỳ ghi và đồng bộ dữ liệu WAL. Backend cũng có thể phải đồng bộ WAL trên đường commit. |
| **Autovacuum launcher và workers** | Lên lịch và thực hiện VACUUM hoặc ANALYZE để thu hồi không gian có thể tái sử dụng, cập nhật thống kê và quản lý tuổi transaction ID. |

Khi p95 của `COMMIT` tăng, đối chiếu các wait event liên quan đến WAL với độ trễ ghi của ổ đĩa và hoạt động checkpoint trong cùng khoảng thời gian. Nếu hệ thống có đồng bộ tới replica, kiểm tra cả độ trễ phía standby. [WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html) · [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) · [Wait Events](https://www.postgresql.org/docs/current/monitoring-stats.html).

## Bài thực hành trên database thử nghiệm

Mở một database thử nghiệm trống bằng [psql](psql.md). Dùng cùng một role có quyền tạo bảng cho các phiên trong bài. Bảng `public.arch_lab_orders` được dùng cho cả hai bài tập.

### So sánh cách đọc trước và sau khi tạo index

```sql
CREATE TABLE public.arch_lab_orders (
    id bigint PRIMARY KEY,
    customer_id integer NOT NULL,
    status text NOT NULL DEFAULT 'pending',
    created_at timestamptz NOT NULL
);

INSERT INTO public.arch_lab_orders (id, customer_id, created_at)
SELECT n, n % 1000, TIMESTAMPTZ '2026-01-01 00:00:00+00' + n * INTERVAL '1 second'
FROM generate_series(1, 30000) AS rows(n);

ANALYZE public.arch_lab_orders;
```

Chạy và lưu plan của truy vấn sau.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at
FROM public.arch_lab_orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

Tạo index rồi chạy lại đúng câu truy vấn đó.

```sql
CREATE INDEX arch_lab_orders_customer_created_idx
    ON public.arch_lab_orders (customer_id, created_at DESC);
```

Ở mỗi lần đo, ghi lại kiểu scan, node sort nếu có, số dòng bị loại khi lọc và số buffer đã chạm. Với dữ liệu mẫu, thường thấy plan ban đầu quét bảng và sort, còn plan sau dùng index để đọc theo thứ tự. Số đo thời gian có thể thay đổi theo tải và độ nóng của cache. [Đọc EXPLAIN ANALYZE](../performance/explain.md).

### Quan sát snapshot và truy phiên chặn

Mở ba phiên `psql` vào cùng database. Chạy từng khối theo thứ tự, giữ phiên A mở trong lúc thao tác với B và C.

**Phiên A** cập nhật hàng `id = 42` và giữ giao dịch mở.

```sql
SET application_name = 'arch_lab_a';
BEGIN ISOLATION LEVEL READ COMMITTED;
UPDATE public.arch_lab_orders SET status = 'paid' WHERE id = 42;
```

**Phiên B** đọc hàng đó rồi thử cập nhật. `SELECT` trả `pending` vì thay đổi của A chưa commit. Lệnh `UPDATE` sẽ chờ, tối đa 60 giây theo `lock_timeout` của giao dịch này.

```sql
SET application_name = 'arch_lab_b';
BEGIN ISOLATION LEVEL READ COMMITTED;
SET LOCAL lock_timeout = '60s';
SELECT status FROM public.arch_lab_orders WHERE id = 42;
UPDATE public.arch_lab_orders SET status = 'cancelled' WHERE id = 42;
```

**Phiên C** chạy truy vấn quan sát khi B đang chờ.

```sql
SELECT application_name,
       pid,
       state,
       now() - xact_start AS transaction_age,
       wait_event_type,
       wait_event,
       pg_blocking_pids(pid) AS blocking_pids
FROM pg_stat_activity
WHERE datname = current_database()
  AND application_name IN ('arch_lab_a', 'arch_lab_b')
ORDER BY application_name;
```

A thường hiện `idle in transaction`. B hiện `active` với `wait_event_type = 'Lock'`. Kiểm tra PID của A có trong `blocking_pids` của B. Để kết thúc, chạy `ROLLBACK;` ở A để giải phóng khóa, rồi chạy `ROLLBACK;` ở B sau khi lệnh cập nhật kết thúc hoặc hết thời gian chờ. [Truy vấn chờ lock](../../troubleshooting/locking.md).

## Áp dụng khi điều tra sự cố

| Triệu chứng | Việc kiểm tra đầu tiên | Căn cứ để thu hẹp nguyên nhân |
| --- | --- | --- |
| API chậm khi tăng số bản sao ứng dụng | Thời gian chờ pool, số kết nối đang sử dụng và số `client backend` trong `pg_stat_activity`. | Nếu thời gian chờ pool chiếm phần lớn độ trễ request, rà số pool và cách giao dịch giữ kết nối. |
| Một câu SQL chậm với dữ liệu thật | Lấy plan với tham số đại diện cho truy vấn chậm. | Đối chiếu số hàng ước tính, số hàng thực tế, buffer và thao tác sort/hash trước khi quyết định chỉnh câu SQL hoặc index. |
| Nhiều thao tác ghi bị treo | `wait_event_type`, `pg_blocking_pids(pid)` và tuổi giao dịch của phiên chặn. | Dò từ phiên chặn tới thao tác của ứng dụng. Đo thời gian ứng dụng giữ giao dịch quanh các lời gọi bên ngoài database. |
| Lệnh ghi xong nhanh nhưng `COMMIT` chậm | Wait event của phiên commit, độ trễ lưu trữ WAL và độ trễ replica đồng bộ nếu có. | Ghép các số đo cùng khung thời gian để phân biệt chờ ghi WAL cục bộ, tải checkpoint và chờ xác nhận từ standby. |
