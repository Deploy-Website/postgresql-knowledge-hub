# High Availability (HA)

Một hệ HA cần bầu leader, ngăn node cũ tiếp tục ghi và chuyển client tới node mới. Patroni có thể dùng etcd hoặc Consul làm DCS, HAProxy kiểm tra vai trò, Keepalived quản lý VIP nếu hạ tầng hỗ trợ.

## Thực hành SQL

```sql
SELECT inet_server_addr(), pg_is_in_recovery(), current_setting('transaction_read_only');
```

## Đọc kết quả

Ghi kết quả qua từng proxy và trực tiếp từng node. Trong trạng thái ổn định cần đúng một primary nhận ghi. Xác nhận bằng giao dịch thử có ID duy nhất trong lab.

## Kiểm tra endpoint ghi từ trong ra ngoài

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Patroni](patroni.md) | Xác minh leader còn giữ lock trong DCS và đúng một node trả HTTP 200 cho /primary |
| [HAProxy](haproxy.md) | Kiểm tra cả REST lẫn cổng SQL từ máy proxy rồi mở kết nối mới đến frontend |
| [Keepalived](keepalived.md) | Khi từng proxy đều tốt nhưng VIP không truy cập được, xác minh nơi giữ IP và đường mạng từ client |

### Đọc thêm

- [Consul](consul.md)
- [etcd](etcd.md)

!!! tip "Bài tập tự kiểm tra"

    Khi DCS mất quorum, ưu tiên loại nguy cơ hai primary. Đừng đồng nhất truy cập được VIP với có quyền ghi an toàn.

## Liên quan

- [PostgreSQL Manual · High Availability (HA)](https://www.postgresql.org/docs/current/high-availability.html)
