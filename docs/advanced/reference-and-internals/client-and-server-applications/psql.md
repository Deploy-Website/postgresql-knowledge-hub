# psql

Khi triển khai migration từ CI, cần mã thoát rõ ràng nếu một câu lệnh thất bại. Tạo file check.sql chứa `SELECT current_database(), current_user, version();` rồi chạy trong lab.

## Thực hành trên dòng lệnh

```bash
psql -X -v ON_ERROR_STOP=1 --single-transaction -d appdb -f check.sql
```

## Đọc kết quả

Thêm dấu chấm phẩy cuối SQL. -X bỏ qua psqlrc, -f cho biết số dòng lỗi. Thử thêm SELECT 1/0 vào cuối file và kiểm tra exit code 3 của lỗi script khi kết nối vẫn hoạt động.

## Dùng biến an toàn trong script

Tạo file inspect.sql với nội dung dưới. Đây là cú pháp của psql, bao gồm meta-command và biến, nên cần chạy qua psql. Đặt tên bảng và giá trị lọc ở hai biến riêng để kiểm tra cách quote.

```text
\conninfo
\timing on
SELECT schemaname, tablename
FROM pg_catalog.:"view_name"
WHERE schemaname = :'schema_name'
ORDER BY tablename LIMIT 5;
```

Trong shell chạy `psql -X -d appdb -v ON_ERROR_STOP=1 -v view_name=pg_tables -v schema_name=pg_catalog -f inspect.sql`. Kỳ vọng tối đa năm dòng từ pg_catalog. Cú pháp dấu nháy kép tạo identifier, dấu nháy đơn tạo literal. Không truyền nguyên biểu thức SQL từ người dùng vào biến trần.

Khi script lỗi, xem số dòng trước khi chạy lại. Mã 2 chỉ tình huống mất kết nối ở chế độ không tương tác. Nếu mất kết nối đúng lúc COMMIT, tra bảng lịch sử migration trước khi quyết định retry.

!!! warning "Lưu ý khi áp dụng"

    Không dùng --single-transaction với CREATE DATABASE hoặc CREATE INDEX CONCURRENTLY. Tránh tự COMMIT trong file khi dựa vào tính nguyên tử của tùy chọn này.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · psql](https://www.postgresql.org/docs/current/app-psql.html)
