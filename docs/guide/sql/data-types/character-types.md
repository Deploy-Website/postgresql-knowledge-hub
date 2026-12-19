# Character Types

Mã bưu chính, số điện thoại và mã sản phẩm có thể chứa toàn chữ số nhưng vẫn cần giữ cách viết ban đầu. Chọn kiểu chuỗi và đặt ràng buộc theo định dạng nghiệp vụ.

## Phân biệt text, varchar và char

| Kiểu | Khi ghi giá trị | Trường hợp sử dụng |
| --- | --- | --- |
| `text` | Không đặt giới hạn độ dài trong khai báo | Mô tả, địa chỉ, mã có quy tắc riêng |
| `varchar` | Không có giới hạn `n` | Tương tự `text` |
| `varchar(n)` | Giới hạn theo ký tự | Tên hiển thị tối đa n ký tự |
| `char(n)` | Đệm khoảng trắng đến đủ n ký tự | Giao tiếp với định dạng cố định cần quy tắc đệm |

PostgreSQL không có lợi thế hiệu năng chung khi dùng `char(n)` thay cho `text`. Với `char(n)`, khoảng trắng cuối không ảnh hưởng khi so sánh hai giá trị cùng kiểu. Với `text` và `varchar`, khoảng trắng cuối có ý nghĩa khi so sánh thông thường.

## Ví dụ kiểm tra độ dài chuỗi tiếng Việt

```sql
SELECT char_length('áo') AS characters,
       octet_length('áo') AS bytes,
       'A'::char(3) = 'A  '::char(3) AS fixed_equal,
       'A'::text = 'A  '::text AS text_equal,
       'ABCDE'::varchar(3) AS shortened;
```

Trong UTF-8, chữ `á` viết sẵn chiếm 2 byte và `o` chiếm 1 byte. Kết quả là 2 ký tự, 3 byte, `true`, `false` và `ABC`. Một ký tự hiển thị có thể gồm chữ cái và dấu kết hợp nên số ký tự SQL đếm được có thể khác số người dùng nhìn thấy.

!!! warning "Ép kiểu có thể làm mất dữ liệu"
    Ghi trực tiếp `ABCDE` vào cột `varchar(3)` gây lỗi. Ép tường minh sang `varchar(3)` cắt còn `ABC` trước khi ghi. Nếu phần vượt quá chỉ gồm dấu cách, PostgreSQL cũng có thể bỏ phần thừa khi gán trực tiếp.

## Ví dụ chuẩn hóa mã sản phẩm

Quy ước mã gồm hai chữ cái ASCII in hoa, dấu gạch ngang và bốn chữ số. Chỉ loại khoảng trắng ở hai đầu và đổi chữ thường sang chữ hoa khi nhập.

```sql
BEGIN;
CREATE TEMP TABLE products (
    sku text PRIMARY KEY CHECK (sku COLLATE "C" ~ '^[A-Z]{2}-[0-9]{4}$'),
    title text NOT NULL CHECK (btrim(title) <> '')
);
INSERT INTO products (sku, title)
VALUES (upper(btrim(' ab-0012 ') COLLATE "C"), 'Áo sơ mi')
RETURNING sku, title;
ROLLBACK;
```

Mã được lưu là `AB-0012`. Khóa chính ngăn nhập lại cùng mã sau chuẩn hóa. `btrim` mặc định loại dấu cách thông thường ở hai đầu. Nếu dữ liệu có tab hoặc xuống dòng, cần xác định thêm các ký tự phải xử lý.

## Liên quan

- [Constraints](../data-definition/constraints.md) · [NULL Values](null-values.md)
- [PostgreSQL – Character Types](https://www.postgresql.org/docs/current/datatype-character.html) · [String Functions](https://www.postgresql.org/docs/current/functions-string.html)
