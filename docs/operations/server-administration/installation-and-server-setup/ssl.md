# SSL và xác minh danh tính server

Hãy thử kết nối đúng và sai hostname tới cùng một IP. Qua đó bạn có thể kiểm tra riêng ba điều kiện khi mở dịch vụ TCP cho ứng dụng.

| Điều kiện | Nơi cấu hình | Cách kiểm chứng |
| --- | --- | --- |
| Server hỗ trợ TLS | `ssl`, chứng chỉ và private key | `pg_stat_ssl` của chính phiên |
| Server yêu cầu TLS trên tuyến này | Thứ tự rule `hostssl` và `hostnossl` | Thử `sslmode=disable` phải thất bại |
| Client tin đúng server | CA tin cậy và `sslmode=verify-full` | Tên hợp lệ thành công, sai tên thất bại |

## 1. Chứng chỉ dùng một ngày trong lab

Dùng cluster [đã khởi động](starting-the-server.md) và OpenSSL 3. Chỉ thực hiện trong `PGDATA` mới của lab, **dừng nếu đã có server.key hoặc server.crt**. Ví dụ tự ký cho `localhost`. Production dùng chứng chỉ có SAN khớp DNS thật, chuỗi CA theo tổ chức và quy trình luân chuyển khóa.

=== "Bash"

    ```bash
    cd "$PGDATA" || exit 1
    umask 077
    openssl req -x509 -newkey rsa:2048 -noenc -days 1 \
      -keyout server.key -out server.crt -subj "/CN=localhost" \
      -addext "subjectAltName=DNS:localhost"
    chmod 600 server.key
    ```

=== "PowerShell"

    Chạy bằng tài khoản sở hữu thư mục lab có ACL riêng. Đảm bảo `openssl.exe` có trong PATH.

    ```powershell
    Set-Location $env:PGDATA
    openssl req -x509 -newkey rsa:2048 -noenc -days 1 -keyout server.key -out server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
    ```

Đặt trong `postgresql.conf` của **lab**. Đường dẫn tương đối tính từ data directory. Không chép private key sang máy client.

```ini
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'
```

Trong shell chạy `pg_ctl reload`, đọc log và mở phiên mới. Nếu reload gặp lỗi chứng chỉ, server có thể tiếp tục dùng cấu hình SSL cũ.

## 2. Thử danh tính đúng và sai

Đứng trong thư mục vừa tạo file. Client lab dùng bản công khai `server.crt` làm điểm tin cậy. Trong thực tế phân phối CA qua kênh độc lập. `hostaddr` cố định IP kết nối, `host` là tên cần đối chiếu. Tắt GSS encryption riêng cho phép thử để đo đúng TLS.

```bash
psql -X -d "host=localhost hostaddr=127.0.0.1 port=56439 dbname=postgres user=ops_admin gssencmode=disable sslmode=verify-full sslrootcert=server.crt"
```

```sql
SHOW ssl;
SELECT ssl, version, cipher
FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```

Trên lab 16.15, phiên trả `t`, `TLSv1.3`, `TLS_AES_256_GCM_SHA384`. Bộ mã tùy bản build và thỏa thuận hai đầu. Thoát bằng `\q` rồi thử đổi duy nhất tên.

```bash
psql -X -d "host=wrong.test hostaddr=127.0.0.1 port=56439 dbname=postgres user=ops_admin gssencmode=disable sslmode=verify-full sslrootcert=server.crt" -c "SELECT 1"
```

Lab báo `server certificate for "localhost" does not match host name "wrong.test"`. Nếu nhận lỗi DNS, timeout hoặc CA, phép thử chưa chứng minh bước kiểm tra hostname. Tiếp tục với [bài HBA](../client-authentication-and-database-roles/the-pg_hbaconf-file.md) để chặn kết nối rõ.

## 3. Thay chứng chỉ mà không làm gián đoạn lần reconnect sau

1. Kiểm kê cả hai chặng khi có pooler. PostgreSQL chỉ quan sát được chặng tới nó. Ghi ngày hết hạn, SAN, issuer và fingerprint của từng endpoint.
2. Nếu đổi CA, triển khai trust bundle chứa CA cũ và mới tới client trước. Xác minh client thực sự đã đọc bundle.
3. Thay cặp chứng chỉ và khóa khớp nhau, giữ quyền file, reload và đọc log. Tạo kết nối **mới** bằng driver ứng dụng qua từng DNS. Giữ bản cũ còn hiệu lực để quay lui nếu cần.
4. Chỉ loại CA cũ sau khi mọi endpoint và client đã chuyển. Lập lịch reconnect có kiểm soát để kiểm tra đường đi qua pool.

!!! warning "Kết nối mã hóa vẫn có thể sai đích"
    `sslmode=require` yêu cầu mã hóa. Với libpq có root CA sẵn, nó có thể kiểm tra như `verify-ca` vì tương thích ngược. Chọn rõ `verify-full` khi cần kiểm tra cả hostname. `ssl=on` ở server vẫn cho phép TCP rõ nếu HBA chấp nhận.

## Câu hỏi phỏng vấn

??? question "Có thể nhìn pg_stat_ssl để biết client đã bật verify-full không?"
    Không. View cho biết TLS trên kết nối hiện tại. Cần xem cấu hình driver và thử sai tên hoặc CA để kiểm tra chính sách tin cậy phía client.

??? question "Vì sao kết nối theo IP bị lỗi dù DNS cùng trỏ về IP đó?"
    Client kiểm tra danh tính được yêu cầu. Chứng chỉ lab chỉ có tên localhost. Dùng đúng DNS hoặc cấp SAN phù hợp nếu bắt buộc dùng IP.

## Liên quan

- [PostgreSQL – SSL phía server](https://www.postgresql.org/docs/current/ssl-tcp.html) · [libpq SSL](https://www.postgresql.org/docs/current/libpq-ssl.html) · [Tham số kết nối](https://www.postgresql.org/docs/current/libpq-connect.html)
- [Phương thức xác thực](../client-authentication-and-database-roles/authentication-methods.md)
