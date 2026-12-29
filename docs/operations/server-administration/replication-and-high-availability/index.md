# High Availability, Replication & Logical Replication

Physical replication phát lại WAL toàn cluster để duy trì standby. Logical replication gửi thay đổi bảng được chọn cho subscriber có schema tương thích.

## Thực hành SQL

```sql
SHOW wal_level;
SELECT slot_name, slot_type, active, restart_lsn
FROM pg_replication_slots;
```

## Đọc kết quả

wal_level logical cho phép giải mã logic. Slot inactive có thể tiếp tục giữ WAL. Kiểm tra consumer và thời gian gián đoạn trước khi quyết định xử lý.

## Chọn kiến trúc từ yêu cầu nghiệp vụ

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Streaming Replication](streaming-replication.md) | Cần chuyển cả cluster sang máy dự phòng, theo dõi lần lượt gửi, ghi, flush và replay WAL |
| [Hot Standby](hot-standby.md) | Cần tách báo cáo đọc, xác định ngưỡng dữ liệu cũ cho phép và cách xử lý xung đột recovery |
| [Publication](publication.md) | Cần cấp dữ liệu một nhóm bảng sang hệ thống khác, chuẩn bị replica identity, schema và quyền cho initial copy |

### Đọc thêm

- [Log Shipping](log-shipping.md)
- [Logical Replication Conflicts](logical-replication-conflicts.md)
- [Subscription](subscription.md)

!!! tip "Bài tập tự kiểm tra"

    Chọn physical khi cần bản sao toàn cluster phục vụ HA và logical khi cần một tập bảng. Cả hai đều có thể truyền thao tác xóa nhầm, cần backup độc lập.

## Liên quan

- [PostgreSQL Manual · High Availability, Replication & Logical Replication](https://www.postgresql.org/docs/current/high-availability.html)
