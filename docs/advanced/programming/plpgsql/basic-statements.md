# Basic Statements

Khi trừ tồn kho, gộp kiểm tra số lượng và cập nhật vào cùng một UPDATE để tránh hai phiên cùng dựa trên số dư cũ.

## Thực hành SQL

Mở một phiên mới trên database thử có quyền tạo bảng tạm. Chạy các bước theo thứ tự trong cùng phiên, trừ phần yêu cầu hai kết nối.

```sql
CREATE TEMP TABLE stock(id int PRIMARY KEY, qty int CHECK(qty>=0));
INSERT INTO stock VALUES(1,5);
DO $$
DECLARE
    remaining int;
BEGIN
    UPDATE stock SET qty=qty-3
        WHERE id=1 AND qty>=3
        RETURNING qty INTO remaining;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Thiếu hàng hoặc sai mã';
    END IF;
    RAISE NOTICE 'Còn %',remaining;
END;
$$;
SELECT *
FROM stock;
```

## Đọc kết quả

Kết quả còn 2. Chạy riêng khối DO lần nữa để đi vào nhánh lỗi. UPDATE chờ khóa hàng nếu có người đang sửa, ở Read Committed điều kiện được xét lại trên phiên bản vừa commit.

## Thử hai giao dịch cạnh tranh

Trên database lab, chạy `CREATE TABLE public.stock_lab(id int PRIMARY KEY, qty int CHECK(qty>=0));` và `INSERT INTO public.stock_lab VALUES(1,5);` ở chế độ autocommit. Chạy đoạn sau trong phiên A, giữ transaction mở rồi chạy lại trong phiên B.

```sql
BEGIN;
UPDATE public.stock_lab SET qty=qty-3
WHERE id=1 AND qty>=3
RETURNING qty;
```

Ở Read Committed, A nhận 2 và B chờ. COMMIT tại A khiến B xét lại điều kiện rồi trả UPDATE 0. Kết thúc B bằng ROLLBACK. Nếu thử lại với A rollback từ số dư 5, B có thể trừ thành công.

## Tách lỗi nghiệp vụ khỏi lỗi dữ liệu

Nếu caller truyền số âm, phép trừ có thể biến thành cộng tồn kho. Phiên bản có tham số dưới dùng cùng bảng stock và từ chối đầu vào sai trước khi chạm tới hàng. Không chạy trong transaction đang ở trạng thái lỗi.

```sql
CREATE FUNCTION pg_temp.reserve(p_id int, p_qty int)
RETURNS int LANGUAGE plpgsql AS $$
DECLARE v_remaining int;
BEGIN
    IF p_qty IS NULL OR p_qty <= 0 THEN
        RAISE EXCEPTION 'Số lượng không hợp lệ' USING ERRCODE='22023';
    END IF;
    UPDATE stock SET qty=qty-p_qty
    WHERE id=p_id AND qty>=p_qty RETURNING qty INTO v_remaining;
    RETURN v_remaining;
END;
$$;
SELECT pg_temp.reserve(1,1);
```

Khi số dư đang là 2, lời gọi trả 1. Yêu cầu 5 trả NULL và không đổi hàng. Dùng qty NOT NULL trong mô hình thật để kết quả NULL không lẫn với số dư chưa xác định.

Hàm này chưa xử lý việc gửi lặp cùng request. Với API retry sau mất kết nối, lưu khóa yêu cầu duy nhất và kết quả đặt hàng trong cùng giao dịch trừ tồn để tránh trừ hai lần.

!!! warning "Lưu ý khi áp dụng"

    Đọc FOUND ngay sau câu lệnh liên quan. Nếu cần phân biệt sai mã và thiếu hàng, thiết kế mã lỗi riêng. Kiểm tra số lượng yêu cầu dương khi chuyển hằng 3 thành tham số.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · Basic Statements](https://www.postgresql.org/docs/current/plpgsql-statements.html)
