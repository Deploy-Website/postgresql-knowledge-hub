# UPDATE

`UPDATE` tính giá trị mới cho các dòng thỏa `WHERE`. Với tồn kho, kiểm tra đủ hàng và trừ hàng trong cùng một câu lệnh để tránh dùng số dư đã cũ.

## Ví dụ giữ hàng

```sql
BEGIN;
CREATE TEMP TABLE stock (
    sku text PRIMARY KEY,
    available integer NOT NULL CHECK (available >= 0)
);
INSERT INTO stock VALUES ('A', 5), ('B', 9);

UPDATE stock SET available = available - 3
WHERE sku = 'A' AND available >= 3
RETURNING sku, available;

UPDATE stock SET available = available - 3
WHERE sku = 'A' AND available >= 3
RETURNING sku, available;
```

Lần đầu trả về `A, 2`. Lần sau trả về 0 dòng vì chỉ còn 2 sản phẩm. Với dữ liệu đầu vào từ ứng dụng, cần kiểm tra số lượng yêu cầu là số dương. Kết quả rỗng cũng có thể do mã hàng không tồn tại.

Ở mức cô lập `READ COMMITTED` mặc định, nếu một phiên khác đang sửa cùng dòng, lệnh có thể phải chờ. Khi phiên kia commit bản cập nhật, PostgreSQL kiểm tra lại điều kiện trên phiên bản mới của dòng. Đọc tồn kho trước rồi ghi một số dư cố định do ứng dụng tính có thể ghi đè thay đổi của phiên khác.

## Nhập kho từ nhiều phiếu bằng UPDATE FROM

Một mã hàng xuất hiện trên hai phiếu nhập. Hãy tổng hợp trước khi nối để mỗi dòng đích khớp tối đa một dòng nguồn.

```sql
CREATE TEMP TABLE receipts (sku text NOT NULL, qty integer NOT NULL CHECK (qty > 0));
INSERT INTO receipts VALUES ('A', 4), ('A', 6), ('B', 1);

UPDATE stock AS s
SET available = s.available + r.qty
FROM (
    SELECT sku, sum(qty) AS qty FROM receipts GROUP BY sku
) AS r
WHERE s.sku = r.sku;

SELECT * FROM stock ORDER BY sku;
ROLLBACK;
```

A có `2 + 4 + 6 = 12` sản phẩm, B có 10. Nếu nối trực tiếp với `receipts`, PostgreSQL chỉ dùng một trong hai dòng nguồn cho A và không bảo đảm chọn dòng nào. Chạy lại lệnh cộng kho sẽ cộng lần nữa, nên hệ thống thực tế cần đánh dấu phiếu đã xử lý trong cùng giao dịch.

!!! warning "Kiểm soát phạm vi ghi"
    Thiếu `WHERE` có thể cập nhật toàn bảng. Số dòng cập nhật bao gồm cả dòng được gán lại giá trị cũ. Khi đồng bộ giá, thêm điều kiện như `s.price IS DISTINCT FROM r.price` để bỏ qua giá không đổi, kể cả khi có NULL.

## Liên quan

- [Subqueries](subqueries.md) · [RETURNING](returning.md)
- [PostgreSQL – UPDATE](https://www.postgresql.org/docs/current/sql-update.html) · [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
