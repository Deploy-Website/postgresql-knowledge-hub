# Schemas

Schema là không gian tên bên trong một database. Hai bảng `sales.orders` và `archive.orders` có thể cùng tồn tại. Schema cũng là nơi cấp quyền tìm đối tượng và tạo đối tượng.

## PostgreSQL tìm bảng như thế nào?

Với tên không kèm schema, PostgreSQL chọn đối tượng phù hợp đầu tiên theo `search_path`. Schema không tồn tại hoặc thiếu quyền `USAGE` bị bỏ qua. Khi tạo bảng thường mà không chỉ định schema, PostgreSQL dùng schema hiện hành và yêu cầu quyền `CREATE` tại đó.

```sql
BEGIN;
SHOW search_path;
CREATE SCHEMA sales;
CREATE SCHEMA archive;
CREATE TABLE sales.orders (id integer PRIMARY KEY);
CREATE TABLE archive.orders (id integer PRIMARY KEY);
INSERT INTO sales.orders VALUES (11);
INSERT INTO archive.orders VALUES (99);

SET LOCAL search_path = sales, archive;
SELECT current_schema(), current_schemas(true);
SELECT id FROM orders;

SET LOCAL search_path = archive, sales;
SELECT id FROM orders;
SELECT id FROM sales.orders;
ROLLBACK;
```

Ba lần đọc lần lượt cho `11`, `99` và `11`. `current_schemas(true)` hiển thị cả schema được tìm ngầm như `pg_catalog`. `SET LOCAL` hết hiệu lực khi transaction kết thúc.

## Kiểm tra quyền trên schema

`USAGE` cho phép tra cứu tên. Quyền đọc dữ liệu cần `SELECT` trên bảng hoặc các cột tương ứng. Kiểm tra quyền thực tế của role hiện hành bằng SQL sau.

```sql
SELECT nspname,
       has_schema_privilege(oid, 'USAGE') AS can_lookup,
       has_schema_privilege(oid, 'CREATE') AS can_create
FROM pg_namespace
WHERE nspname = 'public';
```

!!! warning "Ai được tạo đối tượng trong đường dẫn tìm kiếm?"
    Role có quyền tạo đối tượng trong một schema thuộc `search_path` có thể làm câu lệnh dùng tên không đầy đủ gọi nhầm hàm hoặc đọc nhầm bảng. Dùng tên kèm schema trong migration và chỉ đưa schema đáng tin cậy vào đường dẫn của phiên đặc quyền.

Trong database mới dùng cấu hình mặc định từ PostgreSQL 15, `PUBLIC` không còn mặc nhiên có `CREATE` trên schema `public`. Database nâng cấp từ bản cũ có thể giữ quyền cũ. Kiểm tra quyền trước khi thay đổi để tránh làm hỏng quy trình tạo bảng của ứng dụng.

## Liên quan

- [Privileges](privileges.md)
- [PostgreSQL – Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
