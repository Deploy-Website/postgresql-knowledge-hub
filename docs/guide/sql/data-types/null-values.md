# NULL Values

NULL biểu diễn giá trị thiếu hoặc chưa biết trong một cột có kiểu xác định. Khi khảo sát khách hàng, chưa trả lời khác với trả lời “không”. Nếu lưu cả hai thành `false`, báo cáo không còn phân biệt được hai nhóm.

## Logic ba giá trị

Biểu thức logic SQL có ba kết quả là true, false và unknown (NULL). `WHERE` chỉ giữ dòng có điều kiện là true. Ngược lại, `CHECK` chỉ từ chối khi kết quả là false.

| Biểu thức | Kết quả | Giải thích |
| --- | --- | --- |
| `NULL = NULL` | NULL | Không đủ thông tin để kết luận bằng nhau |
| `NULL IS NULL` | true | Kiểm tra trực tiếp giá trị thiếu |
| `NOT NULL::boolean` | NULL | Phủ định điều chưa biết vẫn chưa biết |
| `false AND NULL` | false | Một vế sai đã quyết định kết quả |
| `true OR NULL` | true | Một vế đúng đã quyết định kết quả |

## Ví dụ phân loại phản hồi

```sql
BEGIN;
CREATE TEMP TABLE customers (
    id integer PRIMARY KEY,
    opted_in boolean,
    discount numeric(5,2) CHECK (discount BETWEEN 0 AND 100)
);
INSERT INTO customers VALUES
    (1, true, 10), (2, false, 0), (3, NULL, NULL);

SELECT id, opted_in IS TRUE AS agreed,
       opted_in IS FALSE AS declined,
       opted_in IS NULL AS unanswered
FROM customers ORDER BY id;

SELECT id FROM customers WHERE NOT opted_in;
SELECT id FROM customers WHERE opted_in IS NOT TRUE ORDER BY id;
```

Khách 1 đồng ý, khách 2 từ chối và khách 3 chưa trả lời. `NOT opted_in` chỉ chọn khách 2. `IS NOT TRUE` chọn cả khách 2 và 3. Để lấy danh sách đã đồng ý, dùng `IS TRUE`.

Cột `discount` chấp nhận NULL vì điều kiện `BETWEEN` lúc đó là unknown. Nếu bắt buộc có mức giảm giá, cần bổ sung `NOT NULL`.

## Giá trị thiếu ảnh hưởng đến mẫu số

```sql
SELECT count(*) AS customers,
       count(discount) AS known,
       round(avg(discount), 2) AS avg_known,
       round(avg(coalesce(discount, 0)), 2) AS avg_assuming_zero
FROM customers;

SELECT count(*) FILTER (WHERE opted_in IS TRUE) * 100.0
       / NULLIF(count(opted_in), 0) AS agreement_pct
FROM customers;
```

Có 3 khách nhưng chỉ 2 mức giảm giá đã biết. `avg(discount)` bỏ qua NULL nên trung bình là 5,00. Thay NULL bằng 0 trước khi tính làm kết quả thành 3,33. Chỉ dùng cách sau nếu nghiệp vụ xác nhận thiếu dữ liệu đồng nghĩa với không giảm giá.

Tỷ lệ đồng ý trên số người đã trả lời là 50%. `NULLIF` chuyển mẫu số 0 thành NULL nếu chưa ai trả lời, tránh lỗi chia cho 0. Khi đó tỷ lệ chưa xác định, khác với tỷ lệ 0% khi tất cả đều từ chối.

## So sánh khi đồng bộ dữ liệu

```sql
UPDATE customers
SET discount = 0
WHERE discount IS DISTINCT FROM 0
RETURNING id, discount;
ROLLBACK;
```

Giả sử chính sách mới đặt mức giảm của mọi khách về 0. Câu lệnh sửa khách 1 và 3, bỏ qua khách 2 đã có giá trị 0. Dùng `discount <> 0` sẽ bỏ sót khách 3. Phép ngược lại là `IS NOT DISTINCT FROM`, coi hai giá trị NULL là khớp nhau.

!!! warning "NULL và tính duy nhất"
    `UNIQUE` mặc định chấp nhận nhiều NULL. Từ PostgreSQL 15, `UNIQUE NULLS NOT DISTINCT` coi các NULL là bằng nhau khi kiểm tra trùng. Với khóa một cột, điều đó cho phép tối đa một dòng có NULL. Nếu mọi dòng đều phải có mã, dùng thêm `NOT NULL`.

## Liên quan

- [Subqueries và bẫy NOT IN](../data-manipulation-and-queries/subqueries.md) · [JSON null và SQL NULL](json-jsonb.md)
- [PostgreSQL – Comparison Functions](https://www.postgresql.org/docs/current/functions-comparison.html) · [Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html) · [Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
