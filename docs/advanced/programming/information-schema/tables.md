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

## Lập danh sách bảng được phép xuất

Khi một job chạy bằng role chỉ đọc, danh sách bảng nhìn thấy có thể rộng hơn danh sách được SELECT toàn bảng. Kết hợp metadata với kiểm tra đặc quyền trước khi chạy job.

```sql
SELECT t.table_schema, t.table_name,
       has_table_privilege(format('%I.%I',t.table_schema,t.table_name),
                           'SELECT') AS can_select
FROM information_schema.tables t
WHERE t.table_type='BASE TABLE' AND t.table_schema='public'
ORDER BY t.table_name;
```

Chạy ở role quản trị rồi bằng role của job trong cùng database. Bảng không xuất hiện và bảng xuất hiện với false là hai tình huống khác nhau. Kiểm tra quyền cột, USAGE trên schema và danh sách role kế thừa.

Khi can_select đúng, RLS vẫn có thể giới hạn số hàng. Đối chiếu một tập mã kiểm thử giữa hai phiên trước khi dùng danh sách này để xuất báo cáo tài chính.

!!! warning "Lưu ý khi áp dụng"

    Bảng cha partition và các partition có thể cùng xuất hiện. Đọc cả cha lẫn con có thể đếm trùng. Kiểm tra pg_inherits trước khi tự động hóa.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · Tables](https://www.postgresql.org/docs/current/infoschema-tables.html)
