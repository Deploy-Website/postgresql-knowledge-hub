# Numeric Types

Chọn kiểu số theo miền giá trị, độ chính xác và quy tắc làm tròn. Số lượng tồn kho cần số nguyên, hóa đơn cần số thập phân chính xác, còn số đo cảm biến thường chấp nhận sai số.

## So sánh các kiểu số

| Kiểu | Dung lượng | Miền hoặc độ chính xác |
| --- | --- | --- |
| `smallint` | 2 byte | −32.768 đến 32.767 |
| `integer` | 4 byte | −2.147.483.648 đến 2.147.483.647 |
| `bigint` | 8 byte | −2⁶³ đến 2⁶³ − 1 |
| `numeric`, `decimal` | Theo giá trị | Số thập phân chính xác trong giới hạn kiểu |
| `real` | 4 byte | Xấp xỉ 6 chữ số có nghĩa |
| `double precision` | 8 byte | Xấp xỉ 15 chữ số có nghĩa |

Trong `numeric(p,s)`, precision `p` là tổng số chữ số có nghĩa cho phép và scale `s` quy định vị trí làm tròn. Với `numeric(6,2)`, tối đa 4 chữ số đứng trước dấu thập phân. PostgreSQL làm tròn trước khi kiểm tra giới hạn. Vì thế `9999.995` thành `10000.00` rồi vượt miền lưu trữ.

## Ví dụ làm tròn hóa đơn

Giả sử ba dòng hàng đều có phí tính được là 0,335 đơn vị tiền. Cần xác định làm tròn từng dòng hay chỉ làm tròn một lần khi xuất hóa đơn.

```sql
WITH fees(amount) AS (
    VALUES (0.335), (0.335), (0.335)
)
SELECT sum(amount::numeric(6,2)) AS by_line,
       round(sum(amount), 2) AS by_invoice
FROM fees;
```

Từng dòng thành 0,34 nên tổng là **1,02**. Tổng gốc là 1,005 và làm tròn thành **1,01**. Nếu lưu từng khoản vào `numeric(6,2)` ngay khi nhập, không thể khôi phục phần lẻ ban đầu để tính theo cách thứ hai.

## Chia số nguyên và so sánh số thực

```sql
SELECT 5 / 2 AS whole,
       5::numeric / 2 AS fraction,
       (5 / 2)::numeric AS cast_too_late,
       0.1::numeric + 0.2::numeric = 0.3::numeric AS exact,
       0.1::float8 + 0.2::float8 = 0.3::float8 AS approximate;
```

Ba cột đầu lần lượt bằng 2, 2,5 và 2. Chia hai số nguyên bỏ phần lẻ về phía 0. Ép kiểu sau phép chia không lấy lại phần lẻ. Hai phép so sánh cuối trả về `true` và `false` do cách biểu diễn thập phân và dấu phẩy động nhị phân.

!!! warning "Kiểm tra dữ liệu đặc biệt"
    PostgreSQL coi `NaN` lớn hơn các số hữu hạn khi so sánh. Nếu đầu vào cho phép chuỗi đặc biệt, riêng `CHECK (price >= 0)` vẫn cho `NaN` đi qua. Với giá trong khoảng từ 0 đến 9999,99, có thể dùng `price numeric(6,2) NOT NULL CHECK (price BETWEEN 0 AND 9999.99)`.

## Liên quan

- [NULLIF và phép chia](null-values.md) · [Identity Columns](../data-definition/identity-columns.md)
- [PostgreSQL – Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html)
