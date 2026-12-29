# Creating a Database

Tách dữ liệu ứng dụng khỏi database quản trị postgres. Dùng tài khoản có CREATEDB cùng khả năng SET ROLE sang chủ sở hữu.

## Chuẩn bị role và giới hạn quyền ghi

Trên cluster lab mới, chạy các lệnh tạo role dưới đây một lần bằng quản trị viên trước bước CREATE DATABASE. Chủ sở hữu dùng cho DDL. Tài khoản đăng nhập chỉ nhận quyền thao tác dữ liệu theo nhu cầu.

```sql
CREATE ROLE app_owner NOLOGIN;
CREATE ROLE app_user LOGIN;
```

Trong psql, đặt mật khẩu bằng `\password app_user` để tránh lưu mật khẩu rõ trong lịch sử SQL.

## Thực hành trên dòng lệnh

```bash
psql -d postgres -c "CREATE DATABASE appdb OWNER app_owner TEMPLATE template0"
psql -d appdb -c "SELECT current_database(), current_user, pg_encoding_to_char(encoding), datcollate FROM pg_database WHERE datname=current_database()"
```

## Đọc kết quả

template0 cung cấp nền sạch khi template1 đã được tùy biến. Dòng sau mở kết nối mới, xác nhận database và collation. current_user vẫn là role kết nối, xem owner bằng lệnh meta \l+ appdb trong psql.

## Kiểm tra bằng tài khoản ứng dụng

Trong phiên quản trị kết nối vào appdb, tạo schema và cấp quyền cho đúng bảng. Role quản trị phải được phép SET ROLE sang app_owner.

```sql
GRANT CONNECT ON DATABASE appdb TO app_user;
SET ROLE app_owner;
CREATE SCHEMA shop AUTHORIZATION app_owner;
CREATE TABLE shop.orders(id integer PRIMARY KEY, amount integer NOT NULL CHECK(amount>0));
GRANT USAGE ON SCHEMA shop TO app_user;
GRANT SELECT, INSERT ON shop.orders TO app_user;
RESET ROLE;
```

Mở kết nối mới bằng `psql -h 127.0.0.1 -U app_user -d appdb` rồi chạy từng câu.

```sql
INSERT INTO shop.orders VALUES (1,120) RETURNING *;
SELECT has_schema_privilege(current_user,'shop','CREATE') AS can_create,
       has_table_privilege(current_user,'shop.orders','DELETE') AS can_delete;
```

Kỳ vọng nhận đơn 1 và hai cờ false. Nếu có cờ true, kiểm tra role kế thừa và quyền PUBLIC. GRANT trên một bảng chưa áp dụng cho bảng tạo sau này. Xác định role chạy migration trước khi đặt ALTER DEFAULT PRIVILEGES.

!!! warning "Lưu ý khi áp dụng"

    CREATE DATABASE chạy ngoài transaction. Tách role chạy ứng dụng khỏi owner, cấp CONNECT, USAGE trên schema và quyền cần thiết trên bảng theo chức năng.

## Liên quan

- [Getting Started](index.md)
- [PostgreSQL Manual · Creating a Database](https://www.postgresql.org/docs/current/sql-createdatabase.html)
