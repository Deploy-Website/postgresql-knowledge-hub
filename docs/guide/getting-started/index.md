# Getting Started

Cài server bằng gói hệ điều hành hoặc Docker, sau đó dùng psql xác nhận kết nối trước khi tạo database riêng. Tách từng bước để tìm lỗi đúng lớp.

## Thực hành trên dòng lệnh

```bash
pg_isready -h 127.0.0.1 -p 5432
psql -h 127.0.0.1 -p 5432 -U postgres -d postgres -c "SELECT version()"
```

## Đọc kết quả

accepting connections cho biết server đang nhận kết nối. Bước đăng nhập còn phụ thuộc mật khẩu và HBA. Thay user, port theo cài đặt thực tế.

## Chọn môi trường để bắt đầu

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Installation](installation.md) | Chọn gói Ubuntu khi cần học cấu trúc service, đường dẫn cấu hình và quyền hệ điều hành |
| [Chạy PostgreSQL bằng Docker](docker.md) | Chọn Docker khi cần lab riêng theo major version, kiểm tra volume và cổng trước khi tạo dữ liệu |
| [Kết nối PostgreSQL bằng psql](psql.md) | Kết nối bằng đúng role, xác nhận database, thử một giao dịch rollback và ghi lại mã lỗi |

### Đọc thêm

- [Architectural Fundamentals](architectural-fundamentals.md)
- [Creating a Database](creating-a-database.md)

!!! tip "Bài tập tự kiểm tra"

    Tạo database học tập, mở lại psql và xác nhận current_database(). Nếu dùng Docker, thử khởi động lại container để kiểm tra dữ liệu trên volume.

## Liên quan

- [PostgreSQL Manual · Getting Started](https://www.postgresql.org/docs/current/tutorial-start.html)
