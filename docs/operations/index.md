# Operations

Ca trực bắt đầu bằng một cảnh báo. Hãy xác định đúng instance, thu bằng chứng trước khi can thiệp và kiểm tra lại bằng đường kết nối của người gặp lỗi. Ba nhóm đầu dưới đây dùng chung một cluster lab để bạn thực hành từ lúc tạo server đến khi bàn giao cho ứng dụng.

## Chọn bài theo sự cố

| Tình huống | Bắt đầu từ đâu | Bằng chứng cần có trước khi xử lý |
| --- | --- | --- |
| Sau reboot, database có vẻ trống | [Installation & Server Setup](server-administration/installation-and-server-setup/index.md) | System identifier, volume, cổng và trạng thái recovery |
| PostgreSQL không lên sau khi đổi ổ dữ liệu | [Startup](server-administration/installation-and-server-setup/starting-the-server.md) · [SELinux](server-administration/client-authentication-and-database-roles/selinux.md) | Dòng lỗi đầu tiên, owner, mount và audit |
| Đã reload nhưng cấu hình chưa đổi | [Setting Parameters](server-administration/server-configuration/setting-parameters.md) | Giá trị hiệu lực, nguồn, context và log |
| API timeout sau rolling deploy | [Connections](server-administration/server-configuration/connections.md) · [Logging](server-administration/server-configuration/logging.md) | Thời gian đợi pool, PID, blocker, thời lượng SQL |
| Báo cáo tràn file tạm hoặc chỉ một tenant chậm | [Bộ nhớ](server-administration/server-configuration/resource-consumption.md) · [Prepared statement](server-administration/server-configuration/query-tuning.md) | Plan với cùng tham số, temp I/O, số job đồng thời |
| Dung lượng pg_wal tăng | [Đo WAL sinh ra và WAL bị giữ](server-administration/server-configuration/write-ahead-log-configuration.md) | Tốc độ tăng thực của filesystem, archive, slot |
| Đổi chứng chỉ hoặc mật khẩu làm client mất kết nối | [TLS](server-administration/installation-and-server-setup/ssl.md) · [HBA](server-administration/client-authentication-and-database-roles/the-pg_hbaconf-file.md) · [SCRAM](server-administration/client-authentication-and-database-roles/authentication-methods.md) | Kết quả của một kết nối vật lý mới qua đúng endpoint |
| Báo cáo chỉ lỗi ở bảng tạo sau deploy | [Roles](security.md) · [Default Privileges](server-administration/client-authentication-and-database-roles/default-privileges.md) | Role tạo bảng, ACL và quyền hiệu lực của login |

## Lộ trình thực hành

1. [Dựng cluster](server-administration/installation-and-server-setup/creating-a-cluster-with-initdb.md) và [khởi động](server-administration/installation-and-server-setup/starting-the-server.md) ở `127.0.0.1:56439`. Giữ terminal gốc để dùng lại các biến môi trường. Thử TLS trước HBA và SCRAM nếu làm bài kết nối.
2. [Điều chỉnh cấu hình](server-administration/server-configuration/index.md). Dùng phiên psql mới cho mỗi bài. So sánh kết quả trước và sau khi chỉ đổi một yếu tố. Bài chờ khóa cần ba phiên cùng database.
3. [Xác thực và phân quyền](server-administration/client-authentication-and-database-roles/index.md). Tách lỗi không vào được server khỏi lỗi sau khi đăng nhập. Dùng role thử để kiểm tra quyền đọc và quyền phải bị từ chối.
4. Sau khi hoàn tất, rollback các phiên còn mở, dọn login thử, phục hồi HBA và cấu hình đã sửa, thoát psql rồi dừng cluster lab bằng `pg_ctl`. Thư mục lab và file khóa TLS còn trên đĩa sau khi dừng. Xác nhận đúng đường dẫn lab trước khi xóa.

!!! note "Môi trường và cách đọc kết quả"
    Các số đo trong ba nhóm bài dùng PostgreSQL 16.15 trên Windows với cluster riêng. Plan, thời gian, PID và bộ đếm có thể khác trên máy bạn. Phần Ubuntu, cgroup v2 và SELinux là hướng dẫn theo nền tảng, cần kiểm tra trên máy Linux tương ứng. Mục tiêu số học và ngưỡng giả định được ghi rõ trong từng tình huống.

## Bài tập bàn giao ca trực

Kịch bản giả định lúc 09h05, ngay sau khi tăng từ 6 lên 8 pod, p95 API vượt 2 giây. Lúc 09h07 có 20 backend `active` nhưng CPU chỉ 30%. Lấy ảnh chụp sau bằng tài khoản được phép xem thống kê. Truy vấn không lấy nội dung SQL của khách hàng.

```sql
SELECT clock_timestamp() AS sampled_at, datname, state, wait_event_type,
       wait_event, count(*) AS sessions,
       max(clock_timestamp() - xact_start) AS oldest_xact
FROM pg_stat_activity
WHERE backend_type = 'client backend' AND pid <> pg_backend_pid()
GROUP BY datname, state, wait_event_type, wait_event
ORDER BY sessions DESC;
```

Trên lab chỉ có một kết nối, kết quả trống là hợp lệ. Thử lại khi A và B đang mở trong bài Connections. `oldest_xact` là tuổi transaction lớn nhất của nhóm, có thể `NULL` khi không có transaction. Nó không đo thời gian chờ khóa.

??? question "Nếu 18 trong 20 backend active đang chờ Lock, bạn bàn giao gì?"
    Ghi giờ, node, database, số request bị ảnh hưởng và danh sách PID chặn từ `pg_blocking_pids`. Xác minh role, tuổi và trạng thái của blocker, liên hệ bên giữ transaction. Kiểm tra lại số waiter và p95 sau khi giải phóng khóa. Chưa đủ dữ liệu để kết luận cần thêm CPU.

??? question "Nếu PostgreSQL chỉ có 10 client backend nhưng pool báo hết kết nối?"
    Xác định số pool, giới hạn từng process, thời gian chờ mượn, thời gian giữ và kết nối bị rò. Kiểm tra cả proxy hoặc node khác. Request chờ trong ứng dụng chưa xuất hiện trong `pg_stat_activity`.

??? question "Khi nào có thể đóng sự cố?"
    Khi nghiệp vụ qua đúng endpoint thành công, hàng chờ và tỷ lệ lỗi trở về mức mục tiêu trong cửa sổ đã thống nhất, không còn tác động phụ và mọi thay đổi tạm có người chịu trách nhiệm hoàn nguyên. Lưu mốc trước và sau để lần trực tiếp theo đối chiếu.

## Liên quan

- [Monitoring](monitoring.md) · [VACUUM & ANALYZE](vacuum.md) · [Backup & Restore](backup-restore.md) · [Kiểm soát đồng thời](../guide/sql/concurrency-control/index.md)
- [PostgreSQL – Server Administration](https://www.postgresql.org/docs/current/admin.html) · [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
