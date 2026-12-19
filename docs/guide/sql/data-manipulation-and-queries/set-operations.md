# Set Operations

Phép toán tập hợp so sánh hoặc gộp các dòng của hai kết quả truy vấn. Khi đối soát đơn hàng, cần quyết định có giữ số lần xuất hiện của mỗi mã hay chỉ xét mã có mặt.

## Chọn phép toán

Giả sử một dòng xuất hiện `m` lần bên trái và `n` lần bên phải.

| Phép toán | Mặc định, loại dòng trùng | Khi có `ALL` |
| --- | --- | --- |
| `UNION` | Có ở ít nhất một bên | `m + n` lần |
| `INTERSECT` | Có ở cả hai bên | `min(m, n)` lần |
| `EXCEPT` | Có ở trái nhưng vắng ở phải | `max(m - n, 0)` lần |

Hai truy vấn phải trả cùng số cột và kiểu dữ liệu tương thích theo **vị trí**. PostgreSQL so sánh cả dòng được chọn. Nếu thêm cột nguồn với hai giá trị khác nhau, cùng mã đơn cũng trở thành hai dòng khác nhau.

## Ví dụ đối soát đơn với kho

Ứng dụng xuất danh sách đơn và kho xuất danh sách đã tiếp nhận. Cả hai nguồn đều có mã lặp.

```sql
BEGIN;
CREATE TEMP TABLE app_export (id integer NOT NULL);
CREATE TEMP TABLE warehouse_export (id integer NOT NULL);
INSERT INTO app_export VALUES (1), (1), (2), (3);
INSERT INTO warehouse_export VALUES (1), (2), (2), (4);

SELECT id FROM app_export
UNION
SELECT id FROM warehouse_export
ORDER BY id;

SELECT id FROM app_export
INTERSECT
SELECT id FROM warehouse_export
ORDER BY id;
```

Danh sách hợp nhất gồm 1, 2, 3, 4. Phần giao gồm 1 và 2. Nếu dùng `UNION ALL`, kết quả hợp nhất có 8 dòng, giữ cả những lần lặp.

### Phân biệt thiếu mã và thiếu lượt

```sql
SELECT id FROM app_export
EXCEPT
SELECT id FROM warehouse_export
ORDER BY id;

SELECT id FROM app_export
EXCEPT ALL
SELECT id FROM warehouse_export
ORDER BY id;
```

`EXCEPT` chỉ trả 3 vì kho chưa nhận mã này. `EXCEPT ALL` trả 1 và 3 vì ứng dụng còn dư một lượt mã 1 so với kho. Chưa thể kết luận kho làm mất lượt đó nếu chưa kiểm tra lỗi xuất trùng ở nguồn.

### Đối soát hai chiều

```sql
SELECT 'app' AS source, id FROM (
    SELECT id FROM app_export EXCEPT ALL SELECT id FROM warehouse_export
) AS a
UNION ALL
SELECT 'warehouse', id FROM (
    SELECT id FROM warehouse_export EXCEPT ALL SELECT id FROM app_export
) AS w
ORDER BY source, id;
ROLLBACK;
```

Kết quả phía ứng dụng dư 1 và 3, phía kho dư 2 và 4. Đặt nhãn nguồn sau khi so sánh để cột nhãn không làm sai phép trừ.

!!! note "Thứ tự và dấu ngoặc"
    `INTERSECT` có độ ưu tiên cao hơn `UNION` và `EXCEPT`. Hai phép sau kết hợp từ trái sang phải. Dùng ngoặc nếu muốn áp dụng `ORDER BY` hoặc `LIMIT` riêng cho một nhánh. Muốn bảo đảm thứ tự kết quả cuối, đặt `ORDER BY` ở cuối toàn bộ truy vấn.

## Liên quan

- [Table Expressions và LATERAL](table-expressions-lateral.md) · [Subqueries](subqueries.md)
- [PostgreSQL – Combining Queries](https://www.postgresql.org/docs/current/queries-union.html)
