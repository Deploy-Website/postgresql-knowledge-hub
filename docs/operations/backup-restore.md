---
title: postgresql.conf và pg_hba.conf
description: Cấu hình PostgreSQL, kiểm soát kết nối và quy trình thay đổi an toàn trên production.
tags:
  - PostgreSQL
  - Configuration
  - Security
  - Production
---

# postgresql.conf và pg_hba.conf

## 1. Bản chất vấn đề

PostgreSQL sử dụng `postgresql.conf` để thiết lập cách database server vận hành và `pg_hba.conf` để quyết định client nào được phép thực hiện xác thực, theo phương thức nào.

<div class="grid cards" markdown>

-   :material-cog: **postgresql.conf**

    ---

    Điều chỉnh bộ nhớ, connection, WAL, logging, autovacuum và network listener.

-   :material-shield-lock: **pg_hba.conf**

    ---

    Kiểm soát loại kết nối, database, role, địa chỉ client và phương thức xác thực.

-   :material-file-cog: **postgresql.auto.conf**

    ---

    Lưu các thiết lập được tạo bởi `ALTER SYSTEM`; có ưu tiên cao hơn `postgresql.conf`.

-   :material-account-key: **pg_ident.conf**

    ---

    Ánh xạ danh tính bên ngoài sang database role khi phương thức xác thực hỗ trợ.

</div>

| Tiêu chí | postgresql.conf | pg_hba.conf |
| --- | --- | --- |
| Mục đích | Cấu hình engine | Xác thực client |
| Định dạng | `name = value` | Các rule theo thứ tự |
| Khi trùng | Giá trị cuối trong luồng đọc file thắng | Rule khớp đầu tiên thắng |
| Áp dụng | Tùy context: reload, restart hoặc session mới | Reload trên Linux; kết nối mới trên Windows |
| Kiểm tra | `pg_settings`, `pg_file_settings` | `pg_hba_file_rules` |

!!! note "Phạm vi"
    Ví dụ dành cho PostgreSQL 18 self-managed trên Linux, Spring Boot/HikariCP và AWS Aurora PostgreSQL. Các tham số cần đối chiếu với major version thực tế. Không áp dụng nguyên xi cấu hình tài nguyên minh họa lên production.

## 2. Kiến trúc và vị trí file

```mermaid
flowchart TD
    A[Spring Boot / psql] --> B[Firewall / Security Group]
    B --> C[PostgreSQL listener]
    C --> D[pg_hba.conf]
    D --> E[Authentication]
    E --> F[CONNECT privilege]
    F --> G[Database session]
    G --> H[Schema / Table privileges]
    I[postgresql.conf] -. Engine settings .-> C
    I -. Runtime settings .-> G
```

### 2.1. Xác định file đang sử dụng

Không suy đoán đường dẫn dựa trên distribution. Truy vấn trực tiếp server:

```sql title="Locate configuration files"
SHOW server_version;
SHOW config_file;
SHOW hba_file;
SHOW ident_file;
SHOW data_directory;
```

=== "Ubuntu / Debian"

    Với cluster cài bằng package của Debian/Ubuntu, đường dẫn thường là:

    ```text
    /etc/postgresql/18/main/postgresql.conf
    /etc/postgresql/18/main/pg_hba.conf
    /var/lib/postgresql/18/main/
    ```

=== "RHEL / Rocky Linux"

    Với package PGDG, đường dẫn thường là:

    ```text
    /var/lib/pgsql/18/data/postgresql.conf
    /var/lib/pgsql/18/data/pg_hba.conf
    ```

=== "Docker"

    Kiểm tra `PGDATA`, volume mount và command arguments. Đường dẫn có thể khác theo tag image; luôn dùng `SHOW config_file` và `SHOW hba_file` để xác nhận.

!!! warning "Managed database"
    Trên Aurora/RDS không có quyền SSH vào database host để sửa các file này. Dùng Parameter Group, Security Group và SQL quản lý role/privilege.

## 3. postgresql.conf

### 3.1. Cú pháp và cách tổ chức

```ini title="postgresql.conf"
# Network
listen_addresses = 'localhost,10.0.1.10'
port = 5432

# Memory
shared_buffers = '2GB'
work_mem = '4MB'

# Load managed configuration fragments
include_dir = 'conf.d'
```

Các dòng bắt đầu bằng `#` là comment. Dùng đơn vị rõ ràng cho memory/time; nếu bỏ đơn vị, PostgreSQL dùng đơn vị mặc định của từng tham số (`pg_settings.unit`).

```text title="Suggested configuration layout"
postgresql.conf
postgresql.auto.conf
pg_hba.conf
conf.d/
  10-network.conf
  20-memory.conf
  30-wal.conf
  40-autovacuum.conf
  50-logging.conf
```

`include` yêu cầu file tồn tại; `include_if_exists` cho phép thiếu file; `include_dir` đọc các file `.conf` hợp lệ theo thứ tự tên kiểu C locale. Giá trị xuất hiện sau trong luồng đọc cấu hình ghi đè giá trị trước.

### 3.2. Thứ tự ưu tiên

```mermaid
flowchart LR
    A[Default] --> B[postgresql.conf + includes]
    B --> C[postgresql.auto.conf]
    C --> D[Server command line]
    D --> E[Database defaults]
    E --> F[Role defaults]
    F --> G[Role in database]
    G --> H[Client startup options]
    H --> I[SET / SET LOCAL]
```

Đây là thứ tự khái quát từ thấp đến cao, chỉ áp dụng nếu context và quyền cho phép. Không phải mọi tham số đều có thể thay đổi ở session. `ALTER ROLE ... IN DATABASE` cụ thể hơn thiết lập riêng theo database hoặc role.

```sql title="Configuration scope"
SHOW statement_timeout;
SET statement_timeout = '30s';
RESET statement_timeout;

BEGIN;
SET LOCAL statement_timeout = '5s';
SELECT 1;
COMMIT;

ALTER ROLE app_user IN DATABASE appdb SET statement_timeout = '30s';
-- Reset default for subsequent connections:
ALTER ROLE app_user IN DATABASE appdb RESET statement_timeout;
```

`SET LOCAL` kết thúc cùng transaction; thiết lập bằng `ALTER ROLE`/`ALTER DATABASE` áp dụng cho session mới. Với connection pool, cần tái tạo connection nếu muốn nhận default mới.

### 3.3. ALTER SYSTEM

```sql title="Change a server-wide reloadable setting"
ALTER SYSTEM SET log_min_duration_statement = '1000ms';
SELECT pg_reload_conf();
SHOW log_min_duration_statement;

-- Remove the override (the underlying configuration becomes effective)
ALTER SYSTEM RESET log_min_duration_statement;
SELECT pg_reload_conf();
```

!!! warning
    `ALTER SYSTEM` ghi vào `postgresql.auto.conf`, không sửa `postgresql.conf`, và không được thực thi trong transaction block. Cần quyền phù hợp. Không dùng đồng thời IaC và `ALTER SYSTEM` mà không có quy ước quản lý override. Không chỉnh tay `postgresql.auto.conf` khi server đang chạy.

## 4. Reload và Restart

| Context trong pg_settings | Ý nghĩa |
| --- | --- |
| `internal` | Không thay đổi trực tiếp |
| `postmaster` | Cần restart server |
| `sighup` | Reload cấu hình |
| `backend` | Thay đổi default cho kết nối mới; có thể đặt lúc khởi tạo kết nối |
| `superuser-backend` | Tương tự backend nhưng giới hạn quyền khi đặt qua client |
| `superuser` | Có thể SET trong session với quyền phù hợp |
| `user` | Người dùng thông thường có thể SET |

```sql title="Inspect runtime settings and restart requirements"
SELECT name, setting, unit, context, source,
       sourcefile, sourceline, pending_restart
FROM pg_settings
WHERE name IN (
    'max_connections', 'shared_buffers', 'work_mem',
    'log_min_duration_statement', 'listen_addresses', 'ssl'
)
ORDER BY name;

SELECT name, setting, context
FROM pg_settings
WHERE pending_restart;
```

=== "SQL"

    ```sql
    SELECT pg_reload_conf();
    ```

=== "Ubuntu / Debian"

    ```bash
    sudo pg_ctlcluster 18 main reload
    # Only in an approved maintenance window:
    sudo pg_ctlcluster 18 main restart
    ```

=== "PGDG / systemd"

    ```bash
    # Confirm actual service name first
    systemctl list-units 'postgresql*'
    sudo systemctl reload postgresql-18
    # Only in an approved maintenance window:
    sudo systemctl restart postgresql-18
    ```

!!! important
    `pg_reload_conf()` trả về true chỉ cho biết tín hiệu reload đã được gửi thành công, không chứng minh mọi giá trị đã áp dụng. Kiểm tra server log, giá trị runtime, `pending_restart` và thử kết nối mới. Reload không tự ngắt session hiện có; restart làm gián đoạn kết nối trên instance.

## 5. Các tham số quan trọng trên production

### 5.1. Network và connection

| Tham số | Vai trò | Lưu ý |
| --- | --- | --- |
| `listen_addresses` | Interface lắng nghe TCP | Giới hạn interface cần thiết; restart |
| `port` | Cổng TCP | Mặc định 5432; restart |
| `max_connections` | Giới hạn kết nối | Tăng có thể làm tăng tài nguyên; restart |
| `superuser_reserved_connections` | Dự phòng kết nối quản trị | Không cấp quyền superuser cho ứng dụng |
| `ssl` | Bật TLS | Cần certificate/key hợp lệ |
| `password_encryption` | Kiểu lưu mật khẩu mới | Ưu tiên SCRAM; không tự chuyển mật khẩu cũ |

### 5.2. Memory

| Tham số | Công dụng | Rủi ro |
| --- | --- | --- |
| `shared_buffers` | Buffer cache dùng chung | Quá lớn làm giảm RAM cho OS/process khác |
| `work_mem` | Bộ nhớ cơ sở cho mỗi sort/hash operation | Nhân theo query operation, session và worker |
| `hash_mem_multiplier` | Hệ số giới hạn cho hash operation | Có thể tăng memory peak |
| `maintenance_work_mem` | VACUUM, CREATE INDEX và maintenance | Cạnh tranh RAM khi chạy đồng thời |
| `autovacuum_work_mem` | Bộ nhớ mỗi autovacuum worker | `-1` kế thừa maintenance_work_mem |
| `effective_cache_size` | Ước lượng cache cho planner | Không cấp phát RAM thực tế |

!!! example "Ví dụ sizing, không phải cấu hình mặc định"
    Với PostgreSQL dedicated server 16 GiB RAM, có thể bắt đầu thử `shared_buffers = '4GB'`, `work_mem = '4MB'`, `maintenance_work_mem = '256MB'`, `effective_cache_size = '10GB'`. Đo workload thực tế trước khi chốt. Aurora có cơ chế quản lý bộ nhớ riêng, không sao chép các tỷ lệ này một cách máy móc.

    Một query có nhiều sort/hash node và parallel worker có thể sử dụng nhiều lần `work_mem`. Công thức `max_connections × work_mem` không phải giới hạn RAM chính xác.

### 5.3. WAL, checkpoint và durability

| Tham số | Ý nghĩa |
| --- | --- |
| `wal_level` | Mức thông tin WAL phục vụ recovery/replication |
| `max_wal_size` | Ngưỡng mềm điều phối checkpoint; không phải giới hạn disk cứng |
| `checkpoint_timeout` | Khoảng thời gian tối đa giữa automatic checkpoint |
| `checkpoint_completion_target` | Phân bổ công việc checkpoint theo thời gian |
| `wal_compression` | Nén full-page images, đổi CPU lấy giảm WAL |
| `fsync` | Đảm bảo flush dữ liệu phục vụ durability |
| `synchronous_commit` | Điều khiển thời điểm xác nhận commit |
| `full_page_writes` | Bảo vệ trước partial page write |

!!! danger "Không đánh đổi durability tùy tiện"
    Không tắt `fsync` hoặc `full_page_writes` trên production để tăng TPS. Không đặt `synchronous_commit = off` toàn hệ thống nếu chưa chấp nhận rủi ro mất transaction đã được xác nhận khi crash.

### 5.4. Autovacuum

Giữ autovacuum hoạt động để tái sử dụng không gian dead tuples, cập nhật thống kê và ngăn transaction ID wraparound. Với bảng tồn kho cập nhật liên tục, cân nhắc tuning theo bảng thay vì giảm scale factor toàn hệ thống.

```sql title="Identify frequently updated tables"
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;
```

```sql title="Illustrative table-level tuning"
-- Replace schema/table and validate workload first.
ALTER TABLE hotel.inventory SET (
    autovacuum_vacuum_scale_factor = 0.05,
    autovacuum_analyze_scale_factor = 0.02
);
-- Rollback:
ALTER TABLE hotel.inventory RESET (
    autovacuum_vacuum_scale_factor,
    autovacuum_analyze_scale_factor
);
```

### 5.5. Logging và timeout

```ini title="Illustrative observability configuration"
log_min_duration_statement = '1000ms'
log_lock_waits = on
log_temp_files = '64MB'
log_statement = 'none'
```

| Tham số | Mục đích |
| --- | --- |
| `log_min_duration_statement` | Ghi statement chạy chậm |
| `log_lock_waits` | Ghi lock wait vượt deadlock_timeout |
| `log_temp_files` | Theo dõi temporary files do xử lý vượt memory |
| `statement_timeout` | Hạn chế thời gian statement |
| `lock_timeout` | Hạn chế thời gian chờ lock |
| `idle_in_transaction_session_timeout` | Ngắt session idle trong transaction kéo dài |

!!! tip "Kiểm soát chi phí log"
    Tránh bật `log_statement = 'all'` thường trực. SQL/log có thể chứa dữ liệu nhạy cảm. Đặt retention, phân quyền đọc log và theo dõi dung lượng/chi phí CloudWatch. Khi cần chẩn đoán, bật logging chi tiết có giới hạn thời gian.

Nên cấu hình timeout theo role/workload thay vì dùng một timeout chung cho cả Web API, migration và batch đồng bộ dài.

## 6. pg_hba.conf

### 6.1. Cấu trúc rule

```text title="Host-based authentication syntax"
# TYPE  DATABASE  USER  ADDRESS       METHOD       OPTIONS
hostssl appdb     app   10.0.2.0/24   scram-sha-256
# Unix socket has no ADDRESS field:
local   all       postgres           peer
```

| Trường | Ý nghĩa |
| --- | --- |
| TYPE | Loại kết nối |
| DATABASE | Database đích; `all`, `sameuser`, `samerole`, tên cụ thể... |
| USER | Role cụ thể, `all`, hoặc `+role` cho thành viên role |
| ADDRESS | IP/CIDR hoặc hostname (chỉ rule TCP) |
| METHOD | Phương thức xác thực |
| OPTIONS | Tùy chọn của phương thức |

| TYPE | Kết nối |
| --- | --- |
| `local` | Unix-domain socket |
| `host` | TCP, có hoặc không có SSL |
| `hostssl` | TCP có SSL/TLS |
| `hostnossl` | TCP không SSL/TLS |
| `hostgssenc` | TCP mã hóa GSSAPI |
| `hostnogssenc` | TCP không mã hóa GSSAPI |

`replication` trong DATABASE là từ khóa cho physical replication; logical replication kết nối tới database cụ thể.

### 6.2. First-match rule

```mermaid
flowchart TD
    A[New connection] --> B{Rule matches type, DB, user, IP?}
    B -->|No| C{More rules?}
    C -->|Yes| B
    C -->|No| D[Reject]
    B -->|Yes| E{Authentication succeeds?}
    E -->|No| D
    E -->|Yes| F[Check CONNECT and other permissions]
```

!!! danger "Không có fallback"
    Khi một rule đã khớp, PostgreSQL không thử rule bên dưới nếu xác thực thất bại. Đặt rule đặc thù trước rule tổng quát. Nếu không có rule khớp, kết nối bị từ chối.

### 6.3. Phương thức xác thực

| Method | Cơ chế | Khuyến nghị |
| --- | --- | --- |
| `scram-sha-256` | Challenge-response dùng SCRAM | Ưu tiên cho password authentication |
| `md5` | Cơ chế cũ; có thể tự chuyển sang SCRAM nếu role lưu SCRAM secret | Không dùng cho triển khai mới; đã deprecated trong PG18 |
| `password` | Gửi mật khẩu dạng cleartext ở lớp PostgreSQL protocol | Tránh; TLS chỉ bảo vệ đường truyền |
| `peer` | Xác thực qua OS user trên Unix socket | Hữu ích cho local admin |
| `cert` | Xác thực bằng client TLS certificate | Phù hợp PKI được quản lý tốt |
| `trust` | Không yêu cầu bằng chứng danh tính | Không dùng cho remote production |
| `reject` | Từ chối vô điều kiện nếu khớp | Explicit deny |

SCRAM xác thực mật khẩu, không mã hóa toàn bộ traffic. Kết hợp TLS để bảo mật dữ liệu trên đường truyền.

### 6.4. CIDR thường gặp

| CIDR | Phạm vi |
| --- | --- |
| `10.0.2.15/32` | Một IPv4 host |
| `10.0.2.0/24` | 256 địa chỉ IPv4 |
| `127.0.0.1/32` | IPv4 loopback |
| `::1/128` | IPv6 loopback |
| `0.0.0.0/0` | Mọi IPv4 |
| `::/0` | Mọi IPv6 |

!!! warning
    Địa chỉ dùng để match là IP client mà PostgreSQL quan sát được, có thể là proxy, NAT hoặc bastion thay vì IP máy người dùng ban đầu. Kiểm tra bằng `inet_client_addr()`.

### 6.5. Cấu hình minh họa production

Giả định DB nằm tại private subnet, Web API ở `10.0.2.0/24`, Batch ở `10.0.3.0/24`, DBA qua bastion `10.0.4.10`. Cần chuẩn bị TLS và role trước khi áp dụng.

```text title="pg_hba.conf — example, not a drop-in replacement" linenums="1"
# Local administrative access
local   all      postgres      peer

# TLS required for application and DBA
hostssl appdb    app_web       10.0.2.0/24    scram-sha-256
hostssl appdb    app_batch     10.0.3.0/24    scram-sha-256
hostssl all      dba_user      10.0.4.10/32   scram-sha-256

# Explicitly deny remaining TCP connections
host    all      all           0.0.0.0/0      reject
host    all      all           ::/0           reject
```

!!! warning "Kiểm tra các luồng phụ thuộc"
    Ví dụ không bao gồm health checks, backup, monitoring, replication, HA agents hay local application connections. Phải bổ sung rule phù hợp trước khi áp dụng; physical replication cần rule riêng. Giữ session quản trị hiện hữu để rollback khi thử nghiệm.

### 6.6. TLS và phân quyền

```bash title="TLS verification with psql"
psql "host=db.internal port=5432 dbname=appdb user=app_web sslmode=verify-full sslrootcert=/path/to/ca.pem"
```

```properties title="Spring Boot application.properties"
spring.datasource.url=jdbc:postgresql://db.internal:5432/appdb?sslmode=verify-full&sslrootcert=/path/to/ca.pem
spring.datasource.username=app_web
spring.datasource.password=${DB_PASSWORD}
```

`hostssl` yêu cầu TLS ở server nhưng không tự ép client xác minh danh tính server. `verify-full` kiểm tra CA và hostname; dùng hostname khớp certificate. Quản lý password bằng secret store; không commit vào Git.

```sql title="Inspect actual session encryption"
SELECT current_user, current_database(), inet_client_addr(),
       s.ssl, s.version, s.cipher
FROM pg_stat_ssl s
WHERE s.pid = pg_backend_pid();
```

Authentication không thay thế authorization. Role còn cần quyền `CONNECT`, `USAGE` và quyền phù hợp trên object. Tách role migration/owner khỏi role runtime; với multi-tenant, cấp quyền theo schema và kiểm tra quyền PUBLIC/default privileges. Không cấp `SUPERUSER` cho application.

## 7. Runbook thay đổi cấu hình production

### 7.1. Kiểm tra trước khi thay đổi

```sql title="Check effective configuration"
SELECT name, setting, unit, context, source, pending_restart
FROM pg_settings
ORDER BY name;
```

```bash title="Back up config files on self-managed Linux"
# Replace paths with the actual SHOW results; protect backup permissions.
CONF_DIR=/etc/postgresql/18/main
sudo cp -a "$CONF_DIR" "${CONF_DIR}.backup.$(date +%Y%m%d-%H%M%S)"
# Also back up external included files and postgresql.auto.conf in PGDATA if relevant.
```

### 7.2. Validate file trước khi reload

```sql title="Detect file parsing / configuration problems"
SELECT sourcefile, sourceline, name, setting, applied, error
FROM pg_file_settings
WHERE error IS NOT NULL OR NOT applied;

SELECT *
FROM pg_hba_file_rules
WHERE error IS NOT NULL;
```

`applied = false` có thể chỉ là tham số bị ghi đè bởi dòng sau, không nhất thiết là lỗi. Các view đọc nội dung file hiện tại, không khẳng định đó là cấu hình đang chạy. Cần quyền quản trị thích hợp để xem.

### 7.3. Apply và xác minh

```sql
SELECT pg_reload_conf();
SELECT name, setting, source, pending_restart
FROM pg_settings
WHERE name IN ('log_min_duration_statement', 'max_connections');
```

```bash title="Test a new connection from the application host"
psql "host=db.internal dbname=appdb user=app_web sslmode=verify-full sslrootcert=/path/to/ca.pem connect_timeout=5" -X -v ON_ERROR_STOP=1 -c 'SELECT current_user, current_database();'
```

Kiểm tra cả positive test (client hợp lệ) và negative test (role/IP không được phép) từ nguồn được phê duyệt. Theo dõi database logs, connection pool, latency và memory. Với thay đổi `postmaster`, thực hiện restart trong maintenance window đã được duyệt.

### 7.4. Rollback

Khôi phục đúng file đã thay đổi và include fragments, hoặc `ALTER SYSTEM RESET` nếu thay đổi tạo bằng SQL; reload/restart theo context. Xác nhận giá trị runtime và thử kết nối mới. Các session đã xác thực không bị thu hồi chỉ vì HBA thay đổi; nếu cần ngắt session, thực hiện theo quy trình incident có phê duyệt.

## 8. Spring Boot và hệ thống multi-tenant

Connection budget cần tính tổng số replica, pool Web, pool Batch, monitoring và dự phòng quản trị. Không đặt pool size bằng `max_connections` cho mỗi ứng dụng.

```properties title="Illustrative HikariCP pool settings"
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.connection-timeout=30000
```

Ví dụ: 4 Web replicas × 10 + 6 Batch jobs đồng thời × 3 = 58 potential application connections, chưa tính các nguồn khác. Đây là giới hạn theo giả định, không phải số connection đang dùng. Điều chỉnh dựa trên DB capacity, concurrency và latency; HikariCP timeout trên là thời gian đợi lấy connection từ pool, không phải SQL statement timeout.

```sql title="Observe connection usage"
SELECT datname, usename, application_name, state, count(*) AS connections
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY datname, usename, application_name, state
ORDER BY connections DESC;
```

## 9. AWS Aurora PostgreSQL

<div class="grid cards" markdown>

-   :material-database-cog: **DB cluster parameter group**

    ---

    Quản lý tham số cấp cluster và default tương ứng cho instance.

-   :material-server: **DB parameter group**

    ---

    Quản lý tham số cấp DB instance, có thể khác giữa writer và reader.

-   :material-shield-check: **VPC Security Group**

    ---

    Giới hạn nguồn TCP 5432; ưu tiên tham chiếu Security Group ứng dụng thay vì mở public CIDR.

-   :material-lock: **TLS / PostgreSQL roles / IAM**

    ---

    Xác thực và phân quyền; dùng IAM database authentication khi phù hợp với workload.

</div>

### 9.1. Kiểm tra parameter group

```bash title="AWS CLI — read-only inventory"
REGION=ap-northeast-1
CLUSTER_ID=my-aurora-cluster

aws rds describe-db-clusters --region "$REGION" \
  --db-cluster-identifier "$CLUSTER_ID" \
  --query 'DBClusters[0].{Version:EngineVersion,Group:DBClusterParameterGroup,Members:DBClusterMembers}'

aws rds describe-db-instances --region "$REGION" \
  --filters "Name=db-cluster-id,Values=$CLUSTER_ID" \
  --query 'DBInstances[].{Instance:DBInstanceIdentifier,Groups:DBParameterGroups}'
```

```bash title="Inspect parameter metadata"
GROUP=my-custom-cluster-group
aws rds describe-db-cluster-parameters --region "$REGION" \
  --db-cluster-parameter-group-name "$GROUP" \
  --query "Parameters[?ParameterName=='rds.force_ssl' || ParameterName=='log_min_duration_statement'].{Name:ParameterName,Value:ParameterValue,Type:ApplyType,Modifiable:IsModifiable,Source:Source}"
```

### 9.2. Dynamic và static parameters

Dynamic có thể áp dụng không cần reboot khi dùng `immediate` trong trường hợp được hỗ trợ; static yêu cầu `pending-reboot`. Việc gắn parameter group mới cũng có thể cần reboot. Kiểm tra apply status của từng instance và cluster member; không giả định reboot reader tự áp dụng thay đổi cho writer.

!!! danger "Shared parameter group"
    Sửa custom parameter group có thể ảnh hưởng nhiều cluster/instance đang dùng chung. Kiểm tra phạm vi trước khi thay đổi. Không sửa default group trực tiếp; tạo custom group đúng engine family và kiểm thử trên staging.

### 9.3. pg_hba.conf trên Aurora

AWS quản lý HBA; không chỉnh trực tiếp file. Để giới hạn truy cập, phối hợp Security Group, private network, database role/password hoặc IAM, quyền SQL và `rds.force_ssl` khi được hỗ trợ. Kiểm tra giá trị `rds.force_ssl` theo engine version thay vì giả định mặc định. Security Group không thay thế quyền database. Khi bật TLS bắt buộc, kiểm thử JDBC/psql với AWS RDS CA bundle và hostname endpoint trước.

```sql title="Verify settings on each Aurora instance"
SHOW max_connections;
SHOW shared_buffers;
SHOW log_min_duration_statement;
SHOW rds.force_ssl;
SELECT name, setting, source, pending_restart
FROM pg_settings
WHERE pending_restart;
```

## 10. Troubleshooting

??? question "Connection refused"
    Kiểm tra service, hostname/port và listener (`SHOW listen_addresses`, `ss -lnt` trên self-managed host). Firewall có thể chủ động reject; trên Aurora kiểm tra endpoint, trạng thái instance và mạng. Lỗi xảy ra trước khi xác thực HBA.

??? question "Connection timed out"
    Kiểm tra routing, Security Group, NACL, VPN/tunnel và DNS. Không mặc định quy lỗi cho pg_hba.conf.

??? question "no pg_hba.conf entry for host ..."
    Kiểm tra IP thực tế, role, database, loại SSL và thứ tự rule. Trên Aurora kiểm tra cả yêu cầu TLS. Không giải quyết bằng cách mở `trust` hoặc toàn bộ Internet.

??? question "password authentication failed"
    Kiểm tra password, role LOGIN, secret rotation, driver hỗ trợ SCRAM và rule khớp đầu tiên. Khi chuyển từ MD5 sang SCRAM, kiểm tra client compatibility rồi đặt lại password cho role bằng kênh an toàn trước khi siết HBA; đổi `password_encryption` không tự nâng cấp verifier cũ.

??? question "Đã sửa file nhưng giá trị không đổi"
    Kiểm tra `SHOW config_file`, `pg_settings.source`, `sourcefile`, `pg_file_settings.error`, `postgresql.auto.conf`, session override và `pending_restart`. Với pool, thử kết nối mới.

??? question "too many clients already"
    Kiểm tra `pg_stat_activity`, pool sizing, idle transaction và số Batch job chạy đồng thời. Không tăng `max_connections` ngay nếu chưa đánh giá RAM và DB concurrency.

## 11. Production checklist

- [ ] Xác định major version, loại triển khai và đúng file/parameter group.
- [ ] Sao lưu cấu hình và ghi lại giá trị runtime trước thay đổi.
- [ ] Kiểm tra quyền, dependency, phạm vi ảnh hưởng và rollback plan.
- [ ] Dùng private network, TLS verify-full và SCRAM hoặc cơ chế xác thực phù hợp.
- [ ] Không dùng `trust` cho remote production; giới hạn CIDR và role.
- [ ] Xác định context reload/restart và maintenance window.
- [ ] Validate lỗi file, kiểm tra rule order, giữ đường quản trị dự phòng.
- [ ] Kiểm thử cả kết nối được phép và bị từ chối.
- [ ] Theo dõi CPU, memory, connection, lock, latency, log và disk.
- [ ] Cập nhật IaC/config repository, change ticket và runbook.

## 12. Cấu hình Material for MkDocs

Bổ sung vào cấu hình hiện có (không ghi đè toàn bộ `mkdocs.yml`):

```yaml title="mkdocs.yml"
theme:
  name: material
  features:
    - content.code.copy
    - content.code.annotate
markdown_extensions:
  - admonition
  - attr_list
  - md_in_html
  - pymdownx.details
  - pymdownx.highlight:
      anchor_linenums: true
  - pymdownx.inlinehilite
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
  - pymdownx.tasklist:
      custom_checkbox: true
  - pymdownx.emoji:
      emoji_index: !!python/name:material.extensions.emoji.twemoji
      emoji_generator: !!python/name:material.extensions.emoji.to_svg
```

## 13. Tài liệu tham khảo

- [PostgreSQL 18 — Setting Parameters](https://www.postgresql.org/docs/18/config-setting.html)
- [PostgreSQL 18 — Server Configuration](https://www.postgresql.org/docs/18/runtime-config.html)
- [PostgreSQL 18 — pg_hba.conf](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
- [PostgreSQL 18 — Password Authentication](https://www.postgresql.org/docs/18/auth-password.html)
- [PostgreSQL 18 — pg_settings](https://www.postgresql.org/docs/18/view-pg-settings.html)
- [PostgreSQL 18 — pg_file_settings](https://www.postgresql.org/docs/18/view-pg-file-settings.html)
- [PostgreSQL 18 — pg_hba_file_rules](https://www.postgresql.org/docs/18/view-pg-hba-file-rules.html)
- [PostgreSQL 18 — Resource Consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [PostgreSQL 18 — SSL Support](https://www.postgresql.org/docs/18/libpq-ssl.html)
- [AWS — Aurora PostgreSQL Parameters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Reference.ParameterGroups.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

!!! success "Takeaway"
    `postgresql.conf` quyết định server vận hành như thế nào; `pg_hba.conf` quyết định client được xác thực bằng cách nào. Quản trị production tốt cần phối hợp network security, authentication, authorization, resource sizing và quy trình thay đổi có kiểm chứng.

