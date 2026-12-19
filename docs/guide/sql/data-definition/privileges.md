# Privileges

Quyền truy cập gắn với role và đối tượng. Để đọc báo cáo, tài khoản đăng nhập cần kết nối được vào database, tra cứu được schema và có quyền đọc các cột được truy vấn.

## Thiết kế quyền cho báo cáo

Dùng role `NOLOGIN` để gom quyền theo công việc. Có thể cấp role này cho tài khoản đăng nhập bằng `GRANT report_reader TO analyst` nếu hai role đã tồn tại. `PUBLIC` đại diện cho mọi role, khác với schema `public`.

| Đối tượng | Quyền | Phạm vi |
| --- | --- | --- |
| Database | `CONNECT` | Mở kết nối, còn phụ thuộc cấu hình xác thực |
| Schema | `USAGE` | Tra cứu đối tượng đã có |
| Bảng | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Thao tác tương ứng trên bảng |
| Sequence | `USAGE` | Cho phép gọi `nextval` và `currval`, cần lưu ý với cột `serial` |

## Ví dụ chỉ cho xem mã đơn và tổng tiền

Chạy trong môi trường thử nghiệm với tài khoản quản trị có thể tạo và `SET ROLE` sang role mẫu. Tên role phải chưa tồn tại vì role dùng chung toàn cluster.

```sql
BEGIN;
CREATE ROLE report_reader NOLOGIN;
CREATE SCHEMA sales;
CREATE TABLE sales.orders (id integer PRIMARY KEY, total numeric, email text);
INSERT INTO sales.orders VALUES (1, 250, 'demo@example.org');

GRANT USAGE ON SCHEMA sales TO report_reader;
GRANT SELECT (id, total) ON sales.orders TO report_reader;

SET LOCAL ROLE report_reader;
SELECT id, total FROM sales.orders;
SELECT has_column_privilege('sales.orders', 'email', 'SELECT') AS can_read_email,
       has_table_privilege('sales.orders', 'DELETE') AS can_delete;
RESET ROLE;
```

Role đọc được `(1, 250)`. Cả hai kiểm tra đều trả về `false` trong môi trường mặc định. `SELECT *` sẽ bị từ chối vì danh sách cột bao gồm `email`.

## Quyền cho bảng tạo sau này

Tách các bảng đã loại bỏ dữ liệu cá nhân vào schema riêng. Thiết lập mặc định dưới role sẽ tạo các bảng đó.

```sql
CREATE SCHEMA reporting;
GRANT USAGE ON SCHEMA reporting TO report_reader;
ALTER DEFAULT PRIVILEGES IN SCHEMA reporting
    GRANT SELECT ON TABLES TO report_reader;
CREATE TABLE reporting.daily_totals (day date PRIMARY KEY, total numeric);
SELECT has_table_privilege('report_reader', 'reporting.daily_totals', 'SELECT');
ROLLBACK;
```

Kết quả là `true`. `ALTER DEFAULT PRIVILEGES` chỉ áp dụng cho đối tượng mới do role được cấu hình tạo ra. Với bảng hiện có, `GRANT SELECT ON ALL TABLES IN SCHEMA reporting TO report_reader` cấp quyền tại thời điểm chạy.

!!! warning "Kiểm tra mọi nguồn cấp quyền"
    `REVOKE` loại bỏ một nguồn quyền. Role vẫn có thể nhận quyền từ `PUBLIC` hoặc role khác. Nếu đã cấp `SELECT` toàn bảng, thu hồi riêng trên một cột không đủ để ẩn cột đó. Quyền sửa định nghĩa hoặc xóa đối tượng gắn với ownership.

## Liên quan

- [Schemas](schemas.md) · [Row Security Policies](row-security-policies.md)
- [PostgreSQL – Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
- [PostgreSQL – ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
