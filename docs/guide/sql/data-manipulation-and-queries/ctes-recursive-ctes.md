# CTEs & Recursive CTEs

Common Table Expression (CTE) đặt tên cho kết quả trung gian trong phạm vi một câu lệnh. Dùng `WITH` để tách các bước tính toán và `WITH RECURSIVE` khi bước tiếp theo cần kết quả của bước trước.

## Ví dụ phát hiện danh mục gốc

Một danh mục có thể có một danh mục cha. Khóa ngoại đảm bảo cha tồn tại nhưng vẫn cho phép tạo chu trình.

```sql
BEGIN;
CREATE TEMP TABLE categories (
    id integer PRIMARY KEY,
    label text NOT NULL,
    parent_id integer REFERENCES categories(id)
);
INSERT INTO categories VALUES
    (1, 'Điện tử', NULL), (2, 'Máy tính', 1),
    (3, 'Laptop', 2), (4, 'Âm thanh', 1);

WITH roots AS (
    SELECT id, label FROM categories WHERE parent_id IS NULL
)
SELECT r.label, count(c.id) AS direct_children
FROM roots AS r
LEFT JOIN categories AS c ON c.parent_id = r.id
GROUP BY r.id, r.label;
```

Điện tử có 2 con trực tiếp. Laptop là con của Máy tính nên chưa được tính.

## Duyệt toàn bộ nhánh

Phần khởi đầu chọn nút 1 ở độ sâu 0. Sau `UNION ALL`, phần đệ quy tìm con của các dòng thuộc vòng trước. PostgreSQL lặp cho đến khi không còn dòng mới.

```sql
WITH RECURSIVE tree AS (
    SELECT id, label, 0 AS depth, ARRAY[id] AS path
    FROM categories WHERE id = 1
    UNION ALL
    SELECT c.id, c.label, t.depth + 1, t.path || c.id
    FROM categories AS c
    JOIN tree AS t ON c.parent_id = t.id
    WHERE NOT (c.id = ANY(t.path))
)
SELECT label, depth, path FROM tree ORDER BY path;
```

| Danh mục | Độ sâu | Đường đi |
| --- | ---: | --- |
| Điện tử | 0 | `{1}` |
| Máy tính | 1 | `{1,2}` |
| Laptop | 2 | `{1,2,3}` |
| Âm thanh | 1 | `{1,4}` |

`path` lưu các mã đã đi qua trên từng nhánh. Điều kiện `ANY` chặn việc quay lại một mã trên nhánh đó. `ORDER BY path` sắp xếp kết quả theo chiều sâu, không quy định thứ tự thực thi.

## Tìm vòng lặp bằng CYCLE

Mô phỏng lỗi gán Điện tử làm con của Laptop. Chọn đích danh nút 1 vì sau thay đổi, cả nhánh này không còn nút có `parent_id IS NULL`.

```sql
UPDATE categories SET parent_id = 3 WHERE id = 1;

WITH RECURSIVE walk(id, label, depth) AS (
    SELECT id, label, 0 FROM categories WHERE id = 1
    UNION ALL
    SELECT c.id, c.label, w.depth + 1
    FROM categories AS c JOIN walk AS w ON c.parent_id = w.id
) CYCLE id SET is_cycle USING visited
SELECT id, label, depth FROM walk WHERE is_cycle;
ROLLBACK;
```

Kết quả là Điện tử ở độ sâu 3 do đường đi `1 → 2 → 3 → 1`. `CYCLE` đánh dấu dòng lặp và dừng mở rộng từ dòng đó. Chỉ đổi `UNION ALL` sang `UNION` không đủ khi `depth` thay đổi khiến dòng vẫn khác nhau.

## Lưu ý về kế hoạch thực thi

- Với CTE đọc không đệ quy, không có tác dụng phụ và chỉ được tham chiếu một lần, PostgreSQL thường gộp CTE vào truy vấn ngoài. Khi tham chiếu nhiều lần, mặc định thường tính riêng một lần.
- `MATERIALIZED` buộc tính riêng. `NOT MATERIALIZED` cho phép gộp khi đủ điều kiện để đẩy bộ lọc xuống, nhưng có thể lặp lại phép tính. So sánh bằng `EXPLAIN` trước khi chọn.
- Với CTE ghi dữ liệu, truyền kết quả giữa các bước qua `RETURNING`. Các bước dùng chung snapshot và không có thứ tự thực thi được bảo đảm. Tránh sửa cùng một dòng hai lần trong một câu lệnh.

## Liên quan

- [RETURNING](returning.md) · [Set Operations](set-operations.md)
- [PostgreSQL – WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
