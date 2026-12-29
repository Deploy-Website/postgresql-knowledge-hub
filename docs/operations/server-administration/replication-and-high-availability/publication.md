# Publication

Publication mô tả tập thay đổi gửi đi. Trên publisher lab cần wal_level=logical, quyền CREATE trên database và quyền sở hữu bảng. Ví dụ dùng primary key làm replica identity.

## Thực hành SQL

```sql
CREATE TABLE public.lab_orders(id bigint PRIMARY KEY, amount int NOT NULL);
INSERT INTO public.lab_orders VALUES(1,120);
CREATE PUBLICATION shop_pub
FOR TABLE public.lab_orders
WITH (publish='insert,update,delete');
SELECT *
FROM pg_publication_tables
WHERE pubname='shop_pub';
```

## Đọc kết quả

Kỳ vọng một bảng thuộc schema public. Ghi lại cấu trúc để tạo trước ở subscriber. Cấp cho role replication quyền kết nối, USAGE schema và SELECT trên bảng để sao chép lần đầu.

## Cấp quyền và kiểm tra replica identity

Trước khi tạo subscription, chuẩn bị role repl có LOGIN và REPLICATION ở publisher. Trong lab giả định quyền CONNECT vào shop đã có. Chạy GRANT USAGE bằng chủ schema hoặc quản trị viên. Dùng chủ bảng để cấp SELECT cho lần copy ban đầu.

```sql
GRANT USAGE ON SCHEMA public TO repl;
GRANT SELECT ON public.lab_orders TO repl;
SELECT relreplident, relpersistence FROM pg_class
WHERE oid='public.lab_orders'::regclass;
```

Với bảng vừa tạo, d là replica identity mặc định và dùng primary key hiện có. Nếu không có khóa thích hợp, UPDATE hoặc DELETE có thể lỗi ở publisher khi bảng thuộc publication phát loại thay đổi đó. Ưu tiên khóa ổn định để định danh hàng.

Logical replication kết nối đến database cụ thể. Quy tắc HBA dùng database shop và IP subscriber. Từ khóa replication trong trường database của HBA dành cho physical replication. Khi thêm bảng, cấp quyền cho bảng mới và refresh publication ở subscriber.

## Kiểm tra thay đổi sau initial copy

Chỉ chạy đoạn này khi subscriber đã có đơn đầu tiên và bảng đã đạt trạng thái ready. Cập nhật một hàng có khóa xác định để dễ đối chiếu.

```sql
UPDATE public.lab_orders SET amount=175
WHERE id=1
RETURNING id, amount;
```

Trên subscriber, đọc lại id 1 tới khi thấy 175. Nếu không thay đổi, kiểm tra publication có phát UPDATE và worker có đang báo lỗi trên subscriber.

!!! warning "Lưu ý khi áp dụng"

    Danh sách publish không điều khiển dữ liệu copy ban đầu. TRUNCATE bị loại trong ví dụ. DDL và trạng thái sequence cần quy trình đồng bộ riêng.

## Liên quan

- [High Availability, Replication & Logical Replication](index.md)
- [Subscription](subscription.md)
- [PostgreSQL Manual · Publication](https://www.postgresql.org/docs/current/sql-createpublication.html)
