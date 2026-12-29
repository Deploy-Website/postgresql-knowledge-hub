# Creating a Database

Tách dữ liệu ứng dụng khỏi database quản trị postgres. Chuẩn bị role app_owner đã tồn tại và tài khoản có CREATEDB cùng khả năng SET ROLE sang chủ sở hữu.

## Thực hành trên dòng lệnh

```bash
psql -d postgres -c "CREATE DATABASE appdb OWNER app_owner TEMPLATE template0"
psql -d appdb -c "SELECT current_database(), current_user, pg_encoding_to_char(encoding), datcollate FROM pg_database WHERE datname=current_database()"
```

## Đọc kết quả

template0 cung cấp nền sạch khi template1 đã được tùy biến. Dòng sau mở kết nối mới, xác nhận database và collation. current_user vẫn là role kết nối, xem owner bằng lệnh meta \l+ appdb trong psql.

!!! warning "Lưu ý khi áp dụng"

    CREATE DATABASE chạy ngoài transaction. Tách role chạy ứng dụng khỏi owner, cấp CONNECT, USAGE trên schema và quyền cần thiết trên bảng theo chức năng.

## Liên quan

- [Getting Started](index.md)
- [PostgreSQL Manual · Creating a Database](https://www.postgresql.org/docs/current/sql-createdatabase.html)
