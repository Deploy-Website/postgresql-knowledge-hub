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

## Tạo mốc khôi phục không phụ thuộc đồng hồ

Trong lab đã có base backup hoàn thành và archive đang hoạt động, dùng restore point có tên duy nhất để đánh dấu ngay trước thao tác sai. Chạy từng lệnh dưới bằng tài khoản được phép, bật autocommit và chỉ dùng bảng thử mới.

```sql
CREATE TABLE public.pitr_marker(id int PRIMARY KEY);
INSERT INTO public.pitr_marker VALUES(101);
SELECT pg_create_restore_point('before_delete_lab_01');
DELETE FROM public.pitr_marker WHERE id=101;
SELECT pg_switch_wal();
```

Xác nhận đoạn WAL chứa mốc đã vào kho. Trên bản sao, thay dòng recovery_target_time bằng `recovery_target_name = 'before_delete_lab_01'`. Chỉ đặt một loại target. Giữ recovery_target_action ở pause rồi khởi động như hướng dẫn trên. Khi đã pause, SELECT trên bảng phải còn id 101, trong khi nguồn lab không còn hàng đó.

Nếu bảng chưa tồn tại, kiểm tra timeline, database và log replay trước khi tiếp tục. Restore point chỉ hữu ích khi đã tạo trước sự cố. Với sự cố thật không có mốc tên, sử dụng timestamp có múi giờ hoặc LSN đã xác minh từ nhật ký.

!!! warning "Lưu ý khi áp dụng"

    Thời điểm đích dựa vào commit. Có thể mất cả giao dịch hợp lệ trong giây cuối. Nếu thiếu WAL hoặc chọn sai timeline, dừng để tìm segment và history phù hợp. Đừng promote chỉ để bỏ qua lỗi.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html)
