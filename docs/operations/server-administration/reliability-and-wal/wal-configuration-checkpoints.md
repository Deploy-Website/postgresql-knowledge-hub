# WAL Configuration & Checkpoints

Checkpoint tạo mốc phục hồi và phát sinh ghi các dirty page. Khi tải ghi theo đợt, cần phân biệt checkpoint do thời gian với checkpoint do áp lực WAL.

## Thực hành SQL

```sql
SHOW checkpoint_timeout;
SHOW checkpoint_completion_target;
SHOW max_wal_size;
SELECT wal_records, wal_fpi, wal_bytes, stats_reset
FROM pg_stat_wal;
```

## Đọc kết quả

Lấy delta wal_bytes chia số giây. Nếu tăng 6 GiB trong 600 giây, tốc độ trung bình là 10,24 MiB/s. Đối chiếu log checkpoint với p95 ghi và số full page image sau từng mốc.

## Đếm checkpoint trên PostgreSQL 16

Lấy hai mẫu của view bên dưới. Trên PostgreSQL 17 trở lên dùng num_timed, num_requested, write_time và sync_time trong pg_stat_checkpointer.

```sql
SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time, stats_reset
FROM pg_stat_bgwriter;
```

Ví dụ tăng 2 timed và 8 requested cho thấy 8 trên 10 lần do yêu cầu. Yêu cầu có thể đến từ backup hoặc CHECKPOINT thủ công. Xem log lý do trước khi quy cho max_wal_size.

!!! warning "Lưu ý khi áp dụng"

    max_wal_size là ngưỡng mềm. Slot chậm và lỗi archive có thể giữ WAL lâu hơn. Tăng khoảng cách checkpoint có thể kéo dài crash recovery, cần đo cả thời gian phục hồi.

## Liên quan

- [Reliability and the Write-Ahead Log](index.md)
- [PostgreSQL Manual · WAL Configuration & Checkpoints](https://www.postgresql.org/docs/current/wal-configuration.html)
