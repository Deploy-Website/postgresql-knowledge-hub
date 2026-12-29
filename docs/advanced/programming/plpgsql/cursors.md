# Cursors

Cursor giữ vị trí đọc trong tập kết quả. Một hàm trả refcursor cho phép client chủ động lấy từng lô trong cùng phiên.

## Thực hành SQL

Mở một phiên mới trên database thử có quyền tạo bảng tạm. Chạy các bước theo thứ tự trong cùng phiên, trừ phần yêu cầu hai kết nối.

```sql
BEGIN;
CREATE FUNCTION pg_temp.report() RETURNS refcursor
LANGUAGE plpgsql AS $$
DECLARE
    c refcursor := 'daily';
BEGIN
    OPEN c FOR SELECT n
        FROM generate_series(1,5) n
        ORDER BY n;
    RETURN c;
END;
$$;
SELECT pg_temp.report();
FETCH 2 FROM daily;
FETCH 3 FROM daily;
CLOSE daily;
ROLLBACK;
```

## Đọc kết quả

FETCH đầu trả 1 và 2. Lần tiếp theo bắt đầu ở 3. CLOSE giải phóng portal và ROLLBACK gỡ hàm thử nghiệm. Nếu bật autocommit và bỏ BEGIN, cursor sẽ đóng trước FETCH.

## Phân trang khi client không giữ session

Với API lấy hai dòng mỗi lần, giữ khóa cuối ở client. Ví dụ dưới mô phỏng lần gọi thứ hai sau khi đã nhận id 1 và 2.

```sql
SELECT id
FROM generate_series(1,5) AS s(id)
WHERE id>2
ORDER BY id
LIMIT 2;
```

Kết quả là 3 và 4. Nếu thứ tự dựa vào created_at có giá trị trùng nhau, dùng cặp (created_at,id) trong cả điều kiện và ORDER BY. Mỗi request mới có thể thấy snapshot khác.

## Quan sát vòng đời cursor

Ví dụ SQL dưới minh họa cách nhìn thấy portal của chính phiên. Chạy trong cùng psql, tách biệt khỏi giao dịch đã kết thúc ở ví dụ đầu.

```sql
BEGIN;
DECLARE page_lab NO SCROLL CURSOR FOR
    SELECT generate_series(1,4) AS n;
FETCH FORWARD 2 FROM page_lab;
SELECT name, is_holdable, is_scrollable FROM pg_cursors
WHERE name='page_lab';
COMMIT;
SELECT count(*) FROM pg_cursors WHERE name='page_lab';
```

Trong giao dịch, pg_cursors trả một dòng với cả hai cờ false. Sau COMMIT, số portal cùng tên là 0. Nếu ứng dụng báo cursor does not exist, tìm COMMIT sớm hoặc lần đổi backend do pool.

WITH HOLD có thể giữ kết quả sau commit trong cùng session nhưng phải lưu kết quả còn cần vào bộ nhớ hoặc file tạm. Đừng chọn cách này nếu request tiếp theo có thể nhận backend khác.

!!! warning "Lưu ý khi áp dụng"

    Cursor thường phụ thuộc transaction. Client chậm có thể giữ snapshot lâu và cản VACUUM. Với API phân trang qua nhiều request, cân nhắc keyset trên khóa có thứ tự duy nhất.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · Cursors](https://www.postgresql.org/docs/current/plpgsql-cursors.html)
