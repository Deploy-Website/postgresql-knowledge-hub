# Installation

Trên Ubuntu dùng gói phân phối cho máy học tập. Server quản lý file dữ liệu và client psql gửi truy vấn. Ghi lại major version thực tế vì phiên bản mặc định phụ thuộc Ubuntu.

## Thực hành trên dòng lệnh

```bash
sudo apt update
sudo apt install postgresql postgresql-client
pg_lsclusters
sudo -u postgres psql -X -d postgres -c "SELECT version(), current_user"
```

## Đọc kết quả

Đọc cột Port và Status. Nếu có nhiều cluster, thêm -p với cổng tương ứng. Trên cấu hình peer mặc định cho socket, tài khoản hệ điều hành postgres có thể đăng nhập cùng tên mà không nhập mật khẩu.

!!! warning "Lưu ý khi áp dụng"

    Nếu trạng thái down, xem file log mà pg_lsclusters liệt kê. Nếu peer thất bại, kiểm tra user hệ điều hành và quy tắc HBA đầu tiên khớp. Không mở cổng ra Internet để sửa lỗi local.

## Liên quan

- [Getting Started](index.md)
- [Tài liệu dự án · Installation](https://www.postgresql.org/download/linux/ubuntu/)
