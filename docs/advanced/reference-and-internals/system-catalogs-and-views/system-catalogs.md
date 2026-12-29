# System Catalogs

System catalog lưu metadata nội bộ. Khi trùng tên bảng ở nhiều schema, dùng OID để nối quan hệ với namespace và kiểm tra loại đối tượng.

## Thực hành SQL

```sql
SELECT c.oid, n.nspname, c.relname, c.relkind, c.reltuples
FROM pg_catalog.pg_class c
JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
WHERE c.oid=to_regclass('pg_catalog.pg_class');
```

## Đọc kết quả

relkind r là bảng thường, i là index, p là bảng phân vùng. Đổi chuỗi thành tên chưa tồn tại để thấy to_regclass trả NULL và truy vấn không có dòng.

## Đọc danh sách cột nội bộ

Tra kiểu thực của cột bằng format_type để giữ thông tin độ dài hoặc độ chính xác nếu kiểu có modifier.

```sql
SELECT attnum, attname, format_type(atttypid,atttypmod) AS sql_type
FROM pg_attribute
WHERE attrelid='pg_catalog.pg_class'::regclass AND attnum>0 AND NOT attisdropped
ORDER BY attnum
LIMIT 5;
```

Lọc attnum dương để loại cột hệ thống. Điều kiện attisdropped loại vị trí còn lưu trong catalog sau khi xóa cột. Đây là lý do số thứ tự có thể gián đoạn.

!!! warning "Lưu ý khi áp dụng"

    reltuples là ước lượng, -1 biểu thị chưa có thống kê. OID có thể thay đổi sau restore. Dùng DDL để thay đổi đối tượng.

## Liên quan

- [Internals Overview, System Catalogs & Views](index.md)
- [PostgreSQL Manual · System Catalogs](https://www.postgresql.org/docs/current/catalog-pg-class.html)
