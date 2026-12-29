# Control Structures

Dùng IF cho điều kiện loại trừ và CONTINUE để bỏ qua bản ghi chưa đủ dữ liệu. Bài toán là tính tổng tiền hợp lệ trong một lô đầu vào.

## Thực hành SQL

Mở một phiên mới trên database thử có quyền tạo bảng tạm. Chạy các bước theo thứ tự trong cùng phiên, trừ phần yêu cầu hai kết nối.

```sql
DO $$
DECLARE
    amount int;
    total bigint := 0;
BEGIN
    FOREACH amount IN ARRAY ARRAY[10,NULL,0,20] LOOP
        CONTINUE WHEN amount IS NULL;
        IF amount < 0 THEN
            RAISE EXCEPTION 'Giá trị âm';
        END IF;
        total := total + amount;
    END LOOP;
    RAISE NOTICE 'Tổng %', total;
END;
$$;
```

## Đọc kết quả

NOTICE hiển thị 30. Thay 0 bằng -1 để kiểm tra lô bị từ chối. Bỏ nhánh NULL sẽ khiến phép cộng trả NULL cho phần còn lại.

## Đối chiếu với SQL theo tập hợp

Nếu nghiệp vụ muốn báo cáo các bản ghi âm thay vì hủy toàn bộ lô, dùng FILTER để tính tổng và đếm lỗi trong một lượt đọc.

```sql
WITH batch(amount) AS (VALUES (10),(NULL),(0),(20),(-3)) SELECT sum(amount) FILTER (WHERE amount>=0) AS total, count(*) FILTER (WHERE amount<0) AS rejected, count(*) FILTER (WHERE amount IS NULL) AS missing
FROM batch;
```

Kết quả lần lượt là 30, 1 và 1. Nếu không có giá trị hợp lệ thì SUM trả NULL. Chỉ dùng COALESCE về 0 khi nghiệp vụ chấp nhận đồng nhất hai trường hợp.

## Giới hạn phạm vi bắt lỗi

Giả sử lô có một mã trùng được phép bỏ qua. Khối EXCEPTION dưới chỉ bao quanh lần thêm một mã. Bất kỳ lỗi khác nào vẫn đi ra ngoài để caller biết lô chưa hoàn tất.

```sql
CREATE TEMP TABLE batch_code(code int PRIMARY KEY);
DO $$
DECLARE v int;
BEGIN
    FOREACH v IN ARRAY ARRAY[1,1,2] LOOP
        BEGIN
            INSERT INTO batch_code VALUES(v);
        EXCEPTION WHEN unique_violation THEN
            RAISE NOTICE 'Trùng mã %',v;
        END;
    END LOOP;
END;
$$;
SELECT * FROM batch_code ORDER BY code;
```

Kết quả có 1 và 2. Phần thay đổi trong khối con phát sinh lỗi bị rollback. Nếu đặt EXCEPTION quanh toàn bộ vòng lặp, lần lỗi có thể làm mất luôn hàng hợp lệ đã thêm trong khối ấy.

Với quy tắc chỉ bỏ qua trùng mã, trong ứng dụng dùng INSERT ... ON CONFLICT (code) DO NOTHING để chỉ rõ khóa cần xử lý. Khối có EXCEPTION có chi phí và có thể bắt nhầm vi phạm UNIQUE khác trong trigger.

!!! warning "Lưu ý khi áp dụng"

    Nếu chỉ cộng một cột đã lưu trong bảng, ưu tiên SUM cùng CHECK ở bước ghi. Chỉ bắt exception có thể xử lý, tránh nuốt lỗi rồi báo lô thành công.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · Control Structures](https://www.postgresql.org/docs/current/plpgsql-control-structures.html)
