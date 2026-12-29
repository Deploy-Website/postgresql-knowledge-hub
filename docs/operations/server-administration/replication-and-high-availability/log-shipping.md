# Log Shipping

Log shipping chuyển các segment WAL đã hoàn tất sang kho mà standby đọc được. Với tải ghi thấp, thay đổi có thể nằm trong segment đang mở trước khi được chuyển.

## Thực hành SQL

```sql
SHOW archive_timeout;
SELECT last_archived_wal, last_archived_time
FROM pg_stat_archiver;
SELECT pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp();
```

## Đọc kết quả

Chạy hai câu đầu trên primary và câu cuối trên standby. So tên segment trong log restore với kho. Nếu file đã có nhưng replay đứng yên, kiểm tra quyền đọc, giải nén và timeline history.

## Xác nhận nguồn WAL hiện tại

Một standby dùng kết hợp archive và streaming có thể replay bình thường khi không có walreceiver. Tách tiến độ nhận qua streaming và tiến độ áp dụng.

```sql
SELECT pg_is_in_recovery(), pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();
SELECT status, sender_host, latest_end_lsn
FROM pg_stat_wal_receiver;
```

Nếu receive LSN đứng yên nhưng replay LSN tiến, standby có thể đang đọc WAL đã lưu. Kiểm tra log restored log file để xác nhận nguồn archive.

## Thiết lập standby chỉ đọc WAL từ kho

Trên máy standby riêng, chuẩn bị base backup hợp lệ, cấu hình cùng major và mount archive chỉ đọc. Ví dụ áp dụng cho WAL thô trong thư mục chia sẻ. Không đặt primary_conninfo nếu muốn kiểm tra riêng cơ chế log shipping.

```ini
restore_command = 'cp /mnt/shop-archive/%f %p'
hot_standby = on
recovery_min_apply_delay = 0
```

Tạo file trống standby.signal trong PGDATA của bản sao trước khi start. Phân biệt với recovery.signal dùng để phục hồi tới mốc rồi kết thúc. Theo dõi log cho tới khi có thể truy vấn và pg_is_in_recovery() trả true.

Ghi một hàng lên primary, commit, chuyển segment bằng pg_switch_wal() với role đủ quyền rồi xác nhận WAL xuất hiện trong kho. Nếu standby cứ đòi cùng tên file, thử quyền đọc bằng user dịch vụ. Không dùng archive_cleanup_command tùy tiện trên kho còn phục vụ PITR và các standby khác.

!!! warning "Lưu ý khi áp dụng"

    Thời gian từ giao dịch cuối có thể dài khi nguồn nhàn rỗi. archive_timeout ngắn có thể làm tăng dung lượng lưu. Duy trì archive đủ lâu cho thời gian gián đoạn dự kiến.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Log Shipping](https://www.postgresql.org/docs/current/warm-standby.html)
