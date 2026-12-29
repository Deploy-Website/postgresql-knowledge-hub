# Views

Trước khi đổi tên cột trong API báo cáo, kiểm kê view và khả năng ghi qua từng view. PostgreSQL lưu truy vấn của view thường và thực thi khi đọc.

## Thực hành SQL

```sql
SELECT table_schema, table_name, is_updatable, check_option, left(view_definition,120) AS preview
FROM information_schema.views
WHERE table_schema='information_schema'
ORDER BY table_name
LIMIT 5;
```

## Đọc kết quả

Thay schema bằng schema báo cáo. YES cho biết cấu trúc cho phép cập nhật. Kiểm tra thêm quyền UPDATE của role ứng dụng và điều kiện CHECK OPTION nếu một thay đổi có thể khiến hàng biến mất khỏi view.

## Thử WITH CHECK OPTION

Tạo một view chỉ cho phép đơn đang mở. Khi client dùng view để đổi trạng thái thành closed, hàng đó sẽ nằm ngoài điều kiện lọc.

```sql
CREATE TEMP TABLE tickets(id int PRIMARY KEY, state text);
CREATE TEMP VIEW open_tickets AS SELECT *
FROM tickets
WHERE state='open' WITH LOCAL CHECK OPTION;
INSERT INTO open_tickets VALUES(1,'open');
SELECT *
FROM tickets;
```

Thử riêng UPDATE open_tickets SET state='closed' WHERE id=1 trong autocommit. PostgreSQL từ chối thay đổi qua view. Lệnh tương đương trên bảng gốc vẫn chịu các quyền và constraint của bảng gốc.

!!! warning "Lưu ý khi áp dụng"

    Định nghĩa có thể là NULL khi role không sở hữu view. Phần preview bị cắt, dùng pg_get_viewdef để xem đầy đủ. Materialized view nằm trong pg_matviews.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · Views](https://www.postgresql.org/docs/current/infoschema-views.html)
