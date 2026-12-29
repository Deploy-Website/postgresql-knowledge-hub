# WAL-G

WAL-G lưu base backup và WAL vào object storage. Dùng prefix riêng cho từng cluster để tránh trộn file cùng tên sau khi dựng lại hệ thống.

## Thực hành trên dòng lệnh

```bash
wal-g backup-list
wal-g backup-fetch /lab/restore LATEST
```

## Đọc kết quả

Trên máy phục hồi đã cấu hình đúng bucket, khóa giải mã và quyền đọc, chọn thư mục rỗng thuộc user PostgreSQL. Sau fetch, kiểm tra PG_VERSION. Để replay, cấu hình restore_command gọi wal-g wal-fetch "%f" "%p" và tạo recovery.signal.

!!! warning "Lưu ý khi áp dụng"

    LATEST phù hợp thử bản mới nhất. PITR về hôm qua cần bản kết thúc trước mốc đích. Cô lập archive đích và kiểm tra liên kết tablespace trước khởi động.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · WAL-G](https://github.com/wal-g/wal-g/blob/master/docs/PostgreSQL.md)
