# Creating a Cluster with initdb

Tạo một cluster dùng riêng cho các bài Operations, chọn locale và xác thực ngay từ đầu, rồi kiểm tra dữ liệu nhận diện trước khi mở kết nối.

## Khi nào dùng initdb?

`initdb` tạo system catalog, database `postgres`, `template0`, `template1` và các file cấu hình ban đầu. Dùng `CREATE DATABASE` nếu chỉ cần database mới trong cluster đã chạy. Một physical standby thường bắt đầu từ base backup của primary.

!!! danger "Dừng nếu đang khôi phục sự cố"
    Thư mục đột nhiên trống sau reboot có thể do thiếu mount. Kiểm tra volume ID, mount và đường dẫn service trước. Chạy `initdb` vào mount point trống có thể tạo ra một cluster hợp lệ nhưng không chứa dữ liệu cũ.

## Chọn thông số trước lần khởi tạo

| Lựa chọn lab | Lý do | Khi triển khai thật |
| --- | --- | --- |
| `UTF8`, locale `C` | Lưu được tiếng Việt, có thứ tự byte dễ lặp lại | Thử sắp xếp, so sánh và chuyển hoa thường với dữ liệu nghiệp vụ. Xem xét ICU nếu cần quy tắc ngôn ngữ |
| `--data-checksums` | Phát hiện hỏng page khi đọc và kiểm tra | Kiểm tra mặc định theo major. Checksum không sửa page |
| `scram-sha-256` | Yêu cầu mật khẩu với kết nối lab | Linux có thể dùng `peer` cho quản trị qua Unix socket |
| `-U ops_admin` | Đặt tên bootstrap superuser | Tách khỏi login của ứng dụng và tài khoản OS chạy server |

## Thực hành trên máy riêng

Chạy bằng tài khoản OS sẽ sở hữu tiến trình server, không dùng root. Dùng binary của cùng major ở mọi bước. Hai nhánh tạo **một thư mục mới** trong vùng tạm, chỉ để học. Nhập mật khẩu riêng của lab khi `-W` yêu cầu và giữ terminal cho bài khởi động.

=== "Linux · Bash"

    ```bash
    export PATH="/usr/lib/postgresql/16/bin:$PATH"
    LAB=$(mktemp -d) || exit 1
    export PGDATA="$LAB/data" PGHOST=127.0.0.1 PGPORT=56439
    export PGUSER=ops_admin PGDATABASE=postgres
    initdb -D "$PGDATA" -U ops_admin -W --encoding=UTF8 --locale=C \
      --data-checksums --auth-local=scram-sha-256 --auth-host=scram-sha-256
    ```

=== "Windows · PowerShell"

    ```powershell
    $env:Path = "C:\Program Files\PostgreSQL\16\bin;$env:Path"
    $LAB = Join-Path $env:TEMP ("pg-ops-" + [guid]::NewGuid())
    New-Item -ItemType Directory -Path $LAB -ErrorAction Stop
    $env:PGDATA = Join-Path $LAB 'data'
    $env:PGHOST = '127.0.0.1'
    $env:PGPORT = '56439'
    $env:PGUSER = 'ops_admin'
    $env:PGDATABASE = 'postgres'
    initdb -D $env:PGDATA -U ops_admin -W --encoding=UTF8 --locale=C --data-checksums --auth-local=scram-sha-256 --auth-host=scram-sha-256
    ```

Chỉ tiếp tục khi `initdb` kết thúc thành công. Nếu gặp `directory exists but is not empty`, ghi lại đường dẫn, kiểm tra owner và `PG_VERSION`. Với lần thử mới, tạo thư mục khác. Không xóa nội dung để bỏ qua lỗi.

### Kiểm tra khi cluster còn dừng

```bash
pg_controldata
```

Lệnh đọc `PGDATA` đã đặt trong terminal, dùng được cả trên PowerShell. Lưu `Database system identifier`, kiểm tra trạng thái `shut down` và `Data page checksum version` khác 0. Sau khi [khởi động](starting-the-server.md), đối chiếu bằng SQL.

```sql
SELECT system_identifier FROM pg_control_system();
SHOW data_checksums;
SELECT datname, pg_encoding_to_char(encoding) AS encoding,
       datcollate, datctype, datistemplate
FROM pg_database ORDER BY datname;
```

Lab 16.15 trả `on`, ba database dùng `UTF8` và `C`. Hai database template có `datistemplate = true`. Database mới mặc định sao từ `template1`, nên extension cài vào đó có thể xuất hiện ở mọi database tạo sau.

## Câu hỏi phỏng vấn

??? question "Đã chọn UTF8, vì sao tên tiếng Việt sắp xếp khác kỳ vọng?"
    Encoding mô tả cách biểu diễn ký tự. Collation quyết định quy tắc sắp xếp. Dùng bộ tên có dấu và ca kiểm thử thứ tự thực tế trước khi chọn collation cho cột và index.

??? question "Có cần initdb để phục hồi pg_basebackup?"
    Bản sao vật lý đã mang catalog và định danh cluster nguồn. Chuẩn bị thư mục đích đúng quyền, phục hồi backup và WAL theo kế hoạch recovery. Không trộn file khởi tạo mới với backup.

## Liên quan

- [PostgreSQL – initdb](https://www.postgresql.org/docs/16/app-initdb.html) · [Creating a cluster](https://www.postgresql.org/docs/current/creating-cluster.html) · [Collation](https://www.postgresql.org/docs/current/collation.html)
- [Khởi động và dừng an toàn](starting-the-server.md)
