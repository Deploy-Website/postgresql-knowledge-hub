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

## Xác nhận dịch vụ sau cài đặt

Trên Ubuntu có postgresql-common, cùng máy có thể chạy nhiều cluster. Chọn đúng cặp version và tên trong pg_lsclusters. Ví dụ dưới giả định dòng 16 main online ở cổng 5432.

```bash
systemctl status postgresql@16-main --no-pager
sudo -u postgres psql -X -p 5432 -d postgres -c "SHOW data_directory"
sudo -u postgres psql -X -p 5432 -d postgres -c "SHOW config_file"
sudo -u postgres psql -X -p 5432 -d postgres -c "SHOW hba_file"
```

Ghi lại ba đường dẫn để phân biệt nơi lưu dữ liệu với cấu hình của gói Ubuntu. Nếu unit chung postgresql ở trạng thái active (exited), vẫn cần kiểm tra unit cụ thể. Khi startup lỗi, dùng `journalctl -u postgresql@16-main -n 50` và file log theo pg_lsclusters.

Thử kết nối TCP bằng role ứng dụng sau khi tạo database. Đăng nhập qua socket bằng sudo chỉ kiểm tra đường local. Nếu TCP từ chối kết nối, xem port và listen_addresses trước khi sửa HBA.

!!! warning "Lưu ý khi áp dụng"

    Nếu trạng thái down, xem file log mà pg_lsclusters liệt kê. Nếu peer thất bại, kiểm tra user hệ điều hành và quy tắc HBA đầu tiên khớp. Không mở cổng ra Internet để sửa lỗi local.

## Liên quan

- [Getting Started](index.md)
- [Tài liệu dự án · Installation](https://www.postgresql.org/download/linux/ubuntu/)
