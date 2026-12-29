# Pagination: offset và keyset

Với dữ liệu lớn và trang nằm sâu, `OFFSET` có thể phải duyệt nhiều bản ghi trước khi trả trang hiện tại. Keyset pagination thường phù hợp hơn với chức năng “Load more”.

## Offset (đơn giản)

```sql
SELECT id, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 50 OFFSET 10000;
```

## Keyset (cursor)

```sql
SELECT id, created_at
FROM orders
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Index tham khảo:

```sql
CREATE INDEX CONCURRENTLY idx_orders_created_id
ON orders (created_at DESC, id DESC);
```

`created_at` cần được định nghĩa `NOT NULL` hoặc xử lý `NULL` rõ ràng; cột `id` đảm bảo thứ tự quyết định. Với kết quả có thể thay đổi liên tục, cả hai cách đều cần cân nhắc consistency của phân trang.

## Thử với hai đơn có cùng thời điểm

Các biến bắt đầu bằng dấu hai chấm ở trên là tham số cần gắn giá trị trong client. Ví dụ SQL độc lập sau mô phỏng trang đầu gồm hai đơn mới nhất, kết thúc tại id 4.

```sql
WITH sample(id, created_at) AS (
    VALUES (5, timestamp '2026-01-01 10:01'),
           (4, timestamp '2026-01-01 10:00'),
           (3, timestamp '2026-01-01 10:00'),
           (2, timestamp '2026-01-01 09:59')
)
SELECT * FROM sample
WHERE (created_at,id) < (timestamp '2026-01-01 10:00',4)
ORDER BY created_at DESC, id DESC
LIMIT 2;
```

Trang sau trả id 3 và 2. Nếu chỉ so sánh created_at, đơn 3 biến mất. Khi truyền cursor qua API, giữ nguyên độ chính xác timestamp và bộ lọc khách hàng. Nếu cột sắp xếp có thể đổi, một đơn vẫn có thể di chuyển giữa hai trang. Báo cáo cần ảnh chụp nhất quán nên cân nhắc transaction với snapshot ổn định và giới hạn thời gian đọc.

## Đo chi phí ở cùng một vị trí

Trong phiên lab mới, tạo 30000 dòng có thứ tự xác định. Hai câu dưới cùng lấy trang sau 20000 dòng. So số hàng mà nút dưới Limit phải duyệt.

```sql
CREATE TEMP TABLE page_lab(id int PRIMARY KEY, created_at timestamp NOT NULL);
INSERT INTO page_lab
SELECT n, timestamp '2026-01-01' + n * interval '1 second'
FROM generate_series(1,30000) n;
CREATE INDEX ON page_lab(created_at DESC,id DESC);
ANALYZE page_lab;
EXPLAIN (ANALYZE,BUFFERS)
SELECT * FROM page_lab ORDER BY created_at DESC,id DESC LIMIT 50 OFFSET 20000;
EXPLAIN (ANALYZE,BUFFERS)
SELECT * FROM page_lab
WHERE (created_at,id) < (timestamp '2026-01-01' + 10001 * interval '1 second',10001)
ORDER BY created_at DESC,id DESC LIMIT 50;
```

Hai tập kết quả bắt đầu ở id 10000 và kết thúc ở 9951. Nếu planner chọn quét index theo thứ tự, nhánh OFFSET phải đưa lên 20050 hàng. Nhánh keyset có thể bắt đầu tại khóa được truyền. Với chức năng nhảy tới trang tùy ý, cần tính chi phí tìm khóa đầu trang nếu client chưa có cursor.

Tham khảo: [LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html), [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html).
