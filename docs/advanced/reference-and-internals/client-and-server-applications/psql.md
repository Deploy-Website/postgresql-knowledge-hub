# psql

Khi triển khai migration từ CI, cần mã thoát rõ ràng nếu một câu lệnh thất bại. Tạo file check.sql chứa `SELECT current_database(), current_user, version();` rồi chạy trong lab.

## Thực hành trên dòng lệnh

```bash
psql -X -v ON_ERROR_STOP=1 --single-transaction -d appdb -f check.sql
```

## Đọc kết quả

Thêm dấu chấm phẩy cuối SQL. -X bỏ qua psqlrc, -f cho biết số dòng lỗi. Thử thêm SELECT 1/0 vào cuối file và kiểm tra exit code 3 của lỗi script khi kết nối vẫn hoạt động.

!!! warning "Lưu ý khi áp dụng"

    Không dùng --single-transaction với CREATE DATABASE hoặc CREATE INDEX CONCURRENTLY. Tránh tự COMMIT trong file khi dựa vào tính nguyên tử của tùy chọn này.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · psql](https://www.postgresql.org/docs/current/app-psql.html)
