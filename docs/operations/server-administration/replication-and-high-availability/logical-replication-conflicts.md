# Logical Replication Conflicts

Lỗi duplicate key có thể dừng apply khi subscriber đã có bản ghi cùng khóa do ghi cục bộ. Mỗi lần thử lại có thể gặp cùng giao dịch nguồn.

## Thực hành SQL

```sql
SELECT subname, apply_error_count, sync_error_count, stats_reset
FROM pg_stat_subscription_stats;
SELECT subname, pid, received_lsn, latest_end_lsn
FROM pg_stat_subscription;
```

## Đọc kết quả

Trên subscriber PostgreSQL 15 trở lên, phân biệt lỗi sao chép ban đầu với lỗi apply. Dùng log để lấy relation, constraint và khóa. So hai bản ghi, lưu bản xung đột, xác định nguồn đúng rồi sửa dữ liệu theo quy trình đối soát.

## Kiểm tra tác động lên publisher

Trong khi subscriber gặp xung đột, theo dõi WAL phải giữ trên máy phát để dự báo rủi ro dung lượng.

```sql
SELECT slot_name, active, confirmed_flush_lsn, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS retained_bytes
FROM pg_replication_slots
WHERE slot_type='logical';
```

So các mẫu sau khi sửa xung đột. confirmed_flush_lsn tiến cho thấy consumer xác nhận thêm dữ liệu. restart_lsn có thể tiến muộn hơn. Không cộng retained_bytes của các slot vì chúng có thể cùng giữ một dải WAL.

!!! warning "Lưu ý khi áp dụng"

    Bỏ qua một transaction có thể loại cả thay đổi hợp lệ ở bảng khác. Sau sửa, xác nhận worker tiến tiếp và WAL giữ bởi slot trên publisher giảm.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Logical Replication Conflicts](https://www.postgresql.org/docs/current/logical-replication-conflicts.html)
