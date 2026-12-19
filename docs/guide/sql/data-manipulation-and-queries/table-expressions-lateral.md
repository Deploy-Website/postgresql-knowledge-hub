# Table Expressions & LATERAL

Table expression tạo tập dòng đầu vào cho truy vấn. Khi lập báo cáo theo khách hàng, hãy xác định mỗi dòng kết quả đại diện cho một khách hay một đơn trước khi chọn kiểu nối.

## Từ bảng nguồn đến báo cáo

Theo thứ tự xử lý logic, `FROM` và `JOIN` tạo tập dòng, `WHERE` lọc từng dòng, `GROUP BY` gom nhóm và `HAVING` lọc nhóm. Planner có thể đổi thứ tự thực thi nếu vẫn giữ đúng kết quả.

| Phép nối | Dòng được giữ |
| --- | --- |
| `INNER JOIN` | Các cặp khớp điều kiện |
| `LEFT JOIN` | Các cặp khớp và dòng bên trái không khớp, bổ sung NULL bên phải |
| `FULL JOIN` | Các cặp khớp và dòng không khớp từ cả hai bên |
| `CROSS JOIN` | Mọi tổ hợp, hai bảng có m và n dòng tạo m × n dòng |

## Ví dụ đếm đơn đã trả tiền

```sql
BEGIN;
CREATE TEMP TABLE customers (id integer PRIMARY KEY, name text NOT NULL);
CREATE TEMP TABLE orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES customers(id),
    placed_on date NOT NULL,
    paid boolean NOT NULL
);
INSERT INTO customers VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');
INSERT INTO orders VALUES
    (10, 1, '2026-04-02', true), (11, 1, '2026-04-02', true),
    (12, 2, '2026-04-03', false);

SELECT c.id, c.name, count(o.id) AS paid_orders
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id AND o.paid
GROUP BY c.id, c.name
ORDER BY c.id;
```

An có 2 đơn đã trả tiền, Bình và Chi đều có 0. Nếu chuyển `o.paid` sang `WHERE`, cả Bình và Chi đều biến mất. Dùng `count(o.id)` để bỏ qua NULL. `count(*)` sẽ đếm cả dòng được bổ sung cho khách không khớp. Muốn chỉ lấy khách có ít nhất hai đơn đã trả, đặt `HAVING count(o.id) >= 2` sau `GROUP BY`.

## Lấy một đơn gần nhất cho từng khách

`LATERAL` cho phép truy vấn con trong `FROM` tham chiếu dòng từ nguồn phía trước. Nhờ vậy `LIMIT 1` áp dụng riêng cho từng khách. Lần này báo cáo lấy cả đơn chưa trả tiền.

```sql
CREATE INDEX orders_latest_idx ON orders (customer_id, placed_on DESC, id DESC);

SELECT c.name, latest.id, latest.placed_on
FROM customers AS c
LEFT JOIN LATERAL (
    SELECT o.id, o.placed_on
    FROM orders AS o
    WHERE o.customer_id = c.id
    ORDER BY o.placed_on DESC, o.id DESC
    LIMIT 1
) AS latest ON true
ORDER BY c.id;
ROLLBACK;
```

| Khách | Mã đơn | Ngày đặt |
| --- | ---: | --- |
| An | 11 | 2026-04-02 |
| Bình | 12 | 2026-04-03 |
| Chi | NULL | NULL |

`ON true` chấp nhận mọi dòng truy vấn con trả về vì điều kiện theo khách đã nằm bên trong. `LEFT JOIN` giữ Chi khi truy vấn con rỗng. Nếu dùng `CROSS JOIN LATERAL` thì Chi bị loại.

!!! note "Quy tắc khi trùng ngày"
    Ví dụ chọn mã lớn hơn khi hai đơn cùng ngày. Mã lớn hơn không chứng minh đơn được đặt muộn hơn. Nếu cần chính xác đến thời điểm, lưu `timestamptz` và dùng mã làm tiêu chí phụ. Index trên khớp với điều kiện và thứ tự trong ví dụ, nhưng planner vẫn có thể chọn quét toàn bảng khi bảng chỉ có ba dòng.

## Liên quan

- [Subqueries](subqueries.md) · [CTEs](ctes-recursive-ctes.md)
- [PostgreSQL – Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
