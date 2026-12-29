# Không thể kết nối PostgreSQL

## Kiểm tra theo tầng

1. **Service**: PostgreSQL đã chạy và đang listen đúng port?
2. **Network**: port có được publish/forward từ Docker hoặc WSL không?
3. **Auth**: tên database/user/password và `pg_hba.conf`?
4. **TLS**: server yêu cầu SSL hay chứng chỉ không tin cậy?

## Các lệnh hữu ích

```bash
# Trong Linux/WSL
ss -ltn | grep 5432
pg_isready -h 127.0.0.1 -p 5432

docker ps
docker logs --tail 100 pgdocs-db
```

Nếu client Windows kết nối Docker trong WSL, kiểm tra IP/port mapping trên cả Windows và WSL; `localhost` có thể hoạt động khác nhau theo WSL networking mode.

## Đọc thông báo lỗi

| Thông báo | Bằng chứng | Kiểm tra kế tiếp |
| --- | --- | --- |
| connection timed out | Không hoàn thành kết nối trong thời hạn | Kiểm tra DNS, route, firewall từ máy client |
| connection refused | Kết nối TCP bị từ chối | Đối chiếu port mapping và listen_addresses |
| no pg_hba.conf entry | Server đã nhận yêu cầu | So địa chỉ nguồn mà server thấy, database, user và SSL với thứ tự HBA |
| password authentication failed | Đã tới bước xác thực | Kiểm tra role, secret được ứng dụng nạp và log phía server |
| database does not exist | Database được yêu cầu không có trên instance đó | Khai báo rõ -d và xác nhận đúng cluster |

## Kiểm tra sau khi sửa

Dùng lại đường kết nối của ứng dụng với thời hạn cụ thể. Ví dụ này dành cho shell Linux và máy lab local.

```bash
PGCONNECT_TIMEOUT=5 psql -X -h 127.0.0.1 -p 5432 -U app -d appdb
```

Trong phiên vừa mở, kiểm tra danh tính và trạng thái TLS.

```sql
SELECT current_database(), current_user, inet_server_addr(), inet_server_port();
SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```

Nếu đi qua proxy, kết quả pg_stat_ssl mô tả đoạn từ proxy tới PostgreSQL. Kiểm tra riêng chứng thư ở phía client. Dùng [hướng dẫn xác thực](../operations/server-administration/client-authentication-and-database-roles/index.md) khi cần sửa HBA.

## Khi đã đăng nhập nhưng truy vấn bị từ chối

Chạy bằng chính role ứng dụng. Ví dụ dùng bảng shop.orders của [bài tạo database](../guide/getting-started/creating-a-database.md).

```sql
SELECT current_database(), session_user, current_user, current_schemas(true);
SELECT has_schema_privilege(current_user,'shop','USAGE') AS schema_usage;
```

Nếu schema tồn tại và USAGE là true, chạy tiếp `SELECT has_table_privilege(current_user,'shop.orders','SELECT');`. Khi câu lệnh báo relation does not exist, kiểm tra tên có phân biệt hoa thường, database và thời điểm migration hoàn tất. Nếu quyền đầy đủ mà dữ liệu rỗng, kiểm tra RLS và điều kiện lọc trong view. Không dùng tài khoản quản trị làm tài khoản dịch vụ để vượt qua lỗi này.

Tham khảo: [Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html).
