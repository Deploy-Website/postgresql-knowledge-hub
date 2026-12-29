# Dựng cụm Primary – Standby và kết nối qua PgBouncer

Dựng lab Linux có primary pg1, standby pg2 cùng major và PgBouncer tại pool.lab. Giả định DNS nội bộ hoạt động, role repl đã có LOGIN REPLICATION và pg1 cho phép replication từ pg2 bằng SCRAM.

## Chuẩn bị primary và kiểm tra HBA

Ví dụ mạng riêng có pg1 ở 10.20.0.11, pg2 ở 10.20.0.12. Cả hai dùng PostgreSQL 16 và storage độc lập. Chạy trên pg1 bằng role quản trị trước bước sao chép. Nếu cần tạo repl, chạy CREATE ROLE repl LOGIN REPLICATION rồi dùng `\password repl` trong psql.

```sql
SHOW wal_level;
SHOW max_wal_senders;
SELECT rolname, rolcanlogin, rolreplication FROM pg_roles WHERE rolname='repl';
SELECT line_number, database, user_name, address, auth_method, error
FROM pg_hba_file_rules WHERE error IS NOT NULL OR 'repl'=ANY(user_name);
```

Cần wal_level replica hoặc logical và hai WAL sender còn trống. Với TLS đã cấu hình, thêm dòng `hostssl replication repl 10.20.0.12/32 scram-sha-256` theo đúng thứ tự HBA rồi reload. Trên pg2, đặt passfile quyền 0600, dùng replication ở trường database và hostname khớp pg1. Xác minh chứng thư với sslmode=verify-full và CA của lab.

Trước khi start pg2, kiểm tra bản sao có mang listen_addresses riêng của pg1 hay đường dẫn tuyệt đối ra ngoài PGDATA. Cấu hình lại địa chỉ của pg2 và HBA cho client kiểm thử. Không cho hai instance dùng chung thư mục dữ liệu. Nếu pg_is_in_recovery trả false trên pg2, cô lập instance và kiểm tra standby.signal trước khi cấp traffic.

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
