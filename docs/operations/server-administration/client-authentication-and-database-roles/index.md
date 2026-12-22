# Client Authentication & Database Roles

Một tài khoản đăng nhập được bằng psql trên máy chủ nhưng API lại báo lỗi. Hãy lần theo đúng đường kết nối và dừng ở lớp đầu tiên có bằng chứng thất bại.

## Bản đồ chẩn đoán

| Dấu hiệu quan sát | Lớp cần kiểm tra | Phép thử kế tiếp |
| --- | --- | --- |
| Timeout hoặc `connection refused` | DNS, TCP, listener, firewall | [Kiểm tra cổng và endpoint](../installation-and-server-setup/starting-the-server.md) |
| `certificate verify failed` | CA, thời hạn, SAN, TLS ở proxy | [Thử đúng và sai hostname](../installation-and-server-setup/ssl.md) |
| `no pg_hba.conf entry` | Loại kết nối, IP nguồn, database, role | [Tìm rule đầu tiên khớp](the-pg_hbaconf-file.md) |
| `password authentication failed` | Secret, role, phương thức, driver | [Thử SCRAM bằng login riêng](authentication-methods.md) |
| `permission denied for database` | Quyền `CONNECT` | [Kiểm tra quyền hiệu lực](../../security.md) |
| `permission denied for schema` hoặc `table` | `USAGE`, quyền đối tượng, role hiện tại | [Roles và membership](../../security.md) |
| Chỉ bảng tạo sau deploy bị lỗi | Role thực thi DDL và default ACL | [Default Privileges](default-privileges.md) |
| Service không đọc được file sau khi đổi volume trên RHEL | Quyền OS, mount, SELinux | [Đối chiếu AVC và nhãn](selinux.md) |

## Chụp danh tính của kết nối thành công

Chạy câu này bằng ứng dụng hoặc psql đi qua đúng host, port, database và TLS của ứng dụng. Không đính kèm DSN chứa mật khẩu vào ticket.

```sql
SELECT current_database(), session_user, current_user,
       inet_client_addr(), inet_server_addr(), inet_server_port(),
       current_setting('application_name') AS app,
       pg_backend_pid(), s.ssl, s.version
FROM pg_stat_ssl AS s WHERE s.pid = pg_backend_pid();

SELECT has_database_privilege(current_database(), 'CONNECT') AS can_connect,
       current_schemas(true) AS effective_search_path;
```

`session_user` thường là login ban đầu, `current_user` quyết định quyền khi thực thi. `inet_client_addr()` có thể là IP pooler hoặc `NULL` với socket. `current_schemas(true)` liệt kê schema hiện hữu có thể tìm kiếm, gồm cả schema ngầm định. Nếu lỗi xảy ra trước khi đăng nhập, dùng log phía server và dữ liệu phía client vì chưa có phiên để chạy SQL.

## Tình huống bàn giao sau deploy

Giả sử `orders_api` đọc được `sales.orders` nhưng không đọc được `sales.order_items`. Chạy bằng tài khoản được phép kiểm tra, thay đúng tên có thật. Truy vấn dưới đây dùng `to_regclass` để tránh báo lỗi khi bảng không tồn tại, với điều kiện phiên kiểm tra truy cập được schema.

```sql
WITH objects(name) AS (
  VALUES ('sales.orders'), ('sales.order_items')
)
SELECT name, to_regclass(name) AS found,
       has_table_privilege(current_user, to_regclass(name), 'SELECT') AS readable
FROM objects;
```

- `found` trống ở cả hai bảng trên database lab mới là kết quả bình thường. Trên hệ thống thật, đối chiếu database, schema, chữ hoa thường và trạng thái migration.
- Bảng tồn tại nhưng `readable = false` dẫn tới kiểm tra owner, ACL và membership. Nếu chỉ bảng mới bị lỗi, thử tạo bảng kế tiếp bằng đúng role migration trong staging.
- `readable = true` nhưng không thấy dòng mong đợi thì kiểm tra điều kiện truy vấn, snapshot, tenant và Row-Level Security. Quyền mức bảng không đảm bảo nhìn thấy mọi dòng. Cũng có thể chỉ được cấp quyền ở một số cột.

!!! tip "Đóng sự cố bằng kiểm thử hai chiều"
    Xác nhận thao tác được phép thành công và thao tác ngoài phạm vi vẫn bị từ chối. Ví dụ role báo cáo đọc được bảng mới nhưng không có `UPDATE` hay `CREATE`. Lặp lại sau reconnect để loại trừ việc chỉ sửa trong một session.

## Câu hỏi phỏng vấn

??? question "Đã cấp SELECT nhưng ứng dụng vẫn báo permission denied for schema. Thiếu gì?"
    Role cần `USAGE` để tra đối tượng trong schema. Kiểm tra cả role thực thi lẫn schema trong câu SQL. `CREATE` trên schema cho phép tạo đối tượng và không cần cho tác vụ chỉ đọc.

??? question "Tại sao localhost chạy được mà cùng mật khẩu qua TCP lại lỗi?"
    Trên Unix, psql không chỉ định host có thể dùng socket và peer. TCP có thể đi qua rule khác, địa chỉ IPv6 hoặc proxy. So sánh đường thực tế bằng `\conninfo` và log trước khi đổi secret.

## Liên quan

- [PostgreSQL – Client authentication](https://www.postgresql.org/docs/current/client-authentication.html) · [Access privilege inquiry functions](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-INFO-ACCESS-TABLE) · [Row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Quy trình kiểm tra TLS](../installation-and-server-setup/ssl.md)
