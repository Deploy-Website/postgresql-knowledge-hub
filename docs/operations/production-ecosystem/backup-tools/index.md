# Backup Enterprise

Chọn hệ thống backup theo vị trí kho, cách quản lý khóa, thời gian restore và khả năng theo dõi chuỗi WAL. Cả ba công cụ cần kiểm tra độc lập đường phục hồi.

## Thực hành SQL

```sql
SELECT pg_size_pretty(sum(pg_database_size(datname))::bigint)
FROM pg_database;
```

## Đọc kết quả

Chạy bằng role có quyền đo mọi database. Tổng trên chỉ để ước lượng dữ liệu nguồn. Đo thêm WAL, tốc độ tải và thời gian replay bằng restore thật.

## So sánh ba cách tổ chức một buổi restore

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Barman](barman.md) | Nếu quản lý nhiều máy chủ tập trung, thử chọn server và backup ID ở máy Barman rồi đo thời gian chuyển dữ liệu |
| [pgBackRest](pgbackrest.md) | Nếu cần kiểm soát chuỗi full, differential và incremental, thử khôi phục đúng nhãn cũ trong một stanza riêng |
| [WAL-G](wal-g.md) | Nếu lưu trên object storage, thử lấy một segment từ môi trường của tài khoản chạy dịch vụ với đúng khóa giải mã |

!!! tip "Bài tập tự kiểm tra"

    Nếu phải tải 300 GiB ở 100 MiB/s thì riêng truyền mất khoảng 51 phút 12 giây. RTO một giờ chỉ còn 8 phút 48 giây cho các bước khác. Đo lại với dữ liệu nén thực tế.

## Liên quan

- [PostgreSQL Manual · Backup Enterprise](https://www.postgresql.org/docs/current/continuous-archiving.html)
