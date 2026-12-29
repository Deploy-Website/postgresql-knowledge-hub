# Storage, Index Internals & Planner Statistics

Khi một báo cáo chậm sau đợt nhập dữ liệu, phân biệt số trang phải đọc, đường truy cập khả dụng và độ chính xác của ước lượng.

## Thực hành SQL

```sql
SELECT relname, relpages, reltuples, pg_relation_size(oid)
FROM pg_class
WHERE oid='pg_class'::regclass;
```

## Đọc kết quả

relpages và reltuples là ước lượng. So kích thước hiện tại với số trang nhân block_size, rồi đọc EXPLAIN để xem planner dự đoán bao nhiêu hàng.

## Phân tích báo cáo chậm sau một đợt nạp

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Database Physical Storage](database-physical-storage.md) | So heap, TOAST và index trước và sau khi thêm dữ liệu, chú ý cột văn bản lớn |
| [Planner Statistics](planner-statistics.md) | Chạy ANALYZE đúng bảng rồi đối chiếu số hàng ước lượng với số hàng trả thực tế tại nút sai lệch đầu tiên |
| [Built-in Index Access Methods](built-in-index-access-methods.md) | Thử một index phù hợp với toán tử lọc, đo cả block đọc và thời gian nạp dữ liệu |

### Đọc thêm

- [Transaction Processing](transaction-processing.md)

!!! tip "Bài tập tự kiểm tra"

    Thử chạy ANALYZE trên bảng lab vừa nạp. Giữ nguyên truy vấn, so rows dự đoán, số block và thời gian thực thi trước khi quyết định tạo index.

## Liên quan

- [PostgreSQL Manual · Storage, Index Internals & Planner Statistics](https://www.postgresql.org/docs/current/storage.html)
