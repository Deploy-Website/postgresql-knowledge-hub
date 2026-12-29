# Routine Reindexing

REINDEX dựng lại index từ bảng. Trước khi chọn lịch, xác định index tăng bất thường so với số hàng và loại trừ thay đổi dữ liệu hợp lệ.

## Thực hành SQL

```sql
SELECT schemaname, relname, indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size, idx_scan
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC
LIMIT 10;
```

## Đọc kết quả

Theo dõi cùng index sau một chu kỳ ghi và VACUUM. Nếu có bằng chứng bloat và đủ chỗ cho bản mới, thử REINDEX INDEX CONCURRENTLY public.orders_idx trên bản sao có index đó, chạy ngoài transaction.

## Theo dõi thao tác đang chạy

Mở phiên thứ hai trong lúc REINDEX ở lab. Xem phase trước khi diễn giải bộ đếm vì mỗi giai đoạn có đơn vị tiến độ riêng.

```sql
SELECT pid, command, phase, blocks_done, blocks_total, lockers_done, lockers_total, current_locker_pid
FROM pg_stat_progress_create_index;
```

Trong pha chờ, tra current_locker_pid ở pg_stat_activity. Không dùng tỷ lệ blocks_done trên blocks_total làm phần trăm của toàn bộ thao tác vì có thể còn pha chờ transaction cũ.

## Kiểm tra sau khi dựng lại index

Trước và sau bảo trì, lưu kích thước và trạng thái index theo tên. Thay public.orders_idx bằng index thực. Dùng to_regclass để nhận kết quả rỗng thay vì lỗi khi tên không tồn tại.

```sql
SELECT indexrelid::regclass, indisvalid, indisready, indisunique,
       pg_relation_size(indexrelid) AS bytes
FROM pg_index WHERE indexrelid=to_regclass('public.orders_idx');
```

indisvalid thể hiện index có thể dùng cho truy vấn, indisready thể hiện index đã nhận thay đổi khi ghi. Kiểm tra cả hai và chạy EXPLAIN với điều kiện truy vấn thật. Nếu kích thước giảm nhưng latency không đổi, ghi nhận lợi ích chính là dung lượng.

Nếu gặp index có hậu tố ccnew hoặc ccold sau lần chạy lỗi, kiểm tra pg_constraint.conindid và trạng thái tiến trình trước khi dọn. Không quyết định xóa chỉ theo tên vì index có thể đang phục vụ ràng buộc.

!!! warning "Lưu ý khi áp dụng"

    CONCURRENTLY vẫn cần khóa ngắn và có thể chờ snapshot cũ. Theo dõi pg_stat_progress_create_index, dung lượng và index invalid sau lỗi. idx_scan thấp không đủ lý do bỏ index UNIQUE.

## Liên quan

- [Routine Database Maintenance Tasks](index.md)
- [PostgreSQL Manual · Routine Reindexing](https://www.postgresql.org/docs/current/sql-reindex.html)
