# CRUD và JOIN trong PostgreSQL

Một cửa hàng cần ghi nhận đơn hàng, xác nhận thanh toán và báo cáo doanh thu của **từng khách hàng**, kể cả khách chưa mua gì. Bài này dùng cùng một bộ dữ liệu để bạn kiểm tra từng thao tác và phát hiện khi phép nối làm sai số liệu.

## Tổng quan

CRUD mô tả bốn thao tác trên dữ liệu. Chữ C là tạo **dòng dữ liệu** bằng `INSERT`. Lệnh `CREATE TABLE` thuộc DDL, dùng để định nghĩa cấu trúc bảng.

| Thao tác | SQL | Câu hỏi cần kiểm tra |
| --- | --- | --- |
| Create | `INSERT` | Đã tạo đơn nào? |
| Read | `SELECT` | Cần trả về một dòng cho mỗi đơn hay mỗi khách? |
| Update | `UPDATE` | Đơn còn ở trạng thái cho phép thanh toán không? |
| Delete | `DELETE` | Có đúng là đơn nháp được phép xóa không? |

`JOIN` ghép các dòng theo điều kiện. Trước khi viết truy vấn, hãy xác định **mỗi dòng kết quả đại diện cho gì**. Một khách có hai đơn sẽ xuất hiện hai lần nếu trả về từng cặp khách và đơn.

## Mô hình dữ liệu

Chạy lần lượt các khối SQL trong **cùng một phiên mới** trên database thử nghiệm có quyền tạo bảng tạm. Giữ transaction mở đến lệnh `ROLLBACK` cuối bài. Nếu gặp lỗi, chạy `ROLLBACK;` rồi bắt đầu lại.

```sql
BEGIN;

CREATE TEMP TABLE customers (
    id integer PRIMARY KEY,
    name text NOT NULL
);

CREATE TEMP TABLE orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES customers(id),
    status text NOT NULL CHECK (status IN ('DRAFT', 'PENDING', 'PAID')),
    amount_vnd bigint NOT NULL CHECK (amount_vnd > 0),
    created_at timestamptz NOT NULL
);

INSERT INTO customers (id, name)
VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');
```

Quan hệ là **một–nhiều**. Mỗi đơn thuộc đúng một khách vì `customer_id` vừa là khóa ngoại vừa có `NOT NULL`. Một khách có thể chưa có đơn. Khóa ngoại kiểm tra tính hợp lệ khi ghi dữ liệu. Khi đọc, bạn vẫn cần chỉ rõ điều kiện nối.

## CRUD theo vòng đời đơn hàng

### INSERT và RETURNING

Cửa hàng nhập năm đơn với mã cố định để tiện đối chiếu. `RETURNING` trả về dữ liệu của các dòng vừa ghi trong cùng câu lệnh. Với cột ID tự sinh, ứng dụng có thể lấy mã mới bằng cách này.

```sql
INSERT INTO orders (id, customer_id, status, amount_vnd, created_at)
VALUES
    (101, 1, 'PAID',    120000, '2026-05-01 09:00+07'),
    (102, 1, 'PENDING',  80000, '2026-05-02 10:00+07'),
    (103, 2, 'PENDING', 150000, '2026-05-02 10:00+07'),
    (104, 2, 'DRAFT',    50000, '2026-05-03 08:00+07'),
    (105, 1, 'PAID',     80000, '2026-05-02 10:00+07')
RETURNING id, status;
```

### SELECT với thứ tự xác định

Màn hình xử lý thanh toán cần hai đơn đang chờ gần nhất. `WHERE` lọc dòng, `ORDER BY` xác định thứ tự và `LIMIT` giới hạn số dòng trả về.

```sql
SELECT id, customer_id, amount_vnd, created_at
FROM orders
WHERE status = 'PENDING'
ORDER BY created_at DESC, id DESC
LIMIT 2;
```

Hai đơn trùng thời điểm nên `id DESC` quyết định thứ tự **103, 102**. Khi viết API, chọn rõ các cột cần trả về và truyền giá trị đầu vào qua tham số của driver.

### UPDATE có điều kiện

Khi nhận xác nhận thanh toán cho đơn 102, chỉ chuyển trạng thái nếu đơn vẫn đang chờ. Đặt cả mã đơn và trạng thái kỳ vọng trong chính câu lệnh ghi.

```sql
UPDATE orders
SET status = 'PAID'
WHERE id = 102 AND status = 'PENDING'
RETURNING id, status, amount_vnd;
```

Lần đầu trả về `102 | PAID | 80000`. Thử chạy lại ngay, bạn nhận **0 dòng** vì trạng thái đã đổi. Trong ứng dụng, 0 dòng cũng có thể do mã đơn không tồn tại. Nếu cần phân biệt, hãy đọc lại đơn theo ID trước khi phản hồi.

### DELETE có giới hạn

Đơn 104 là bản nháp nhập thử. Chỉ xóa nếu nó vẫn là bản nháp.

```sql
DELETE FROM orders
WHERE id = 104 AND status = 'DRAFT'
RETURNING id, customer_id;
```

Kết quả là `104 | 2`. Còn bốn đơn, trong đó An có ba đơn đã thanh toán, Bình có một đơn đang chờ và Chi chưa có đơn.

!!! warning "Kiểm tra trước khi ghi"
    Bỏ `WHERE` trong `UPDATE` hoặc `DELETE` có thể tác động đến toàn bộ bảng. Với thao tác thủ công, xem trước bằng `SELECT` cùng điều kiện, kiểm tra số dòng thực sự thay đổi trong transaction rồi mới quyết định `COMMIT` hay `ROLLBACK`. Kết quả xem trước có thể thay đổi nếu phiên khác cùng ghi dữ liệu.

## JOIN và số dòng kết quả

### INNER JOIN để lấy từng đơn

`JOIN` mặc định là `INNER JOIN`. Mỗi cặp thỏa mãn `ON` tạo ra một dòng. Bí danh `c` và `o` giúp phân biệt hai cột cùng tên `id`.

```sql
SELECT c.name, o.id AS order_id, o.status
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
ORDER BY c.id, o.id;
```

Kết quả có bốn dòng. An xuất hiện ba lần với các đơn 101, 102, 105. Bình xuất hiện một lần với đơn 103. Chi không có dòng khớp.

| Phép nối | Dòng được giữ | Số dòng với dữ liệu hiện tại |
| --- | --- | ---: |
| `INNER JOIN` | Các cặp khớp | 4 |
| `LEFT JOIN` | Các cặp khớp và khách chưa có đơn | 5 |
| `RIGHT JOIN` | Các cặp khớp và đơn không có khách tương ứng | 4 |
| `FULL JOIN` | Các cặp khớp và dòng không khớp ở cả hai phía | 5 |
| `CROSS JOIN` | Mọi tổ hợp khách và đơn, không dùng `ON` | 12 |

Bảng trên đặt `customers` bên trái, `orders` bên phải và nối theo mã khách, trừ `CROSS JOIN`. Khóa ngoại và `NOT NULL` loại trừ đơn không có khách tương ứng. Với outer join, PostgreSQL điền `NULL` vào các cột của phía thiếu dòng khớp.

### LEFT JOIN để giữ khách có doanh thu bằng 0

Báo cáo cần một dòng cho mỗi khách. Chỉ ghép đơn đã thanh toán rồi dùng `GROUP BY` để gom các đơn của cùng khách. Nhóm theo cả mã và tên để hai người trùng tên vẫn có dòng riêng.

```sql
SELECT c.id, c.name,
       count(o.id) AS paid_orders,
       coalesce(sum(o.amount_vnd), 0) AS revenue_vnd
FROM customers AS c
LEFT JOIN orders AS o
       ON o.customer_id = c.id AND o.status = 'PAID'
GROUP BY c.id, c.name
ORDER BY c.id;
```

| id | name | paid_orders | revenue_vnd |
| ---: | --- | ---: | ---: |
| 1 | An | 3 | 280000 |
| 2 | Bình | 0 | 0 |
| 3 | Chi | 0 | 0 |

- `ON` xác định đơn nào được ghép. Bình có đơn nhưng không có đơn đã thanh toán, nên vẫn được giữ giống Chi.
- `count(o.id)` bỏ qua `NULL`. Nếu dùng `count(*)`, dòng giữ chỗ của Bình và Chi sẽ khiến mỗi người bị tính một đơn.
- `sum` trả về `NULL` khi không có giá trị để cộng. `coalesce` chuyển kết quả đó thành 0 theo yêu cầu báo cáo.

??? question "Chuyển điều kiện trạng thái xuống WHERE thì sao?"
    Nếu chỉ giữ `ON o.customer_id = c.id` rồi thêm `WHERE o.status = 'PAID'` trước `GROUP BY`, kết quả chỉ còn An. Đơn của Bình có trạng thái `PENDING`. Với Chi, so sánh `NULL = 'PAID'` cho kết quả không xác định. `WHERE` chỉ giữ dòng có điều kiện đúng.

    Thêm `OR o.id IS NULL` vào `WHERE` sẽ lấy lại Chi nhưng vẫn mất Bình vì Bình đã khớp với đơn 103.

### NOT EXISTS để tìm khách chưa từng thanh toán

Nếu chỉ cần biết có đơn phù hợp hay không, dùng `EXISTS`. Phủ định điều kiện này để lấy khách chưa có bất kỳ đơn `PAID` nào.

```sql
SELECT c.id, c.name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.id AND o.status = 'PAID'
)
ORDER BY c.id;
```

Kết quả gồm Bình và Chi. Bỏ điều kiện trạng thái bên trong truy vấn con sẽ đổi câu hỏi thành “Ai chưa từng đặt đơn?” và chỉ còn Chi.

## Lưu ý khi nối thêm bảng

Đơn 101 có hai kiện hàng. Nếu ghép trực tiếp từng kiện với đơn rồi cộng tiền đơn, giá trị 120000 sẽ được tính hai lần.

```sql
CREATE TEMP TABLE parcels (
    id integer PRIMARY KEY,
    order_id integer NOT NULL REFERENCES orders(id)
);

INSERT INTO parcels (id, order_id) VALUES (1, 101), (2, 101);

SELECT o.id, o.amount_vnd, p.id AS parcel_id
FROM orders AS o
LEFT JOIN parcels AS p ON p.order_id = o.id
WHERE o.status = 'PAID'
ORDER BY o.id, p.id;
```

Bốn dòng có số tiền lần lượt là `120000, 120000, 80000, 80000`. Cộng trực tiếp sẽ ra **400000**. Dùng `sum(DISTINCT o.amount_vnd)` lại chỉ ra **200000** vì hai đơn khác nhau cùng có giá 80000.

Để báo cáo cả tiền và số kiện, hãy đếm kiện theo từng đơn **trước khi nối**. Khi đó mỗi đơn chỉ khớp tối đa một dòng tổng hợp.

```sql
WITH parcels_per_order AS (
    SELECT order_id, count(*) AS parcel_count
    FROM parcels
    GROUP BY order_id
)
SELECT sum(o.amount_vnd) AS revenue_vnd,
       coalesce(sum(p.parcel_count), 0) AS parcels
FROM orders AS o
LEFT JOIN parcels_per_order AS p ON p.order_id = o.id
WHERE o.status = 'PAID';
```

Kết quả đúng là **280000 đồng và 2 kiện**. Hai đơn chưa có kiện vẫn đóng góp vào doanh thu.

!!! tip "Áp dụng khi dùng UPDATE ... FROM"
    Nếu một dòng đích khớp với hai dòng nguồn, PostgreSQL chỉ dùng một trong hai để cập nhật và bạn không thể dự đoán chắc dòng nào. Hãy kiểm tra tính duy nhất của khóa nối hoặc tổng hợp nguồn về một dòng cho mỗi khóa theo quy tắc nghiệp vụ.

Kết thúc bài thực hành bằng cách hoàn tác cả việc tạo bảng tạm và các thay đổi dữ liệu.

```sql
ROLLBACK;
```

## Liên quan

- Đọc tiếp về [khóa ngoại](language-and-advanced-features/foreign-keys.md) và [transaction](transactions.md).
- Tài liệu PostgreSQL về [RETURNING](https://www.postgresql.org/docs/current/dml-returning.html), [UPDATE ... FROM](https://www.postgresql.org/docs/current/sql-update.html#SQL-UPDATE-NOTES) và [điều kiện JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN).
- Tra cứu [hàm tổng hợp](https://www.postgresql.org/docs/current/functions-aggregate.html) và [EXISTS](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS).
- Theo dõi [lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba).
