# Log File Maintenance

Khi đĩa log tăng mạnh, xác định ai quản lý vòng đời file. PostgreSQL có thể tự xoay qua logging_collector hoặc chuyển stderr cho systemd và nền tảng container.

## Thực hành SQL

```sql
SHOW logging_collector;
SHOW log_destination;
SHOW log_directory;
SHOW log_rotation_age;
SHOW log_rotation_size;
SELECT pg_current_logfile();
```

## Đọc kết quả

Nếu collector bật, ghi nhận file hiện tại và tốc độ tăng. Ví dụ 2 GiB mỗi ngày với 14 ngày lưu cần 28 GiB chưa nén cộng dự phòng cho đỉnh. Nếu trả NULL, kiểm tra journal hoặc log driver.

## Ước lượng lượng file do collector quản lý

Chỉ chạy khi thư mục log_directory tồn tại và role có quyền đọc. Nếu gặp lỗi `could not open directory "log"`, kiểm tra đường dẫn tương đối với data_directory và trạng thái logging_collector. Cụm mới gửi stderr ra ngoài có thể chưa có thư mục này. Với container gửi stderr ra ngoài, dùng số liệu từ log driver thay cho truy vấn này.

```sql
SELECT count(*), pg_size_pretty(sum(size)::bigint), min(modification), max(modification)
FROM pg_ls_logdir();
```

Thời điểm sửa cuối chưa chắc là thời điểm tạo. Phân biệt file đang ghi với file đã đóng và kiểm tra quy tắc retention có bao phủ cả file đổi tên sau rotation.

## Xác minh xoay log không gián đoạn

Khi logging_collector đang bật và đã xác nhận log_filename có thành phần thời gian đủ phân biệt, dùng role được cấp quyền yêu cầu xoay log. Thực hiện trên lab với đích stderr và chạy câu cuối ở phiên mới sau vài giây.

```sql
SELECT pg_current_logfile('stderr');
SELECT pg_rotate_logfile();
SELECT pg_current_logfile('stderr');
```

Giá trị true cho biết đã gửi tín hiệu. Nếu tên không đổi, xem chu kỳ định dạng tên và log_destination. Gửi một truy vấn có application_name riêng rồi kiểm tra file mới có dòng phù hợp với chính sách ghi hiện tại hay không.

Khi dùng logrotate ngoài PostgreSQL, xác nhận tiến trình đã mở file mới trước khi nén file cũ. Khi dùng journald hoặc container, đặt retention ở lớp đó. Tránh bật log_statement toàn hệ thống chỉ để tạo một dòng kiểm tra.

!!! warning "Lưu ý khi áp dụng"

    Xoay file chưa đảm bảo xóa file cũ. Chỉ nén file đã đóng sau khi xác nhận chuyển kho, hạn chế quyền đọc và rà lại cấu hình log tham số nhạy cảm.

## Liên quan

- [Routine Database Maintenance Tasks](index.md)
- [PostgreSQL Manual · Log File Maintenance](https://www.postgresql.org/docs/current/logfile-maintenance.html)
