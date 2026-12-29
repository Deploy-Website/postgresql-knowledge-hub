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

## Ghi nhận thay đổi thật bằng AFTER ROW

Giữ bảng depot và dòng HCM từ ví dụ trước. Trigger thứ hai nhận giá trị sau chuẩn hóa. WHEN giúp loại lần ghi mà giá trị cuối cùng không đổi.

```sql
CREATE TEMP TABLE code_log(old_code text, new_code text);
CREATE FUNCTION pg_temp.log_code() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO code_log VALUES(OLD.code,NEW.code);
    RETURN NULL;
END;
$$;
CREATE TRIGGER audit_code AFTER UPDATE ON depot FOR EACH ROW
WHEN (OLD.code IS DISTINCT FROM NEW.code)
EXECUTE FUNCTION pg_temp.log_code();
UPDATE depot SET code=' hcm ';
UPDATE depot SET code=' dn ';
SELECT * FROM code_log;
```

Lần đầu BEFORE đưa giá trị trở lại HCM nên không có log. Lần sau ghi đúng một dòng HCM sang DN. Giá trị trả về của AFTER ROW bị bỏ qua. RETURN NULL tại đây không hủy UPDATE.

Dữ liệu trong code_log cùng transaction với UPDATE nên cũng mất khi rollback. Nếu cần audit cả thao tác thất bại, đánh giá log hệ thống riêng với chính sách ẩn thông tin nhạy cảm.

!!! warning "Lưu ý khi áp dụng"

    RETURN NULL trong BEFORE ROW bỏ qua hàng. Với DELETE hãy xét OLD. Bổ sung CHECK nếu muốn từ chối chuỗi trống sau btrim.

## Liên quan

- [Procedural Languages & PL/pgSQL](index.md)
- [PostgreSQL Manual · Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html)
