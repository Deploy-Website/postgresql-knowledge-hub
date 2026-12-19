# Row Security Policies

Row-Level Security (RLS) giới hạn những dòng mà một role được đọc hoặc thay đổi. Ví dụ, hai cửa hàng dùng chung bảng đơn hàng nhưng mỗi cửa hàng chỉ được thao tác trên đơn của mình.

## Hai bước kiểm tra

Quyền trên bảng quyết định role có được thực hiện lệnh hay không. Khi bật RLS, PostgreSQL còn áp dụng các policy phù hợp với role và lệnh.

| Lệnh | `USING` xét dòng hiện có | `WITH CHECK` xét dòng mới |
| --- | --- | --- |
| `SELECT` | Lọc dòng trả về | — |
| `INSERT` | — | Từ chối dòng sai điều kiện |
| `UPDATE` | Lọc dòng có thể sửa | Kiểm tra giá trị sau khi sửa |
| `DELETE` | Lọc dòng có thể xóa | — |

Nếu đã bật RLS mà không có policy phù hợp, PostgreSQL mặc định từ chối truy cập dòng đối với role chịu RLS. Các policy permissive kết hợp bằng `OR`. Policy restrictive bổ sung điều kiện bằng `AND` và cần ít nhất một policy permissive cho phép.

## Ví dụ mỗi cửa hàng dùng một role

Chạy bằng tài khoản quản trị trong môi trường thử nghiệm có thể tạo và chuyển sang hai role chưa tồn tại. Mô hình này giả định ứng dụng kiểm soát việc chọn role và mỗi cửa hàng không thể chuyển sang role của cửa hàng khác.

```sql
BEGIN;
CREATE ROLE shop_a NOLOGIN;
CREATE ROLE shop_b NOLOGIN;
CREATE SCHEMA sales;
CREATE TABLE sales.orders (
    id integer PRIMARY KEY,
    shop name NOT NULL DEFAULT current_user,
    total numeric NOT NULL
);
INSERT INTO sales.orders VALUES (1, 'shop_a', 100), (2, 'shop_b', 200);
GRANT USAGE ON SCHEMA sales TO shop_a, shop_b;
GRANT SELECT, INSERT, UPDATE ON sales.orders TO shop_a, shop_b;

ALTER TABLE sales.orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_orders ON sales.orders
    FOR ALL TO shop_a, shop_b
    USING (shop = current_user)
    WITH CHECK (shop = current_user);
```

### Kiểm tra bằng role ứng dụng

```sql
SET LOCAL ROLE shop_a;
SELECT id FROM sales.orders;
UPDATE sales.orders SET total = 0 WHERE id = 2 RETURNING id;
INSERT INTO sales.orders (id, total) VALUES (3, 150) RETURNING shop;
RESET ROLE;

SET LOCAL ROLE shop_b;
SELECT id, total FROM sales.orders;
RESET ROLE;
ROLLBACK;
```

`shop_a` thấy đơn 1, cập nhật 0 dòng của đơn 2 và tạo đơn 3 mang tên `shop_a`. Khi chuyển sang `shop_b`, chỉ đơn 2 hiện ra với tổng tiền vẫn là 200.

Nếu `shop_a` đổi `shop` của đơn 1 thành `shop_b`, dòng cũ thỏa `USING` nhưng dòng mới vi phạm `WITH CHECK`. Khi đó toàn bộ câu lệnh bị từ chối. Đây là điểm khác với cập nhật 0 dòng ở trên.

!!! warning "Tránh kiểm thử bằng chủ bảng"
    Chủ bảng thường bỏ qua RLS trừ khi dùng `ALTER TABLE ... FORCE ROW LEVEL SECURITY`. Superuser và role có thuộc tính `BYPASSRLS` vẫn bỏ qua RLS. Các thao tác như `TRUNCATE` không chịu bộ lọc dòng. Nếu mọi cửa hàng cùng dùng một role, `current_user` không phân biệt được chúng.

## Liên quan

- [Privileges](privileges.md)
- [PostgreSQL – Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL – CREATE POLICY](https://www.postgresql.org/docs/current/sql-createpolicy.html)
