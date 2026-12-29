# pg_upgrade

Khi nâng major version, pg_upgrade dựng lại metadata và tái sử dụng định dạng file tương thích. Bước đầu là diễn tập trên bản sao có đủ binary và extension của hai phiên bản.

## Thực hành trên dòng lệnh

```bash
/opt/pg17/bin/pg_upgrade --check -b /opt/pg16/bin -B /opt/pg17/bin -d /lab/old -D /lab/new
```

## Đọc kết quả

Ví dụ nâng 16 lên 17. Khởi tạo cluster mới với thông số tương thích, dừng cả hai cluster lab và chạy từ thư mục ghi được bằng chủ dịch vụ. Đọc báo cáo thư viện thiếu, sửa rồi chạy lại đến khi kiểm tra đạt.

## Chốt điều kiện chuyển đổi và quay lại

Trên cluster cũ và bản sao sau nâng cấp, chạy cùng bộ kiểm tra trong từng database nghiệp vụ. Lưu kết quả theo phiên bản. Kiểm tra extension trên máy đích trước vì pg_upgrade không tự cài thư viện hệ điều hành.

```sql
SELECT current_database(), current_setting('server_version');
SELECT extname, extversion FROM pg_extension ORDER BY extname;
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
SELECT datname, datcollate, datctype FROM pg_database ORDER BY datname;
```

Phân biệt index invalid đã tồn tại với lỗi mới. Nếu collation thay đổi, xác định index phụ thuộc cần dựng lại trước khi cập nhật thông tin phiên bản collation. Chạy lại truy vấn tiêu biểu sau khi thu thập statistics.

Ngăn ghi lên cụm cũ trong suốt lần chuyển thật. Trước khi mở ghi trên cụm mới, xác nhận backup, job nền và cách dựng lại replica. Khi cụm mới đã nhận đơn, chuyển DNS ngược sẽ bỏ sót các ghi mới nếu chưa đối soát.

!!! warning "Lưu ý khi áp dụng"

    --check chưa chuyển dữ liệu. Đo thời gian chạy thật trên bản sao và thực hiện hướng dẫn cập nhật statistics sau nâng cấp. Với link mode, khởi động cụm mới có thể khiến cụm cũ không còn dùng an toàn.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
