# initdb

initdb tạo cluster gồm catalog dùng chung, database postgres và các template. Dùng khi cần một môi trường thử tách biệt. Chạy bằng tài khoản hệ điều hành sẽ sở hữu dịch vụ.

## Thực hành trên dòng lệnh

```bash
initdb -D ./lab-data -U labadmin -E UTF8 --locale=C -A scram-sha-256 -W
```

## Đọc kết quả

Chọn thư mục mới trên volume còn trống. Nhập mật khẩu khi được hỏi. Sau khi lệnh thành công, kiểm tra PG_VERSION và hai file postgresql.conf, pg_hba.conf trước khi khởi động bằng pg_ctl.

## Kiểm tra cluster trước khi đăng ký dịch vụ

Hãy chạy bằng đúng tài khoản đã tạo thư mục, dùng pg_controldata cùng major version với initdb. Trên máy có nhiều bộ binary, kiểm tra cả đường dẫn và phiên bản để tránh khởi động nhầm cluster bằng dịch vụ mặc định.

```bash
command -v initdb pg_ctl pg_controldata
pg_controldata ./lab-data
cat ./lab-data/PG_VERSION
postgres -D ./lab-data -C port
```

Ghi lại Database system identifier, trạng thái cluster, kích thước WAL segment và Data page checksum version. Sau initdb thành công và trước khi start, cluster ở trạng thái shut down. Giá trị port đọc từ file có thể khác cổng mà pg_ctl truyền khi start.

Nếu initdb báo thư mục không rỗng, dừng tại đây. Kiểm tra mount, owner và PG_VERSION. Với volume chứa lost+found, tạo thư mục con thuộc tài khoản dịch vụ. Nếu cần checksum, xác định mặc định theo phiên bản và chọn tùy chọn khi khởi tạo trước khi nạp dữ liệu.

!!! warning "Lưu ý khi áp dụng"

    Locale C sắp theo byte, có thể khác thứ tự tiếng Việt mong muốn. Nếu dịch vụ đã có dữ liệu, kiểm tra đường dẫn mount trước khi khởi tạo.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · initdb](https://www.postgresql.org/docs/current/app-initdb.html)
