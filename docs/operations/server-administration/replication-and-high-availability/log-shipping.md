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

!!! warning "Lưu ý khi áp dụng"

    Thời gian từ giao dịch cuối có thể dài khi nguồn nhàn rỗi. archive_timeout ngắn có thể làm tăng dung lượng lưu. Duy trì archive đủ lâu cho thời gian gián đoạn dự kiến.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Log Shipping](https://www.postgresql.org/docs/current/warm-standby.html)
