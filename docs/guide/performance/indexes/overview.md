# Tổng quan về Indexes

Một cửa hàng có 100.000 đơn. Nhân viên cần tra cứu đơn của một khách, còn bộ phận đối soát cần lấy 90.000 đơn của một tài khoản bán sỉ. Cả hai truy vấn đều lọc theo `customer_id`. **Vì sao PostgreSQL dùng index cho truy vấn thứ nhất nhưng có thể quét cả bảng cho truy vấn thứ hai?**

Bài này giúp bạn hiểu đường đi từ khóa tìm kiếm đến dòng dữ liệu, đo lượng công việc trước và sau khi tạo index, rồi cân nhắc chi phí duy trì index trên bảng đang nhận đơn.

## Index lưu gì?

Bảng PostgreSQL thông thường lưu các phiên bản dòng trong các trang dữ liệu gọi là **heap page**. Index là cấu trúc lưu riêng để PostgreSQL có thêm cách tìm những dòng có khả năng thỏa điều kiện.

Với B-tree, loại index mặc định của `CREATE INDEX`, PostgreSQL duy trì các khóa theo thứ tự. Khi tìm một giá trị, hệ thống đi từ trang gốc qua các trang trung gian nếu có, đến trang lá chứa khóa cần tìm. Tại đây, index có thể trỏ đến một hoặc nhiều vị trí trong heap.

Ví dụ, index trên `customer_id` giúp tìm đơn của khách 42. Truy vấn còn cần `id` và `total` nên phải đọc dữ liệu từ bảng.

```mermaid
flowchart LR
    Q["customer_id = 42"] --> R["Gốc B-tree"]
    R --> L["Trang lá có khóa 42"]
    L --> T["TID của phiên bản dòng"]
    T --> H["Trang heap"]
    H --> V{"Dòng có hiển thị trong snapshot?"}
    V -->|Có| A["Trả về id và total"]
    V -->|Không| B["Bỏ qua"]
```

- **TID** xác định vị trí vật lý bằng số trang và vị trí mục trong trang. Vị trí này có thể thay đổi sau cập nhật, nên ứng dụng cần dùng khóa nghiệp vụ hoặc khóa chính để định danh dòng.
- **Snapshot** quyết định phiên bản dòng mà truy vấn được phép thấy theo cơ chế MVCC. Tìm thấy khóa trong index chưa đủ để kết luận rằng dòng sẽ xuất hiện trong kết quả.
- Thứ tự khóa trong B-tree không buộc các dòng cùng khách nằm cạnh nhau trong heap. Nếu các đơn nằm rải rác, lấy từng đơn qua index có thể dẫn đến việc truy cập gần như mọi trang của bảng.

## Planner chọn cách đọc như thế nào?

Planner ước tính số dòng phù hợp dựa trên thống kê, sau đó so sánh chi phí của các kế hoạch khả thi. Chi phí bao gồm công việc đọc trang, xử lý dòng và đánh giá biểu thức. Cột `cost` của `EXPLAIN` dùng đơn vị chi phí của planner, không đo bằng mili giây.

| Cách đọc | Công việc chính | Khi nào đáng cân nhắc? |
| --- | --- | --- |
| `Seq Scan` | Duyệt các trang bảng và kiểm tra điều kiện | Bảng chỉ có vài trang hoặc truy vấn cần phần lớn các trang |
| `Index Scan` | Tìm khóa trong index rồi theo vị trí đến heap | Chỉ cần một số dòng hoặc có thể dừng sớm theo thứ tự index |
| `Bitmap Index Scan` + `Bitmap Heap Scan` | Thu thập vị trí ứng viên, sau đó đọc heap theo trang | Có các dòng khớp rải rác và cần gom truy cập theo trang |
| `Index Only Scan` | Lấy các giá trị cần thiết từ index nếu loại index hỗ trợ | Index cung cấp đủ cột và có thể giảm số lần kiểm tra heap nhờ visibility map |

**Selectivity** của một điều kiện là tỷ lệ dòng dự kiến thỏa điều kiện đó. Nếu chỉ 1 trong 100.000 dòng khớp, tỷ lệ là 0,001%. Nếu 90.000 dòng khớp, tỷ lệ là 90%. Cùng một cột có thể có cả hai trường hợp khi phân bố dữ liệu lệch.

!!! note "Có nên dùng quy tắc 10%?"
    Không có tỷ lệ cố định buộc planner chuyển cách đọc. Cùng 1.000 dòng có thể nằm liền nhau trên vài trang hoặc phân tán trên 1.000 trang. Độ rộng dòng, mức độ tương quan với thứ tự vật lý, cache, chi phí đọc và yêu cầu `ORDER BY ... LIMIT` đều có thể làm thay đổi kế hoạch.

## Thực hành với 100.000 đơn hàng

Chạy lần lượt năm khối SQL trong **cùng một phiên** trên database thử nghiệm PostgreSQL 15 trở lên, với quyền tạo bảng tạm. Bài dùng một transaction và kết thúc bằng `ROLLBACK`. Nếu dừng giữa chừng, chạy `ROLLBACK` để dọn bảng và index vừa tạo.

### 1. Chuẩn bị dữ liệu phân bố lệch

Cứ 10 đơn thì 9 đơn thuộc khách 1. Đơn còn lại thuộc một khách khác nhau. Khóa chính tạo sẵn index trên `id`, còn cột dùng để tìm khách chưa có index.

```sql
BEGIN;
SET LOCAL enable_seqscan = on;
CREATE TEMP TABLE demo_orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL,
    total integer NOT NULL
);

INSERT INTO demo_orders (id, customer_id, total)
SELECT n,
       CASE WHEN n % 10 = 0 THEN n / 10 + 1 ELSE 1 END,
       100 + n % 500
FROM generate_series(1, 100000) AS g(n);

ANALYZE demo_orders;

SELECT count(*) AS all_orders,
       count(*) FILTER (WHERE customer_id = 42) AS customer_42,
       count(*) FILTER (WHERE customer_id = 1) AS customer_1
FROM demo_orders;
```

Kết quả phải là `100000`, `1` và `90000`. `ANALYZE` thu thập thống kê sau khi nạp dữ liệu. Bước này đặc biệt cần cho bảng tạm vì autovacuum không thể tự phân tích bảng tạm của phiên khác. `SET LOCAL` cho phép planner cân nhắc quét tuần tự trong giao dịch này, không ép planner chọn nó.

### 2. Đo trước khi tạo index

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, total FROM demo_orders WHERE customer_id = 42;
```

`EXPLAIN ANALYZE` thực sự chạy truy vấn. `BUFFERS` cho biết hoạt động truy cập các trang, còn `TIMING OFF` tắt đo thời gian từng node nhưng vẫn giữ số dòng thực tế và thời gian tổng.

Trích các trường cần đọc từ lần chạy thử trên PGlite dùng PostgreSQL 17.5, đã lược bỏ chi phí và thời gian.

```text
Seq Scan on demo_orders  (actual rows=1 loops=1)
  Filter: (customer_id = 42)
  Rows Removed by Filter: 99999
  Buffers: local hit=541
```

Node chạy một lần, trả 1 dòng và loại 99.999 dòng. Dù kết quả chỉ có một đơn, PostgreSQL vẫn phải xét cả bảng. Index của khóa chính sắp theo `id` nên không giúp định vị trực tiếp theo `customer_id`.

### 3. Thêm index và chạy lại đúng truy vấn

```sql
CREATE INDEX demo_orders_customer_idx ON demo_orders (customer_id);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, total FROM demo_orders WHERE customer_id = 42;
```

```text
Index Scan using demo_orders_customer_idx on demo_orders  (actual rows=1 loops=1)
  Index Cond: (customer_id = 42)
  Buffers: local hit=1 read=2
```

Điều kiện từ `Filter` đã chuyển thành `Index Cond`. PostgreSQL dùng điều kiện để định vị khóa ngay khi tra index. Số lượt truy cập buffer ở node đọc giảm từ 541 xuống 3 và kết quả vẫn là một dòng.

| Trường | Cách hiểu trong ví dụ |
| --- | --- |
| `local` | Buffer dành cho đối tượng tạm của phiên. Với bảng thường, thường thấy `shared` |
| `hit` | Trang có sẵn trong buffer của PostgreSQL |
| `read` | Trang cần được nạp vào buffer, có thể được phục vụ từ cache của hệ điều hành |
| `actual rows` và `loops` | Số dòng trung bình mỗi lần thực thi node và số lần thực thi |

Không suy ra truy vấn chạy nhanh gấp `541 / 3` lần. Các bộ đếm là lượt truy cập, có thể tính lặp cùng một trang. Một lượt `hit` và một lượt `read` cũng có chi phí khác nhau.

### 4. Giữ index, đổi khách hàng

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, total FROM demo_orders WHERE customer_id = 1;
```

```text
Seq Scan on demo_orders  (actual rows=90000 loops=1)
  Filter: (customer_id = 1)
  Rows Removed by Filter: 10000
  Buffers: local hit=541
```

Vì cứ 10 đơn lại có 9 đơn của khách 1, các dòng cần lấy trải trên gần như toàn bộ heap. Nếu tra index, PostgreSQL vẫn phải đến các trang đó để lấy `id` và `total`, đồng thời phải đọc thêm index. Quét tuần tự là lựa chọn hợp lý trong lần đo này.

!!! tip "Nếu máy bạn cho kế hoạch khác"
    So sánh `rows` ước tính trong phần `cost` với `actual rows` của node đọc. Nếu chênh lệch lớn, kiểm tra dữ liệu và thống kê trước. Nếu hai giá trị gần nhau, xem số trang cần đọc và cấu hình chi phí. Planner có thể chọn bitmap scan. Tránh tắt `enable_seqscan` để buộc kết quả giống một ví dụ.

### 5. Đo dung lượng và dọn dữ liệu

```sql
SELECT pg_size_pretty(pg_relation_size('demo_orders')) AS heap_size,
       pg_size_pretty(pg_relation_size('demo_orders_customer_idx')) AS index_size;

ROLLBACK;
```

Lần chạy thử ghi nhận heap **4.328 kB** và index mới **848 kB**. `pg_relation_size` ở đây đo phần dữ liệu chính của từng đối tượng. Số đo heap không bao gồm index khóa chính hay index vừa tạo. Dung lượng thực tế phụ thuộc dữ liệu và môi trường.

## Quyết định có nên tạo index trên hệ thống thật

### Đánh đổi giữa đọc và ghi

- Khi `INSERT`, PostgreSQL phải thêm mục vào các index áp dụng cho dòng mới. Bảng có thêm index sẽ tốn thêm dung lượng và công việc ghi.
- Khi `UPDATE`, PostgreSQL tạo phiên bản dòng mới. Với B-tree, thay đổi cột được index có thể làm mất cơ hội cập nhật HOT. HOT cho phép tránh tạo mục index mới khi thỏa các điều kiện, gồm cả việc còn chỗ trên cùng trang heap.
- Khi `DELETE`, phiên bản dòng cũ có thể vẫn cần cho transaction khác. Việc dọn các mục index không còn cần thiết tạo thêm công việc bảo trì cho `VACUUM`.

### Checklist trước khi triển khai

1. **Xác định truy vấn đích.** Ghi lại câu SQL, tần suất, thời gian phản hồi và các giá trị tham số đại diện cho cả nhóm phổ biến lẫn nhóm hiếm.
2. **Kiểm tra index sẵn có.** `PRIMARY KEY` và `UNIQUE` đã tạo index bảo đảm duy nhất. Khóa ngoại không tự tạo index trên cột tham chiếu ở bảng con. Kiểm tra định nghĩa trước khi thêm index trùng.
3. **Đo cùng điều kiện.** So sánh số dòng, buffer và thời gian qua các lần chạy trên dữ liệu đại diện. Đo cả chi phí ghi nếu bảng nhận đơn liên tục. Bảng tạm trong bài dùng để giải thích kế hoạch, không đại diện cho tải ghi đồng thời của production.
4. **Chọn thời điểm tạo.** `CREATE INDEX` thông thường cho phép đọc nhưng chặn ghi trên bảng trong lúc tạo. Với bảng thường cần tiếp tục nhận ghi, đánh giá `CREATE INDEX CONCURRENTLY`. Lệnh này cần thêm công việc, có thể phải chờ transaction khác và phải chạy ngoài transaction block.
5. **Xác nhận sau triển khai.** Kiểm tra lại truy vấn ứng dụng và độ trễ ghi. Nếu tạo đồng thời thất bại, kiểm tra trạng thái `indisvalid` trong `pg_index` vì có thể còn index không hợp lệ vẫn làm tăng chi phí ghi.

!!! warning "Phạm vi của EXPLAIN ANALYZE"
    Các ví dụ trên chỉ đo `SELECT`. Khi dùng với `UPDATE` hoặc `DELETE`, PostgreSQL thực thi thay đổi thật. Hãy bắt đầu bằng `EXPLAIN` không kèm `ANALYZE` nếu chỉ cần xem kế hoạch dự kiến.

## Câu hỏi phỏng vấn

**Truy vấn trả một dòng có luôn cần index không?** Hãy phân biệt số dòng trả về và số dòng phải đọc. `SELECT count(*) FROM demo_orders` trả một dòng tổng hợp nhưng vẫn phải xét các dòng hiển thị để đếm chính xác. Ngược lại, điều kiện `customer_id = 42` chỉ cần định vị một đơn trong bộ dữ liệu trên.

**Vì sao thấy Index Only Scan mà vẫn có Heap Fetches?** Index cung cấp đủ giá trị cho truy vấn, nhưng PostgreSQL vẫn cần kiểm tra tính hiển thị của phiên bản dòng. Với trang chưa được đánh dấu all-visible trong visibility map, hệ thống phải kiểm tra heap.

## Chọn bài thực hành tiếp theo

Mỗi bài dùng dữ liệu riêng. Mở một phiên thử nghiệm mới cho từng bài và đọc hướng dẫn transaction trước khi chạy, đặc biệt với bài có `VACUUM`.

| Vấn đề cần giải quyết | Bài thực hành |
| --- | --- |
| Chọn phương thức cho phép so sánh, khoảng giao nhau, mảng hay dữ liệu theo thời gian | [Index Types](../indexes.md) |
| Đã có index nhưng phải lọc 245 đơn để lấy 5 đơn chờ | [Multicolumn Indexes](multicolumn-indexes.md) |
| Tra tên đăng nhập không phân biệt hoa thường và ngăn tên trùng trong từng tổ chức | [Expression Indexes](expression-indexes.md) |
| SQL chạy trực tiếp dùng index nhưng prepared statement của worker lại quét bảng | [Partial Indexes](partial-indexes.md) |
| Vẫn thấy `Index Only Scan` nhưng số lần đến heap tăng sau khi sửa ghi chú | [Covering Indexes](covering-indexes.md) |
| Ước lượng lệch 20 lần hoặc cần xác minh một index có thể gỡ hay không | [Examining Index Usage](examining-index-usage.md) |

## Liên quan

- [Đọc EXPLAIN ANALYZE](../explain.md) · [Ràng buộc dữ liệu](../../sql/data-definition/constraints.md)
- [PostgreSQL – Introduction to Indexes](https://www.postgresql.org/docs/current/indexes-intro.html) · [Examining Index Usage](https://www.postgresql.org/docs/current/indexes-examine.html)
- [PostgreSQL – Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [Index-Only Scans](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [PostgreSQL – HOT](https://www.postgresql.org/docs/current/storage-hot.html) · [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
