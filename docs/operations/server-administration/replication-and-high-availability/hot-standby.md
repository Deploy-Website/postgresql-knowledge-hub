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

!!! warning "Lưu ý khi áp dụng"

    hot_standby_feedback có thể giảm xung đột snapshot nhưng kéo dài thời gian giữ dead tuple trên primary. max_standby_streaming_delay giới hạn thời gian trì hoãn replay tích lũy.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [PostgreSQL Manual · Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)
