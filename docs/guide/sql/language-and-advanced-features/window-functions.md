# Window Functions trong PostgreSQL

Cửa hàng cần hiển thị từng đơn hàng kèm tổng chi tiêu của khách, xếp hạng đơn theo giá trị và tính doanh thu ba ngày gần nhất. Bài này hướng dẫn chọn tập dòng cho từng phép tính và kiểm tra kết quả khi có đơn đồng hạng hoặc ngày không phát sinh giao dịch.

## Tổng quan

**Window function** tính một giá trị cho mỗi dòng dựa trên các dòng có liên quan. Dấu hiệu nhận biết là mệnh đề `OVER`. Cùng một hàm `sum` có thể phục vụ hai yêu cầu khác nhau.

| Câu hỏi | Biểu thức | Mỗi dòng kết quả đại diện cho |
| --- | --- | --- |
| Mỗi khách đã chi bao nhiêu? | `sum(amount_vnd)` với `GROUP BY customer_id` | Một khách hàng |
| Đơn này nằm trong tổng chi tiêu bao nhiêu của khách? | `sum(amount_vnd) OVER (PARTITION BY customer_id)` | Một đơn hàng |

Window function giữ số dòng **đầu vào của bước tính cửa sổ**. Nếu trước đó đã `GROUP BY` theo ngày, mỗi dòng đầu vào là một ngày. Nếu `JOIN` làm một đơn xuất hiện ba lần, cả ba dòng có thể được tính vào tổng.

### Đọc cú pháp OVER

| Thành phần | Câu hỏi cần trả lời | Ví dụ |
| --- | --- | --- |
| `PARTITION BY` | Khi nào bắt đầu một nhóm tính toán mới? | Tách theo `customer_id` để tính riêng từng khách |
| `ORDER BY` bên trong `OVER` | Dòng nào trước, dòng nào sau? | Theo ngày mua, sau đó theo mã đơn |
| Window frame | Trong nhóm hiện tại, phép tính dùng đoạn dòng nào? | Từ đầu nhóm đến dòng hiện tại |
| `ORDER BY` cuối truy vấn | Trả kết quả cho người đọc theo thứ tự nào? | Theo khách, ngày và mã đơn |

`OVER ()` đặt toàn bộ dòng đầu vào vào một partition. `PARTITION BY` ở đây chỉ phân nhóm cho phép tính trong truy vấn, không thay đổi cách lưu trữ bảng.

## Mô hình dữ liệu

Chạy các khối SQL theo thứ tự trong cùng một phiên mới trên database thử nghiệm có quyền tạo bảng tạm. Giữ transaction đến lệnh `ROLLBACK` cuối bài. Nếu gặp lỗi ngoài dự kiến, chạy `ROLLBACK;` rồi bắt đầu lại.

```sql
BEGIN;

CREATE TEMP TABLE wf_orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL,
    order_date date NOT NULL,
    amount_vnd bigint NOT NULL CHECK (amount_vnd > 0),
    status text NOT NULL CHECK (status IN ('PAID', 'PENDING'))
);

INSERT INTO wf_orders (id, customer_id, order_date, amount_vnd, status)
VALUES
    (101, 1, '2026-05-01', 100000, 'PAID'),
    (102, 1, '2026-05-02', 200000, 'PAID'),
    (103, 1, '2026-05-02', 200000, 'PAID'),
    (104, 1, '2026-05-05',  50000, 'PAID'),
    (105, 1, '2026-05-06', 900000, 'PENDING'),
    (201, 2, '2026-05-01',  90000, 'PAID'),
    (202, 2, '2026-05-05', 110000, 'PAID');
```

Dữ liệu chỉ lưu ngày mua. Khi cần thứ tự giữa hai đơn cùng ngày, bài dùng `id` tăng dần làm quy ước. Trong ứng dụng cần đúng trình tự thanh toán, hãy sắp theo thời điểm thanh toán rồi dùng khóa duy nhất để phân định khi trùng thời điểm.

## Giữ chi tiết đơn khi tính tổng

### So sánh GROUP BY và OVER

```sql
SELECT customer_id, sum(amount_vnd) AS total_vnd
FROM wf_orders
WHERE status = 'PAID'
GROUP BY customer_id
ORDER BY customer_id;
```

Kết quả có hai dòng. Khách 1 đã chi 550.000 đồng và khách 2 đã chi 200.000 đồng. Để hiển thị cả mã đơn, số tiền từng đơn và tỷ trọng của đơn trong tổng chi tiêu của khách, dùng cửa sổ đặt tên bằng `WINDOW`.

```sql
SELECT customer_id, id, amount_vnd,
       sum(amount_vnd) OVER customer AS total_vnd,
       round(100.0 * amount_vnd / sum(amount_vnd) OVER customer, 2) AS pct
FROM wf_orders
WHERE status = 'PAID'
WINDOW customer AS (PARTITION BY customer_id)
ORDER BY customer_id, id;
```

| customer_id | id | amount_vnd | total_vnd | pct |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 101 | 100000 | 550000 | 18.18 |
| 1 | 102 | 200000 | 550000 | 36.36 |
| 1 | 103 | 200000 | 550000 | 36.36 |
| 1 | 104 | 50000 | 550000 | 9.09 |
| 2 | 201 | 90000 | 200000 | 45.00 |
| 2 | 202 | 110000 | 200000 | 55.00 |

`WHERE` loại đơn 105 trước khi tính tổng. Mẫu số luôn dương vì mỗi dòng đang xét thuộc một nhóm có ít nhất một đơn với `amount_vnd > 0`. Tổng tỷ lệ hiển thị của khách 1 là 99,99% do làm tròn từng dòng.

!!! warning "Lọc trước hay sau khi tính?"
    Nếu thêm `AND id = 102` vào `WHERE` trên, cửa sổ chỉ còn một dòng và tỷ trọng thành 100%. Muốn lấy riêng đơn 102 nhưng giữ tỷ trọng 36,36%, tính cửa sổ trong truy vấn con rồi lọc `id = 102` ở truy vấn ngoài.

## Xếp hạng và lấy Top N theo nhóm

### ROW_NUMBER, RANK và DENSE_RANK

Khách 1 có hai đơn cùng giá trị cao nhất. Các dòng bằng nhau theo **tất cả biểu thức trong ORDER BY của cửa sổ** được gọi là *peers*. Cách xử lý các dòng này quyết định báo cáo trả về bao nhiêu đơn.

```sql
SELECT id, amount_vnd,
       row_number() OVER (ORDER BY amount_vnd DESC, id) AS rn,
       rank() OVER by_amount AS position,
       dense_rank() OVER by_amount AS price_level
FROM wf_orders
WHERE status = 'PAID' AND customer_id = 1
WINDOW by_amount AS (ORDER BY amount_vnd DESC)
ORDER BY amount_vnd DESC, id;
```

| id | amount_vnd | rn | position | price_level |
| ---: | ---: | ---: | ---: | ---: |
| 102 | 200000 | 1 | 1 | 1 |
| 103 | 200000 | 2 | 1 | 1 |
| 101 | 100000 | 3 | 3 | 2 |
| 104 | 50000 | 4 | 4 | 3 |

- `row_number()` đánh số từng dòng. Điều kiện `rn <= 2` lấy tối đa hai đơn. Thêm `id` để kết quả ổn định khi bằng tiền.
- `rank()` cho các đơn bằng tiền cùng hạng và bỏ qua vị trí đã dùng. `position <= 2` chỉ lấy 102 và 103 vì không có hạng 2.
- `dense_rank()` đánh hạng liên tiếp cho từng mức tiền. `price_level <= 2` lấy ba đơn 102, 103 và 101.

Nếu thêm `id` vào `by_amount`, hai đơn 102 và 103 sẽ khác nhau theo khóa sắp xếp và mất đồng hạng. Khi chỉ cần ổn định thứ tự hiển thị, đặt `id` ở `ORDER BY` ngoài cùng.

### Hai đơn giá trị cao nhất của từng khách

Window function được tính sau `WHERE`, `GROUP BY` và `HAVING`. Để lọc theo kết quả cửa sổ, tạo một cấp truy vấn mới bằng CTE hoặc truy vấn con.

```sql
WITH ranked AS (
    SELECT customer_id, id, amount_vnd,
           row_number() OVER (
               PARTITION BY customer_id
               ORDER BY amount_vnd DESC, id
           ) AS rn
    FROM wf_orders
    WHERE status = 'PAID'
)
SELECT customer_id, id, amount_vnd, rn
FROM ranked
WHERE rn <= 2
ORDER BY customer_id, rn;
```

Khách 1 có các đơn 102, 103. Khách 2 có các đơn 202, 201. Nếu chỉ dùng `LIMIT 2` ở cuối truy vấn, toàn bộ báo cáo sẽ có tối đa hai dòng.

## Window frame và tổng lũy kế

### Vì sao tổng có thể tăng theo cả nhóm?

Với `ORDER BY` trong cửa sổ và không chỉ định frame, PostgreSQL mặc định dùng `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Frame bắt đầu từ đầu partition và kết thúc ở **dòng cuối cùng đồng hạng với dòng hiện tại**. Khi bỏ `ORDER BY`, frame mặc định bao gồm cả partition.

```sql
SELECT id, order_date, amount_vnd,
       sum(amount_vnd) OVER (ORDER BY order_date) AS through_day,
       sum(amount_vnd) OVER (
           ORDER BY order_date, id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS through_order
FROM wf_orders
WHERE status = 'PAID' AND customer_id = 1
ORDER BY order_date, id;
```

| id | order_date | amount_vnd | through_day | through_order |
| ---: | --- | ---: | ---: | ---: |
| 101 | 2026-05-01 | 100000 | 100000 | 100000 |
| 102 | 2026-05-02 | 200000 | 500000 | 300000 |
| 103 | 2026-05-02 | 200000 | 500000 | 500000 |
| 104 | 2026-05-05 | 50000 | 550000 | 550000 |

Ở đơn 102, `through_day` đã cộng cả đơn 103 vì chúng cùng ngày. `through_order` dừng đúng ở đơn 102. Chỉ đổi sang `ROWS` mà vẫn sắp theo ngày sẽ không xác định đơn nào trong ngày được cộng trước.

### Chọn ROWS, RANGE hay GROUPS

| Frame kết thúc tại `CURRENT ROW` | Đơn vị đếm | Ý nghĩa khi sắp theo ngày |
| --- | --- | --- |
| `ROWS 2 PRECEDING` | Dòng | Dòng hiện tại và tối đa hai dòng trước |
| `RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW` | Khoảng giá trị | Từ hai ngày trước đến hết ngày hiện tại khi cột sắp xếp là `date` |
| `GROUPS 2 PRECEDING` | Nhóm đồng hạng | Ngày hiện tại và tối đa hai ngày có giao dịch liền trước, gồm mọi đơn trong các ngày đó |

Với `RANGE` dùng khoảng lệch như `INTERVAL '2 days'`, cửa sổ phải có đúng một biểu thức `ORDER BY`. Đừng thêm `id` vào cửa sổ này.

### Doanh thu ba ngày gần nhất khi có ngày trống

Báo cáo dưới đây gộp đơn đã thanh toán của cả cửa hàng theo ngày trước khi tính cửa sổ. Mỗi dòng đầu vào lúc này ứng với một ngày có doanh thu.

```sql
WITH daily AS (
    SELECT order_date, sum(amount_vnd) AS revenue
    FROM wf_orders
    WHERE status = 'PAID'
    GROUP BY order_date
)
SELECT order_date, revenue,
       sum(revenue) OVER (
           ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS last_3_rows,
       sum(revenue) OVER (
           ORDER BY order_date
           RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW
       ) AS last_3_days
FROM daily
ORDER BY order_date;
```

| order_date | revenue | last_3_rows | last_3_days |
| --- | ---: | ---: | ---: |
| 2026-05-01 | 190000 | 190000 | 190000 |
| 2026-05-02 | 400000 | 590000 | 590000 |
| 2026-05-05 | 160000 | 750000 | 160000 |

Ngày 5/5, ba dòng gần nhất gồm ngày 1, 2 và 5. Ba ngày theo lịch là ngày 3, 4 và 5, chỉ ngày 5 có doanh thu. `RANGE` không tự sinh dòng cho ngày trống.

??? question "Nếu cần trung bình mỗi ngày, kể cả ngày không bán được hàng?"
    Với kỳ 3–5/5, trung bình đúng là `160000 / 3`, xấp xỉ 53.333,33 đồng/ngày. `avg(revenue)` trên các dòng có sẵn trong khoảng chỉ thấy ngày 5 nên trả về 160.000. Hãy tạo dãy ngày bằng `generate_series`, `LEFT JOIN` doanh thu theo ngày và thay giá trị thiếu bằng 0 trước khi tính trung bình. Nhớ lấy cả hai ngày trước ngày đầu báo cáo nếu cần đủ ba ngày cho dòng đầu tiên.

## So sánh với đơn trước, đơn sau và đơn cuối

### LAG và LEAD

`lag` đọc một dòng phía trước, `lead` đọc một dòng phía sau theo thứ tự trong partition. Khoảng cách mặc định là một dòng. Nếu không có dòng đích và không chỉ định giá trị thay thế, kết quả là `NULL`.

```sql
SELECT customer_id, id, order_date,
       lag(id) OVER history AS previous_id,
       order_date - lag(order_date) OVER history AS gap_days,
       lead(id) OVER history AS next_id
FROM wf_orders
WHERE status = 'PAID'
WINDOW history AS (PARTITION BY customer_id ORDER BY order_date, id)
ORDER BY customer_id, order_date, id;
```

Đơn 103 cách đơn 102 đúng 0 ngày. Đơn 104 cách đơn 103 ba ngày. Với đơn 201, `previous_id` là `NULL` vì đây là đơn đầu tiên của khách 2. `lag` và `lead` tìm dòng trong partition theo vị trí, không bị giới hạn bởi frame như `sum`.

### Bẫy LAST_VALUE

`first_value`, `last_value` và `nth_value` lấy giá trị theo **frame hiện tại**. Khi thứ tự là duy nhất, frame mặc định kết thúc ngay tại dòng đang xét. Muốn biết mã đơn cuối cùng của cả khách, phải mở rộng điểm kết thúc đến `UNBOUNDED FOLLOWING`.

```sql
SELECT customer_id, id,
       last_value(id) OVER history AS default_last,
       first_value(id) OVER full_history AS first_paid,
       last_value(id) OVER full_history AS last_paid
FROM wf_orders
WHERE status = 'PAID'
WINDOW history AS (PARTITION BY customer_id ORDER BY order_date, id),
       full_history AS (
           history ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       )
ORDER BY customer_id, order_date, id;
```

Ở đơn 102, `default_last` là 102, `first_paid` là 101 và `last_paid` là 104. Đơn 105 có ngày muộn hơn nhưng chưa thanh toán nên không tham gia cửa sổ.

## Lưu ý vận hành

- **Kiểm tra số dòng trước khi tính.** Khi nối đơn với chi tiết, hãy tổng hợp chi tiết về một dòng mỗi đơn trước nếu cần cộng tiền đơn. Xem [ví dụ tránh cộng trùng doanh thu](../queries.md).
- **Đọc kế hoạch thực thi.** Dùng `EXPLAIN (ANALYZE, BUFFERS)` trước câu `SELECT` để kiểm tra `WindowAgg`, `Sort` và lượng dữ liệu tạm. Nếu thấy `Sort Method: external merge` kèm `Disk`, bước sắp xếp đã dùng đĩa.
- **Đánh giá index theo truy vấn.** Với lịch sử đơn đã thanh toán, B-tree `(customer_id, order_date, id) WHERE status = 'PAID'` có thể cung cấp thứ tự cần thiết. Cửa sổ xếp theo số tiền cần thứ tự khác. Kiểm tra kế hoạch trên dữ liệu đại diện trước khi tạo index. Bảy dòng mẫu không đủ để kết luận hiệu năng.

Kết thúc bài thực hành và hoàn tác việc tạo bảng tạm.

```sql
ROLLBACK;
```

## Liên quan

- [CRUD và JOIN](../queries.md) · [Views](views.md) · [Transactions](../transactions.md)
- PostgreSQL hướng dẫn [Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html) và [các hàm cửa sổ](https://www.postgresql.org/docs/current/functions-window.html).
- Tra cứu [cú pháp frame](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS), [mệnh đề WINDOW](https://www.postgresql.org/docs/current/sql-select.html#SQL-WINDOW) và [index hỗ trợ ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html).
- [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
