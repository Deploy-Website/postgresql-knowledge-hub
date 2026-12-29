# Client & Server Applications

Phân biệt công cụ kết nối qua mạng với công cụ cần truy cập thư mục dữ liệu. pg_dump dùng kết nối client, trong khi initdb và pg_ctl chạy trên máy quản lý cluster.

## Thực hành trên dòng lệnh

```bash
psql --version
pg_dump --version
psql -X -d postgres -c "SHOW server_version"
```

## Đọc kết quả

Hai lệnh đầu đọc binary trên PATH. Lệnh cuối hỏi server qua kết nối mặc định. Nếu phiên bản khác nhau, xác định chính xác đường dẫn binary trước khi backup hoặc nâng cấp.

## Bài thực hành liên quan

- [initdb](initdb.md)
- [pg_basebackup](pg_basebackup.md)
- [pg_ctl](pg_ctl.md)
- [pg_dump](pg_dump.md)
- [pg_restore](pg_restore.md)
- [pg_upgrade](pg_upgrade.md)
- [pgbench](pgbench.md)
- [psql](psql.md)

!!! tip "Bài tập tự kiểm tra"

    Diễn tập chuỗi initdb, khởi động, tạo dữ liệu, dump, restore và kiểm tra từ phiên mới. Lưu mã thoát và thông tin phiên bản để tái hiện lỗi.

## Liên quan

- [PostgreSQL Manual · Client & Server Applications](https://www.postgresql.org/docs/current/reference.html)
