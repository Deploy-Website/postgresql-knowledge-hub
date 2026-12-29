# Guide

Lộ trình đề xuất: làm quen với `psql`, cách PostgreSQL thực thi SQL, sau đó tìm hiểu index, execution plan và tối ưu truy vấn.

## Nội dung

- [Kết nối bằng psql](getting-started/psql.md)
- [Cài PostgreSQL với Docker](getting-started/docker.md)
- [SELECT, JOIN và lọc dữ liệu](sql/queries.md)
- [Transaction và MVCC](sql/transactions.md)
- [Đọc EXPLAIN ANALYZE](performance/explain.md)
- [Thiết kế index](performance/indexes.md)

## Bài tập đầu tiên trong psql
Mở một phiên trên database học tập. Dùng bảng tạm để thử luồng nhận đơn, lấy mã vừa tạo và xem kế hoạch đọc dữ liệu.

```sql
CREATE TEMP TABLE orders_lab(
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount integer NOT NULL CHECK (amount > 0)
);
INSERT INTO orders_lab(amount) VALUES (120), (80) RETURNING id;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders_lab WHERE id = 1;
```

Hai đơn có mã 1 và 2. Với hai hàng, Seq Scan vẫn có thể hợp lý. Chạy lại sau khi nạp thêm dữ liệu và ANALYZE để xem lựa chọn của planner. Đóng phiên sẽ xóa bảng thử.

Nếu chưa có server, bắt đầu từ [Getting Started](getting-started/index.md). Khi đã đọc được plan, chuyển sang [lộ trình thực hành](../best-practices/index.md).
