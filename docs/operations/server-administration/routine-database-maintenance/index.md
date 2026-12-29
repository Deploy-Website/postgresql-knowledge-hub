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

## Bài thực hành liên quan

- [Autovacuum](autovacuum.md)
- [Log File Maintenance](log-file-maintenance.md)
- [Routine Reindexing](routine-reindexing.md)
- [Transaction ID Wraparound](transaction-id-wraparound.md)

!!! tip "Bài tập tự kiểm tra"

    Xác định chủ sở hữu cảnh báo tuổi XID và dung lượng đĩa. Trước thao tác ghi lại bảng, xác nhận dung lượng tạm, cửa sổ khóa và tiến độ replica.

## Liên quan

- [PostgreSQL Manual · Routine Database Maintenance Tasks](https://www.postgresql.org/docs/current/maintenance.html)
