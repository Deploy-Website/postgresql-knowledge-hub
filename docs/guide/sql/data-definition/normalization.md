# Normalization

Chuẩn hóa là cách tổ chức dữ liệu theo các phụ thuộc giữa thuộc tính để giảm sai lệch khi thêm, sửa hoặc xóa. Hãy xét một file bán hàng chứa mã đơn, mã khách, tên khách và danh sách sản phẩm.

## Từ file nhập đến mô hình quan hệ

Giả sử mỗi đơn thuộc một khách hàng. Một sản phẩm có thể xuất hiện hai lần trong cùng đơn với mức giảm giá khác nhau. Vì vậy cặp `(order_id, line_no)` xác định dòng hàng, còn `(order_id, product_id)` có thể lặp.

| Dạng chuẩn | Tiêu chí | Áp dụng |
| --- | --- | --- |
| 1NF | Mỗi ô có một giá trị theo miền dữ liệu, không có nhóm cột lặp | Thay `product_1`, `product_2` bằng từng dòng hàng |
| 2NF | Đạt 1NF và mỗi thuộc tính không thuộc khóa ứng viên nào phụ thuộc đầy đủ vào từng khóa ứng viên | `customer_id` chỉ phụ thuộc `order_id`, nên chuyển về bảng đơn |
| 3NF | Với mỗi phụ thuộc hàm không tầm thường `X → A`, X là siêu khóa hoặc A thuộc một khóa ứng viên | `order_id → customer_id → customer_name` nên lưu tên hiện tại ở bảng khách |

`X → A` nghĩa là hai dòng cùng giá trị X phải có cùng giá trị A. Siêu khóa xác định duy nhất một dòng. Khóa ứng viên là siêu khóa tối thiểu, bỏ bất kỳ cột nào cũng mất tính duy nhất.

Nếu chép tên hiện tại của khách vào từng dòng hàng, việc đổi tên có thể bỏ sót dòng. Xóa đơn cuối cùng cũng có thể làm mất thông tin khách. Tách bảng cho phép tạo khách trước khi có đơn đầu tiên.

## Ví dụ giữ giá đã bán

Giá niêm yết hiện tại phụ thuộc vào sản phẩm. Giá chốt lúc bán phụ thuộc vào dòng hàng. Hai giá trị có thể trùng nhau hôm nay nhưng mô tả hai sự kiện khác nhau.

```sql
BEGIN;
CREATE TABLE customers (
    id integer PRIMARY KEY,
    customer_name text NOT NULL
);
CREATE TABLE products (
    id integer PRIMARY KEY,
    list_price numeric(12,2) NOT NULL CHECK (list_price >= 0)
);
CREATE TABLE orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES customers(id)
);
CREATE TABLE order_items (
    order_id integer REFERENCES orders(id),
    line_no integer,
    product_id integer NOT NULL REFERENCES products(id),
    qty integer NOT NULL CHECK (qty > 0),
    unit_price numeric(12,2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, line_no)
);

INSERT INTO customers VALUES (1, 'An');
INSERT INTO products VALUES (7, 100);
INSERT INTO orders VALUES (10, 1);
INSERT INTO order_items VALUES (10, 1, 7, 2, 100), (10, 2, 7, 1, 80);
UPDATE products SET list_price = 120 WHERE id = 7;
```

### Đối chiếu hóa đơn sau khi đổi giá

```sql
SELECT o.id, c.customer_name,
       sum(i.qty * i.unit_price) AS billed,
       sum(i.qty * p.list_price) AS at_current_price
FROM orders AS o
JOIN customers AS c ON c.id = o.customer_id
JOIN order_items AS i ON i.order_id = o.id
JOIN products AS p ON p.id = i.product_id
GROUP BY o.id, c.customer_name;
ROLLBACK;
```

Đơn 10 của An có tổng tiền `2 × 100 + 1 × 80 = 280`. Nếu tính từ giá niêm yết mới, kết quả thành `3 × 120 = 360`, cao hơn hóa đơn 80.

!!! tip "Khi nào lưu thêm dữ liệu?"
    Nếu hóa đơn cần tên khách tại thời điểm xuất, hãy lưu tên đã in như một thuộc tính lịch sử. Nếu lưu thêm tổng tiền để giảm chi phí tổng hợp, hãy xác định cách đồng bộ khi sửa dòng hàng và truy vấn đối soát với tổng tính lại.

## Liên quan

- [Constraints](constraints.md) · [Tables](tables.md)
- [Microsoft – Database normalization basics](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description)
- [PostgreSQL – Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
