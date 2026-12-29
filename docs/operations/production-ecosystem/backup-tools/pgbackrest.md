# pgBackRest

Stanza nhóm cấu hình cluster với repository. Full độc lập về dữ liệu nền, differential dựa trên full, incremental dựa trên bản trước và có thể kéo dài chuỗi cần đọc khi restore.

## Thực hành trên dòng lệnh

```bash
pgbackrest --stanza=shop check
pgbackrest --stanza=shop --type=full backup
pgbackrest --stanza=shop info
```

## Đọc kết quả

Chạy trên lab đã stanza-create và bật archive-push. check có thể kích hoạt chuyển WAL. Xem nhãn backup, thời gian bắt đầu và kết thúc, dải WAL cùng kích thước repository. Dùng nhãn này để cố định bản thử restore.

## Restore một backup cố định trên máy cách ly

Chuẩn bị máy lab có binary cùng major, quyền đọc repository và cấu hình stanza shop riêng. Đường dẫn PGDATA phải mới. Ví dụ giả định không có tablespace ngoài. Thay nhãn trong biến bằng nhãn từ info.

```bash
LABEL=20260115-020000F
pgbackrest --stanza=shop --pg1-path=/lab/restore --set="$LABEL" --type=immediate --target-action=pause restore
```

immediate yêu cầu dừng recovery tại mốc nhất quán sớm nhất có thể của bản sao. Muốn đến thời điểm nghiệp vụ muộn hơn, cần target theo thời gian và đủ WAL. Sau restore, rà đường dẫn tuyệt đối, cấu hình archive, mạng và job nền trước khi khởi động máy lab với hot_standby bật.

Đọc log để xác nhận đã pause. Kiểm tra `SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state();` và dữ liệu đã biết. Không dùng --delta để thử trên PGDATA đang có dữ liệu. Giữ log và nhãn backup để lặp lại cùng bài thử.

!!! warning "Lưu ý khi áp dụng"

    Kiểm tra đủ dung lượng và cửa sổ I/O trước full. Xóa file thủ công có thể làm hỏng chuỗi. Thiết lập retention qua công cụ rồi thử phục hồi điểm cũ nhất cần giữ.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · pgBackRest](https://pgbackrest.org/user-guide.html)
