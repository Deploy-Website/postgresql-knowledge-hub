# Installation & Server Setup

Bạn vừa nhận một VM có sẵn `psql`. Dịch vụ báo đang chạy nhưng ứng dụng nhìn thấy database trống. Trước khi chạy migration, hãy chứng minh ứng dụng kết nối đúng **cluster**, đúng database và đúng vai trò của node.

## Từ bộ cài đến một kết nối đã xác minh

Một cluster PostgreSQL là tập các database dùng chung một data directory, hệ thống role và tiến trình server quản lý chúng. Một máy có thể chạy hai cluster cùng phiên bản. Một cụm HA có thể có hai máy mang cùng `system_identifier` do sao chép vật lý.

| Bước | Bằng chứng cần thu thập | Khi nào dừng |
| --- | --- | --- |
| [Kiểm kê binary](installation-from-binaries.md) | Phiên bản client, server, đường dẫn gói, service | Binary sắp chạy khác major của dữ liệu |
| [Tạo cluster](creating-a-cluster-with-initdb.md) hoặc [dùng Docker](../../../guide/getting-started/docker.md) | Volume, owner, locale, checksum | Chưa xác định volume đã mount hay chưa |
| [Khởi động](starting-the-server.md) | Log, cổng, truy vấn qua đường kết nối thật | Probe thành công nhưng ứng dụng vào sai node |
| [Đối chiếu tài nguyên](managing-kernel-resources.md) | Giới hạn tiến trình, bộ nhớ cgroup, dung lượng | Có OOM hoặc filesystem hết chỗ |
| [Xác minh TLS](ssl.md) | Tên DNS, chuỗi tin cậy, thử sai tên | Client vẫn chấp nhận danh tính sai |

## Thực hành bàn giao một instance

Các bài dùng cluster tự quản PostgreSQL 16 riêng, tài khoản quản trị lab `ops_admin`, database `postgres`, TCP `127.0.0.1:56439`. Bài `initdb` và `Starting the Server` nối tiếp nhau trong cùng terminal. Docker là nhánh độc lập với tên và cổng riêng.

Sau khi khởi động, chạy SQL sau từ client quản trị. Ghi lại cùng với tên môi trường, endpoint và giờ UTC.

```sql
SELECT clock_timestamp() AT TIME ZONE 'UTC' AS checked_utc,
       current_database(), session_user, current_user,
       inet_server_addr(), inet_server_port(),
       current_setting('server_version') AS version,
       pg_is_in_recovery() AS in_recovery,
       current_setting('transaction_read_only') AS read_only;

SELECT system_identifier FROM pg_control_system();
SHOW data_directory;
SHOW config_file;
SHOW hba_file;
```

Trong lab mới, mong đợi `postgres`, `ops_admin`, cổng `56439`, `in_recovery = false`, `read_only = off`. Khi kết nối qua Unix socket, địa chỉ và cổng IP có thể là `NULL`. Quyền xem đường dẫn và control data có thể bị giới hạn. Với dịch vụ managed, đối chiếu thêm instance ID trong control plane.

### Trước khi giao cho ứng dụng

1. Chạy lại truy vấn đầu bằng role ứng dụng từ chính mạng của ứng dụng. Nếu có proxy, ghi cả endpoint client gọi và backend PostgreSQL quan sát được.
2. Kiểm tra một mốc dữ liệu đã biết như phiên bản migration và một truy vấn đọc bằng role thật. Với writer, thử ghi vào bảng kiểm thử được phép và kiểm tra từ kết nối khác sau commit.
3. Xác nhận ai quản lý restart, nơi nhận log, đường dẫn tới bản backup và lần restore thử gần nhất. Chỉ mở traffic sau khi các mốc khớp hồ sơ triển khai.

!!! warning "Dấu hiệu vừa tạo nhầm cluster"
    Nếu mất toàn bộ database sau reboot và system identifier thay đổi, dừng luồng ghi. Giữ nguyên cả hai nơi lưu trữ, kiểm tra mount, service và log lúc khởi động. Chụp lại bằng chứng trước khi gắn lại volume. Ghi vào cả hai nơi sẽ làm việc đối soát phức tạp hơn.

## Câu hỏi phỏng vấn

??? question "Hai endpoint có cùng system identifier. Có chắc đang nói chuyện với cùng máy?"
    Primary và physical standby cùng nguồn có thể có cùng identifier. Đối chiếu địa chỉ backend, trạng thái recovery và danh tính node từ hệ thống điều phối. Identifier hữu ích để phát hiện nhầm nguồn dữ liệu.

??? question "Vì sao kiểm tra bằng superuser thành công mà API vẫn lỗi?"
    Superuser có thể đi qua socket, dùng HBA riêng và bỏ qua kiểm tra quyền đối tượng. Cần thử đúng driver, DNS, TLS, database và role của API.

## Liên quan

- [PostgreSQL – Server setup](https://www.postgresql.org/docs/current/runtime.html) · [System information](https://www.postgresql.org/docs/current/functions-info.html)
- [Server Configuration](../server-configuration/index.md) · [Lộ trình DBA](https://roadmap.sh/postgresql-dba)
