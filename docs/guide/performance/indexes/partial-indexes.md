# Partial Indexes trong PostgreSQL

Bảng hàng đợi lưu 100.000 công việc để tra cứu lịch sử. Chỉ 1.000 việc ở trạng thái `ready`. Worker cần 10 việc đầu tiên của một hàng đợi theo giờ chạy. Bài này đo lợi ích của việc chỉ lập index cho nhóm đang chờ, kiểm tra hành vi của prepared statement và áp dụng cùng cơ chế để giới hạn số gói đăng ký đang hoạt động.

## Tách điều kiện chọn dòng khỏi khóa tìm kiếm

Trong `CREATE INDEX ... ON pi_jobs (queue_id, run_at, id) WHERE state = 'ready'` có hai quyết định độc lập.

- **Predicate** là biểu thức sau `WHERE`. Chỉ phiên bản dòng thỏa điều kiện mới được thêm vào index. Giá trị `FALSE` hoặc `NULL` đều không đạt.
- **Key** là các cột trong ngoặc. B-tree nhóm theo hàng đợi, rồi sắp theo giờ chạy và mã công việc. Mọi mục trong index này đều dành cho `ready`, nên không cần thêm `state` vào khóa chỉ để kiểm tra điều kiện đó.

Planner phải chứng minh khi lập kế hoạch rằng mọi dòng cần cho phần truy vấn dùng index đều thỏa predicate. Sau đó planner mới so chi phí với các đường đọc khác.

| Điều kiện truy vấn | Có đủ cơ sở dùng `pi_ready` cho toàn bộ kết quả? |
| --- | --- |
| `state = 'ready' AND queue_id = 3` | Có, thêm điều kiện hàng đợi chỉ thu hẹp tập kết quả |
| `state = 'ready' AND run_at <= now()` | Có, mốc thời gian nằm trong truy vấn |
| `state IN ('ready', 'retry')` | Không, thiếu các việc đang chờ thử lại |
| `state <> 'done'` | Không, kể cả khi hôm nay dữ liệu chỉ có hai trạng thái |
| `state = $2` trong generic plan | Không, tham số có thể mang giá trị khác |

PostgreSQL nhận ra một số quan hệ đơn giản như `x < 2` suy ra `x < 10`. Với điều kiện phức tạp, nên dùng cùng cách biểu diễn predicate trong DDL và truy vấn, rồi kiểm tra plan thực tế.

## Thực hành với hàng đợi

Chạy tuần tự trong một phiên thử nghiệm mới trên PostgreSQL 15 trở lên. Các số đo dưới đây lấy từ PostgreSQL 16.15. `ROLLBACK` cuối bài dọn dữ liệu. Nếu ngắt sau khi `PREPARE`, đóng phiên để dọn cả prepared statement.

### 1. Đo index đầy đủ

Có 10 hàng đợi, mỗi hàng có 10.000 việc. Trong từng hàng, việc đầu tiên và cứ sau 100 việc lại có một việc `ready`. Đây là truy vấn **xem** lịch, chưa nhận việc hay khóa dòng.

```sql
BEGIN;
CREATE TEMP TABLE pi_jobs (
    id integer PRIMARY KEY,
    queue_id integer NOT NULL,
    state text NOT NULL,
    run_at timestamptz NOT NULL
);

INSERT INTO pi_jobs
SELECT n, 1 + (n - 1) % 10,
       CASE WHEN ((n - 1) / 10) % 100 = 0 THEN 'ready' ELSE 'done' END,
       timestamptz '2026-01-01 00:00+00' + n * interval '1 minute'
FROM generate_series(1, 100000) AS g(n);

ANALYZE pi_jobs;
CREATE INDEX pi_full ON pi_jobs (queue_id, run_at, id);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, run_at FROM pi_jobs
WHERE queue_id = 3 AND state = 'ready'
ORDER BY run_at, id LIMIT 10;

SELECT pg_size_pretty(pg_relation_size('pi_full')) AS full_size;
```

Plan dùng `Index Scan` với `Index Cond: (queue_id = 3)`. Để gặp việc thứ 10, executor xét đến vị trí `1 + 9 × 100 = 901` trong hàng. Có 891 dòng bị loại bởi `Filter`. Index đã giải quyết thứ tự, nhưng việc tìm đúng trạng thái vẫn phụ thuộc vào vị trí các việc đang chờ.

### 2. Giữ nguyên khóa, thay tập dòng

```sql
DROP INDEX pg_temp.pi_full;
CREATE INDEX pi_ready ON pi_jobs (queue_id, run_at, id)
WHERE state = 'ready';

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, run_at FROM pi_jobs
WHERE queue_id = 3 AND state = 'ready'
ORDER BY run_at, id LIMIT 10;

SELECT pg_size_pretty(pg_relation_size('pi_ready')) AS partial_size;
```

| Quan sát | `pi_full` | `pi_ready` |
| --- | ---: | ---: |
| Số dòng thuộc phạm vi index khi tạo | 100.000 | 1.000 |
| Dung lượng đo bằng `pg_relation_size` | 3.984 kB | 56 kB |
| Dòng bị loại tại `Filter` | 891 | 0 |
| Lượt truy cập buffer cục bộ tại `Limit` | 65 | 13 |

Plan mới là `Index Only Scan`, có `Index Cond: (queue_id = 3)` và `Heap Fetches: 10`. Predicate đã bảo đảm trạng thái nên executor không cần đọc `state` để lọc lại. Việc kiểm tra tính hiển thị của dòng vẫn có thể cần heap, như [thí nghiệm về covering index](covering-indexes.md).

Nếu các màn hình khác cần mọi trạng thái, hãy so sánh thêm với B-tree đầy đủ trên `(queue_id, state, run_at, id)`. Đối chứng trên cố ý giữ nguyên khóa để đo tác động của predicate.

### 3. Vì sao worker có lúc quét cả bảng?

Một **custom plan** được lập với giá trị của lần gọi hiện tại. Một **generic plan** phải đúng cho mọi bộ tham số. Dùng `SET LOCAL` trong transaction thử nghiệm để tách hai trường hợp, sau đó giữ generic plan nhưng cố định riêng điều kiện nghiệp vụ.

```sql
PREPARE job_list(integer, text) AS
SELECT id, run_at FROM pi_jobs
WHERE queue_id = $1 AND state = $2
ORDER BY run_at, id LIMIT 10;

SET LOCAL plan_cache_mode = force_custom_plan;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE job_list(3, 'ready');

SET LOCAL plan_cache_mode = force_generic_plan;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE job_list(3, 'ready');

PREPARE ready_list(integer) AS
SELECT id, run_at FROM pi_jobs
WHERE queue_id = $1 AND state = 'ready'
ORDER BY run_at, id LIMIT 10;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE ready_list(3);
DEALLOCATE job_list;
DEALLOCATE ready_list;
```

| Lần gọi | Kế hoạch đã đo | Cách giải thích |
| --- | --- | --- |
| `job_list(3, 'ready')`, custom | `Index Only Scan` trên `pi_ready` | Planner biết giá trị `'ready'` |
| Cùng lời gọi, generic | `Seq Scan → Sort → Limit` | Phải xét cả trường hợp `$2 = 'done'`, lần đo loại 99.900 dòng |
| `ready_list(3)`, generic | `Index Only Scan` trên `pi_ready` | `queue_id = $1` là điều kiện trên khóa, predicate đã cố định |

!!! tip "Tái hiện đúng cách ứng dụng gửi SQL"
    Khi `plan_cache_mode = auto`, PostgreSQL có thể tiếp tục dùng custom plan hoặc chuyển sang generic plan dựa trên chi phí ước lượng. Trong cùng kết nối, kiểm tra `generic_plans` và `custom_plans` của `pg_prepared_statements` trước khi `DEALLOCATE`. Dán SQL đã thay toàn bộ tham số bằng hằng vào psql có thể che mất vấn đề.

Nếu worker chỉ xử lý việc `ready`, dùng câu SQL chuyên cho tác vụ này và tiếp tục bind mã hàng đợi. Với API thật sự cho phép chọn trạng thái, giữ tham số và đo thêm index đầy đủ. Không nối chuỗi đầu vào của người dùng vào SQL hoặc ép custom plan cho toàn server chỉ vì một truy vấn.

## Dùng UNIQUE có điều kiện để bảo vệ dữ liệu

Mỗi khách hàng có thể có nhiều gói đã kết thúc nhưng **tối đa một gói chưa kết thúc**. Cột `ended_at IS NULL` biểu thị gói còn hiệu lực. Lệnh dưới đổi gói đang hoạt động sang `pro` và giữ nguyên lịch sử `trial`.

```sql
CREATE TEMP TABLE pi_subscriptions (
    customer_id integer NOT NULL,
    plan_code text NOT NULL,
    ended_at timestamptz
);
CREATE UNIQUE INDEX pi_one_active ON pi_subscriptions (customer_id)
WHERE ended_at IS NULL;

INSERT INTO pi_subscriptions VALUES (42, 'trial', now()), (42, 'basic', NULL);

INSERT INTO pi_subscriptions VALUES (42, 'pro', NULL)
ON CONFLICT (customer_id) WHERE ended_at IS NULL
DO UPDATE SET plan_code = EXCLUDED.plan_code
RETURNING *;

SELECT * FROM pi_subscriptions WHERE customer_id = 42;
ROLLBACK;
```

Kết quả cuối có hai dòng của khách 42. Gói `trial` đã kết thúc, gói `pro` có `ended_at` bằng `NULL`. Phần `WHERE` ngay sau `ON CONFLICT (customer_id)` giúp PostgreSQL suy ra unique index phù hợp. Nếu bỏ phần này, trong mô hình trên không còn unique index bao phủ mọi `customer_id` để làm căn cứ xử lý xung đột.

Nếu nghiệp vụ cần giữ cả lịch sử `basic`, phải kết thúc gói đó và thêm gói mới trong một transaction. Upsert ở đây sửa tại chỗ. Trước khi tạo index trên dữ liệu cũ, nhóm các dòng `ended_at IS NULL` theo khách và xử lý nhóm có `count(*) > 1`.

## Lưu ý vận hành

- **Trạng thái thay đổi.** Khi chuyển `ready` sang `done`, phiên bản mới nằm ngoài index. Mục cũ có thể còn tồn tại cho tới khi được dọn theo MVCC. Theo dõi tỷ lệ việc chờ, dung lượng, dead tuples và lịch autovacuum khi hàng đợi tồn đọng. Thay đổi cột predicate có thể cản trở HOT.
- **Cửa sổ thời gian trượt.** Predicate `WHERE run_at >= now() - interval '7 days'` không hợp lệ vì `now()` không immutable. Thời gian trôi không tự cập nhật mục index. Dùng mốc động trong truy vấn, kết hợp khóa thời gian hoặc cân nhắc partition theo thời gian nếu cần quản lý vòng đời dữ liệu.
- **Nhiều worker.** Hai phiên cùng đọc danh sách có thể thấy cùng một việc. Nếu cần nhận việc độc quyền, thiết kế transaction chọn dòng với `FOR UPDATE SKIP LOCKED` rồi cập nhật trạng thái trước khi commit. Đo lại plan vì khóa dòng cần truy cập heap. Việc bỏ qua dòng đang khóa cũng làm thay đổi thứ tự nhận việc.
- **Triển khai.** `DROP INDEX` trong bài chỉ áp dụng cho bảng tạm. Trên bảng thật, tạo và kiểm tra ứng viên mới trước khi quyết định bỏ index cũ. Đo p95 của cả thao tác tìm việc và chuyển trạng thái trong giờ cao điểm.

## Câu hỏi phỏng vấn

??? question "Tập con chiếm dưới 5% thì nên tạo partial index?"
    Tỷ lệ này chưa cho biết tần suất đọc, vị trí các dòng khớp, chi phí chuyển trạng thái hoặc khả năng chứng minh predicate. Hãy đo lúc hàng đợi gần trống và lúc tồn đọng. Nếu truy vấn cần cả trạng thái khác, riêng index này không đáp ứng được.

??? question "Có nên tạo một partial index cho mỗi tenant?"
    Nếu số tenant tăng liên tục, mỗi lần lập kế hoạch phải xem xét các ứng viên và hệ thống phải quản lý thêm DDL. Thử một index chung có `tenant_id` ở đầu. Xem xét partitioning riêng khi có nhu cầu tách dữ liệu và vận hành theo phân vùng.

??? question "UNIQUE (customer_id, ended_at) mặc định có thay được pi_one_active không?"
    Không. Theo mặc định các giá trị `NULL` được coi là phân biệt khi kiểm tra duy nhất. Hai gói chưa kết thúc vẫn có thể cùng tồn tại. Ngoài ra khóa ghép còn áp đặt điều kiện lên lịch sử, trong khi partial unique index chỉ ràng buộc các dòng đang hoạt động.

## Liên quan

- [Multicolumn Indexes](multicolumn-indexes.md) · [INSERT và ON CONFLICT](../../sql/data-manipulation-and-queries/insert.md) · [Kiểm tra cách sử dụng index](examining-index-usage.md)
- [PostgreSQL – Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) · [PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html) · [pg_prepared_statements](https://www.postgresql.org/docs/current/view-pg-prepared-statements.html)
- [INSERT](https://www.postgresql.org/docs/current/sql-insert.html) · [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · [SELECT và SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
