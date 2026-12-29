# Kết nối PostgreSQL bằng psql

`psql` là client dòng lệnh chính thức để quản trị và chạy SQL.

## Kết nối

```bash
psql -h localhost -p 5432 -U app_user -d appdb
```

Dùng `-W` nếu muốn buộc hỏi mật khẩu. Không đưa mật khẩu vào câu lệnh shell hoặc repository.

## Các lệnh hữu ích

```text
\conninfo       -- Hiển thị kết nối hiện tại
\l              -- Danh sách database
\dt             -- Danh sách table trong search_path
\d+ orders      -- Mô tả bảng orders
\timing on      -- Bật thời gian chạy lệnh
\q              -- Thoát
```

Các chú thích bên phải chỉ để tra cứu. Trong psql hãy nhập từng meta-command ở cột trái, không kèm dấu chấm phẩy.

## Kiểm tra phiên bản

```sql
SELECT version();
SHOW server_version;
SHOW client_encoding;
```

## Thử một giao dịch và đọc lỗi

Dùng database học tập có quyền tạo bảng tạm. Trong cùng cửa sổ psql, tạo bảng ở chế độ autocommit rồi chạy phần còn lại từng dòng để quan sát prompt thay đổi. Lỗi khóa trùng là chủ ý.

```text
CREATE TEMP TABLE cart(id integer PRIMARY KEY);
BEGIN;
INSERT INTO cart VALUES (1);
SAVEPOINT before_retry;
INSERT INTO cart VALUES (1);
\errverbose
ROLLBACK TO SAVEPOINT before_retry;
SELECT * FROM cart;
ROLLBACK;
SELECT count(*) FROM cart;
```

Sau lần INSERT thứ hai, SQLSTATE 23505 cho biết vi phạm UNIQUE. Prompt mặc định chuyển sang trạng thái lỗi. ROLLBACK TO giữ lần thêm đầu tiên nên SELECT trả id 1. ROLLBACK cuối hủy toàn bộ giao dịch, số hàng trở về 0.

Kịch bản này dành cho phiên tương tác mặc định. Khi chạy script tự động, thêm `-X -v ON_ERROR_STOP=1` và xử lý lỗi trong quy trình triển khai. Dùng `\i file.sql` để đọc script trong phiên hiện tại và `\r` để xóa câu lệnh chưa gửi.

Tham khảo: [psql official manual](https://www.postgresql.org/docs/current/app-psql.html).
