# Continuous Archiving

Continuous archiving chuyển từng WAL segment hoàn tất sang kho bền vững. Kết hợp với base backup để phát lại thay đổi tới một thời điểm sau khi backup kết thúc.

## Thực hành SQL

```sql
SHOW archive_mode;
SHOW archive_command;
SELECT archived_count, last_archived_wal, last_archived_time, failed_count, last_failed_wal, last_failed_time, stats_reset
FROM pg_stat_archiver;
```

## Đọc kết quả

Nếu failed_count tăng giữa hai mẫu, đối chiếu log, quyền ghi và dung lượng kho. Nếu không có lỗi nhưng lần archive cuối đã lâu, kiểm tra tốc độ sinh WAL và archive_library trước khi kết luận gián đoạn.

## Ước lượng khoảng trống khi kho bị lỗi

Lấy hai mẫu trên primary cách nhau một phút trong hai transaction riêng. Chỉ so khi stats_reset giữ nguyên.

```sql
SELECT clock_timestamp(), wal_bytes, stats_reset
FROM pg_stat_wal;
```

Nếu WAL tăng 600 MiB mỗi phút và đĩa còn 18 GiB, khoảng thời gian lý thuyết là 30,72 phút khi không giải phóng được WAL. Trừ dự phòng cho tăng tải và dữ liệu khác trên cùng volume. Không xóa segment thủ công.

!!! warning "Lưu ý khi áp dụng"

    Lệnh archive chỉ được báo thành công khi file đã lưu bền vững. Phải xử lý lần gửi lại cùng nội dung và từ chối ghi đè file khác nội dung. Archive kẹt có thể làm đầy pg_wal.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Continuous Archiving](https://www.postgresql.org/docs/current/continuous-archiving.html)
