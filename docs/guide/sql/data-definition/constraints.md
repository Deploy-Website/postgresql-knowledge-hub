# Constraints

Ràng buộc giúp database kiểm tra dữ liệu từ mọi luồng ghi, kể cả tác vụ nhập file và ứng dụng chạy đồng thời. Hãy đặt tên cho các quy tắc nghiệp vụ để nhận ra chúng trong thông báo lỗi.

## Chọn ràng buộc

| Quy tắc | Cách biểu diễn | Điểm cần nhớ |
| --- | --- | --- |
| Bắt buộc có giá trị | `NOT NULL` | Chuỗi rỗng vẫn là một giá trị |
| Số lượng dương | `CHECK (qty > 0)` | Chỉ từ chối khi biểu thức là `false`, nên cần thêm `NOT NULL` |
| Mỗi dòng có định danh | `PRIMARY KEY` | Duy nhất, không NULL, mỗi bảng có tối đa một khóa chính |
| Mã đối tác không trùng | `UNIQUE` | Mặc định cho phép lặp NULL. Từ PostgreSQL 15 có `UNIQUE NULLS NOT DISTINCT` |
| Dòng hàng phải thuộc đơn tồn tại | `FOREIGN KEY` | Nếu bắt buộc tham chiếu, đặt thêm `NOT NULL` |

## Ví dụ sửa dữ liệu cũ trước khi xác thực

Một hệ thống cũ cho phép nhập số lượng bằng 0. Cần chặn lỗi mới ngay trong khi rà soát dữ liệu lịch sử.

```sql
BEGIN;
CREATE TABLE orders (id integer PRIMARY KEY);
CREATE TABLE order_items (
    order_id integer REFERENCES orders(id) ON DELETE CASCADE,
    line_no integer,
    qty integer NOT NULL,
    PRIMARY KEY (order_id, line_no)
);
INSERT INTO orders VALUES (10);
INSERT INTO order_items VALUES (10, 1, 0), (10, 2, 3);

ALTER TABLE order_items
    ADD CONSTRAINT positive_qty CHECK (qty > 0) NOT VALID;
SELECT order_id, line_no FROM order_items WHERE qty <= 0;
```

Truy vấn trả về dòng `(10, 1)`. `NOT VALID` hoãn bước quét dữ liệu cũ. PostgreSQL vẫn kiểm tra dòng được thêm hoặc cập nhật sau khi đặt ràng buộc.

Giả sử đã đối chiếu phiếu đặt hàng và xác nhận số lượng đúng là 2.

```sql
UPDATE order_items SET qty = 2 WHERE order_id = 10 AND line_no = 1;
ALTER TABLE order_items VALIDATE CONSTRAINT positive_qty;

SELECT convalidated FROM pg_constraint
WHERE conrelid = 'order_items'::regclass AND conname = 'positive_qty';

DELETE FROM orders WHERE id = 10;
SELECT count(*) FROM order_items;
ROLLBACK;
```

`convalidated` trả về `true`. Sau khi xóa đơn, số dòng hàng còn lại là 0 do `ON DELETE CASCADE`.

## Lưu ý vận hành

- Dùng `CASCADE` khi dòng con chỉ có ý nghĩa cùng dòng cha. Với chứng từ phải giữ lịch sử, cân nhắc `RESTRICT` để chặn xóa. `SET NULL` cần cột cho phép NULL. `NO ACTION` mặc định có thể hoãn kiểm tra nếu khóa ngoại được khai báo `DEFERRABLE` và chuyển sang chế độ hoãn.
- PostgreSQL tự tạo index cho khóa chính và `UNIQUE`. Khóa ngoại không tự tạo index phía tham chiếu. Ở đây index khóa chính đã bắt đầu bằng `order_id`, có thể dùng để tìm các dòng con khi xóa đơn.
- Với bảng đang hoạt động, commit bước thêm `CHECK ... NOT VALID` trước khi sửa dữ liệu theo lô và chạy `VALIDATE CONSTRAINT` ở transaction riêng để giải phóng khóa của bước đầu.
- Tránh dùng `CHECK` để so sánh với dòng khác. Nếu cần ngăn hai lịch đặt cùng phòng chồng thời gian, xem `EXCLUDE` với kiểu range.

## Liên quan

- [Normalization](normalization.md) · [Tables](tables.md)
- [PostgreSQL – Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL – ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
