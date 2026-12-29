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

## Đối chiếu quyền ghi thực tế

Giữ phiên đã tạo open_tickets. Truy vấn sau tách khả năng cập nhật của định nghĩa view khỏi quyền UPDATE được cấp cho tài khoản hiện tại.

```sql
SELECT table_name, check_option, is_updatable,
       has_table_privilege('open_tickets','UPDATE') AS may_update
FROM information_schema.views
WHERE table_schema=pg_my_temp_schema()::regnamespace::text
  AND table_name='open_tickets';
```

Trong phiên chủ sở hữu, kỳ vọng LOCAL, YES và true. Điều kiện CHECK OPTION vẫn có thể từ chối bản ghi sau cập nhật. Để kiểm tra quyền ứng dụng, cần view thường trong schema lab vì bảng tạm chỉ dùng được trong một phiên.

Nếu view lồng nhau, phân biệt LOCAL với CASCADED. LOCAL chỉ kiểm tra điều kiện của chính view và các điều kiện đã được yêu cầu ở tầng dưới. CASCADED mở rộng kiểm tra qua các view nền có thể cập nhật.

!!! warning "Lưu ý khi áp dụng"

    Định nghĩa có thể là NULL khi role không sở hữu view. Phần preview bị cắt, dùng pg_get_viewdef để xem đầy đủ. Materialized view nằm trong pg_matviews.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · Views](https://www.postgresql.org/docs/current/infoschema-views.html)
