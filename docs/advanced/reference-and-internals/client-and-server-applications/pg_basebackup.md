# pg_basebackup

pg_basebackup sao chép toàn cluster qua giao thức replication. Để lấy bản thử, chuẩn bị role repl có REPLICATION và LOGIN, HBA cho replication và hai WAL sender trống khi stream WAL.

## Thực hành trên dòng lệnh

```bash
pg_basebackup -h db.lab -U repl -D ./base-lab -Fp -X stream -P
pg_verifybackup ./base-lab
```

## Đọc kết quả

Thư mục đích phải mới hoặc rỗng. -Fp giữ dạng cây file. -X stream lấy WAL song song, giúp có WAL cần thiết tới cuối backup. pg_verifybackup kiểm tra theo manifest trước khi khởi động bản sao.

## Diễn tập khởi động từ bản sao

Trước khi thử, giữ nguyên thư mục đã verify. Dùng máy lab cô lập chạy cùng major, không có tablespace ngoài hay symlink trỏ về volume nguồn. Rà postgresql.auto.conf, include, đường dẫn tuyệt đối, preload library và tác vụ nền. Các lệnh dưới dành cho bản backup từ primary độc lập không có recovery.signal hoặc standby.signal.

```bash
cp -a ./base-lab ./restore-lab
pg_ctl -D ./restore-lab -l ./restore.log -o "-p 55433 -h 127.0.0.1 -c archive_mode=off" -w start
psql -h 127.0.0.1 -p 55433 -U labadmin -d postgres -c "SELECT pg_is_in_recovery(), current_setting('data_directory')"
pg_ctl -D ./restore-lab -m fast -w stop
```

Kỳ vọng recovery kết thúc, đường dẫn đúng restore-lab và một mốc dữ liệu đã commit trước backup còn tồn tại. Thay labadmin bằng tài khoản đăng nhập đã có trên nguồn. Đo thời gian từ khi bắt đầu copy tới khi đọc được mốc đó.

Nếu server yêu cầu thêm WAL, xem dòng lỗi đầu trong restore.log, backup_label và archive. Không xóa backup_label để buộc khởi động. Nếu mục tiêu là standby, chuẩn bị cấu hình kết nối nguồn và dùng -R khi tạo backup.

!!! warning "Lưu ý khi áp dụng"

    Ví dụ giả định không có tablespace ngoài. Nếu có hãy ánh xạ từng đường dẫn bằng -T. Kiểm tra manifest thành công vẫn cần phục hồi thử trên máy cô lập.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
