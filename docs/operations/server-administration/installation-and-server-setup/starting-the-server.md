# Starting the Server

Sau khi deploy, health check chuyển xanh nhưng API ghi đơn hàng vẫn lỗi. Tách ba câu hỏi khi kiểm tra startup. Có đúng tiến trình đang chạy? PostgreSQL có nhận kết nối? Role ứng dụng có làm được việc cần làm?

## Chọn đúng công cụ quản lý

Cluster tự tạo trong [bài initdb](creating-a-cluster-with-initdb.md) dùng `pg_ctl`. Nếu cluster thuộc systemd, Windows Service hoặc operator, dùng chính công cụ đang quản lý nó. Hai bộ điều khiển có thể cùng cố khởi động khi một bên thấy tiến trình dừng.

Trong terminal của bài trước, chạy `pg_ctl status` và `pg_isready -h 127.0.0.1 -p 56439`. Với lab chưa chạy, mong đợi không có server. Nếu thấy phản hồi, xác định chủ cổng trước. `no response` cũng có thể do tiến trình khác chiếm cổng mà không nói giao thức PostgreSQL.

=== "Bash"

    ```bash
    pg_ctl -D "$PGDATA" -l "$LAB/server.log" \
      -o "-c listen_addresses=127.0.0.1 -p 56439" -w -t 60 start
    tail -n 20 "$LAB/server.log"
    ```

=== "PowerShell"

    ```powershell
    pg_ctl -D $env:PGDATA -l "$LAB\server.log" -o "-c listen_addresses=127.0.0.1 -p 56439" -w -t 60 start
    Get-Content "$LAB\server.log" -Tail 20
    ```

`listen_addresses` giới hạn TCP ở loopback. Linux còn có Unix socket. Nếu thư mục socket mặc định của gói không cho user lab ghi, thêm `-k $LAB` vào chuỗi `-o` trong Bash, giữ nguyên hai tùy chọn TCP. `-t 60` chỉ giới hạn thời gian client chờ. Server vẫn có thể đang recovery sau timeout.

## Kiểm tra từ ngoài vào

```bash
pg_ctl status
pg_isready -h 127.0.0.1 -p 56439 -t 3
psql -X -h 127.0.0.1 -p 56439 -U ops_admin -d postgres
```

`pg_isready` trả mã 0 khi nhận kết nối, 1 khi server từ chối tạm thời, 2 khi không phản hồi và 3 khi không thực hiện được phép thử vì tham số không hợp lệ. Probe có thể trả 0 dù mật khẩu sai.

Chạy trong psql. Câu ghi dưới đây chỉ xác minh khả năng tạo bảng thường của **role lab** trên node ghi. Dùng tên không trùng với đối tượng có sẵn.

```sql
SELECT pg_postmaster_start_time(), pg_is_in_recovery(),
       inet_server_port(), current_user;
BEGIN;
CREATE TABLE public.ops_write_probe (id integer PRIMARY KEY);
INSERT INTO public.ops_write_probe VALUES (1) RETURNING id;
ROLLBACK;
```

Kỳ vọng cổng `56439`, recovery `false`, trả `1`, sau rollback không còn bảng lab. Ứng dụng thường không cần quyền tạo bảng. Khi nghiệm thu ứng dụng, dùng nghiệp vụ thử đã kiểm soát, tránh trigger gọi dịch vụ ngoài và sequence có tác dụng tồn tại sau rollback.

## Khi startup thất bại

| Dòng log hoặc triệu chứng | Việc cần làm trước khi thử lại |
| --- | --- |
| `Address already in use` | Đối chiếu PID lắng nghe và cấu hình port. Không dừng tiến trình lạ |
| `database files are incompatible with server` | So `PG_VERSION` với major của binary do service gọi |
| `lock file "postmaster.pid" already exists` | Đối chiếu PID, command line, volume và node khác có thể đang giữ storage. Không xóa file khi chưa loại trừ server còn sống |
| `database system is starting up` | Đọc các dòng redo, lỗi đọc WAL và I/O. Restart liên tục có thể làm chậm recovery |

## Dừng sau khi làm xong các bài lab

Thoát psql bằng `\q`. Chỉ dừng khi đã đối chiếu đúng `PGDATA`. Để tiếp tục bài TLS hoặc cấu hình, giữ server chạy.

```bash
pg_ctl status
pg_ctl -m fast -w -t 60 stop
pg_ctl status
```

`smart` chờ client tự rời, có thể bị pool giữ vô hạn. `fast` cắt session, hủy transaction đang chạy và shutdown có kiểm soát. `immediate` bỏ qua shutdown bình thường và lần sau cần crash recovery. Trước bảo trì hãy ngừng nhận request và cho pool trả kết nối.

## Câu hỏi phỏng vấn

??? question "Tại sao probe xanh nhưng INSERT lỗi read-only?"
    Standby có thể nhận truy vấn đọc. Kiểm tra `pg_is_in_recovery()`, `SHOW transaction_read_only` và đường định tuyến của writer. Primary cũng có thể mở transaction chỉ đọc.

??? question "Client mất kết nối lúc COMMIT vì restart. Retry ngay được không?"
    Có thể server đã commit trước khi client nhận phản hồi. Tra cứu theo mã yêu cầu duy nhất và áp dụng cơ chế idempotency trước khi gửi lại.

## Liên quan

- [pg_ctl](https://www.postgresql.org/docs/current/app-pg-ctl.html) · [pg_isready](https://www.postgresql.org/docs/current/app-pg-isready.html) · [Shutdown](https://www.postgresql.org/docs/current/server-shutdown.html)
- [Ngân sách kết nối](../server-configuration/connections.md) · [TLS](ssl.md)
