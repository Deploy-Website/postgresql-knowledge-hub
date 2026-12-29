# Barman

Barman tập trung backup nhiều server trên máy quản trị riêng. Khi một server không có bản mới, tách lỗi kết nối nguồn khỏi lỗi thu nhận WAL.

## Thực hành trên dòng lệnh

```bash
barman list-servers
barman check shop
barman list-backups shop
barman show-backup shop latest
```

## Đọc kết quả

Chạy bằng user Barman sau khi khai báo server shop. Tìm kiểm tra FAILED, đối chiếu trạng thái DONE và thời điểm kết thúc với lịch. Nếu WAL archiving lỗi, xem log receiver hoặc archive_command tùy phương thức truyền.

!!! warning "Lưu ý khi áp dụng"

    latest có thể thay đổi giữa hai lệnh. Lưu ID cố định khi diễn tập restore. Kiểm tra WAL từ backup đó tới đúng mốc yêu cầu trước khi công bố RPO.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · Barman](https://docs.pgbarman.org/)
