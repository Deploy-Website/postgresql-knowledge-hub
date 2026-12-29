# Built-in Index Access Methods

Chọn access method theo toán tử truy vấn. B-tree hỗ trợ khoảng và thứ tự, GIN lập danh sách hàng cho từng phần tử, BRIN tóm tắt dải block có tương quan với dữ liệu.

## Thực hành SQL

```sql
CREATE TEMP TABLE events AS SELECT n AS id, ARRAY[n%100] AS tags
FROM generate_series(1,20000) n;
CREATE INDEX ON events USING gin(tags);
ANALYZE events;
EXPLAIN (ANALYZE,BUFFERS) SELECT *
FROM events
WHERE tags @> ARRAY[7];
```

## Đọc kết quả

Có 200 hàng khớp. Tìm Bitmap Index Scan và Recheck Cond nếu planner chọn GIN. Thử đổi điều kiện thành id BETWEEN 10 AND 20 rồi thêm B-tree trên id để so sánh.

## Đo chi phí lưu trữ

Giữ bảng events của ví dụ. Thêm B-tree trên id, kiểm tra khả năng trả dữ liệu đúng thứ tự và kích thước từng index.

```sql
CREATE INDEX events_id_lab ON events(id);
EXPLAIN (ANALYZE, BUFFERS) SELECT id
FROM events
WHERE id>=100
ORDER BY id
LIMIT 20;
SELECT indexrelid::regclass, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_index
WHERE indrelid='events'::regclass;
```

Nếu thấy Index Only Scan, đọc Heap Fetches để biết có bao nhiêu lần vẫn phải tra heap. Chạy VACUUM events ngoài transaction ở lab rồi so lại. Không suy luận hiệu quả chỉ từ tên nút.

## Thử BRIN với dữ liệu có thứ tự

Bảng events được tạo theo id tăng dần. Thêm chỉ mục BRIN chia khoảng 8 trang cho lab. Kiểm tra trên bảng chưa có B-tree thứ hai cạnh tranh bằng cách dùng bản sao độc lập.

```sql
CREATE TEMP TABLE event_history AS SELECT id FROM events ORDER BY id;
CREATE INDEX history_brin ON event_history USING brin(id)
WITH (pages_per_range=8);
ANALYZE event_history;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM event_history
WHERE id BETWEEN 9000 AND 9010;
```

BRIN lưu tóm tắt theo dải trang nên có thể trả cả trang chứa hàng không khớp. Nếu thấy Bitmap Heap Scan, đọc Rows Removed by Index Recheck và số block lossy. Với bảng nhỏ planner vẫn có thể chọn Seq Scan.

Tạo lại bản sao theo ORDER BY random() ở một phiên khác và so correlation trong pg_stats. Khi mỗi dải chứa gần đủ min và max, BRIN khó loại block. Đổi pages_per_range trên lab để đo đánh đổi kích thước và độ chọn lọc.

!!! warning "Lưu ý khi áp dụng"

    Planner có thể chọn Seq Scan khi đọc phần lớn bảng. Đo cả chi phí ghi và kích thước index trước khi giữ hai index phục vụ cùng một nhóm truy vấn.

## Liên quan

- [Storage, Index Internals & Planner Statistics](index.md)
- [PostgreSQL Manual · Built-in Index Access Methods](https://www.postgresql.org/docs/current/indexes-types.html)
