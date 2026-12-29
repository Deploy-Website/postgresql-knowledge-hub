# Reliability and the Write-Ahead Log

Theo vòng đời một lần ghi từ WAL buffer tới storage và checkpoint. Trên primary, LSN giúp phân biệt vị trí chèn, ghi và flush tại thời điểm quan sát.

## Thực hành SQL

```sql
SELECT pg_current_wal_insert_lsn(), pg_current_wal_lsn(), pg_current_wal_flush_lsn();
```

## Đọc kết quả

Ba mốc có thể trùng khi hệ thống nhàn rỗi. Lấy lại trong lúc tải ghi và dùng pg_wal_lsn_diff để đo khoảng cách byte. Đây là số liệu toàn cluster.

## Chọn hướng điều tra khi ghi chậm

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Reliability](reliability.md) | Xác nhận chính sách durability và đường storage trước khi đo để hai môi trường có cùng cam kết |
| [WAL Configuration & Checkpoints](wal-configuration-checkpoints.md) | Nếu độ trễ tăng theo chu kỳ, ghép log checkpoint với WAL phát sinh và thời gian sync |
| [Background Writer](background-writer.md) | Nếu client backend phải ghi trang trong giờ tải cao, so tiến độ background writer với nhu cầu buffer mới |

### Đọc thêm

- [Asynchronous Commit](asynchronous-commit.md)

!!! tip "Bài tập tự kiểm tra"

    Đo thêm độ trễ commit và thời gian phục hồi sau crash trong lab. Tránh kết luận cấu hình an toàn chỉ từ một mẫu LSN trùng nhau.

## Liên quan

- [PostgreSQL Manual · Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
