# Reliability

PostgreSQL ghi WAL trước khi trang dữ liệu tương ứng được đưa xuống storage bền vững. Sau crash, recovery phát lại WAL từ vị trí redo thích hợp để đưa dữ liệu về trạng thái nhất quán.

## Thực hành SQL

```sql
SHOW fsync;
SHOW synchronous_commit;
SHOW full_page_writes;
SHOW wal_sync_method;
SHOW data_checksums;
```

## Đọc kết quả

fsync điều phối việc đồng bộ xuống thiết bị, synchronous_commit kiểm soát thời điểm báo thành công. full_page_writes giúp xử lý trang bị ghi dở bằng ảnh trang ở lần thay đổi đầu sau checkpoint.

!!! warning "Lưu ý khi áp dụng"

    Checksum giúp phát hiện hỏng trang nhưng không tự sửa. Xác minh storage tôn trọng flush và thử khôi phục từ backup độc lập trước khi đánh giá độ bền.

## Liên quan

- [Reliability and the Write-Ahead Log](index.md)
- [PostgreSQL Manual · Reliability](https://www.postgresql.org/docs/current/wal-reliability.html)
