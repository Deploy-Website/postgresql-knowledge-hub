# Giai đoạn 3 · Vận hành, backup và bảo mật

Xây quy trình từ cấu hình kết nối tới giám sát và phục hồi. Dùng database lab và role giới hạn quyền để thử cả trường hợp bị từ chối.

## Thực hành SQL

```sql
SELECT current_user, inet_client_addr(), current_setting('port'), pg_is_in_recovery();
```

## Đọc kết quả

Địa chỉ có thể NULL nếu kết nối qua socket Unix. Ghi lại role, cổng và vai trò node trước khi sửa HBA hoặc thử restore.

## Bài thực hành liên quan

- [Khôi phục bảng đã xóa bằng PITR](khoi-phuc-bang-da-xoa-bang-pitr.md)
- [Theo dõi Autovacuum và pg_stat_statements](theo-doi-autovacuum-va-pg_stat_statements.md)
- [postgresql.conf và pg_hba.conf](tinh-chinh-postgresqlconf-va-pg_hbaconf.md)

!!! tip "Bài tập tự kiểm tra"

    Bàn giao một biên bản có thời gian phát hiện lỗi, bản backup sử dụng, mốc dữ liệu cuối và thời gian truy vấn ứng dụng hoạt động lại.

## Liên quan

- [PostgreSQL Manual · Giai đoạn 3 · Vận hành, backup và bảo mật](https://www.postgresql.org/docs/current/admin.html)
