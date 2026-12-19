# RETURNING

`RETURNING` trả dữ liệu từ chính các dòng vừa được thay đổi. Ứng dụng có thể nhận mã đơn do database cấp mà không cần truy vấn riêng để đoán mã vừa sinh.

## Giá trị nhận được

| Lệnh | Dữ liệu trả về theo mặc định | Ứng dụng |
| --- | --- | --- |
| `INSERT` | Dòng mới, gồm cả giá trị mặc định | Lấy mã đơn |
| `UPDATE` | Dòng sau cập nhật | Hiển thị số dư mới |
| `DELETE` | Dòng vừa bị xóa | Lưu thông tin vào bảng lịch sử |

Danh sách sau `RETURNING` có thể chứa cột, biểu thức và bí danh như danh sách sau `SELECT`. Chỉ trả các trường ứng dụng cần để tránh gửi kèm dữ liệu nhạy cảm.

## Ví dụ tạo đơn và ghi dòng hàng

```sql
BEGIN;
CREATE TEMP TABLE orders (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id integer NOT NULL,
    status text NOT NULL DEFAULT 'draft'
);
CREATE TEMP TABLE order_items (
    order_id bigint REFERENCES orders(id),
    sku text,
    qty integer NOT NULL CHECK (qty > 0),
    PRIMARY KEY (order_id, sku)
);

WITH created AS (
    INSERT INTO orders (customer_id) VALUES (42)
    RETURNING id
)
INSERT INTO order_items (order_id, sku, qty)
SELECT c.id, v.sku, v.qty
FROM created AS c
CROSS JOIN (VALUES ('A', 2), ('B', 1)) AS v(sku, qty)
RETURNING order_id, sku, qty;
```

`created` trả đúng một mã đơn. `CROSS JOIN` ghép mã đó với cả hai sản phẩm. Kết quả gồm `(1, A, 2)` và `(1, B, 1)`. Nếu một dòng hàng vi phạm ràng buộc, toàn bộ câu lệnh thất bại, bao gồm bước tạo đơn.

### Xác nhận thay đổi

```sql
UPDATE orders SET status = 'confirmed'
WHERE id = 1 AND status = 'draft'
RETURNING id, status;

DELETE FROM order_items WHERE order_id = 1 AND sku = 'B'
RETURNING sku, qty AS removed_qty;
ROLLBACK;
```

Lệnh đầu trả `(1, confirmed)`. Lệnh sau cho biết đã xóa 1 đơn vị sản phẩm B. Mã 1 ở đây thuộc bảng tạm vừa tạo. Trong ứng dụng hãy dùng mã nhận được từ bước tạo đơn.

!!! note "Kết quả của lệnh và kết quả giao dịch"
    Nếu không có dòng phù hợp, kết quả rỗng, không phải một dòng chứa NULL. Với thao tác theo lô, ghép kết quả bằng khóa thay vì vị trí. Nhận được dữ liệu từ `RETURNING` chưa có nghĩa transaction đã commit. Trong bài này, `ROLLBACK` hoàn tác cả đơn hàng.

## Liên quan

- [INSERT](insert.md) · [CTEs](ctes-recursive-ctes.md)
- [PostgreSQL – Returning Data from Modified Rows](https://www.postgresql.org/docs/current/dml-returning.html)
