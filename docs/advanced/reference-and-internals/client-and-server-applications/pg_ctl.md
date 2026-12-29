# pg_ctl

pg_ctl điều khiển tiến trình PostgreSQL tự quản. Dùng đường dẫn tường minh để phân biệt các cluster chạy cùng máy trong lab.

## Thực hành trên dòng lệnh

```bash
pg_ctl -D ./lab-data -l ./lab.log -o "-p 55432 -h 127.0.0.1" -w start
pg_ctl -D ./lab-data status
psql -h 127.0.0.1 -p 55432 -U labadmin -d postgres -c "SHOW data_directory"
```

## Đọc kết quả

Sau bài initdb, đối chiếu thư mục SQL trả về với đường dẫn tuyệt đối của lab-data. Nếu start thất bại, đọc dòng FATAL trong lab.log và kiểm tra cổng đang dùng.

## Khi nào reload có hiệu lực

Để thử quy trình đổi cấu hình, ghi lại giá trị hiện tại rồi sửa log_min_duration_statement trong file cấu hình lab thành 500ms. Dùng tài khoản quản trị kết nối đúng cổng 55432. Trước khi reload, truy vấn pg_file_settings để phát hiện lỗi cú pháp.

```sql
SELECT sourcefile, sourceline, name, setting, error
FROM pg_file_settings
WHERE error IS NOT NULL OR name='log_min_duration_statement';
```

Nếu có error, sửa file trước. Sau đó chạy `pg_ctl -D ./lab-data reload` trong shell và mở phiên psql mới. Kiểm tra `SHOW log_min_duration_statement;` và đối chiếu pg_settings.sourcefile nếu không nhận giá trị mong đợi. Khôi phục giá trị ban đầu và reload lại.

Đối với port hoặc shared_buffers, xem context và pending_restart trong pg_settings. Reload chỉ gửi yêu cầu đọc lại file. Trạng thái lệnh thành công không chứng minh tham số mới đã có hiệu lực.

!!! warning "Lưu ý khi áp dụng"

    Khi học xong chạy pg_ctl -D ./lab-data -m fast -w stop để ngắt các phiên và rollback giao dịch dở dang trong lab. Với dịch vụ do systemd hoặc Patroni quản lý hãy dùng cơ chế của nó.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_ctl](https://www.postgresql.org/docs/current/app-pg-ctl.html)
