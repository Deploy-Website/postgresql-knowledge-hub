# Setting Parameters

Bạn sửa `postgresql.conf`, reload thành công nhưng `SHOW` vẫn trả giá trị cũ. Bài này giúp tách giá trị trên đĩa, giá trị server có thể áp dụng và giá trị phiên đang dùng.

## Tìm nguồn đang có hiệu lực

Chạy bằng quản trị lab. `pg_file_settings` mặc định chỉ dành cho superuser. `sourcefile` có thể bị ẩn do thiếu quyền hoặc tham số đến từ nguồn khác.

```sql
SHOW config_file;
SELECT name, setting, unit, context, source, sourcefile, sourceline,
       boot_val, reset_val, pending_restart
FROM pg_settings
WHERE name IN ('work_mem', 'max_connections', 'port', 'log_min_duration_statement');

SELECT seqno, sourcefile, sourceline, name, setting, applied, error
FROM pg_file_settings
WHERE name IN ('work_mem', 'max_connections', 'port') OR error IS NOT NULL
ORDER BY seqno;
```

Đọc file theo `seqno` kể cả các file include. Khi một dòng bị dòng sau ghi đè, `applied = false` có thể đi cùng `error IS NULL`. View đọc **nội dung file hiện tại**. Nếu chưa reload, nó có thể khác cấu hình đang chạy.

| `context` | Cách thay đổi | Cần xác minh |
| --- | --- | --- |
| `postmaster` | Restart có kế hoạch | Thời điểm khởi động và giá trị mới |
| `sighup` | Reload | Log server và giá trị sau khi xử lý tín hiệu |
| `backend`, `superuser-backend` | Giá trị file sau reload cho kết nối mới | Kết nối vật lý mới, chú ý quyền |
| `user`, `superuser` | Có thể `SET` trong phiên nếu đủ quyền | Phạm vi transaction, phiên và nguồn đặt mặc định |
| `internal` | Server xác định | Không thể đổi bằng `SET` |

## Thực hành 1 — Ba giá trị trong một phiên

Mở psql mới. Giả sử ban đầu `work_mem` là `4MB`.

```sql
SHOW work_mem;
SET work_mem = '8MB';
BEGIN;
SET LOCAL work_mem = '32MB';
SELECT current_setting('work_mem'), source, reset_val, unit
FROM pg_settings WHERE name = 'work_mem';
COMMIT;
SHOW work_mem;
RESET work_mem;
SHOW work_mem;
```

Giữa transaction, giá trị là `32MB`. Sau commit còn `8MB`. Sau `RESET` trở về mặc định của phiên, có thể đã bao gồm cấu hình role. `boot_val` là giá trị khởi đầu khi không có nguồn ghi đè. Với pool, dùng `SET LOCAL` trong transaction bao quanh truy vấn để giới hạn ảnh hưởng lên người mượn sau.

### Nếu chỉ một tài khoản bị khác

```sql
SELECT coalesce(d.datname, '*') AS db, coalesce(r.rolname, '*') AS role_name,
       cfg
FROM pg_db_role_setting s
LEFT JOIN pg_database d ON d.oid = s.setdatabase
LEFT JOIN pg_roles r ON r.oid = s.setrole
CROSS JOIN LATERAL unnest(s.setconfig) AS u(cfg)
WHERE cfg LIKE 'work_mem=%';
```

Trong các mặc định đăng nhập, thiết lập cho cặp role/database cụ thể ưu tiên hơn role riêng, rồi đến database riêng. `SET ROLE` không chạy lại các mặc định đăng nhập. Kiểm tra thêm client startup options và lệnh khởi tạo pool.

## Thực hành 2 — Reload chưa đủ

Chỉ làm trên lab có `max_connections = 100` và không có nguồn ghi đè. Giữ phiên quản trị mở. Sao lưu file rồi thêm dòng sau vào cuối `postgresql.conf`.

```ini
max_connections = 110
```

Chạy `SELECT pg_reload_conf()` ở chế độ autocommit. Đợi log báo nhận SIGHUP rồi chạy lại hai truy vấn đầu trong **cùng phiên**. Sau khi quan sát, bỏ đúng dòng vừa thêm và reload lần nữa. Không cần restart cho bài này.

| Mốc đo trên PostgreSQL 16.15 Windows | `setting` | `pending_restart` |
| --- | ---: | --- |
| Trước sửa | 100 | false |
| Sau reload, phiên đang mở | 100 | true |
| Sau reload, phiên mở mới trong lần thử | 100 | false |
| Phục hồi file và reload, phiên ban đầu | 100 | false |

Log ghi `parameter "max_connections" cannot be changed without restarting the server`. Dòng `110` trong `pg_file_settings` có `applied = false`. Kết quả phiên mới là quan sát trên môi trường lab, không nên dùng làm quy tắc cho mọi hệ điều hành. Đối chiếu `context`, giá trị đang chạy và log trước khi quyết định.

!!! warning "Thận trọng với ALTER SYSTEM"
    `ALTER SYSTEM` ghi vào `postgresql.auto.conf`, được đọc sau `postgresql.conf`. Tham số truyền khi chạy `postgres -c` còn có thể ghi đè cả hai. Không chạy `ALTER SYSTEM` trong transaction. Nếu trước đó có giá trị riêng ở auto.conf, khôi phục giá trị đó. Chỉ dùng `ALTER SYSTEM RESET tên_tham_số` khi muốn bỏ hẳn lớp ghi đè đó. Sau đó reload hoặc restart theo context.

## Câu hỏi phỏng vấn

??? question "pg_reload_conf() trả true có đảm bảo mọi dòng hợp lệ?"
    Hàm xác nhận gửi tín hiệu. Kiểm tra log, `pg_file_settings.error` và giá trị hiệu lực. Một số thay đổi cần restart dù cú pháp đúng.

??? question "Đổi ALTER ROLE rồi mở tab mới trên ứng dụng có đủ không?"
    Tab mới có thể mượn lại backend cũ. Tạo kết nối vật lý mới bằng đúng role và database, so PID, `source` và `SHOW` rồi mới lập kế hoạch thay dần các kết nối pool.

## Liên quan

- [Setting Parameters](https://www.postgresql.org/docs/current/config-setting.html) · [pg_file_settings](https://www.postgresql.org/docs/current/view-pg-file-settings.html) · [ALTER SYSTEM](https://www.postgresql.org/docs/current/sql-altersystem.html)
- [Server Configuration](index.md) · [Connections](connections.md)
