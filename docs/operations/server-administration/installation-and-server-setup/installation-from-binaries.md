# Installation from Binaries

Một máy có `psql` 16 và service PostgreSQL 15. Khi vá lỗi, bạn cần xác định gói nào cung cấp tiến trình đang chạy và cách kiểm tra sau khi thay binary.

## Phân biệt ba phiên bản

| Kiểm tra | Trả lời được | Điểm dễ nhầm |
| --- | --- | --- |
| `psql --version` | Client đang đứng đầu PATH | Có thể đang kết nối máy khác |
| `postgres --version` | Server binary được gọi từ shell | Service có thể dùng đường dẫn khác |
| `SHOW server_version` | Server phục vụ kết nối hiện tại | Proxy có thể định tuyến tới replica |

### Kiểm kê trước khi cài

=== "Ubuntu / Debian"

    Chạy trong Bash. `pg_lsclusters` thuộc gói `postgresql-common`. Các lệnh của gói Debian chỉ thấy cluster do công cụ đó quản lý.

    ```bash
    command -v psql
    apt-cache policy postgresql-16 postgresql-client-16
    pg_lsclusters
    systemctl list-units 'postgresql*' --all
    ```

=== "Windows"

    Chạy trong PowerShell. Đọc `PathName` để xác định binary và tham số `-D` mà service dùng.

    ```powershell
    Get-Command psql, postgres, initdb, pg_ctl -All | Select-Object Name, Source
    Get-CimInstance Win32_Service -Filter "Name LIKE 'postgresql%'" |
        Select-Object Name, State, StartName, PathName
    ```

Nếu chưa cài, lệnh tìm binary có thể báo không tìm thấy. Nếu chỉ cần một máy chạy job dump, cài client phù hợp và kiểm tra thêm `pg_dump --version`. `pg_dump` cũ hơn major của server sẽ từ chối dump.

## Cài một major xác định trên Ubuntu

Ví dụ dành cho VM Ubuntu 24.04 mới có candidate PostgreSQL 16. Kiểm tra kho của bản phân phối hoặc làm theo [hướng dẫn PGDG](https://www.postgresql.org/download/linux/ubuntu/) nếu cần major khác. Không thêm kho mới giữa đợt vá khi chưa đánh giá thay đổi dependency.

```bash
sudo apt-get update
apt-cache policy postgresql-16 postgresql-client-16
sudo apt-get --simulate install postgresql-16 postgresql-client-16
```

Đọc phiên bản candidate, origin và danh sách gói bị thay thế. Nếu đúng kế hoạch, cài và kiểm tra cluster mà package có thể tự tạo.

```bash
sudo apt-get install postgresql-16 postgresql-client-16
pg_lsclusters
/usr/lib/postgresql/16/bin/postgres --version
```

Giả sử kết quả là `16 main 5432 online postgres`. Chỉ khi đúng hàng này mới dùng các giá trị dưới đây.

```bash
systemctl status postgresql@16-main --no-pager
sudo -u postgres /usr/lib/postgresql/16/bin/psql -X -p 5432 -d postgres
```

Trong psql, ghi nhận bằng chứng để so sánh sau lần bảo trì.

```sql
SHOW server_version;
SHOW data_directory;
SHOW config_file;
SELECT pg_postmaster_start_time(), pg_is_in_recovery();
SELECT extname, extversion FROM pg_extension ORDER BY extname;
```

Danh sách extension thuộc database hiện tại. Kiểm kê từng database và cả thư viện trong `shared_preload_libraries` trước khi nâng cấp. Nếu package đã tạo `main`, giữ nguyên cluster đó. Bài tiếp theo tạo một lab độc lập ở cổng khác.

## Runbook vá minor

1. Đọc release notes từ bản đang chạy tới bản đích. Kiểm tra yêu cầu riêng như reindex và gói extension tương thích. Xác nhận backup có thể khôi phục, lịch gián đoạn và phương án chuyển traffic.
2. Xác định package manager có tự restart service hay không. Tạm ngừng nhận việc mới trên node, chờ giao dịch kết thúc, cập nhật theo cơ chế quản lý của hệ thống.
3. Kiểm tra lại phiên bản qua SQL, thời điểm postmaster khởi động, log nạp thư viện, truy vấn ứng dụng và trạng thái replica. Nếu thất bại, giữ node ngoài luồng phục vụ và dùng phương án khôi phục đã thử.

!!! warning "Đổi major"
    Từ 16.x sang 17.x cần quy trình nâng cấp dữ liệu như `pg_upgrade`, dump/restore hoặc chuyển đổi qua replication phù hợp. Không khởi động binary mới trỏ trực tiếp vào data directory của major cũ.

## Câu hỏi phỏng vấn

??? question "Đã nâng package nhưng SQL vẫn trả phiên bản cũ. Kiểm tra gì trước?"
    Đối chiếu endpoint với service, PID, đường dẫn thực thi và thời điểm khởi động. Tiến trình cũ có thể vẫn chạy, hoặc bạn đang kết nối sang node khác.

??? question "Có thể lấy thư mục extension của major cũ chép sang major mới?"
    Extension có mã C phụ thuộc ABI. Cài build tương thích, đọc hướng dẫn upgrade của extension và thử nâng cấp trên bản sao trước.

## Liên quan

- [PostgreSQL – Versioning](https://www.postgresql.org/support/versioning/) · [Upgrading a cluster](https://www.postgresql.org/docs/current/upgrading.html) · [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
- [Khởi tạo cluster riêng](creating-a-cluster-with-initdb.md)
