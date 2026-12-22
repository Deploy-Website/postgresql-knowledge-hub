# Authentication Methods

Khi chuyển sang SCRAM, một ứng dụng vẫn chạy nhưng job đêm mất kết nối sau lần xoay mật khẩu đầu tiên. Tìm nguyên nhân bằng cách tách phương thức HBA, loại thông tin xác thực đã lưu và khả năng của từng client.

## Chọn theo đường kết nối

| Phương thức | Server kiểm tra | Điều kiện cần xem |
| --- | --- | --- |
| `peer` | Tên tài khoản OS do kernel cung cấp | Unix socket, ánh xạ qua `pg_ident.conf` nếu cần |
| `scram-sha-256` | Bằng chứng client biết mật khẩu | Driver hỗ trợ SCRAM, verifier phù hợp, dùng thêm TLS để bảo vệ lưu lượng |
| `cert` | Chứng chỉ client được CA tin cậy và danh tính phù hợp | `hostssl`, ánh xạ tên, cấp mới và thu hồi chứng chỉ |
| `password` | Client gửi mật khẩu dạng rõ ở lớp giao thức PostgreSQL | Nếu dùng phải bảo vệ đường truyền. Tránh khi có thể chọn SCRAM |
| `trust` | Không yêu cầu bằng chứng danh tính | Bất kỳ ai lọt qua rule đều có thể khai tên role mà rule cho phép. Không dùng cho tuyến ứng dụng |

Chứng chỉ **server** giúp client kiểm tra đích. Chứng chỉ **client** giúp server kiểm tra người gọi. SCRAM xác thực mật khẩu nhưng không tự mã hóa toàn bộ SQL và kết quả.

## Lab — Tạo login thử không ghi mật khẩu vào bài

Dùng psql mới với quản trị [lab TLS](../installation-and-server-setup/ssl.md). Kiểm tra tên chưa tồn tại. Các lệnh chạy autocommit để phiên thứ hai đăng nhập được. `\password` là meta-command của psql, nhập secret riêng khi được hỏi.

```sql
SHOW password_encryption;
SELECT rolname FROM pg_roles WHERE rolname = 'ops_scram_probe';
```

Chỉ tiếp tục nếu truy vấn không trả dòng. Trong **psql** chạy từng dòng sau.

```text
SET password_encryption = 'scram-sha-256';
CREATE ROLE ops_scram_probe LOGIN CONNECTION LIMIT 1;
\password ops_scram_probe
RESET password_encryption;
```

Lab mặc định cho `PUBLIC` kết nối `postgres`. Trên môi trường giới hạn chặt hơn, kiểm tra `CONNECT` trước. Dùng truy vấn sau bằng superuser lab để xác định định dạng, tránh in nội dung verifier.

```sql
SELECT rolname, rolcanlogin, rolvaliduntil,
       CASE WHEN rolpassword IS NULL THEN 'unset'
            WHEN rolpassword LIKE 'SCRAM-SHA-256$%' THEN 'scram'
            ELSE 'other' END AS format
FROM pg_authid WHERE rolname = 'ops_scram_probe';
```

Từ terminal thứ hai, đứng tại nơi chứa bản công khai của chứng chỉ lab. Tùy chọn `-W` yêu cầu nhập mật khẩu. Thử một lần bằng mật khẩu đúng rồi một lần bằng giá trị sai **chỉ trên lab**.

```bash
psql -X -W -d "host=localhost hostaddr=127.0.0.1 port=56439 dbname=postgres user=ops_scram_probe sslmode=verify-full sslrootcert=server.crt gssencmode=disable" -c "SELECT session_user, current_user"
```

Ca đúng trả hai cột đều là `ops_scram_probe`. Ca sai phải bị từ chối ở lớp xác thực mật khẩu. Nếu báo lỗi certificate hay HBA, giải quyết lớp đó trước. Khi client đã thoát, quay lại phiên quản trị để dọn role vừa tạo.

```sql
DROP ROLE ops_scram_probe;
```

## Chuyển hệ thống cũ sang SCRAM theo từng nhóm

1. Kiểm kê phiên bản driver, công cụ backup, exporter, BI, pooler và các job ít chạy. Kiểm tra riêng cả hai chặng nếu pooler xác thực lại với PostgreSQL.
2. Tạo login thử có quyền tối thiểu và verifier SCRAM. Thử kết nối mới từ từng loại client trong staging. Kiểm tra đăng nhập lẫn truy vấn nghiệp vụ được phép.
3. Đặt `password_encryption` cho những lần đặt mật khẩu tiếp theo, xoay secret từng nhóm và thay dần kết nối. Theo dõi lỗi xác thực, hàng chờ pool và tỷ lệ reconnect. Giữ phương án quay lại bản client tương thích hoặc login dự phòng đã kiểm thử.
4. Khi tất cả role trong phạm vi có verifier phù hợp và client đã được xác minh, đổi rule HBA sang `scram-sha-256`. Kiểm tra rule thực tế, reload theo nền tảng và thử lại job theo lịch.

!!! warning "Đổi HBA về md5 chưa chắc khôi phục được client cũ"
    PostgreSQL 16 có thể tự chọn SCRAM khi rule ghi `md5` nhưng mật khẩu role đã lưu dạng SCRAM. Vì vậy client cũ có thể lỗi ngay khi xoay secret. Đổi `password_encryption` cũng không chuyển đổi verifier hiện hữu. Không sao chép verifier vào ticket hay log.

## Câu hỏi phỏng vấn

??? question "Đổi mật khẩu xong, vì sao API còn hoạt động suốt 30 phút rồi mới lỗi?"
    Kết nối pool đã được xác thực trước khi đổi. Đến lúc thay kết nối, client mới dùng secret hoặc driver không tương thích. Buộc kiểm tra một kết nối vật lý mới trong từng bước rollout.

??? question "Có nên dùng cùng mật khẩu OS postgres cho role database postgres?"
    Hai danh tính có vòng đời độc lập. Dùng cơ chế phù hợp từng đường truy cập, kiểm soát tài khoản OS và tách secret database. Peer có thể xác thực quản trị cục bộ mà không cần mật khẩu database.

## Liên quan

- [Password authentication trên PostgreSQL 16](https://www.postgresql.org/docs/16/auth-password.html) · [Peer](https://www.postgresql.org/docs/current/auth-peer.html) · [Certificate](https://www.postgresql.org/docs/current/auth-cert.html) · [psql](https://www.postgresql.org/docs/current/app-psql.html)
- [Kiểm tra HBA](the-pg_hbaconf-file.md) · [Roles và quyền hiệu lực](../../security.md)
