# Hot Standby

Hot standby cho phép truy vấn chỉ đọc trong quá trình replay. Báo cáo dài có thể cần phiên bản hàng mà primary đã dọn, khiến replay phải đợi hoặc hủy truy vấn.

## Thực hành SQL

```sql
SELECT pg_is_in_recovery(), current_setting('transaction_read_only');
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin
FROM pg_stat_database_conflicts
WHERE datname=current_database();
```

## Đọc kết quả

Trên standby đang replay kỳ vọng true và on. Nếu confl_snapshot tăng khi chạy báo cáo, chia nhỏ khoảng dữ liệu hoặc chuyển báo cáo sang replica riêng. Với confl_lock, đối chiếu DDL trên primary.

## Kiểm tra chính sách chờ replay

Trên standby, đọc các giới hạn theo hai nguồn WAL. Standby có thể chuyển từ archive sang streaming khi bắt kịp nguồn.

```sql
SHOW max_standby_archive_delay;
SHOW max_standby_streaming_delay;
SHOW hot_standby_feedback;
```

Nếu standby phục vụ failover, ghi lại lượng WAL chưa replay khi tăng thời gian chờ. Với replica dùng cho báo cáo, đo thêm dung lượng bảng nguồn trước và sau khi bật feedback.

## Phân biệt dữ liệu cũ và snapshot cũ

Trên primary đã commit đơn thử, ghi lại LSN bằng pg_current_wal_flush_lsn() khi synchronous_commit đang bật. Truy vấn sau trên standby dùng LSN minh họa. Thay nó bằng giá trị vừa lấy từ đúng primary trên cùng timeline.

```sql
SELECT pg_is_in_recovery(), pg_last_wal_replay_lsn() AS replayed,
       pg_last_wal_replay_lsn() >= '0/3000040'::pg_lsn AS caught_up;
```

Nếu chưa đạt mốc, đợi có giới hạn hoặc đọc qua primary. Nếu đã đạt, mở transaction mới rồi đọc theo khóa đơn. Với Repeatable Read, transaction mở trước đó vẫn có thể giữ snapshot cũ dù replay đã vượt mốc.

Cần kiểm tra thêm database, schema, role và chính sách RLS khi bản ghi chưa xuất hiện. Sau failover, xác minh lịch sử timeline trước khi dùng phép so LSN. Giá trị lớn hơn ở một nhánh khác chưa đảm bảo chứa cùng giao dịch.

!!! warning "Lưu ý khi áp dụng"

    hot_standby_feedback có thể giảm xung đột snapshot nhưng kéo dài thời gian giữ dead tuple trên primary. max_standby_streaming_delay giới hạn thời gian trì hoãn replay tích lũy.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)
