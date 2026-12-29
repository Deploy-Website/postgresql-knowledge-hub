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

## Bật archive trong lab và kiểm tra đường truyền

Dùng Linux với thư mục /lab/archive trên volume độc lập, thuộc user dịch vụ và chỉ dành cho cluster thử. Đây là mẫu tối giản để quan sát segment mới. Đặt cấu hình sau trong postgresql.conf khi wal_level là replica hoặc logical.

```ini
archive_mode = on
archive_command = 'test ! -f /lab/archive/%f && cp %p /lab/archive/%f'
```

Khởi động lại instance thử để nhận archive_mode. Sau một lần ghi lên bảng thường, dùng role được phép chạy `SELECT pg_walfile_name(pg_current_wal_insert_lsn());` rồi `SELECT pg_switch_wal();`. Chờ file đã ghi nhận xuất hiện ở kho và đối chiếu pg_stat_archiver. Khi không có hoạt động WAL mới, pg_switch_wal có thể không tạo segment mới.

Mẫu cp từ chối mọi file đã tồn tại, kể cả trường hợp gửi lại cùng nội dung và có thể để lại bản sao dở khi gián đoạn. Trên production dùng cơ chế archive có kiểm tra nội dung, ghi bền vững và retry an toàn. Diễn tập đọc lại từ một máy khác bằng chính quyền của tiến trình restore.

!!! warning "Lưu ý khi áp dụng"

    Lệnh archive chỉ được báo thành công khi file đã lưu bền vững. Phải xử lý lần gửi lại cùng nội dung và từ chối ghi đè file khác nội dung. Archive kẹt có thể làm đầy pg_wal.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Continuous Archiving](https://www.postgresql.org/docs/current/continuous-archiving.html)
