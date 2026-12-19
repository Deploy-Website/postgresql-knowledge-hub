# Arrays

Array lưu các phần tử cùng kiểu trong một cột và giữ thứ tự của chúng. Với sản phẩm có một danh sách nhãn ngắn do ứng dụng quản lý, `text[]` cho phép đọc cả danh sách cùng sản phẩm.

## Mô hình dữ liệu

Mỗi sản phẩm trong bài có tối đa 5 nhãn. Danh sách rỗng nghĩa là đã biết sản phẩm chưa có nhãn. Không cho phép bản thân mảng hoặc từng phần tử là NULL.

```sql
BEGIN;
CREATE TEMP TABLE products (
    sku text PRIMARY KEY,
    tags text[] NOT NULL DEFAULT ARRAY[]::text[],
    CHECK (cardinality(tags) <= 5),
    CHECK (cardinality(tags) = 0 OR
           (array_ndims(tags) = 1 AND array_lower(tags, 1) = 1)),
    CHECK (array_position(tags, NULL) IS NULL)
);
INSERT INTO products VALUES
    ('A', ARRAY['sale', 'new']),
    ('B', ARRAY['sale']),
    ('C', DEFAULT);

SELECT sku, tags[1] AS first_tag, cardinality(tags) AS tag_count,
       array_length(tags, 1) AS first_dimension
FROM products ORDER BY sku;
```

| Mã | Nhãn đầu | Số phần tử | Độ dài chiều 1 |
| --- | --- | ---: | ---: |
| A | sale | 2 | 2 |
| B | sale | 1 | 1 |
| C | NULL | 0 | NULL |

`cardinality` đếm tổng số phần tử. `array_length` trả NULL nếu chiều được hỏi không tồn tại. PostgreSQL mặc định đánh số từ 1 nhưng cho phép chỉ số bắt đầu khác. Ràng buộc ở trên bảo đảm `tags[1]` là phần tử đầu với mọi mảng không rỗng.

!!! note "Khai báo kích thước"
    Viết `text[5]` không buộc PostgreSQL giới hạn 5 phần tử hay chỉ nhận mảng một chiều. Cần kiểm tra kích thước và số chiều khi chúng là quy tắc nghiệp vụ. `array_position` chỉ hỗ trợ mảng một chiều.

## Tìm theo một hoặc nhiều nhãn

```sql
CREATE INDEX products_tags_gin ON products USING gin (tags);

SELECT sku FROM products WHERE 'sale' = ANY(tags) ORDER BY sku;
SELECT sku FROM products WHERE tags @> ARRAY['sale', 'new'];
SELECT sku FROM products WHERE tags && ARRAY['new', 'vip'];
```

- `= ANY` so sánh với từng phần tử, trả A và B.
- `@>` yêu cầu có đủ các nhãn bên phải, chỉ trả A. Số lần lặp không được tính khi kiểm tra chứa.
- `&&` yêu cầu có ít nhất một nhãn chung, chỉ trả A.

GIN trên mảng hỗ trợ `@>` và `&&`. Khi cần tìm một nhãn bằng toán tử được index này hỗ trợ, thử `tags @> ARRAY['sale']` và kiểm tra kế hoạch thay vì mặc định `= ANY` sẽ dùng GIN.

## Thống kê theo nhãn

```sql
SELECT t.tag, count(DISTINCT p.sku) AS product_count
FROM products AS p
CROSS JOIN LATERAL unnest(p.tags) AS t(tag)
GROUP BY t.tag
ORDER BY t.tag;
ROLLBACK;
```

`unnest` mở mỗi phần tử thành một dòng. Nhãn `new` có 1 sản phẩm và `sale` có 2. C không sinh dòng nào. Dùng `count(DISTINCT p.sku)` vì mảng có thể chứa nhãn trùng.

Nếu nhãn cần tên hiển thị, khóa ngoại hoặc quy tắc duy nhất cho từng cặp sản phẩm và nhãn, tách bảng `tags` và bảng liên kết `product_tags` với khóa chính `(sku, tag_id)`.

## Liên quan

- [Normalization](../data-definition/normalization.md) · [LATERAL](../data-manipulation-and-queries/table-expressions-lateral.md)
- [PostgreSQL – Arrays](https://www.postgresql.org/docs/current/arrays.html) · [Array Functions](https://www.postgresql.org/docs/current/functions-array.html)
