# pg_basebackup

pg_basebackup sao chép toàn cluster qua giao thức replication. Để lấy bản thử, chuẩn bị role repl có REPLICATION và LOGIN, HBA cho replication và hai WAL sender trống khi stream WAL.

## Thực hành trên dòng lệnh

```bash
pg_basebackup -h db.lab -U repl -D ./base-lab -Fp -X stream -P
pg_verifybackup ./base-lab
```

## Đọc kết quả

Thư mục đích phải mới hoặc rỗng. -Fp giữ dạng cây file. -X stream lấy WAL song song, giúp có WAL cần thiết tới cuối backup. pg_verifybackup kiểm tra theo manifest trước khi khởi động bản sao.

!!! warning "Lưu ý khi áp dụng"

    Ví dụ giả định không có tablespace ngoài. Nếu có hãy ánh xạ từng đường dẫn bằng -T. Kiểm tra manifest thành công vẫn cần phục hồi thử trên máy cô lập.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
