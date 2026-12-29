# File System Level Backup

Bản sao cấp filesystem phải giữ trạng thái nhất quán của toàn cluster. Sao chép tuần tự các file đang thay đổi có thể ghép trang dữ liệu và WAL thuộc hai thời điểm khác nhau.

## Thực hành SQL

```sql
SHOW data_directory;
SELECT spcname, pg_tablespace_location(oid)
FROM pg_tablespace;
SHOW config_file;
SHOW hba_file;
```

## Đọc kết quả

Lập danh sách volume từ các đường dẫn, kể cả pg_wal nếu là symlink. Đường dẫn tablespace mặc định rỗng vì nằm trong cluster. Với cold backup, dừng sạch dịch vụ, xác nhận đã dừng, sao chép mọi thư mục kèm quyền và liên kết rồi mới bật lại.

## Kiểm tra dấu vân tay cluster

Trước khi chụp snapshot, ghi lại system identifier của nguồn. Sau khi gắn bản sao vào mạng lab, kiểm tra lại bằng role có quyền đọc control data.

```sql
SELECT system_identifier, pg_control_version, catalog_version_no
FROM pg_control_system();
```

Bản sao vật lý có cùng system identifier. Giá trị khớp giúp phát hiện nhầm nguồn nhưng không phân biệt hai standby cùng cluster. Ghi thêm thời điểm snapshot và ID volume.

## Quy trình cold backup có thể kiểm tra

Chỉ áp dụng cho cluster Linux tự quản trong lab đã có cửa sổ ngừng dịch vụ. Ví dụ giả định không có tablespace ngoài, không có symlink WAL và toàn bộ cấu hình nằm trong data directory. Kiểm tra những điều kiện đó trước khi dừng.

```bash
pg_ctl -D /lab/data -m fast -w stop
pg_controldata /lab/data
rsync -aH --numeric-ids /lab/data/ /backup/shop-01/
```

Chạy từng dòng bằng tài khoản có quyền phù hợp. Chỉ copy khi trạng thái là shut down, đích mới và không nằm dưới nguồn. Dấu gạch cuối data/ giúp chép nội dung thay vì lồng thêm thư mục. Kiểm tra mã thoát rsync và bật lại nguồn bằng đúng quy trình ban đầu.

Giữ bản backup nguyên trạng. Thử khôi phục sang thư mục thứ ba trên máy cách ly cùng major và kiểm tra quyền sở hữu trước start. Nếu có tablespace ngoài, rsync kiểu này chỉ bảo toàn liên kết. Cần sao chép cả đích liên kết trong thời gian dịch vụ dừng và ánh xạ lại khi restore.

!!! warning "Lưu ý khi áp dụng"

    Snapshot khi đang chạy cần nhất quán đồng thời trên tất cả volume liên quan và chứa WAL cần cho crash recovery. Nếu storage không đảm bảo điều này, dùng pg_basebackup.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · File System Level Backup](https://www.postgresql.org/docs/current/backup-file.html)
