# The pg_hba.conf File

Bạn thêm một dòng `hostssl` nhưng ứng dụng vẫn kết nối được khi tắt TLS. Bài này tái hiện cách một rule rộng có thể cho phép đường đi ngoài dự kiến và cách kiểm tra mà vẫn giữ lối quản trị.

## Cách PostgreSQL chọn rule

Server xét theo thứ tự, chọn dòng đầu khớp loại kết nối, database, user và địa chỉ client. Khi xác thực theo dòng đó thất bại, server kết thúc yêu cầu. Nếu không có dòng nào khớp, server từ chối.

| Loại | Áp dụng cho |
| --- | --- |
| `local` | Unix-domain socket |
| `host` | TCP có hoặc không có TLS |
| `hostssl` | TCP đã dùng TLS |
| `hostnossl` | TCP không dùng TLS |

`127.0.0.1/32` chỉ bao phủ một địa chỉ IPv4. `::1/128` là loopback IPv6. Qua NAT hoặc pooler, dùng địa chỉ mà PostgreSQL nhìn thấy. Trường user `+ops_reader` dùng membership, còn `ops_reader` chỉ khớp trực tiếp tên login đó.

## Thực hành trên lab đã bật TLS

Hoàn thành [thử verify-full](../installation-and-server-setup/ssl.md) trước. Giữ một phiên quản trị mở, bảo đảm có quyền phục hồi file từ OS. Dùng superuser để kiểm tra đường dẫn và thứ tự kể cả file được include.

```sql
SHOW hba_file;
SELECT rule_number, file_name, line_number, type, database, user_name,
       address, netmask, auth_method, error
FROM pg_hba_file_rules
ORDER BY rule_number NULLS LAST, file_name, line_number;
```

### 1. Chứng minh lỗ hổng cấu hình

Trong lab mới, dòng `host all all 127.0.0.1/32 scram-sha-256` cho phép cả hai loại TCP. Nếu chỉ thêm `hostssl` phía dưới, rule rộng vẫn khớp trước. Ngay cả khi đưa `hostssl` lên trên, client không TLS sẽ bỏ qua nó và khớp rule rộng phía sau.

Từ shell lab, thử trước khi sửa. Câu này chỉ dùng mật khẩu SCRAM lab trên loopback.

```bash
psql -X -d "host=127.0.0.1 port=56439 dbname=postgres user=ops_admin sslmode=disable gssencmode=disable" -c "SELECT 1"
```

### 2. Giới hạn đúng tuyến

Sao lưu file nguyên bản kèm quyền truy cập. Đặt hai dòng này **trước** rule `host` rộng trong file lab. Phạm vi chỉ gồm một user, database và IP.

```text
hostnossl  postgres  ops_admin  127.0.0.1/32  reject
hostssl    postgres  ops_admin  127.0.0.1/32  scram-sha-256
```

Chạy lại truy vấn `pg_hba_file_rules`. Nếu có `error`, khôi phục file trước khi tiếp tục. Trên Unix, gửi `SELECT pg_reload_conf();` rồi xem log server. Trên Windows, thay đổi HBA có hiệu lực với kết nối mới ngay khi file thay đổi. Chuẩn bị bản hoàn chỉnh trước khi thay file.

### 3. Thử cả hai nhánh bằng kết nối mới

Chạy lại lệnh `sslmode=disable`. Lab trả `FATAL: pg_hba.conf rejects connection ... no encryption`. Sau đó, từ thư mục chứa bản công khai `server.crt` của lab, thử lệnh sau.

```bash
psql -X -d "host=localhost hostaddr=127.0.0.1 port=56439 dbname=postgres user=ops_admin sslmode=verify-full sslrootcert=server.crt gssencmode=disable" -c "SELECT ssl FROM pg_stat_ssl WHERE pid=pg_backend_pid()"
```

Kỳ vọng `t`. Nếu cả hai thất bại, giữ phiên quản trị cũ, khôi phục file, reload và xem log. Kết thúc lab bằng cách **phục hồi file gốc**, reload rồi kiểm tra một login mới. Không giữ ngoại lệ thử nghiệm trên server thật.

!!! warning "Phạm vi của phép thử"
    View đọc file trên đĩa và không xác nhận các rule đã được server nạp thành công. Session đang mở không được xác thực lại. Với production, thử từng endpoint, họ địa chỉ và đường đi qua pool. Giữ đường quản trị dự phòng cho đến khi hoàn tất.

## Câu hỏi phỏng vấn

??? question "Có thể thêm rule mật khẩu dự phòng dưới rule chứng chỉ nếu client quên chứng chỉ?"
    Nếu kết nối khớp dòng yêu cầu chứng chỉ rồi xác thực thất bại, server không chuyển sang dòng kế tiếp. Thiết kế phương thức theo nhóm kết nối tách biệt và kiểm tra cả ca bị từ chối.

??? question "Đổi pg_hba.conf có sửa được connection refused không?"
    Lỗi TCP này thường xảy ra trước khi PostgreSQL xét HBA. Kiểm tra DNS, port, listener và firewall. Khi đã tới server, phân biệt không có rule, explicit reject và xác thực thất bại qua log.

## Liên quan

- [PostgreSQL – pg_hba.conf](https://www.postgresql.org/docs/16/auth-pg-hba-conf.html) · [pg_hba_file_rules](https://www.postgresql.org/docs/16/view-pg-hba-file-rules.html)
- [Authentication Methods](authentication-methods.md) · [Roles và membership](../../security.md)
