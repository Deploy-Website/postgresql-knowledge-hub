# Transaction Processing

MVCC cho phép mỗi câu đọc thấy một snapshot. Với Read Committed, hai SELECT trong cùng transaction có thể thấy hai giá trị đã commit khác nhau.

## Thực hành SQL

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT pg_current_snapshot(), current_setting('transaction_isolation');
SELECT pg_current_snapshot();
ROLLBACK;
```

## Đọc kết quả

Hai lần đọc dùng chung snapshot. Để thử với hai phiên, tạo bảng thường trong database lab và commit một hàng. Phiên A đọc hàng trong transaction trên, B sửa rồi commit. A đọc lại trước và sau ROLLBACK.

## Chuẩn bị kịch bản hai phiên

Chạy phần chuẩn bị một lần ở chế độ autocommit trên database thử. Mở hai cửa sổ psql tới cùng database và cùng schema.

```sql
CREATE TABLE public.isolation_lab(id int PRIMARY KEY, balance int);
INSERT INTO public.isolation_lab VALUES(1,100);
```

Trong A chạy BEGIN ISOLATION LEVEL REPEATABLE READ rồi SELECT balance FROM public.isolation_lab. B chạy UPDATE public.isolation_lab SET balance=80 WHERE id=1 ở autocommit. A vẫn đọc 100 cho tới khi kết thúc transaction. Bắt đầu transaction mới sẽ thấy 80.

!!! warning "Lưu ý khi áp dụng"

    Snapshot không chặn mọi ghi. Nếu A cố cập nhật hàng B đã đổi, có thể gặp SQLSTATE 40001. Thử lại toàn bộ transaction và kiểm soát tác dụng phụ ngoài database.

## Liên quan

- [Storage, Index Internals & Planner Statistics](index.md)
- [PostgreSQL Manual · Transaction Processing](https://www.postgresql.org/docs/current/transaction-iso.html)
