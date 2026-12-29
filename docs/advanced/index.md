# Lập trình và kiến trúc PostgreSQL

Một yêu cầu tra cứu đơn hàng đi qua nhiều lớp. Bắt đầu từ kiểu dữ liệu mà ứng dụng nhìn thấy, kiểm tra hàm và trigger can thiệp khi ghi, rồi theo dõi cách planner đọc bảng.

## Thực hành SQL

```sql
SELECT current_database(), current_schema(), current_user;
SHOW search_path;
```

## Đọc kết quả

Dùng cùng truy vấn với role triển khai và role ứng dụng. Nếu kết quả khác, kiểm tra tên schema đầy đủ trước khi so execution plan.

## Lần theo một lỗi ghi đơn hàng

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Columns](programming/information-schema/columns.md) | Khi INSERT thiếu cột bắt buộc, kiểm tra default và identity theo role ứng dụng |
| [Trigger Functions](programming/plpgsql/trigger-functions.md) | Khi giá trị sau INSERT khác payload, liệt kê trigger và thử với RETURNING |
| [System Catalogs](reference-and-internals/system-catalogs-and-views/system-catalogs.md) | Khi lỗi UNIQUE nhắc tên lạ, tra constraint và index theo OID |

### Đọc thêm

- [Extending SQL, Triggers & Event Triggers](programming/extensions-and-triggers/index.md)
- [The Information Schema](programming/information-schema/index.md)
- [Procedural Languages & PL/pgSQL](programming/plpgsql/index.md)
- [Client & Server Applications](reference-and-internals/client-and-server-applications/index.md)
- [Storage, Index Internals & Planner Statistics](reference-and-internals/storage-index-and-planner-statistics/index.md)
- [Internals Overview, System Catalogs & Views](reference-and-internals/system-catalogs-and-views/index.md)

!!! tip "Bài tập tự kiểm tra"

    Chọn một bảng thật trong lab, ghi lại metadata, index, plan và quyền cần thiết. Thử giải thích vì sao hai role có thể nhìn thấy tập đối tượng khác nhau.

## Liên quan

- [PostgreSQL Manual · Lập trình và kiến trúc PostgreSQL](https://www.postgresql.org/docs/current/internals.html)
