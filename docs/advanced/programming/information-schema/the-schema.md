# The Schema

Information schema là tập view theo chuẩn SQL trong từng database. Công cụ kiểm tra migration có thể dùng cùng một truy vấn trên các môi trường có tên database khác nhau.

## Thực hành SQL

```sql
SELECT catalog_name, schema_name, schema_owner
FROM information_schema.schemata
ORDER BY schema_name;
```

## Đọc kết quả

catalog_name cho biết database đang khảo sát. So sánh schema_owner với role triển khai dự kiến. Nếu thiếu schema, đối chiếu current_database() và current_user trước khi tạo lại.

## Kiểm tra quyền ở hai cấp

Một ứng dụng có thể tìm thấy schema nhưng đọc bảng bị từ chối. Thử bằng cùng role của ứng dụng và thay hai đối tượng mẫu bằng tên đầy đủ thực tế.

```sql
SELECT has_schema_privilege(current_user,'pg_catalog','USAGE') AS can_resolve, has_table_privilege(current_user,'pg_catalog.pg_class','SELECT') AS can_read;
```

Nếu cả hai đều true mà dữ liệu vẫn thiếu, kiểm tra điều kiện view và row-level security. Quyền SELECT trên bảng chưa cho biết chính sách lọc hàng đang áp dụng.

## Tái hiện hai bảng cùng tên

Trong database thử có quyền CREATE, tạo hai schema chưa tồn tại. Dùng SET LOCAL để giới hạn thay đổi search_path trong giao dịch và ROLLBACK để bỏ toàn bộ cấu trúc thử.

```sql
BEGIN;
CREATE SCHEMA demo_a;
CREATE SCHEMA demo_b;
CREATE TABLE demo_a.items(id int);
CREATE TABLE demo_b.items(id int);
SET LOCAL search_path = demo_b, demo_a;
SELECT current_schema(), to_regclass('items') = 'demo_b.items'::regclass;
ROLLBACK;
```

Kết quả demo_b và true. Đổi thứ tự hai schema rồi chạy lại từ đầu để thấy tên không đầy đủ có thể trỏ sang bảng khác. Với migration nhiều tenant, ghi schema cụ thể vào DDL và xác nhận owner trước thao tác.

Không đặt schema do người dùng không tin cậy có quyền CREATE ở vị trí ưu tiên trong search_path của tác vụ đặc quyền. Rà cả cấu hình role và database khi các môi trường cho kết quả khác nhau.

!!! warning "Lưu ý khi áp dụng"

    Quyền truy cập ảnh hưởng kết quả. Có USAGE trên schema chưa đảm bảo SELECT trên bảng. Dùng tên đầy đủ schema.table khi search_path giữa các môi trường khác nhau.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · The Schema](https://www.postgresql.org/docs/current/information-schema.html)
