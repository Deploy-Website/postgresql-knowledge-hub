# JSON & JSONB

Với danh mục bán hàng, mã hàng và giá thường có cấu trúc ổn định. Thuộc tính như màu áo hoặc dung lượng ổ đĩa lại tùy ngành hàng. Có thể giữ các trường chung ở cột quan hệ và đặt thuộc tính riêng trong một cột JSONB.

## So sánh cách lưu

| Đặc điểm | `json` | `jsonb` |
| --- | --- | --- |
| Biểu diễn | Giữ văn bản JSON hợp lệ đã nhập | Phân tích thành dạng nhị phân khi ghi |
| Khoảng trắng và thứ tự khóa object | Giữ nguyên | Không giữ cách trình bày gốc |
| Khóa lặp trong object | Giữ các cặp, hàm xử lý thường dùng giá trị cuối | Chỉ giữ giá trị cuối |
| Truy vấn | Phải phân tích lại văn bản khi xử lý | Hỗ trợ containment và GIN index |

Cả hai đều kiểm tra cú pháp JSON. Nếu cần bảo toàn chính xác từng byte của thông điệp gốc, hãy lưu riêng dữ liệu thô. Việc chuyển encoding có thể làm biểu diễn văn bản khác chuỗi byte đã nhận.

## Ví dụ lọc sản phẩm

```sql
BEGIN;
CREATE TEMP TABLE products (
    sku text PRIMARY KEY,
    attrs jsonb NOT NULL CHECK (jsonb_typeof(attrs) = 'object')
);
INSERT INTO products VALUES
    ('A', '{"color":"blue","size":42,"tags":["sale","new"]}'),
    ('B', '{"color":null,"size":"42"}'),
    ('C', '{}');

SELECT sku, attrs -> 'color' AS json_value,
       attrs ->> 'color' AS text_value,
       attrs ? 'color' AS has_key,
       jsonb_typeof(attrs -> 'color') AS kind
FROM products ORDER BY sku;
```

| Mã | `json_value` | `text_value` | `has_key` | `kind` |
| --- | --- | --- | --- | --- |
| A | `"blue"` | blue | true | string |
| B | JSON `null` | SQL NULL | true | chuỗi `null` |
| C | SQL NULL | SQL NULL | false | SQL NULL |

`->` giữ kiểu JSONB. `->>` trả văn bản và làm mất phân biệt giữa khóa vắng mặt với giá trị JSON null. Dùng `?` để kiểm tra khóa ở cấp ngoài cùng. Với đường dẫn lồng nhau, `attrs #>> '{tags,0}'` lấy nhãn đầu tiên dưới dạng text.

### Chọn index theo toán tử

```sql
CREATE INDEX products_attrs_gin ON products USING gin (attrs);
CREATE INDEX products_color_idx ON products ((attrs ->> 'color'));

SELECT sku FROM products WHERE attrs @> '{"size":42}';
SELECT sku FROM products WHERE attrs ->> 'size' = '42' ORDER BY sku;
SELECT sku FROM products WHERE attrs ->> 'color' = 'blue';
```

Truy vấn đầu chỉ trả A vì `@>` phân biệt số 42 với chuỗi `"42"`. Truy vấn thứ hai trả A và B vì đã chuyển sang text. Truy vấn cuối trả A.

GIN mặc định trên `attrs` hỗ trợ `@>` và `?`. B-tree trên biểu thức màu phục vụ so sánh bằng của truy vấn cuối. GIN với `jsonb_path_ops` hỗ trợ `@>`, `@?` và `@@` nhưng không hỗ trợ `?`. Chọn theo truy vấn thực tế và kiểm tra `EXPLAIN` trên dữ liệu đại diện.

### Cập nhật một thuộc tính

```sql
UPDATE products
SET attrs = jsonb_set(attrs, '{size}', '42'::jsonb)
WHERE sku = 'B'
RETURNING attrs, jsonb_typeof(attrs -> 'size') AS size_type;
ROLLBACK;
```

B chuyển từ chuỗi sang số, `size_type` là `number`. `jsonb_set` có thể tạo khóa cuối bị thiếu theo mặc định nhưng các cấp cha của đường dẫn phải tồn tại.

!!! warning "Khi nào tách thành cột?"
    Cập nhật một khóa vẫn khóa dòng chứa toàn bộ tài liệu. Nếu trường thường xuyên được cập nhật độc lập, cần khóa ngoại hoặc cần kiểm soát kiểu chặt chẽ, cân nhắc cột riêng hoặc bảng con.

## Liên quan

- [Arrays](arrays.md) · [NULL Values](null-values.md)
- [PostgreSQL – JSON Types](https://www.postgresql.org/docs/current/datatype-json.html) · [JSON Functions](https://www.postgresql.org/docs/current/functions-json.html)
