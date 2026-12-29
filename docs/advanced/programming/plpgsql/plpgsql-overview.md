# PL/pgSQL Overview

PL/pgSQL tổ chức logic theo khối DECLARE, BEGIN và END. Hàm dưới đây tính phí vận chuyển bằng đơn vị đồng để dùng chung trong truy vấn báo giá.

## Thực hành SQL

Mở một phiên mới trên database thử có quyền tạo bảng tạm. Chạy các bước theo thứ tự trong cùng phiên, trừ phần yêu cầu hai kết nối.

```sql
CREATE FUNCTION pg_temp.shipping(subtotal bigint) RETURNS integer
LANGUAGE plpgsql IMMUTABLE STRICT AS $$
BEGIN
    IF subtotal < 0 THEN
        RAISE EXCEPTION 'Tổng tiền âm';
    END IF;
    RETURN CASE WHEN subtotal >= 500000 THEN 0 ELSE 30000 END;
END;
$$;
SELECT n, pg_temp.shipping(n)
FROM (VALUES(499999),(500000),(NULL::int)) v(n);
```

## Đọc kết quả

Ba kết quả là 30000, 0 và NULL. STRICT bỏ qua thân hàm với đầu vào NULL. BEGIN trong thân hàm mở khối lệnh, transaction do bên gọi quản lý.

## Viết kiểm thử biên cho hàm

Giữ phiên đã tạo hàm. Dùng IS DISTINCT FROM để kiểm tra cả trường hợp NULL mà phép so sánh thông thường có thể bỏ sót.

```sql
WITH cases(amount, expected) AS (VALUES(0,30000),(499999,30000),(500000,0),(500001,0),(NULL,NULL)) SELECT *
FROM cases
WHERE pg_temp.shipping(amount) IS DISTINCT
FROM expected;
```

Không có dòng nghĩa là năm ca khớp. Đổi ngưỡng của hàm sang phép lớn hơn nghiêm ngặt và chạy lại để thấy ca 500000 phát hiện sai lệch.

!!! warning "Lưu ý khi áp dụng"

    IMMUTABLE phù hợp với công thức cố định. Khi đọc bảng chính sách phí, đánh giá lại volatility. Hàm pg_temp chỉ tồn tại trong phiên thử.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · PL/pgSQL Overview](https://www.postgresql.org/docs/current/plpgsql-structure.html)
