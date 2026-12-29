# The Information Schema

Dùng information_schema để kiểm tra cấu trúc trước khi nâng phiên bản ứng dụng. Mỗi view mô tả một cấp từ schema tới bảng, cột và định nghĩa view.

## Thực hành SQL

```sql
SELECT table_type, count(*)
FROM information_schema.tables
WHERE table_schema='public'
GROUP BY table_type;
```

## Đọc kết quả

Không có hàng nghĩa là role hiện tại chưa thấy đối tượng phù hợp trong public. Chọn schema từ schemata rồi đi sâu xuống columns.

## Bài thực hành liên quan

- [Columns](columns.md)
- [Tables](tables.md)
- [The Schema](the-schema.md)
- [Views](views.md)

!!! tip "Bài tập tự kiểm tra"

    Lập danh sách cột bắt buộc mà ứng dụng phải truyền khi INSERT. Loại cột có default, identity hoặc được sinh tự động. Kiểm tra riêng constraint nghiệp vụ.

## Liên quan

- [PostgreSQL Manual · The Information Schema](https://www.postgresql.org/docs/current/information-schema.html)
