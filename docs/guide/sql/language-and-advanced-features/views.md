# Views trong PostgreSQL

Cửa hàng cần dùng chung cách tính doanh thu cho API và báo cáo cuối ngày. Bài này hướng dẫn cách đóng gói truy vấn bằng view, kiểm tra khi nào có thể ghi qua view và chọn thời điểm làm mới dữ liệu báo cáo.

## Tổng quan

**View thường** lưu định nghĩa của một truy vấn `SELECT`. Khi bạn đọc view, PostgreSQL xử lý truy vấn đó cùng câu SQL bên ngoài. Dữ liệu bạn thấy tuân theo quy tắc hiển thị của transaction, nên thay đổi chưa commit từ phiên khác sẽ không xuất hiện.

**Materialized view** lưu cả kết quả truy vấn. Khi bảng nguồn thay đổi, kết quả đã lưu giữ nguyên cho đến khi được làm mới bằng `REFRESH MATERIALIZED VIEW`.

| Nhu cầu | Lựa chọn | Điều cần cân nhắc |
| --- | --- | --- |
| Dùng một truy vấn phụ trong một câu SQL | CTE với `WITH` | Tên CTE chỉ có hiệu lực trong câu lệnh đó |
| Dùng chung quy tắc tính doanh thu giữa các ứng dụng | View thường | Chi phí tính toán phát sinh khi đọc |
| Đọc lại báo cáo đã tổng hợp tại một thời điểm | Materialized view | Cần dung lượng lưu trữ và kế hoạch làm mới |

## Mô hình dữ liệu

Bài thực hành dùng lại tình huống trong [CRUD và JOIN](../queries.md) với ba khách hàng và ba đơn. Bạn có thể chạy độc lập, không cần giữ dữ liệu của bài trước.

!!! note "Chuẩn bị phiên SQL"
    Chạy các khối SQL theo thứ tự trong cùng một phiên trên database thử nghiệm có quyền tạo schema. Schema `view_lab` phải chưa tồn tại. Chạy đến `ROLLBACK` cuối bài để dọn các đối tượng vừa tạo. Nếu gặp lỗi, chạy `ROLLBACK;` trước khi thử lại.

```sql
BEGIN;
CREATE SCHEMA view_lab;

CREATE TABLE view_lab.customers (
    id integer PRIMARY KEY,
    name text NOT NULL
);

CREATE TABLE view_lab.orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES view_lab.customers(id),
    status text NOT NULL CHECK (status IN ('PENDING', 'PAID')),
    amount_vnd bigint NOT NULL CHECK (amount_vnd > 0)
);

INSERT INTO view_lab.customers (id, name)
VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');

INSERT INTO view_lab.orders (id, customer_id, status, amount_vnd)
VALUES (101, 1, 'PAID', 120000),
       (102, 1, 'PENDING', 80000),
       (103, 2, 'PENDING', 150000);
```

## Tạo view báo cáo theo khách hàng

Quy ước **mỗi dòng ứng với một khách hàng**. Chỉ đơn `PAID` đóng góp vào doanh thu. Đặt điều kiện trạng thái trong `ON` để giữ cả Bình đang chờ thanh toán và Chi chưa đặt đơn.

```sql
CREATE VIEW view_lab.customer_revenue AS
SELECT c.id AS customer_id,
       c.name AS customer_name,
       count(o.id) AS paid_orders,
       coalesce(sum(o.amount_vnd), 0) AS revenue_vnd
FROM view_lab.customers AS c
LEFT JOIN view_lab.orders AS o
       ON o.customer_id = c.id AND o.status = 'PAID'
GROUP BY c.id, c.name;

SELECT customer_id, customer_name, paid_orders, revenue_vnd
FROM view_lab.customer_revenue
ORDER BY customer_id;
```

| customer_id | customer_name | paid_orders | revenue_vnd |
| ---: | --- | ---: | ---: |
| 1 | An | 1 | 120000 |
| 2 | Bình | 0 | 0 |
| 3 | Chi | 0 | 0 |

Ứng dụng có thể lọc theo cột đã tính mà không cần viết lại phép nối. Ví dụ, truy vấn sau lấy khách đã chi từ 100.000 đồng. Đặt `ORDER BY` ở truy vấn ngoài cùng để xác định thứ tự trả về.

```sql
SELECT customer_id, customer_name, revenue_vnd
FROM view_lab.customer_revenue
WHERE revenue_vnd >= 100000
ORDER BY revenue_vnd DESC, customer_id;
```

Hiện chỉ có An đạt ngưỡng. Nếu hai ứng dụng cùng đọc view này, bạn có thể sửa cách tính doanh thu tại một nơi. Trước khi sửa, hãy kiểm tra các ứng dụng có cùng yêu cầu nghiệp vụ hay không.

## Ghi dữ liệu qua view

### Khi nào PostgreSQL tự chuyển lệnh ghi xuống bảng gốc?

View `customer_revenue` dùng `JOIN`, `GROUP BY` và hàm tổng hợp nên không tự động cập nhật được. Nếu tăng tổng doanh thu của An thêm 80.000 đồng, PostgreSQL không thể suy ra cần sửa đơn nào hay thêm đơn mới.

Với hàng đợi xử lý thanh toán, mỗi dòng đại diện cho đúng một đơn. Tạo view đơn giản trên một bảng rồi sửa số tiền của đơn 103 qua view.

```sql
CREATE VIEW view_lab.pending_orders AS
SELECT id, customer_id, status, amount_vnd
FROM view_lab.orders
WHERE status = 'PENDING'
WITH CASCADED CHECK OPTION;

UPDATE view_lab.pending_orders
SET amount_vnd = 155000
WHERE id = 103
RETURNING id, amount_vnd;

SELECT id, amount_vnd
FROM view_lab.orders
WHERE id = 103;
```

Cả hai kết quả đều là `103 | 155000`. PostgreSQL đã sửa dòng trong `orders`. View không giữ bản sao riêng của đơn.

Để nhận biết một view tự động cập nhật được, hãy kiểm tra các điều kiện chính sau.

- `FROM` chỉ tham chiếu một bảng hoặc một view khác có thể cập nhật.
- Cấp truy vấn ngoài cùng không dùng `WITH`, `DISTINCT`, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET` hay phép tập hợp như `UNION`.
- Danh sách `SELECT` không có hàm tổng hợp, hàm cửa sổ hay hàm trả về tập hợp. Cột tính bằng biểu thức như `amount_vnd / 1000` chỉ đọc được, dù các cột ánh xạ trực tiếp vẫn có thể ghi.

### WHERE và WITH CHECK OPTION kiểm tra gì?

`WHERE` quyết định dòng **trước khi sửa** có xuất hiện trong view hay không. `WITH CHECK OPTION` buộc dòng **sau khi thêm hoặc sửa qua view** vẫn thỏa điều kiện. Hai tình huống sau giúp phân biệt kết quả.

| Thao tác qua `pending_orders` | Kết quả |
| --- | --- |
| Sửa số tiền đơn 101 | 0 dòng vì đơn đã là `PAID` |
| Đổi đơn 102 từ `PENDING` sang `PAID` | Lỗi `44000` vì dòng mới vi phạm `CHECK OPTION` |

Không có `CHECK OPTION`, thao tác thứ hai có thể thành công và đơn sẽ biến mất khỏi hàng đợi. Với các view lồng nhau, `CASCADED` kiểm tra cả điều kiện của các view bên dưới có thể tự động cập nhật. `LOCAL` chỉ bổ sung kiểm tra cho view hiện tại, còn các kiểm tra đã khai báo ở tầng dưới vẫn có hiệu lực.

!!! warning "Giới hạn của CHECK OPTION"
    Ghi trực tiếp vào bảng gốc không đi qua kiểm tra của view. Tùy chọn này cũng không ngăn `DELETE`. Nếu nhân viên chỉ được sửa số tiền, hãy giới hạn quyền `UPDATE` theo cột và kiểm tra cả quyền được kế thừa từ role khác.

## So sánh dữ liệu trước và sau thanh toán

### Lưu báo cáo tại thời điểm hiện tại

`CREATE MATERIALIZED VIEW` mặc định chạy truy vấn và lưu kết quả ngay khi tạo. Dùng lại view doanh thu để hai báo cáo áp dụng cùng quy tắc.

```sql
CREATE MATERIALIZED VIEW view_lab.revenue_snapshot AS
SELECT customer_id, paid_orders, revenue_vnd
FROM view_lab.customer_revenue;

CREATE UNIQUE INDEX revenue_snapshot_customer_idx
ON view_lab.revenue_snapshot (customer_id);
```

### Xác nhận thanh toán và đối chiếu

Luồng xác nhận thanh toán có quyền cập nhật bảng gốc. Sau khi thanh toán đơn 102, so sánh hai nguồn trong cùng một câu lệnh.

```sql
UPDATE view_lab.orders
SET status = 'PAID'
WHERE id = 102 AND status = 'PENDING'
RETURNING id, status;

SELECT v.customer_name,
       v.revenue_vnd AS live_vnd,
       s.revenue_vnd AS snapshot_vnd
FROM view_lab.customer_revenue AS v
JOIN view_lab.revenue_snapshot AS s USING (customer_id)
WHERE v.customer_id = 1;
```

| customer_name | live_vnd | snapshot_vnd |
| --- | ---: | ---: |
| An | 200000 | 120000 |

Phiên hiện tại thấy thay đổi của chính nó ngay cả trước `COMMIT`. Đơn 102 đã rời `pending_orders`, còn báo cáo đã lưu vẫn thiếu 80.000 đồng.

### Làm mới báo cáo

```sql
REFRESH MATERIALIZED VIEW view_lab.revenue_snapshot;

SELECT customer_id, paid_orders, revenue_vnd
FROM view_lab.revenue_snapshot
WHERE customer_id = 1;
```

Kết quả là `1 | 2 | 200000`. Lệnh `REFRESH` chạy lại truy vấn và thay thế kết quả đã lưu. PostgreSQL không tự lập lịch cho lệnh này.

!!! tip "Chọn cách refresh khi có người đọc báo cáo"
    `REFRESH` thông thường có thể chặn các phiên đang muốn đọc báo cáo. `REFRESH MATERIALIZED VIEW CONCURRENTLY view_lab.revenue_snapshot;` cho phép tiếp tục đọc trong lúc làm mới. Cách này yêu cầu view đã có dữ liệu được nạp và có ít nhất một unique index chỉ dùng tên cột, bao phủ mọi dòng, như index trên `customer_id` ở trên. Mỗi materialized view chỉ chạy được một lần refresh tại một thời điểm.

    Nếu báo cáo phải cập nhật trong vòng 15 phút, hãy tính cả thời gian chạy truy vấn và độ trễ của lịch chạy. Ghi nhận lần refresh thành công gần nhất để phát hiện khi tác vụ thất bại.

## Kiểm tra và bảo trì view

### Xem định nghĩa và khả năng cập nhật

```sql
SELECT table_name, is_updatable, is_insertable_into, check_option
FROM information_schema.views
WHERE table_schema = 'view_lab'
ORDER BY table_name;

SELECT pg_get_viewdef('view_lab.customer_revenue'::regclass, true);
```

| table_name | is_updatable | is_insertable_into | check_option |
| --- | --- | --- | --- |
| customer_revenue | NO | NO | NONE |
| pending_orders | YES | YES | CASCADED |

`pg_get_viewdef` dựng lại câu `SELECT` từ định nghĩa đã lưu. Để tra cứu materialized view, dùng `pg_matviews`. Khả năng cập nhật trong metadata không thay thế việc kiểm tra quyền của role thực thi.

### Thay đổi cấu trúc mà không làm hỏng ứng dụng

`CREATE OR REPLACE VIEW` cho phép đổi biểu thức truy vấn nếu các cột hiện có giữ nguyên tên, thứ tự và kiểu dữ liệu. Bạn có thể thêm cột ở cuối. Ví dụ, thêm cờ nhận biết khách đã thanh toán mà vẫn giữ bốn cột đầu.

```sql
CREATE OR REPLACE VIEW view_lab.customer_revenue AS
SELECT c.id AS customer_id,
       c.name AS customer_name,
       count(o.id) AS paid_orders,
       coalesce(sum(o.amount_vnd), 0) AS revenue_vnd,
       count(o.id) > 0 AS has_paid
FROM view_lab.customers AS c
LEFT JOIN view_lab.orders AS o
       ON o.customer_id = c.id AND o.status = 'PAID'
GROUP BY c.id, c.name;

SELECT customer_name, has_paid
FROM view_lab.customer_revenue
ORDER BY customer_id;
```

An có `has_paid = true`, Bình và Chi có `false`. Materialized view vẫn chỉ có ba cột đã chọn khi tạo. Ngay cả `SELECT *` trong định nghĩa view cũng chỉ lấy danh sách cột tại thời điểm tạo. Hãy liệt kê cột để người đọc biết dữ liệu nào được cung cấp.

Nếu cần đổi tên cột, dùng `ALTER VIEW ... RENAME COLUMN` và cập nhật bên sử dụng. Khi cần đổi kiểu dữ liệu mà ứng dụng cũ vẫn đang chạy, có thể tạo view phiên bản mới rồi chuyển dần các truy vấn. Tránh `DROP VIEW ... CASCADE` khi chưa kiểm tra phụ thuộc vì lệnh có thể xóa cả báo cáo phụ thuộc.

### Phân quyền và hiệu năng

- **Mặc định**, người đọc cần `USAGE` trên schema chứa view và `SELECT` trên view. PostgreSQL kiểm tra quyền trên bảng nguồn theo chủ sở hữu view. Có thể dùng cách này để chỉ cung cấp các cột báo cáo cho role không có quyền đọc trực tiếp bảng.
- **Từ PostgreSQL 15**, tùy chọn `WITH (security_invoker = true)` yêu cầu người gọi có quyền tương ứng trên cả view và bảng nguồn. Khi bảng bật Row-Level Security, chính sách của người gọi được áp dụng thay cho chính sách của chủ view. Hãy kiểm thử bằng role ứng dụng thực tế.
- **Khi truy vấn chậm**, dùng `EXPLAIN (ANALYZE, BUFFERS)` với câu `SELECT` thực tế để xem PostgreSQL đọc bao nhiêu dòng và tổng hợp ở đâu. View thường không có index riêng. Có thể tạo index trên bảng nguồn hoặc trên materialized view tùy kế hoạch thực thi.

Kết thúc phiên thực hành và hoàn tác mọi thay đổi từ `BEGIN`.

```sql
ROLLBACK;
```

## Liên quan

- [CRUD và JOIN](../queries.md) · [Transactions](../transactions.md) · [Row Security Policies](../data-definition/row-security-policies.md)
- PostgreSQL hướng dẫn [sử dụng view](https://www.postgresql.org/docs/current/tutorial-views.html), [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html) và [information_schema.views](https://www.postgresql.org/docs/current/infoschema-views.html).
- PostgreSQL giải thích [Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html) và [REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html).
- [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
