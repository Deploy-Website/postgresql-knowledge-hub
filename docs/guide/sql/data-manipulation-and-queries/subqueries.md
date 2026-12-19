# Subqueries

Subquery là truy vấn nằm trong một câu lệnh khác. Cách dùng phụ thuộc vào câu hỏi cần trả lời và số dòng truy vấn con có thể trả về.

| Câu hỏi | Biểu thức | Đặc điểm |
| --- | --- | --- |
| Có ít nhất một dòng khớp? | `EXISTS (SELECT ...)` | Trả về true hoặc false |
| Giá trị có trong danh sách? | `x IN (SELECT ...)` | Tương đương `x = ANY (...)` |
| Có lớn hơn mọi giá trị? | `x > ALL (SELECT ...)` | Đúng với tập rỗng, còn `> ANY` sai với tập rỗng |
| Cần đúng một giá trị? | `(SELECT ...)` | Một cột, tối đa một dòng. Không có dòng cho NULL, hơn một dòng gây lỗi |

## Ví dụ tìm đơn chưa có thanh toán

Cổng thanh toán có thể gửi giao dịch chưa ghép được với đơn hàng. Dòng đó có `order_id` bằng NULL.

```sql
BEGIN;
CREATE TEMP TABLE orders (id integer PRIMARY KEY);
CREATE TEMP TABLE payments (
    id integer PRIMARY KEY,
    order_id integer REFERENCES orders(id),
    amount integer NOT NULL
);
INSERT INTO orders VALUES (1), (2), (3);
INSERT INTO payments VALUES (10, 1, 70), (11, 1, 30), (12, NULL, 50);

SELECT id FROM orders
WHERE id NOT IN (SELECT order_id FROM payments);
```

Kết quả rỗng. Với đơn 2, phép so sánh `2 <> 1` đúng nhưng `2 <> NULL` là chưa xác định. Vì vậy `NOT IN` trả về NULL cho đơn 2 và 3. `WHERE` chỉ giữ dòng có điều kiện là true.

### Kiểm tra sự vắng mặt bằng NOT EXISTS

```sql
SELECT o.id FROM orders AS o
WHERE NOT EXISTS (
    SELECT 1 FROM payments AS p WHERE p.order_id = o.id
)
ORDER BY o.id;
```

Kết quả là 2 và 3. Đây là **correlated subquery** vì truy vấn con tham chiếu `o.id` của truy vấn ngoài. `SELECT 1` chỉ biểu thị việc kiểm tra có dòng khớp. Đơn 1 có hai giao dịch nhưng khi dùng `EXISTS`, đơn đó chỉ xuất hiện một lần.

### Tính tổng bằng scalar subquery

```sql
SELECT o.id,
       COALESCE((SELECT sum(p.amount) FROM payments AS p
                 WHERE p.order_id = o.id), 0) AS paid
FROM orders AS o
ORDER BY o.id;
ROLLBACK;
```

Số tiền theo thứ tự là 100, 0 và 0. `sum` không có `GROUP BY` tạo một dòng tổng hợp. `COALESCE` chuyển tổng NULL thành 0. Nếu chỉ chọn `p.amount`, đơn 1 có hai kết quả và vi phạm yêu cầu của scalar subquery.

!!! tip "Khi dữ liệu tăng"
    So sánh kế hoạch với phương án tổng hợp theo `order_id` rồi `LEFT JOIN`. Dùng `EXPLAIN (ANALYZE, BUFFERS)` trên truy vấn đọc và chú ý số vòng lặp `loops`. Cú pháp truy vấn con không tự quyết định cách planner thực thi.

## Liên quan

- [Table Expressions và LATERAL](table-expressions-lateral.md)
- [PostgreSQL – Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html) · [Scalar Subqueries](https://www.postgresql.org/docs/current/sql-expressions.html#SQL-SYNTAX-SCALAR-SUBQUERIES)
