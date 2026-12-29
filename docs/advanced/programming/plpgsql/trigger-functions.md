# Trigger Functions

Dùng BEFORE ROW khi cần chuẩn hóa giá trị trước khi kiểm tra UNIQUE. Ví dụ hệ thống quy ước mã kho viết hoa và bỏ khoảng trắng hai đầu.

## Thực hành SQL

Mở một phiên mới trên database thử có quyền tạo bảng tạm. Chạy các bước theo thứ tự trong cùng phiên, trừ phần yêu cầu hai kết nối.

```sql
CREATE TEMP TABLE depot(code text UNIQUE NOT NULL);
CREATE FUNCTION pg_temp.clean_code() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.code := upper(btrim(NEW.code));
    RETURN NEW;
END;
$$;
CREATE TRIGGER normalize BEFORE INSERT OR UPDATE OF code ON depot FOR EACH ROW EXECUTE FUNCTION pg_temp.clean_code();
INSERT INTO depot VALUES (' hn ')
RETURNING code;
```

## Đọc kết quả

Kết quả là HN. Thêm một hàng hn sẽ vi phạm UNIQUE sau chuẩn hóa. UPDATE dùng được cả OLD và NEW để so sánh trước và sau.

## Xác nhận đường UPDATE

Kiểm tra cập nhật mã và xem trigger nào thực sự gắn với bảng tạm trong phiên hiện tại.

```sql
UPDATE depot SET code=' hcm '
WHERE code='HN'
RETURNING code;
SELECT tgname, pg_get_triggerdef(oid)
FROM pg_trigger
WHERE tgrelid='depot'::regclass AND NOT tgisinternal;
```

Mã mới là HCM. UPDATE OF code kích hoạt theo danh sách cột trong SET, kể cả khi giá trị gán bằng giá trị cũ. Nếu bước xử lý tốn chi phí, cân nhắc điều kiện WHEN cho trigger UPDATE riêng.

!!! warning "Lưu ý khi áp dụng"

    RETURN NULL trong BEFORE ROW bỏ qua hàng. Với DELETE hãy xét OLD. Bổ sung CHECK nếu muốn từ chối chuỗi trống sau btrim.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html)
