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

## Chứng minh có thể khôi phục về mốc cũ

Trên máy quản trị lab, chọn backup DONE kết thúc trước thời điểm cần cứu. Ghi ID cố định từ list-backups và nhận diện phiên bản CLI, vì tham số restore có thể khác giữa các bản Barman.

```bash
barman --version
barman check shop
barman list-backups shop
barman show-backup shop latest
barman restore --help
```

Thay latest bằng ID đã chọn khi lập biên bản. Với phiên bản dùng lệnh recover, xem `barman recover --help`. Chuẩn bị thư mục mới trên máy cách ly và ánh xạ tablespace ra volume lab. Dùng lệnh của bản cài với database server shop, ID backup và đích đã xác nhận.

Ghi riêng thời gian truyền và thời gian replay. Nếu backup hoàn tất nhưng không đạt mốc, đối chiếu timeline và WAL còn lưu. Chỉ chấp nhận bài thử khi mốc trước sự cố tồn tại và giao dịch sai chưa xuất hiện. Đưa cả thời gian kiểm tra nghiệp vụ vào RTO.

!!! warning "Lưu ý khi áp dụng"

    latest có thể thay đổi giữa hai lệnh. Lưu ID cố định khi diễn tập restore. Kiểm tra WAL từ backup đó tới đúng mốc yêu cầu trước khi công bố RPO.

## Liên quan

- [Backup Enterprise](index.md)
- [Tài liệu dự án · Barman](https://docs.pgbarman.org/)
