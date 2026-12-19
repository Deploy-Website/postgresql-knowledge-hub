# DELETE

`DELETE` xóa các dòng thỏa điều kiện. Với tác vụ dọn giỏ hàng, cần phân biệt giỏ đã hết hạn với giỏ đã chuyển thành đơn và giới hạn số dòng xử lý mỗi lần.

## Xem trước phạm vi xóa

Giả sử ngày chốt là 01/04/2026. Chỉ xóa giỏ chưa thanh toán có ngày hết hạn **trước** ngày chốt.

```sql
BEGIN;
CREATE TEMP TABLE carts (
    id integer PRIMARY KEY,
    expires_on date NOT NULL,
    checked_out boolean NOT NULL DEFAULT false
);
INSERT INTO carts VALUES
    (1, '2026-03-15', false), (2, '2026-03-15', false),
    (3, '2026-03-16', true),  (4, '2026-03-20', false),
    (5, '2026-04-01', false);

SELECT id FROM carts
WHERE NOT checked_out AND expires_on < DATE '2026-04-01'
ORDER BY expires_on, id;
```

Danh sách ứng viên gồm 1, 2 và 4. Câu `SELECT` này chỉ để kiểm tra, không giữ chỗ các dòng cho lệnh xóa sau đó.

## Xóa theo lô bằng DELETE USING

PostgreSQL không hỗ trợ `DELETE ... LIMIT` trực tiếp. Dùng CTE chọn khóa chính của tối đa hai giỏ cũ nhất. `USING` đưa danh sách khóa vào lệnh xóa.

```sql
WITH batch AS (
    SELECT id FROM carts
    WHERE NOT checked_out AND expires_on < DATE '2026-04-01'
    ORDER BY expires_on, id
    LIMIT 2
    FOR UPDATE SKIP LOCKED
)
DELETE FROM carts AS c
USING batch AS b
WHERE c.id = b.id
RETURNING c.id;

SELECT id FROM carts ORDER BY id;
ROLLBACK;
```

Trong phiên thử nghiệm, lệnh xóa trả về tập mã 1 và 2, không đảm bảo thứ tự. Giỏ 3 đã thanh toán, giỏ 4 chờ lô tiếp theo và giỏ 5 nằm đúng ngày chốt.

## Lưu ý vận hành

- Khi áp dụng cho bảng dùng chung, `FOR UPDATE` khóa các dòng được chọn. `SKIP LOCKED` bỏ qua dòng đang bị khóa nên lô rỗng chưa chứng minh đã dọn hết. Kiểm tra lại sau khi các worker kết thúc. Commit mỗi lô riêng nếu muốn giải phóng khóa giữa các lô.
- Kiểm tra khóa ngoại trước khi chạy. `ON DELETE CASCADE` có thể xóa thêm dòng con ngoài giới hạn của lô ở bảng cha.
- Thiếu `WHERE` trong `DELETE FROM carts` sẽ xóa toàn bộ dòng mà lệnh có thể truy cập. `TRUNCATE` không hỗ trợ bộ lọc và có cơ chế khóa khác.
- Dòng đã xóa có thể còn chiếm chỗ cho đến khi `VACUUM` thu hồi vùng có thể tái sử dụng. File trên đĩa thường không thu nhỏ tương ứng ngay sau `DELETE`.

## Liên quan

- [CTEs](ctes-recursive-ctes.md) · [Constraints](../data-definition/constraints.md)
- [PostgreSQL – DELETE](https://www.postgresql.org/docs/current/sql-delete.html) · [SELECT và khóa dòng](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL – Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
