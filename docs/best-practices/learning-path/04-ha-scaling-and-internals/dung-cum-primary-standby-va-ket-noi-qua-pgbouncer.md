# Dựng cụm Primary – Standby và kết nối qua PgBouncer

Dựng lab Linux có primary pg1, standby pg2 cùng major và PgBouncer tại pool.lab. Giả định DNS nội bộ hoạt động, role repl đã có LOGIN REPLICATION và pg1 cho phép replication từ pg2 bằng SCRAM.

## Thực hành trên dòng lệnh

```bash
pg_basebackup -h pg1 -U repl -D /lab/standby -R -X stream -P
pg_ctl -D /lab/standby -l /lab/standby.log -w start
psql -h pg2 -U app -d appdb -c "SELECT pg_is_in_recovery()"
```

## Đọc kết quả

Chạy trên pg2 bằng chủ dịch vụ, dùng thư mục trống, passfile cho kết nối lại và cấu hình listen_addresses cùng HBA chỉ cho mạng lab. -R tạo standby.signal và ghi thông tin upstream. Kỳ vọng true trên pg2, trạng thái streaming trên pg1.

## Đặt pool trước primary

Trên máy pool.lab, thêm route vào pgbouncer.ini của instance lab có sẵn xác thực SCRAM cho app. Khai báo đúng một mục cho mỗi phần và giới hạn địa chỉ lắng nghe ở mạng lab.

```ini
[databases]
appdb = host=pg1 port=5432 dbname=appdb

[pgbouncer]
pool_mode = transaction
default_pool_size = 5
listen_port = 6432
```

Sau khi nạp lại cấu hình, mở phiên qua pool và đối chiếu với pg2.

```bash
psql -h pool.lab -p 6432 -U app -d appdb -c "SELECT inet_server_addr(), pg_is_in_recovery()"
```

Kỳ vọng địa chỉ pg1 và false. Tạo một đơn thử qua pool, commit rồi đọc trực tiếp pg2. Đo khoảng thời gian tới lần đầu đọc thấy đơn. Nếu không thấy, kiểm tra cùng database, trạng thái WAL receiver và replay LSN.

!!! warning "Lưu ý khi áp dụng"

    PgBouncer giữ pool riêng theo database và user. Nếu trỏ trực tiếp pg1, đổi leader cần cập nhật route và tái kết nối backend. Muốn chuyển tự động hãy trỏ tới proxy kiểm tra vai trò primary.

## Liên quan

- [Giai đoạn 4 · HA, mở rộng và kiến trúc lõi](index.md)
- [Diễn tập failover với Patroni](dien-tap-failover-voi-patroni.md)
- [Tài liệu dự án · Dựng cụm Primary – Standby và kết nối qua PgBouncer](https://www.pgbouncer.org/config.html)
