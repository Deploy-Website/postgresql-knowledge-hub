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

## Kiểm tra ranh giới của độ bền

Bảng tạm và bảng UNLOGGED có hành vi phục hồi khác bảng thường. Trước khi cam kết khả năng khôi phục, kiểm kê các bảng nghiệp vụ và xác định dữ liệu nào có thể tái tạo từ nguồn khác.

```sql
SELECT n.nspname, c.relname, c.relpersistence
FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
WHERE c.relkind IN ('r','m') AND c.relpersistence <> 'p'
ORDER BY 1,2;
```

Giá trị u là unlogged, t là temporary. Một bảng unlogged có thể giữ nội dung sau restart sạch nhưng bị làm rỗng sau crash recovery. Dữ liệu của nó không được truyền qua physical replication. Nếu bảng lưu hàng đợi duy nhất, cần đổi thiết kế trước khi chạy failover.

Thử quy trình phục hồi trên hạ tầng riêng. Ghi mốc nghiệp vụ ra ngoài cluster, phục hồi bản backup, đối chiếu từng mã và quyền đăng nhập. Rà cả lớp cache của hypervisor, storage và nguồn điện dự phòng với đội hạ tầng.

!!! warning "Lưu ý khi áp dụng"

    Checksum giúp phát hiện hỏng trang nhưng không tự sửa. Xác minh storage tôn trọng flush và thử khôi phục từ backup độc lập trước khi đánh giá độ bền.

## Liên quan

- [Reliability and the Write-Ahead Log](index.md)
- [PostgreSQL Manual · Reliability](https://www.postgresql.org/docs/current/wal-reliability.html)
