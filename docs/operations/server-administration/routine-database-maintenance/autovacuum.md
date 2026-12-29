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

## Điều chỉnh riêng bảng có tốc độ cập nhật cao

Giả sử một bảng hàng đợi có khoảng 2 triệu hàng và mục tiêu thử là kích hoạt vacuum sau khoảng 41000 hàng thay đổi do UPDATE hoặc DELETE. Trên lab, lưu reloptions ban đầu rồi đặt ngưỡng 1000 cộng hệ số 0,02.

```sql
SELECT reloptions FROM pg_class WHERE oid='public.queue_lab'::regclass;
ALTER TABLE public.queue_lab SET (
    autovacuum_vacuum_threshold=1000, autovacuum_vacuum_scale_factor=0.02
);
```

Bảng thử phải là bảng thường do tài khoản lab sở hữu. Phép tính dùng reltuples và không cam kết worker bắt đầu ngay. Theo dõi n_dead_tup, last_autovacuum, số lượt vacuum và I/O qua một chu kỳ tải. Với bảng chủ yếu INSERT cần kiểm tra ngưỡng insert riêng.

Nếu hai tùy chọn trước đó chưa được đặt, hoàn nguyên bằng `ALTER TABLE public.queue_lab RESET (autovacuum_vacuum_threshold, autovacuum_vacuum_scale_factor);`. Nếu đã có giá trị riêng, khôi phục đúng hai giá trị cũ. Theo dõi thời gian chờ khóa của DDL.

!!! warning "Lưu ý khi áp dụng"

    Số hàng chỉ là ước lượng. Snapshot dài, slot hoặc transaction chuẩn bị có thể giữ lại hàng chết. Giảm hệ số từng bảng sau khi đo tốc độ phát sinh và tốc độ dọn.

## Liên quan

- [Routine Database Maintenance Tasks](index.md)
- [PostgreSQL Manual · Autovacuum](https://www.postgresql.org/docs/current/routine-vacuuming.html)
