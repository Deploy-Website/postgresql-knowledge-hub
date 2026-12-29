# initdb

initdb tạo cluster gồm catalog dùng chung, database postgres và các template. Dùng khi cần một môi trường thử tách biệt. Chạy bằng tài khoản hệ điều hành sẽ sở hữu dịch vụ.

## Thực hành trên dòng lệnh

```bash
initdb -D ./lab-data -U labadmin -E UTF8 --locale=C -A scram-sha-256 -W
```

## Đọc kết quả

Chọn thư mục mới trên volume còn trống. Nhập mật khẩu khi được hỏi. Sau khi lệnh thành công, kiểm tra PG_VERSION và hai file postgresql.conf, pg_hba.conf trước khi khởi động bằng pg_ctl.

!!! warning "Lưu ý khi áp dụng"

    Locale C sắp theo byte, có thể khác thứ tự tiếng Việt mong muốn. Nếu dịch vụ đã có dữ liệu, kiểm tra đường dẫn mount trước khi khởi tạo.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · initdb](https://www.postgresql.org/docs/current/app-initdb.html)
