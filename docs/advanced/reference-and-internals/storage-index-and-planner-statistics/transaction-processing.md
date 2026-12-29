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

## Thử xung đột cập nhật

Sau phần đọc snapshot, mở lại hai phiên. Trong A chạy hai câu đầu, chờ B thực hiện `UPDATE public.isolation_lab SET balance=75 WHERE id=1;` ở autocommit. Sau đó chạy hai câu cuối ở A, từng câu một.

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM public.isolation_lab WHERE id=1;
UPDATE public.isolation_lab SET balance=balance-5 WHERE id=1;
ROLLBACK;
```

A đã đọc snapshot trước khi B commit nên lần cập nhật cạnh tranh sẽ gặp SQLSTATE 40001. ROLLBACK đưa phiên về trạng thái dùng được. Khi chạy liền cả khối mà không có B xen giữa, UPDATE sẽ thành công rồi bị rollback.

Chạy lại toàn bộ bước đọc, kiểm tra số dư và ghi trong một transaction mới, có giới hạn số lần thử. Giữ mã yêu cầu ổn định giữa các lần thử để không gửi trùng thông báo hoặc yêu cầu thanh toán.

!!! warning "Lưu ý khi áp dụng"

    Snapshot không chặn mọi ghi. Nếu A cố cập nhật hàng B đã đổi, có thể gặp SQLSTATE 40001. Thử lại toàn bộ transaction và kiểm soát tác dụng phụ ngoài database.

## Liên quan

- [Storage, Index Internals & Planner Statistics](index.md)
- [PostgreSQL Manual · Transaction Processing](https://www.postgresql.org/docs/current/transaction-iso.html)
