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

## Phân loại lỗi trước khi sửa dữ liệu

Giả sử log báo duplicate key trên lab_orders_pkey với id 1. Tạm ngừng luồng ghi cục bộ vào bảng subscriber và chạy cùng phép đọc ở hai đầu. Lưu bản ghi xung đột vào nơi bảo mật cùng thời điểm và mã sự cố.

```sql
SELECT current_database(), inet_server_addr(), id, amount
FROM public.lab_orders WHERE id=1;
```

Nếu subscriber có dữ liệu nghiệp vụ riêng, không xóa hàng chỉ để worker chạy tiếp. Thống nhất nguồn đúng, kiểm tra FK, trigger và các bảng khác thuộc cùng giao dịch. Khi đã sửa theo quy trình, theo dõi worker thử lại và kiểm tra kết quả cuối ở hai đầu.

Bộ đếm lỗi tích lũy sẽ không tự về 0 khi hết lỗi. Theo dõi delta, trạng thái worker, LSN và WAL giữ lại. Xác minh nguyên nhân ghi chéo đã được loại bỏ trước khi đóng sự cố.

!!! warning "Lưu ý khi áp dụng"

    Bỏ qua một transaction có thể loại cả thay đổi hợp lệ ở bảng khác. Sau sửa, xác nhận worker tiến tiếp và WAL giữ bởi slot trên publisher giảm.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Logical Replication Conflicts](https://www.postgresql.org/docs/current/logical-replication-conflicts.html)
