# Routine Database Maintenance Tasks

Xây lịch bảo trì theo tốc độ thay đổi dữ liệu. Kiểm tra vacuum và tuổi XID trước, sau đó xem dung lượng index và tốc độ tăng log.

## Thực hành SQL

```sql
SELECT datname, age(datfrozenxid), pg_size_pretty(pg_database_size(oid))
FROM pg_database
WHERE datname=current_database();
```

## Đọc kết quả

Ghi số liệu cùng giờ trong một tuần. Dung lượng tăng cùng số dòng thật khác với tăng sau mỗi đợt UPDATE dù tổng số dòng giữ nguyên. Điều tra từng bảng trước khi xây lại index.

## Lịch kiểm tra cho bảng cập nhật thường xuyên

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Autovacuum](autovacuum.md) | Sau giờ nạp, đo n_dead_tup, thời điểm dọn và thời lượng transaction giữ snapshot |
| [Transaction ID Wraparound](transaction-id-wraparound.md) | Khi tuổi database tăng qua nhiều ngày, tìm bảng già nhất và mốc xmin giữ lại từ prepared transaction hoặc slot |
| [Routine Reindexing](routine-reindexing.md) | Trước bảo trì, đối chiếu kích thước index với tăng trưởng dữ liệu và dự trù dung lượng bản mới cùng WAL |

### Đọc thêm

- [Log File Maintenance](log-file-maintenance.md)

!!! tip "Bài tập tự kiểm tra"

    Xác định chủ sở hữu cảnh báo tuổi XID và dung lượng đĩa. Trước thao tác ghi lại bảng, xác nhận dung lượng tạm, cửa sổ khóa và tiến độ replica.

## Liên quan

- [PostgreSQL Manual · Routine Database Maintenance Tasks](https://www.postgresql.org/docs/current/maintenance.html)
