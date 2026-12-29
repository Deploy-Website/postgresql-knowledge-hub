# Point-in-Time Recovery (PITR)

Giả sử thao tác xóa commit lúc 10 giờ 15 theo UTC+7. Chọn base backup đã kết thúc trước 10 giờ 14 phút 59 giây và tập WAL liên tục tới sau mốc đó. Phục hồi toàn cluster trên máy cách ly.

## Cấu hình phục hồi

```ini
restore_command = 'cp /lab/archive/%f %p'
recovery_target_time = '2026-01-15 10:14:59+07'
recovery_target_action = 'pause'
hot_standby = on
```

## Đọc kết quả

Đây là cấu hình Linux cho kho WAL dạng file thô. Sau khi giải nén backup, bỏ cấu hình standby cũ trên bản sao, tạo recovery.signal trong PGDATA, đặt cổng riêng rồi khởi động. Đọc log để xác nhận đạt target và pause trước khi xuất bảng cần cứu.

## Kiểm tra trước khi kết thúc recovery

```sql
SELECT pg_is_in_recovery(), pg_last_xact_replay_timestamp(),
       pg_get_wal_replay_pause_state();
```

Chờ trạng thái paused và kiểm tra khóa đơn hàng đã biết. Timestamp cuối có thể sớm hơn target khi không có giao dịch ở khoảng giữa. Xuất dữ liệu cần thiết trước khi cho replay tiếp vì thao tác resume ở đích có thể kết thúc recovery.

!!! warning "Lưu ý khi áp dụng"

    Thời điểm đích dựa vào commit. Có thể mất cả giao dịch hợp lệ trong giây cuối. Nếu thiếu WAL hoặc chọn sai timeline, dừng để tìm segment và history phù hợp. Đừng promote chỉ để bỏ qua lỗi.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html)
