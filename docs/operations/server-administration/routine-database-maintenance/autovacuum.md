# Autovacuum

UPDATE và DELETE để lại phiên bản hàng cũ. Autovacuum thu hồi chỗ tái sử dụng khi các snapshot không còn cần chúng. Autoanalyze cập nhật thống kê cho planner theo điều kiện riêng.

## Thực hành SQL

```sql
SELECT relname, n_live_tup, n_dead_tup, n_mod_since_analyze, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_vacuum_scale_factor;
```

## Đọc kết quả

Với ngưỡng 50, hệ số 0,2 và reltuples một triệu, mốc cơ bản cho UPDATE và DELETE là 200050. Kiểm tra reloptions từng bảng và giới hạn theo phiên bản. Khi vượt mốc, xem pg_stat_progress_vacuum và worker đang bận.

## Tìm nguyên nhân dọn không hết

Kiểm tra giao dịch có snapshot lâu và so với thời điểm hàng cũ phát sinh. Chạy bằng role đủ quyền xem phiên ứng dụng.

```sql
SELECT pid, application_name, state, age(backend_xmin) AS xmin_age, clock_timestamp()-xact_start AS duration
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY xmin_age DESC
LIMIT 10;
```

Một xmin rất cũ là tín hiệu để tra cứu thêm. Nếu không thấy phiên phù hợp, kiểm tra pg_replication_slots và pg_prepared_xacts. Chỉ kết thúc phiên sau khi đánh giá tác động nghiệp vụ.

!!! warning "Lưu ý khi áp dụng"

    Số hàng chỉ là ước lượng. Snapshot dài, slot hoặc transaction chuẩn bị có thể giữ lại hàng chết. Giảm hệ số từng bảng sau khi đo tốc độ phát sinh và tốc độ dọn.

## Liên quan

- [Routine Database Maintenance Tasks](index.md)
- [PostgreSQL Manual · Autovacuum](https://www.postgresql.org/docs/current/routine-vacuuming.html)
