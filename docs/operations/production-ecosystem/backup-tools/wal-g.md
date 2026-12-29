# WAL-G

WAL-G lưu base backup và WAL vào object storage. Dùng prefix riêng cho từng cluster để tránh trộn file cùng tên sau khi dựng lại hệ thống.

## Thực hành trên dòng lệnh

```bash
wal-g backup-list
wal-g backup-fetch /lab/restore LATEST
```

## Đọc kết quả

Trên máy phục hồi đã cấu hình đúng bucket, khóa giải mã và quyền đọc, chọn thư mục rỗng thuộc user PostgreSQL. Sau fetch, kiểm tra PG_VERSION. Để replay, cấu hình restore_command gọi wal-g wal-fetch "%f" "%p" và tạo recovery.signal.

## Xác minh quyền đọc WAL bằng chính tài khoản dịch vụ

Sau khi fetch base backup, lấy tên segment thực sự thuộc backup từ metadata hoặc log phục hồi. Trên máy cách ly Linux, thay giá trị SEGMENT và dùng thư mục tạm mới. Chạy dưới đúng user sẽ khởi động PostgreSQL.

```bash
SEGMENT=00000001000000000000002A
TESTDIR=$(mktemp -d)
wal-g wal-fetch "$SEGMENT" "$TESTDIR/$SEGMENT"
wc -c "$TESTDIR/$SEGMENT"
```

Đối chiếu kích thước giải nén với Bytes per WAL segment từ pg_controldata của bản sao. Nếu CLI chạy được bằng SSH nhưng recovery thất bại, kiểm tra đường dẫn tuyệt đối tới wal-g, biến môi trường và quyền đọc khóa giải mã của service manager.

Một segment tải được chưa chứng minh đủ chuỗi. Khởi động thử tới target trên cổng riêng, ghi segment đầu tiên bị thiếu nếu có. Phân biệt lỗi quyền truy cập kho với yêu cầu segment tiếp theo chưa tồn tại khi recovery đã đến cuối archive.

!!! warning "Lưu ý khi áp dụng"

    LATEST phù hợp thử bản mới nhất. PITR về hôm qua cần bản kết thúc trước mốc đích. Cô lập archive đích và kiểm tra liên kết tablespace trước khởi động.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · WAL-G](https://github.com/wal-g/wal-g/blob/master/docs/PostgreSQL.md)
