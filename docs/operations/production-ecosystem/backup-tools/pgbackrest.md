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

!!! warning "Lưu ý khi áp dụng"

    Kiểm tra đủ dung lượng và cửa sổ I/O trước full. Xóa file thủ công có thể làm hỏng chuỗi. Thiết lập retention qua công cụ rồi thử phục hồi điểm cũ nhất cần giữ.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · pgBackRest](https://pgbackrest.org/user-guide.html)
