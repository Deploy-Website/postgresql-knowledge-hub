# Quy trình tối ưu truy vấn PostgreSQL

API cần trả **20 đơn đã thanh toán mới nhất có ít nhất một dòng hàng**, kèm tổng tiền từng đơn. Truy vấn ban đầu join 240.000 dòng rồi mới chọn 20 đơn. Đưa `LIMIT` lên trước join giảm lượng việc nhưng có thể khiến API chỉ trả 19 đơn dù vẫn còn đơn hợp lệ.

Bài này đi từ yêu cầu nghiệp vụ đến quyết định triển khai. Bạn sẽ đo ba kế hoạch trên cùng dữ liệu, chủ động tạo trường hợp làm sai kết quả và sửa truy vấn để vượt qua phép thử đó.

## 1. Chọn truy vấn và xác định điều kiện thành công

Trước khi thay SQL, ghi lại thông tin để có thể lặp lại phép đo.

| Cần ghi | Cách dùng |
| --- | --- |
| Tần suất, tổng thời gian, p95 và p99 theo endpoint | Phân biệt truy vấn chiếm tổng thời gian lớn nhất với truy vấn làm một nhóm request quá hạn |
| SQL thật, kiểu tham số, giá trị phổ biến, hiếm và rỗng | Tái hiện cùng điều kiện từ ứng dụng, kể cả prepared statement |
| Phiên bản PostgreSQL, role, cấu hình, kích thước bảng và index | Giải thích khác biệt giữa staging và production |
| Kết quả bắt buộc | Kiểm tra số dòng, khóa, thứ tự, dòng trùng, `NULL` và tổng tiền |
| Chỉ số bảo vệ hệ thống | Theo dõi thông lượng, p95 ghi, CPU, I/O, temp I/O, chờ khóa và replication lag nếu có |

Nếu đã bật `pg_stat_statements`, so chênh lệch `calls`, `total_exec_time`, `rows`, `shared_blks_read` và `temp_blks_written` giữa hai mốc cho cùng database, user, `queryid` và `toplevel`. Kiểm tra bộ đếm đã reset hoặc entry đã bị loại hay chưa. Tỷ lệ `Δtotal_exec_time / Δcalls` cho thời gian thực thi trung bình của khoảng đo khi số lần gọi tăng. Để biết p95, cần mẫu hoặc histogram độ trễ từ ứng dụng hay hệ thống giám sát.

!!! tip "Xác nhận truy vấn thực sự là nơi phát sinh độ trễ"
    Nếu request mất 2 giây nhưng truy vấn chỉ thực thi 30 ms trên server, kiểm tra thời gian đợi pool, số lượt SQL trong mỗi request, chờ khóa, truyền kết quả và xử lý ở ứng dụng. Đừng dùng một lần chạy trên máy cá nhân để loại trừ tình trạng chờ trên production.

## 2. Dựng dữ liệu và giữ cố định index

Chạy theo thứ tự trong một phiên thử nghiệm PostgreSQL 15 trở lên. Dữ liệu gồm 50.000 đơn, 40.000 đơn đã thanh toán và 300.000 dòng hàng. Mỗi đơn có sáu dòng. Các đơn có thể trùng thời điểm nên cần thêm `id DESC` để có thứ tự xác định.

Hai index đã tồn tại **trước khi đo cả ba phương án**. Nhờ vậy ta đo tác động của cách viết SQL, không trộn với tác động của việc thêm index.

```sql
BEGIN;
SET LOCAL jit = off;
SET LOCAL work_mem = '4MB';
CREATE TEMP TABLE pt_orders (
    id integer PRIMARY KEY,
    placed_at timestamp NOT NULL,
    state text NOT NULL
);
INSERT INTO pt_orders
SELECT n, timestamp '2026-01-01' + (n / 10) * interval '1 minute',
       CASE WHEN n % 5 = 0 THEN 'draft' ELSE 'paid' END
FROM generate_series(1, 50000) AS g(n);

CREATE TEMP TABLE pt_lines AS
SELECT n AS order_id, k AS qty, 1000 + n % 500 AS unit_price
FROM generate_series(1, 50000) AS g(n)
CROSS JOIN generate_series(1, 6) AS x(k);

CREATE INDEX pt_lines_order ON pt_lines (order_id);
CREATE INDEX pt_orders_paid ON pt_orders (placed_at DESC, id DESC)
WHERE state = 'paid';
ANALYZE pt_orders;
ANALYZE pt_lines;
```

Các view tạm dưới đây lưu định nghĩa truy vấn để đo và so sánh lại. Chúng không lưu sẵn kết quả. `TABLE pt_before` tương đương đọc tất cả cột từ view đó.

## 3. Đo mốc ban đầu

```sql
CREATE TEMP VIEW pt_before AS
SELECT o.id, o.placed_at, sum(l.qty * l.unit_price) AS total
FROM pt_orders AS o
JOIN pt_lines AS l ON l.order_id = o.id
WHERE o.state = 'paid'
GROUP BY o.id, o.placed_at
ORDER BY o.placed_at DESC, o.id DESC
LIMIT 20;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) TABLE pt_before;
```

Plan rút gọn từ PostgreSQL 16.15, số dòng là kết quả thực tế của từng node.

```text
Limit                         20
  Sort                        20  (top-N heapsort)
    HashAggregate         40.000
      Hash Join          240.000
        Seq Scan lines   300.000
        Hash
          Seq Scan orders 40.000  (loại 10.000)
```

`Sort` chỉ giữ 20 ứng viên với bộ nhớ 27 kB nhưng phải nhận đủ 40.000 nhóm mới xác định được 20 đơn đứng đầu. Tăng `work_mem` cho sort không loại bỏ việc đọc 300.000 dòng hàng. Điểm cần thay đổi là **số đơn phải tính tiền**.

## 4. Thử chọn đơn trước, tính tiền sau

Thứ tự trang chỉ phụ thuộc vào thời điểm và ID trên bảng đơn. Thử lấy 20 đơn trước bằng partial index, sau đó tra các dòng hàng cho mỗi đơn. Giữ `ORDER BY` bên ngoài vì thứ tự của truy vấn con không bảo đảm thứ tự phản hồi cuối.

```sql
CREATE TEMP VIEW pt_after AS
WITH latest AS (
    SELECT id, placed_at FROM pt_orders
    WHERE state = 'paid'
    ORDER BY placed_at DESC, id DESC LIMIT 20
)
SELECT o.id, o.placed_at, sum(l.qty * l.unit_price) AS total
FROM latest AS o
JOIN pt_lines AS l ON l.order_id = o.id
GROUP BY o.id, o.placed_at
ORDER BY o.placed_at DESC, o.id DESC;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) TABLE pt_after;
```

| Node chính | Kết quả đo |
| --- | --- |
| `Index Only Scan` trên `pt_orders_paid` | Đưa 20 đơn vào `Limit`, vẫn có 20 heap fetch |
| `Index Scan` trên `pt_lines_order` | Trung bình 6 dòng mỗi vòng, 20 vòng |
| `Nested Loop` | 120 dòng để tính tiền |
| `GroupAggregate` | 20 đơn |

Tại node gốc, tổng lượt truy cập buffer cục bộ giảm từ 1.983 xuống 183. Nhưng phương án này ngầm giả định **mọi đơn đã thanh toán đều có dòng hàng**. Khóa ngoại từ dòng hàng đến đơn, nếu có, cũng không bảo đảm chiều ngược lại.

## 5. Chủ động tìm trường hợp trả sai

`EXCEPT ALL` tìm phần chênh lệch và giữ số lần xuất hiện của dòng. Chạy hai chiều để bắt cả dòng thiếu lẫn dòng dư. Sau phép thử đầu, dùng savepoint để mô phỏng đơn mới nhất chưa có dữ liệu chi tiết do lệch nhịp nhập liệu.

```sql
SELECT count(*) AS differences FROM (
    (TABLE pt_before EXCEPT ALL TABLE pt_after)
    UNION ALL
    (TABLE pt_after EXCEPT ALL TABLE pt_before)
) AS diff;
SELECT count(*) AS rows_returned, sum(total) AS total_amount FROM pt_after;

SAVEPOINT missing_line;
DELETE FROM pt_lines WHERE order_id = 49999;
SELECT count(*) AS differences FROM (
    (TABLE pt_before EXCEPT ALL TABLE pt_after)
    UNION ALL
    (TABLE pt_after EXCEPT ALL TABLE pt_before)
) AS diff;
ROLLBACK TO SAVEPOINT missing_line;
```

- Khi mọi đơn đều có chi tiết, `differences = 0`. Phương án mới trả 20 đơn với tổng 624.750.
- Sau khi xóa sáu dòng của đơn 49.999, `differences = 1`. Truy vấn ban đầu loại đơn này lúc join rồi lấy thêm đơn tiếp theo. Phương án mới đã dùng một trong 20 vị trí cho đơn bị loại và chỉ còn 19 kết quả.
- `ROLLBACK TO SAVEPOINT` phục hồi dữ liệu để lần đo sau dùng cùng phân bố ban đầu.

!!! warning "Điều kiện nào phải nằm trước LIMIT?"
    Mọi điều kiện quyết định một đơn có được tham gia xếp hạng phải được áp dụng trước khi cắt trang. Nếu xếp theo tổng tiền hoặc có `HAVING sum(...) > …`, không thể dùng nguyên phép viết lại dưới đây. Cần tính hoặc duy trì đại lượng đó trước khi chọn top 20.

## 6. Giữ điều kiện tồn tại trong bước chọn đơn

Dùng `EXISTS` để chỉ nhận đơn có ít nhất một dòng hàng. Sau khi có 20 đơn hợp lệ, vẫn phải join lại **toàn bộ** dòng hàng của chúng để tính tổng. Nếu sản phẩm yêu cầu hiển thị cả đơn chưa có chi tiết với tổng 0, đó là quy tắc khác cần thiết kế bằng `LEFT JOIN` và xử lý `NULL`.

```sql
CREATE TEMP VIEW pt_guarded AS
WITH latest AS (
    SELECT id, placed_at FROM pt_orders
    WHERE state = 'paid'
      AND EXISTS (SELECT 1 FROM pt_lines AS li WHERE li.order_id = pt_orders.id)
    ORDER BY placed_at DESC, id DESC LIMIT 20
)
SELECT o.id, o.placed_at, sum(l.qty * l.unit_price) AS total
FROM latest AS o
JOIN pt_lines AS l ON l.order_id = o.id
GROUP BY o.id, o.placed_at
ORDER BY o.placed_at DESC, o.id DESC;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) TABLE pt_guarded;
SELECT count(*) AS differences FROM (
    (TABLE pt_before EXCEPT ALL TABLE pt_guarded)
    UNION ALL
    (TABLE pt_guarded EXCEPT ALL TABLE pt_before)
) AS diff;

DELETE FROM pt_lines WHERE order_id = 49999;
SELECT count(*) AS differences FROM (
    (TABLE pt_before EXCEPT ALL TABLE pt_guarded)
    UNION ALL
    (TABLE pt_guarded EXCEPT ALL TABLE pt_before)
) AS diff;
ROLLBACK;
```

Trong lần đo, planner dùng `Nested Loop Semi Join` cho `EXISTS`. Mỗi đơn ứng viên chỉ cần tìm một chi tiết để xác nhận đủ điều kiện. Nhánh tính tiền tiếp tục lấy sáu dòng trên mỗi đơn. Cả hai lượt đối chiếu đều trả `differences = 0`, bao gồm trường hợp thiếu chi tiết.

`EXCEPT ALL` không kiểm tra thứ tự. Với các view trong bài, hai phương án dùng cùng khóa sắp xếp có `id` duy nhất. Khi tích hợp, kiểm tra thêm danh sách ID đúng thứ tự ở đầu ra API và các trang kế tiếp.

## 7. So sánh ba kế hoạch

| Chỉ số | A · Join trước | B · Limit trước | C · EXISTS rồi Limit |
| --- | ---: | ---: | ---: |
| Dòng đưa vào bước tính tổng | 240.000 | 120 | 120 |
| Buffer cục bộ tại gốc, một lượt minh họa | 1.983 | 183 | 263 |
| Trung vị `Execution Time`, 5 lượt | 111,999 ms | 0,097 ms | 0,108 ms |
| Số dòng khi đơn mới nhất thiếu chi tiết | 20 | 19 | 20 |
| Chênh lệch so với A ở ca thiếu chi tiết | Mốc đối chiếu | 1 | 0 |

Chọn **C** để kiểm thử dưới tải. Phương án B có trung vị thấp hơn trong lần thử nhưng không đáp ứng yêu cầu. Chi phí thêm của C là các lần kiểm tra sự tồn tại trước khi tính tổng. Nếu phần lớn đơn mới thiếu chi tiết, C có thể cần kiểm tra xa hơn 20 đơn đầu. Cần đưa phân bố đó vào bộ thử.

??? example "Cách tái lập phép đo thời gian"
    Dừng ở bước 6 sau khi tạo `pt_guarded`, trước lần `DELETE` cuối. Dùng cùng phiên, chưa rollback. Chạy `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) TABLE tên_view;`, thay tên bằng `pt_before`, `pt_after` hoặc `pt_guarded` tương ứng A, B, C.

    Chạy một lượt làm nóng cho mỗi view. Sau đó chạy lần lượt **ABC, CBA, BCA, CAB, ACB**. Ghi `Execution Time`, sắp năm số của từng view và lấy giá trị thứ ba. Hoàn tất các bước kiểm thử còn lại rồi rollback. Không lấy số nhỏ nhất và không suy ra p95 từ năm lượt chạy này.

    Các số đo dùng bảng tạm trên một kết nối, chưa bao gồm chi phí gửi phản hồi, tải đồng thời hay độ trễ ứng dụng. Chênh lệch 0,011 ms giữa B và C trong lần thử này có thể chịu ảnh hưởng của cache và cách đo. Lý do chọn C là giữ đúng tập đơn.

## 8. Kiểm thử hồi quy và triển khai

1. **Bổ sung ca biên.** Không có đơn, ít hơn 20 đơn, 20 đơn liên tiếp không có chi tiết, các đơn trùng thời điểm và một đơn có số dòng hàng lớn bất thường. Tính tổng với kiểu dữ liệu đủ rộng. Nếu tích `qty * unit_price` có thể vượt integer, ép kiểu trước phép nhân.
2. **So trên tải đại diện.** Chạy cùng số client và cơ cấu đọc/ghi trên bản sao. Ghi p50, p95, p99, thông lượng và thời gian chờ pool. Đối chiếu cả thời điểm vừa nạp dữ liệu và khi cache đã ổn định.
3. **Kiểm tra giả định về index.** Cần đường tìm kiếm theo `order_id`. Nếu ứng dụng bind trạng thái thay vì cố định `'paid'`, so [custom và generic plan](indexes/partial-indexes.md) để biết partial index có còn được chọn. Đo chi phí ghi nếu phải thêm index thật.
4. **Triển khai có thể quay lui.** Phát hành cho một phần lưu lượng, so cùng khung giờ và nhóm request. Chuẩn bị chuyển lại SQL cũ nếu xuất hiện sai kết quả hoặc vi phạm ngân sách độ trễ đã thống nhất. Không gỡ index cũ trong cùng bước thử SQL mới.
5. **Lưu bằng chứng.** Giữ plan trước và sau, SQL, tham số đã ẩn dữ liệu nhạy cảm, phiên bản, kết quả đối chiếu và số đo sau triển khai. Nhờ vậy có thể phân tích lại khi phân bố đơn hàng thay đổi.

## Câu hỏi phỏng vấn

??? question "Vì sao đã có index mà planner vẫn chọn Hash Join và Seq Scan?"
    A cần tính tổng cho 40.000 đơn, dùng 240.000 trên 300.000 dòng hàng. Quét tuần tự và join bằng hash là phương án hợp lý cho tập này. Sau khi giảm tập đơn, chi phí của các lần tìm theo index mới cạnh tranh được.

??? question "Có thể thay EXCEPT ALL hai chiều bằng so count và tổng tiền?"
    Không đủ. Hai đơn khác nhau có thể có cùng số tiền, hay hai sai lệch có thể bù nhau. So từng dòng theo cả hai chiều để phát hiện khác biệt giá trị và số lần xuất hiện, kiểm tra thứ tự riêng.

??? question "CTE có phải nguyên nhân chính làm phương án C hiệu quả?"
    Vai trò chính là xác định đúng 20 đơn hợp lệ trước khi tính tổng. CTE giúp diễn đạt ranh giới đó. Planner có thể gộp CTE phù hợp vào truy vấn ngoài. Kiểm tra vị trí `Limit` và lượng dòng vào join trong plan thực thay vì phụ thuộc vào từ khóa `WITH`.

## Liên quan

- [Đọc EXPLAIN](explain.md) · [Thống kê planner](performance-and-parallel-query/statistics-used-by-the-planner.md) · [Trực quan hóa plan](performance-and-parallel-query/visualizing-execution-plans.md)
- [CTE và materialization](../sql/data-manipulation-and-queries/ctes-recursive-ctes.md) · [Kiểm tra index](indexes/examining-index-usage.md)
- [PostgreSQL – Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html) · [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [Combining Queries](https://www.postgresql.org/docs/current/queries-union.html) · [LIMIT và OFFSET](https://www.postgresql.org/docs/current/queries-limit.html) · [WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
