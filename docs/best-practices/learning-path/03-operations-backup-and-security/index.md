# Giai đoạn 3 · Vận hành, backup và bảo mật

Xây quy trình từ cấu hình kết nối tới giám sát và phục hồi. Dùng database lab và role giới hạn quyền để thử cả trường hợp bị từ chối.

## Thực hành SQL

```sql
SELECT current_user, inet_client_addr(), current_setting('port'), pg_is_in_recovery();
```

## Đọc kết quả

Địa chỉ có thể NULL nếu kết nối qua socket Unix. Ghi lại role, cổng và vai trò node trước khi sửa HBA hoặc thử restore.

## Diễn tập khôi phục bảng đã xóa

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [postgresql.conf và pg_hba.conf](tinh-chinh-postgresqlconf-va-pg_hbaconf.md) | Ghi lại role sẽ restore, địa chỉ máy lab, quyền tối thiểu và nơi lấy bản cấu hình còn tốt |
| [Theo dõi Autovacuum và pg_stat_statements](theo-doi-autovacuum-va-pg_stat_statements.md) | Chụp tải nền, WAL và truy vấn tiêu biểu trước khi tạo dữ liệu thử, để có mốc so sau restore |
| [Khôi phục bảng đã xóa bằng PITR](khoi-phuc-bang-da-xoa-bang-pitr.md) | Khôi phục vào cluster riêng, đối chiếu ID đơn và quyền đọc bằng tài khoản ứng dụng trước khi kết luận |

!!! tip "Bài tập tự kiểm tra"

    Bàn giao một biên bản có thời gian phát hiện lỗi, bản backup sử dụng, mốc dữ liệu cuối và thời gian truy vấn ứng dụng hoạt động lại.

## Liên quan

- [PostgreSQL Manual · Giai đoạn 3 · Vận hành, backup và bảo mật](https://www.postgresql.org/docs/current/admin.html)
