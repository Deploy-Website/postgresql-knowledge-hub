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

## Tách lỗi kết nối khỏi lỗi đồng bộ bảng

Trên subscriber, kiểm tra tình trạng từng bảng rồi đối chiếu worker. Truy vấn chỉ đọc metadata và không hiển thị chuỗi kết nối chứa thông tin nhạy cảm.

```sql
SELECT s.subname, r.srrelid::regclass AS relation, r.srsubstate
FROM pg_subscription s JOIN pg_subscription_rel r ON r.srsubid=s.oid
WHERE s.subname='shop_sub';
SELECT pid, relid::regclass, received_lsn, latest_end_lsn
FROM pg_stat_subscription WHERE subname='shop_sub';
```

Trạng thái d biểu thị đang copy, r cho biết bảng sẵn sàng cho replication bình thường. Nếu bảng kẹt ở giai đoạn copy, kiểm tra SELECT trên publisher, dữ liệu trùng ở đích và dung lượng. Nếu thiếu PID, xem log xác thực, chứng thư và giới hạn worker.

Khi publication có thêm bảng, dựng schema tương thích ở đích trước rồi chạy `ALTER SUBSCRIPTION shop_sub REFRESH PUBLICATION;` ngoài transaction. Chờ bảng mới sẵn sàng. Mặc định refresh có thể copy dữ liệu ban đầu nên kiểm tra dữ liệu có sẵn ở đích.

!!! warning "Lưu ý khi áp dụng"

    Mặc định tạo slot giữ WAL trên nguồn. Khi kết thúc lab, DROP SUBSCRIPTION shop_sub lúc nguồn còn kết nối được và xác minh slot được dọn. Dừng subscriber kéo dài có thể làm đầy đĩa nguồn.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [Publication](publication.md)
- [PostgreSQL Manual · Subscription](https://www.postgresql.org/docs/current/sql-createsubscription.html)
