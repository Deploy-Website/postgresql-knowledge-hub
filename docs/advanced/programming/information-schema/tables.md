# Tables

Khi lập danh sách bảng cần xuất dữ liệu, tách bảng lưu dữ liệu khỏi view và foreign table. Đọc foreign table có thể phát sinh truy vấn sang máy khác.

## Thực hành SQL

```sql
SELECT table_schema, table_type, count(*) AS objects
FROM information_schema.tables
GROUP BY table_schema, table_type
ORDER BY 1,2;
```

## Đọc kết quả

Tìm schema nghiệp vụ rồi lọc table_type = 'BASE TABLE'. Thay count bằng table_name để lập danh sách. Chạy lại bằng role xuất dữ liệu để phát hiện khác biệt về quyền.

## Tránh đếm trùng bảng phân vùng

Kiểm tra quan hệ cha con trước khi viết công cụ tự thống kê số dòng. Câu sau trả về từng cạnh trong cây kế thừa, kể cả khi có nhiều cấp.

```sql
SELECT inhparent::regclass AS parent, inhrelid::regclass AS child
FROM pg_inherits
ORDER BY 1,2;
```

Với bảng orders chia theo tháng, đọc orders đã bao gồm các tháng. Khi tính tổng dung lượng thay vì số hàng, duyệt từng partition lá vì bảng cha phân vùng không lưu heap riêng.

!!! warning "Lưu ý khi áp dụng"

    Bảng cha partition và các partition có thể cùng xuất hiện. Đọc cả cha lẫn con có thể đếm trùng. Kiểm tra pg_inherits trước khi tự động hóa.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · Tables](https://www.postgresql.org/docs/current/infoschema-tables.html)
