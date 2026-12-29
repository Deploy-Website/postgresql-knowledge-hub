# Streaming Replication

Streaming replication truyền WAL ngay khi có dữ liệu. Tách các mốc gửi, ghi, flush và replay để tìm đoạn gây chậm trên đường từ primary đến standby.

## Thực hành SQL

```sql
SELECT application_name, state, sync_state, pg_wal_lsn_diff(pg_current_wal_lsn(),sent_lsn) AS unsent, pg_wal_lsn_diff(sent_lsn,write_lsn) AS in_flight, pg_wal_lsn_diff(write_lsn,flush_lsn) AS unflushed, pg_wal_lsn_diff(flush_lsn,replay_lsn) AS unapplied
FROM pg_stat_replication;
```

## Đọc kết quả

Chạy trên primary. Nếu unapplied tăng liên tục nhưng unflushed thấp, xem CPU và recovery conflict bên nhận. Nếu in_flight tăng, kiểm tra mạng, tốc độ ghi và nhịp phản hồi standby.

## Đối chiếu ở máy nhận

Đọc view walreceiver trên standby ngay sau khi lấy mẫu primary. Trong cụm cascading, sender_host cho biết node upstream trực tiếp.

```sql
SELECT status, sender_host, written_lsn, flushed_lsn, latest_end_lsn, last_msg_receipt_time
FROM pg_stat_wal_receiver;
```

Nếu view rỗng, kiểm tra node có đang recovery và dùng archive hay không. Nếu last_msg_receipt_time cũ, xem log kết nối trước khi kết luận replay chậm.

## Ước lượng thời gian bắt kịp

Tính tốc độ phát sinh WAL và tốc độ replay giữa hai mẫu trong cùng khoảng. Ví dụ backlog ban đầu là 600 MiB, primary phát 5 MiB/s và standby áp dụng 8 MiB/s.

```sql
WITH sample(backlog_mib, produced, applied) AS (VALUES (600,5,8))
SELECT CASE WHEN applied>produced
            THEN backlog_mib::numeric/(applied-produced) END AS seconds
FROM sample;
```

Standby giảm backlog 3 MiB mỗi giây, cần khoảng 200 giây nếu tốc độ giữ nguyên. Khi tốc độ áp dụng thấp hơn hoặc bằng tốc độ phát sinh, kết quả NULL vì không có thời gian hội tụ hữu hạn theo giả định đó.

Đo lại sau khi batch kết thúc hoặc thay đổi tải đọc ở standby. Không chia backlog cho riêng tốc độ replay nếu nguồn vẫn tiếp tục ghi. Khi connection đặt lại hoặc timeline thay đổi, bắt đầu cửa sổ đo mới.

!!! warning "Lưu ý khi áp dụng"

    Đơn vị là byte. Bản ghi phản hồi có độ trễ, NULL có thể là chưa nhận trạng thái. View chỉ thể hiện các kết nối trực tiếp nên cần kiểm tra riêng từng tầng cascading.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)
