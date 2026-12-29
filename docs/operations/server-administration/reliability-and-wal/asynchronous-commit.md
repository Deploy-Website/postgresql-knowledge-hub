# Asynchronous Commit

Với dữ liệu có thể tạo lại như dấu vết xử lý thử, asynchronous commit cho phép trả thành công trước khi WAL của giao dịch được flush bền vững.

## Thực hành SQL

```sql
CREATE TEMP TABLE staging(n int);
BEGIN;
SET LOCAL synchronous_commit=off;
SHOW synchronous_commit;
INSERT INTO staging VALUES(1);
COMMIT;
SHOW synchronous_commit;
```

## Đọc kết quả

SHOW đầu trả off. Sau COMMIT giá trị trở về cấu hình phiên. Bảng tạm chỉ minh họa phạm vi SET LOCAL. Để đo độ trễ WAL cần bảng thường trong database thử và cùng số lần commit ở hai lượt.

## Đo chi phí theo từng commit

Tạo bảng thường riêng trên lab, bật timing trong psql và chạy từng transaction một. Thay on bằng off trong lượt thứ hai và giữ nguyên số hàng mỗi giao dịch.

```sql
CREATE TABLE public.commit_lab(n int);
BEGIN;
SET LOCAL synchronous_commit=on;
INSERT INTO public.commit_lab VALUES (1);
COMMIT;
```

Chỉ tạo bảng một lần. Lặp lại phần từ BEGIN, thu thời gian COMMIT qua các lượt và so trung vị cùng p95. Một lệnh nạp 10000 hàng rồi commit chỉ đo một lần chờ xác nhận.

!!! warning "Lưu ý khi áp dụng"

    Sau sự cố có thể mất giao dịch vừa được xác nhận. Tránh dùng cho thanh toán hoặc phát sự kiện không thể thu hồi. Giữ fsync bật để bảo vệ tính nhất quán.

## Liên quan

- [Reliability and the Write-Ahead Log](index.md)
- [PostgreSQL Manual · Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
