# Write-Ahead Log Configuration

Disk chứa `pg_wal` tăng sau khi triển khai job đồng bộ. Hãy tách **tốc độ sinh WAL** khỏi **lượng WAL phải giữ** trước khi tăng `max_wal_size`.

## Ba quyết định độc lập

| Câu hỏi | Tham số hoặc nguồn quan sát | Ý nghĩa vận hành |
| --- | --- | --- |
| Sinh bao nhiêu WAL? | `pg_stat_wal`, `EXPLAIN (WAL)`, `full_page_writes`, `wal_compression` | DML, index và full-page image đều có chi phí |
| Khi nào cần checkpoint? | `checkpoint_timeout`, `max_wal_size`, `checkpoint_completion_target` | Cân bằng I/O ghi, dung lượng và thời gian redo |
| Khi nào có thể tái sử dụng segment? | Archive, replication slot, `wal_keep_size`, `min_wal_size` | Segment cũ có thể vẫn cần cho bên tiêu thụ |

WAL ghi thông tin phục hồi trước khi data page tương ứng được ghi bền xuống đĩa. Sau checkpoint, lần sửa đầu tiên của một page có thể sinh full-page image. Checkpoint dày hơn có thể làm tăng lượng image. `wal_compression` nén image với chi phí CPU, không nén toàn bộ luồng bản ghi.

## Lab — Đồng bộ dữ liệu không thay đổi

Chạy trên primary lab, dùng bảng thường để phát sinh WAL. `EXPLAIN ANALYZE` thực hiện lệnh ghi. Rollback dọn bảng nhưng WAL đã phát sinh vẫn tồn tại.

```sql
BEGIN;
CREATE TABLE public.ops_wal (id int PRIMARY KEY, note text);
EXPLAIN (ANALYZE, WAL, BUFFERS, TIMING OFF)
INSERT INTO public.ops_wal SELECT i, repeat('a', 80)
FROM generate_series(1, 10000) AS g(i);
EXPLAIN (ANALYZE, WAL, BUFFERS, TIMING OFF)
UPDATE public.ops_wal SET note = repeat('a', 80);
EXPLAIN (ANALYZE, WAL, BUFFERS, TIMING OFF)
UPDATE public.ops_wal SET note = repeat('a', 80)
WHERE note IS DISTINCT FROM repeat('a', 80);
ROLLBACK;
```

| Thao tác | Dòng đưa vào node ghi | WAL records | WAL bytes |
| --- | ---: | ---: | ---: |
| Insert ban đầu | 10.000 | 20.029 | 2.068.901 |
| Gán lại cùng giá trị | 10.000 | 30.135 | 2.893.984 |
| Chỉ cập nhật khi khác | 0 | Không có dòng WAL trong plan | Không ghi nhận |

Đây là một lần đo 16.15. Đọc số dòng ở node con của `Update`, vì node ghi không có `RETURNING` có thể báo 0 dòng trả về. Câu cuối vẫn quét bảng và loại 10.000 dòng. `IS DISTINCT FROM` so sánh an toàn khi có `NULL`. Kiểm tra trigger theo dòng, audit, `updated_at` và số dòng ứng dụng mong đợi trước khi bỏ thao tác ghi.

## Runbook khi pg_wal chiếm đĩa

Chạy trên primary bằng tài khoản giám sát đủ quyền. Lấy hai mẫu cách nhau 60 giây trong autocommit và giữ thời điểm thực tế.

```sql
SELECT clock_timestamp(), wal_records, wal_fpi, wal_bytes, stats_reset
FROM pg_stat_wal;

SELECT archived_count, failed_count, last_archived_wal,
       last_archived_time, last_failed_wal, last_failed_time, stats_reset
FROM pg_stat_archiver;

SELECT slot_name, slot_type, active, wal_status, restart_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS distance
FROM pg_replication_slots ORDER BY restart_lsn NULLS LAST;
```

1. **Bảo vệ dung lượng.** Xem dung lượng trống của filesystem thực chứa `pg_wal`, kể cả symlink. Nếu còn 12 GiB và mức sử dụng thực tăng 2 GiB mỗi 10 phút, dự báo tuyến tính còn 60 phút. Ưu tiên mở rộng đĩa hoặc giảm job ghi trước khi chạm trần.
2. **Đo tốc độ sinh.** Nếu mốc reset không đổi, lấy chênh lệch `wal_bytes` chia số giây. Tăng 600 MiB trong 60 giây là 10 MiB/s. Đây không phải tốc độ tăng dung lượng đĩa, vì segment có thể được tái sử dụng.
3. **Tìm nguyên nhân giữ lại.** Nếu số lỗi archive tăng, kiểm tra log, quyền và đích lưu trữ. Nếu khoảng cách tới `restart_lsn` tăng, xác minh consumer và tốc độ bắt kịp. Các slot có thể giữ cùng segment, không cộng khoảng cách. `NULL` có thể do slot chưa dự trữ WAL.
4. **Xác minh phục hồi.** Theo dõi archive thành công trở lại, khoảng cách slot và dung lượng qua các checkpoint. Thư mục có thể duy trì kích thước khi server tái sử dụng file.

!!! danger "max_wal_size là ngưỡng mềm"
    Không xóa file trong `pg_wal`, không tắt `fsync` hoặc `full_page_writes` để giải phóng đĩa. Không drop slot chỉ vì `active = false`. Giới hạn `max_slot_wal_keep_size` có thể làm mất WAL consumer cần và buộc tạo lại replica hoặc đồng bộ lại dữ liệu.

## Câu hỏi phỏng vấn

??? question "Tăng max_wal_size có giải quyết archive bị lỗi quyền ghi?"
    Không. Có thể làm thay đổi tần suất checkpoint. Cần khôi phục đường archive, kiểm tra backlog và thử khả năng restore từ chuỗi WAL.

??? question "Replica đang kết nối, slot active có đảm bảo WAL không tích tụ?"
    Không. Consumer đang đọc vẫn có thể chậm hơn primary. Theo dõi xu hướng `restart_lsn`, tình trạng slot và các transaction dài liên quan đến logical decoding.

## Liên quan

- [PostgreSQL – WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html) · [WAL settings](https://www.postgresql.org/docs/16/runtime-config-wal.html) · [Replication slots](https://www.postgresql.org/docs/current/view-pg-replication-slots.html)
- [Cơ chế WAL](../../high-level-database-concepts/co-che-write-ahead-log-wal.md) · [Logging](logging.md)
