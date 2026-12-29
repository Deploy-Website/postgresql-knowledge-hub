# VACUUM & ANALYZE

`VACUUM` dọn các dead tuples để tái sử dụng dung lượng và hỗ trợ duy trì sức khỏe lưu trữ; `ANALYZE` cập nhật thống kê phục vụ query planner.

## Thao tác

```sql
VACUUM (VERBOSE, ANALYZE) orders;
```

## Tình huống thực tế

Sau batch `UPDATE`/`DELETE` lớn, hãy kiểm tra autovacuum, tỉ lệ dead tuples và hiệu năng truy vấn. Không mặc định chạy `VACUUM FULL` vì lệnh này khóa bảng mạnh và cần thêm dung lượng lưu trữ.

## Đo trước và sau khi dọn
Trên phiên lab mới, tạo bảng tạm để tránh phụ thuộc vào autovacuum. Chạy từng câu ở autocommit vì VACUUM không chạy trong transaction block.

```sql
CREATE TEMP TABLE vacuum_lab AS
SELECT i, repeat('x',100) AS payload FROM generate_series(1,20000) i;
DELETE FROM vacuum_lab WHERE i % 2 = 0;
SELECT pg_relation_size('vacuum_lab');
VACUUM (VERBOSE, ANALYZE) vacuum_lab;
SELECT pg_relation_size('vacuum_lab'), count(*) FROM vacuum_lab;
```

Còn 10000 hàng. Các hàng bị xóa nằm xen kẽ nên phần cuối file có thể vẫn chứa hàng sống. VACUUM thường giải phóng chỗ bên trong trang để ghi mới dù file trên đĩa chưa giảm. Đọc VERBOSE để xem bao nhiêu tuple đã dọn.

Bảng tạm do chính phiên sở hữu bảo trì. Với bảng ứng dụng, xem [autovacuum](server-administration/routine-database-maintenance/autovacuum.md) và kiểm tra snapshot lâu trước khi tăng tần suất dọn.

## Phân biệt thiếu thống kê với thiếu dung lượng tái sử dụng

Sau batch, xem biến động trên từng bảng thường. Dùng thời gian của cả thao tác tự động và thủ công. Các bộ đếm là ước lượng, có thể cập nhật chậm sau khi transaction kết thúc.

```sql
SELECT relname, n_dead_tup, n_mod_since_analyze,
       last_vacuum, last_autovacuum, last_analyze, last_autoanalyze
FROM pg_stat_user_tables ORDER BY n_mod_since_analyze DESC LIMIT 10;
```

Nếu plan ước lượng sai sau khi nhập dữ liệu nhưng ít phiên bản chết, chạy ANALYZE trên đúng bảng lab và so plan. Nếu n_dead_tup cao sau UPDATE, kiểm tra vacuum đang chạy và snapshot cũ. Với bảng partition, xem cả parent khi thống kê ở cấp parent đã lỗi thời.

Không chạy VACUUM FULL theo lịch chỉ vì file chưa giảm. Đo nhu cầu thu hồi dung lượng thật, khoảng khóa độc quyền và chỗ trống cho bản ghi lại. Với bảng cập nhật liên tục, tái sử dụng chỗ cũ có thể phù hợp hơn.

Tham khảo: [Routine VACUUM](https://www.postgresql.org/docs/current/routine-vacuuming.html), [VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html).
