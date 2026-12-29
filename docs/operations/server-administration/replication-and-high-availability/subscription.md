# Subscription

Subscriber kéo thay đổi từ publication. Chuẩn bị database lab ở cluster khác và tạo bảng trống bằng lệnh đầu bên dưới. Dùng tài khoản quản trị lab, kết nối TLS và passfile của user dịch vụ phía subscriber.

## Thực hành SQL

```sql
CREATE TABLE public.lab_orders(id bigint PRIMARY KEY, amount int NOT NULL);
CREATE SUBSCRIPTION shop_sub
CONNECTION 'host=pub.lab dbname=shop user=repl sslmode=verify-full'
PUBLICATION shop_pub;
SELECT srrelid::regclass, srsubstate
FROM pg_subscription_rel
WHERE srsubid=(SELECT oid
FROM pg_subscription
WHERE subname='shop_sub');
```

## Đọc kết quả

Chạy từng lệnh ở autocommit với CA tin cậy. Chờ trạng thái r rồi kiểm tra đơn id 1. Sửa amount ở publisher, đọc lại bên nhận và ghi thời gian hội tụ. Kiểm tra log cả hai đầu nếu không thấy worker.

!!! warning "Lưu ý khi áp dụng"

    Mặc định tạo slot giữ WAL trên nguồn. Khi kết thúc lab, DROP SUBSCRIPTION shop_sub lúc nguồn còn kết nối được và xác minh slot được dọn. Dừng subscriber kéo dài có thể làm đầy đĩa nguồn.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [Publication](publication.md)
- [PostgreSQL Manual · Subscription](https://www.postgresql.org/docs/current/sql-createsubscription.html)
