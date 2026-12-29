# Physical Backup with pg_basebackup

Đánh giá điều kiện trước khi sao lưu vật lý qua mạng. Với -X stream, một kết nối truyền file nền và một kết nối truyền WAL trong thời gian copy.

## Thực hành SQL

```sql
SHOW max_wal_senders;
SHOW wal_level;
SELECT application_name, state, sent_lsn
FROM pg_stat_replication;
SELECT phase, backup_total, backup_streamed
FROM pg_stat_progress_basebackup;
```

## Đọc kết quả

Chạy truy vấn cuối ở phiên thứ hai khi lệnh bên dưới hoạt động. So backup_streamed với backup_total khi đã có ước lượng, ghi thời gian qua từng phase. Không có dòng khi không có backup đang truyền.

## Tạo và kiểm tra bản sao

Trên máy backup có kết nối replication tới pg1, dùng đường dẫn mới, không có tablespace ngoài và client cùng major với server.

```bash
pg_basebackup -h pg1 -U repl -D ./base-test -Fp -X stream -P
pg_verifybackup ./base-test
```

Chỉ kiểm tra manifest khi lệnh đầu thành công. Dùng bản sao riêng để thử startup, vì startup thay đổi file trong thư mục dữ liệu.

## Theo dõi slot trong lúc truyền

Xem slot trên primary khi backup đang chạy. Lệnh dưới đây cần thực hiện trong phiên độc lập với tiến trình sao lưu.

```sql
SELECT slot_name, active, temporary, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS retained_bytes
FROM pg_replication_slots
WHERE slot_type='physical';
```

Với stream và không chỉ định slot cố định, phiên bản hỗ trợ có thể dùng slot tạm. Slot tạm biến mất sau phiên. Nếu dùng slot lâu dài cho standby, phải theo dõi tới khi standby bắt đầu nhận WAL.

## Chọn mục đích trước khi khởi động bản sao

| Mục đích | Việc kiểm tra trước start | Kết quả cần xác nhận |
| --- | --- | --- |
| Thử restore độc lập | Cách ly mạng, job nền, archive và tablespace khỏi nguồn | Đọc được mốc đã commit và recovery đã kết thúc |
| Dựng standby | Dùng -R khi lấy bản sao, chuẩn bị passfile, HBA và kế hoạch giữ WAL | Standby vẫn ở recovery và replay tiến sau khi nguồn ghi |
| Khôi phục theo thời gian | Dùng bản sao kết thúc trước mốc, cấu hình recovery.signal và nguồn WAL | Log cho biết đạt target, dữ liệu sau mốc chưa xuất hiện |

Đọc tiếp [diễn tập khởi động bản sao](../../../advanced/reference-and-internals/client-and-server-applications/pg_basebackup.md) và [cấu hình PITR](point-in-time-recovery-pitr.md).

!!! warning "Lưu ý khi áp dụng"

    Dự trù dung lượng cho WAL giữ lại nếu client chậm. Với backup từ standby, kiểm tra giới hạn của phiên bản và tránh promote giữa chừng.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Physical Backup with pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
