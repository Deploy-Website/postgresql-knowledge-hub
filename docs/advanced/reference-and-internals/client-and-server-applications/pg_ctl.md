# pg_ctl

pg_ctl điều khiển tiến trình PostgreSQL tự quản. Dùng đường dẫn tường minh để phân biệt các cluster chạy cùng máy trong lab.

## Thực hành trên dòng lệnh

```bash
pg_ctl -D ./lab-data -l ./lab.log -o "-p 55432 -h 127.0.0.1" -w start
pg_ctl -D ./lab-data status
psql -h 127.0.0.1 -p 55432 -U labadmin -d postgres -c "SHOW data_directory"
```

## Đọc kết quả

Sau bài initdb, đối chiếu thư mục SQL trả về với đường dẫn tuyệt đối của lab-data. Nếu start thất bại, đọc dòng FATAL trong lab.log và kiểm tra cổng đang dùng.

!!! warning "Lưu ý khi áp dụng"

    Khi học xong chạy pg_ctl -D ./lab-data -m fast -w stop để ngắt các phiên và rollback giao dịch dở dang trong lab. Với dịch vụ do systemd hoặc Patroni quản lý hãy dùng cơ chế của nó.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_ctl](https://www.postgresql.org/docs/current/app-pg-ctl.html)
