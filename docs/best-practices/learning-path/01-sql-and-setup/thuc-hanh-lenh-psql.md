# Thực hành lệnh psql

!!! abstract "Mục tiêu"

    - Sử dụng `psql` để kết nối, truy vấn và quản trị PostgreSQL.
    - Thực thi SQL tự động trên Linux, Windows và Docker.
    - Xuất CSV, kiểm tra connection, lock và hiệu năng trên production.
    - Giảm rủi ro khi thực thi câu lệnh thay đổi dữ liệu.

## 1. Tổng quan

`psql` là CLI client chính thức của PostgreSQL. Nó kết nối tới database server để thực thi SQL, đồng thời cung cấp meta-command để khám phá schema, định dạng kết quả và tự động hóa công việc.

```mermaid
graph LR
    A[Developer / DBA] --> B[psql client]
    B -->|SQL qua TCP hoặc Unix socket| C[PostgreSQL Server]
    C -->|Kết quả| B
    B --> D[Terminal / CSV / Log]
```

| Nhóm lệnh | Ví dụ | Nơi xử lý |
| --- | --- | --- |
| SQL | `SELECT * FROM orders;` | Database server |
| Meta-command | `\dt`, `\d+`, `\conninfo` | psql client (có thể gửi truy vấn tới server) |
| Shell command | `psql -f script.sql` | Hệ điều hành |

!!! tip "Quy tắc cú pháp"

    SQL thường kết thúc bằng `;`. Meta-command bắt đầu bằng `\`, thường kết thúc khi xuống dòng, không thêm dấu `;`.

## 2. Cài đặt client

=== "Ubuntu / Debian"

    ```bash
    sudo apt update
    sudo apt install postgresql-client
    psql --version
    ```

=== "Rocky Linux / RHEL"

    ```bash
    sudo dnf install postgresql
    psql --version
    ```

    Tên package có thể khác nếu dùng PostgreSQL Yum Repository (PGDG).

=== "Windows"

    Cài PostgreSQL client từ [trang tải chính thức](https://www.postgresql.org/download/windows/), thêm thư mục `bin` vào PATH.

    ```powershell
    psql --version
    Get-Command psql
    ```

=== "Docker"

    ```bash
    docker run --rm postgres:18 psql --version
    ```

!!! note "Phiên bản"

    Bài viết sử dụng PostgreSQL 18 làm baseline nhất quán với các bài trước. Nên dùng client cùng major version với server hoặc client mới hơn tương thích; meta-command có thể không hoạt động đầy đủ nếu client quá cũ.

## 3. Kết nối database

### 3.1. Kết nối cơ bản

```bash
psql -h db.example.internal -p 5432 -U app_reader -d hotel_db
```

| Tham số | Ý nghĩa |
| --- | --- |
| `-h` | Hostname hoặc IP |
| `-p` | Port |
| `-U` | Database role |
| `-d` | Database hoặc connection string |
| `-W` | Yêu cầu nhập password trước khi kết nối |
| `-w` | Không hỏi password, phù hợp automation |
| `-X` | Không đọc psqlrc |

=== "Linux local"

    ```bash
    sudo -u postgres psql -d postgres
    ```

    Chỉ dùng tài khoản quản trị khi cần; xác thực phụ thuộc `pg_hba.conf`.

=== "Docker Compose"

    ```bash
    docker compose exec db psql -U app_reader -d hotel_db
    ```

    Giả định service tên `db` và role đã tồn tại.

=== "Remote TLS"

    ```bash
    psql "host=db.example.internal port=5432 dbname=hotel_db user=app_reader sslmode=verify-full sslrootcert=/path/to/ca.pem connect_timeout=5"
    ```

### 3.2. Quản lý mật khẩu

Dùng password file để tránh ghi mật khẩu trực tiếp vào command line.

=== "Linux"

    File `~/.pgpass`:

    ```text
    db.example.internal:5432:hotel_db:app_reader:REPLACE_WITH_PASSWORD
    ```

    ```bash
    chmod 600 ~/.pgpass
    ```

=== "Windows"

    File `%APPDATA%\postgresql\pgpass.conf` có cùng định dạng. Hạn chế quyền truy cập bằng ACL của Windows.

Có thể đặt đường dẫn riêng qua `PGPASSFILE`. Ký tự `:` và `\` trong các trường cần escape bằng `\`.

!!! danger "Bảo mật thông tin kết nối"

    Không commit password file, không đưa password vào URI trên command line hoặc log CI/CD. Password file chứa mật khẩu dạng rõ; cần giới hạn quyền đọc và quản lý vòng đời secret.

### 3.3. Xác nhận môi trường

```sql
\conninfo
SELECT current_database(), current_user, inet_server_addr(),
       inet_server_port(), pg_is_in_recovery();
SHOW server_version;
SHOW search_path;
SHOW TimeZone;
```

`pg_is_in_recovery()` cho biết server đang recovery hay không; không thay thế kiểm tra quyền ghi hoặc cấu hình read-only. Với Unix socket, địa chỉ server có thể NULL.

## 4. Cheat sheet meta-command

| Lệnh | Tác dụng |
| --- | --- |
| `\?` | Help của psql |
| `\h SELECT` | Help cú pháp SQL |
| `\l+` | Danh sách database và thông tin bổ sung |
| `\c hotel_db` | Kết nối database khác |
| `\dn+` | Danh sách schema |
| `\dt public.*` | Danh sách bảng trong public |
| `\d+ public.orders` | Cấu trúc bảng, index, constraint, storage |
| `\di+ public.*` | Danh sách index |
| `\dv` | View |
| `\dm` | Materialized view |
| `\df` | Function |
| `\dx` | Extension |
| `\du+` | Role |
| `\dp public.orders` | Quyền trên bảng |
| `\ddp` | Default privileges |
| `\timing on` | Hiển thị thời gian thực thi |
| `\x auto` | Tự động hiển thị dạng dọc |
| `\pset pager off` | Tắt pager |
| `\p` | Xem query buffer |
| `\r` | Xóa query buffer |
| `\i file.sql` | Thực thi file SQL |
| `\ir file.sql` | Include tương đối với script hiện tại |
| `\q` | Thoát |

??? tip "Lỗi nhập câu lệnh chưa hoàn chỉnh"

    Nếu prompt chuyển sang `hotel_db->`, câu SQL có thể chưa kết thúc. Dùng `\p` để xem buffer và `\r` để xóa. Nếu đang ở trong chuỗi chưa đóng hoặc lệnh đang chạy, dùng Ctrl+C để hủy; nếu transaction đã lỗi thì cần `ROLLBACK;`.

## 5. Lab thực hành: hệ thống đặt phòng khách sạn

!!! warning "Môi trường thực hành"

    Chỉ chạy phần tạo schema và ghi dữ liệu trên database lab riêng. Các câu SQL bên dưới giả định role có quyền tạo schema. Không chạy nguyên bài trên production.

### 5.1. Khởi tạo dữ liệu

```sql
CREATE SCHEMA psql_lab;
CREATE TABLE psql_lab.bookings (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    check_in date NOT NULL,
    status text NOT NULL CHECK (status IN ('PENDING','CONFIRMED','CANCELLED')),
    created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO psql_lab.bookings (property_id, check_in, status)
VALUES (101, CURRENT_DATE + 1, 'PENDING'),
       (101, CURRENT_DATE + 2, 'CONFIRMED'),
       (102, CURRENT_DATE + 3, 'CONFIRMED');
```

### 5.2. Khám phá dữ liệu

```sql
\dt psql_lab.*
\d+ psql_lab.bookings
\timing on
SELECT property_id, status, count(*) AS total
FROM psql_lab.bookings
GROUP BY property_id, status
ORDER BY property_id, status;
```

### 5.3. Thực hành transaction an toàn

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
SET LOCAL statement_timeout = '15s';
UPDATE psql_lab.bookings
SET status = 'CONFIRMED'
WHERE id = 1 AND status = 'PENDING'
RETURNING id, property_id, status;
ROLLBACK;
```

!!! tip "Kiểm tra trước khi COMMIT"

    Kiểm tra đúng database, schema, điều kiện WHERE, số dòng dự kiến và kết quả RETURNING. Lab dùng ROLLBACK để giữ nguyên dữ liệu. Không để transaction mở trong thời gian dài khi kiểm tra thủ công.

## 6. Định dạng và xuất kết quả

```sql
\x auto
\pset null '[NULL]'
\pset pager off
SELECT * FROM psql_lab.bookings ORDER BY id LIMIT 10;
```

=== "CSV từ terminal"

    ```bash
    psql -X -w -d hotel_db --csv -c 'SELECT * FROM psql_lab.bookings ORDER BY id' > bookings.csv
    ```

=== "CSV qua meta-command"

    ```sql
    \copy (SELECT * FROM psql_lab.bookings ORDER BY id) TO 'bookings.csv' WITH (FORMAT csv, HEADER true)
    ```

=== "TXT"

    ```sql
    \o bookings.txt
    SELECT * FROM psql_lab.bookings ORDER BY id;
    \o
    ```

| Phương thức | Vị trí file | Lưu ý |
| --- | --- | --- |
| `\copy` | Máy chạy psql | Quyền file của OS user chạy client |
| SQL `COPY ... TO '/path'` | Database server | Cần quyền server file phù hợp |
| `--csv` và redirect | Máy chạy shell | Encoding phụ thuộc client và shell |

!!! warning "Dữ liệu lớn"

    Ưu tiên `\copy` để xuất tập dữ liệu lớn, giới hạn phạm vi truy vấn và tránh dữ liệu nhạy cảm. Với Docker, file client nằm trong container nếu psql chạy bên trong container; cần mount thư mục hoặc chuyển stdout ra host.

## 7. Chạy script SQL production

### 7.1. File SQL mẫu

`report.sql`:

```sql
SELECT property_id, count(*) AS total
FROM psql_lab.bookings
WHERE check_in >= CURRENT_DATE
GROUP BY property_id
ORDER BY property_id;
```

=== "Bash"

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    psql -X -w -h db.example.internal -U app_reader -d hotel_db \
      -v ON_ERROR_STOP=1 -f report.sql
    ```

=== "PowerShell"

    ```powershell
    $psqlArgs = @(
        '-X', '-w',
        '-h', 'db.example.internal',
        '-U', 'app_reader',
        '-d', 'hotel_db',
        '-v', 'ON_ERROR_STOP=1',
        '-f', (Join-Path $PSScriptRoot 'report.sql')
    )
    & psql @psqlArgs
    if ($LASTEXITCODE -ne 0) {
        throw "psql failed: $LASTEXITCODE"
    }
    ```

    Truyền từng argument bằng array để tránh lỗi `extra command-line argument ... ignored`.

=== "Docker Compose"

    ```bash
    docker compose exec -T db psql -X -w -U app_reader -d hotel_db \
      -v ON_ERROR_STOP=1 -f - < report.sql
    ```

### 7.2. Thực thi migration trong một transaction

```bash
psql -X -w -d hotel_db -v ON_ERROR_STOP=1 --single-transaction -f migration.sql
```

!!! warning "Giới hạn transaction"

    `ON_ERROR_STOP` dừng khi gặp lỗi nhưng không tự rollback các lệnh đã commit trước đó. `--single-transaction` phù hợp script có thể chạy trong một transaction và không tự điều khiển transaction. Không sử dụng cho `CREATE INDEX CONCURRENTLY`, `VACUUM`, `CREATE DATABASE`.

| Exit code | Ý nghĩa |
| --- | --- |
| 0 | Kết thúc bình thường |
| 1 | Lỗi nghiêm trọng của psql |
| 2 | Mất kết nối trong chế độ không tương tác |
| 3 | Script lỗi khi bật ON_ERROR_STOP |

### 7.3. Truyền biến an toàn

`find-bookings.sql`:

```sql
SELECT id, property_id, status
FROM psql_lab.bookings
WHERE property_id = :'property_id'::bigint;
```

```bash
psql -X -w -d hotel_db -v ON_ERROR_STOP=1 -v property_id=101 -f find-bookings.sql
```

Dùng `:'name'` cho SQL literal, `:"name"` cho identifier; tránh `:name` thô với dữ liệu không tin cậy. Không thay thế prepared statement của ứng dụng bằng psql variable. Dùng file SQL cho nội suy biến; không giả định SQL truyền qua `-c` hỗ trợ nội suy meta-command.

## 8. Kết nối Aurora PostgreSQL private qua AWS SSM

Giả định AWS CLI, Session Manager plugin, SSO profile, managed EC2 và quyền IAM/network đã được thiết lập. EC2 phải truy cập được Aurora port 5432.

```powershell
aws sso login --profile my-sso
```

Tạo `tunnel.json`:

```json
{
  "host": ["your-cluster.cluster-example.ap-northeast-1.rds.amazonaws.com"],
  "portNumber": ["5432"],
  "localPortNumber": ["15432"]
}
```

Terminal 1:

```powershell
aws ssm start-session --profile my-sso --region ap-northeast-1 --target i-REPLACE --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters file://tunnel.json
```

Terminal 2:

```powershell
psql "host=your-cluster.cluster-example.ap-northeast-1.rds.amazonaws.com hostaddr=127.0.0.1 port=15432 dbname=hotel_db user=app_reader sslmode=verify-full sslrootcert=C:/certs/global-bundle.pem connect_timeout=5"
```

!!! info "TLS qua tunnel"

    `hostaddr` chỉ địa chỉ TCP local, `host` giữ DNS endpoint để xác minh hostname chứng chỉ. Password file phải khớp hostname và port local 15432. Dùng CA bundle chính thức của RDS. AWS SSO xác thực AWS CLI, không tự động thay thế xác thực PostgreSQL.

## 9. Các truy vấn vận hành production

### 9.1. Kiểm tra connection

```sql
SELECT state, count(*) AS connections
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY state ORDER BY connections DESC;
SHOW max_connections;
```

Số connection client toàn cluster không đồng nghĩa số query đang thực thi; còn có slot dự trữ và giới hạn theo role/database.

### 9.2. Query đang chạy lâu

```sql
SELECT pid, datname, usename, application_name,
       now() - query_start AS elapsed,
       wait_event_type, wait_event, left(query, 200) AS query
FROM pg_stat_activity
WHERE state = 'active' AND pid <> pg_backend_pid()
ORDER BY query_start LIMIT 20;
```

### 9.3. Transaction idle

```sql
SELECT pid, usename, application_name,
       now() - xact_start AS transaction_age
FROM pg_stat_activity
WHERE state IN ('idle in transaction', 'idle in transaction (aborted)')
ORDER BY xact_start;
```

### 9.4. Tìm blocking session

```sql
SELECT a.pid AS blocked_pid, b.pid AS blocking_pid,
       a.wait_event, left(a.query, 150) AS blocked_query,
       left(b.query, 150) AS blocking_query
FROM pg_stat_activity a
CROSS JOIN LATERAL unnest(pg_blocking_pids(a.pid)) AS p(pid)
JOIN pg_stat_activity b ON b.pid = p.pid
WHERE a.datname = current_database();
```

!!! danger "Không tự động terminate session"

    Sau khi xác minh PID, owner, tác động nghiệp vụ và được phê duyệt, DBA có thể cân nhắc `pg_cancel_backend(pid)` trước. `pg_terminate_backend(pid)` ngắt session và rollback transaction chưa commit; có thể ảnh hưởng hệ thống. PID có thể được tái sử dụng, nên kiểm tra lại ngay trước thao tác.

### 9.5. Theo dõi dung lượng

```sql
SELECT pg_size_pretty(pg_database_size(current_database()));
SELECT schemaname, relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC LIMIT 15;
```

### 9.6. Theo dõi thống kê autovacuum

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 20;
```

`n_dead_tup` là ước tính, không phải phép đo chính xác bloat.

### 9.7. Phân tích SQL

```sql
EXPLAIN SELECT * FROM psql_lab.bookings WHERE property_id = 101;
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM psql_lab.bookings WHERE property_id = 101;
```

!!! warning "EXPLAIN ANALYZE thực thi câu lệnh thật"

    Chỉ dùng khi đã đánh giá chi phí và side effect. Với DML, rollback không hoàn tác mọi tác động (ví dụ sequence hoặc side effect bên ngoài). Trên production nên bắt đầu bằng EXPLAIN không ANALYZE.

### 9.8. Theo dõi định kỳ trong terminal

```sql
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;
\watch 5
```

Ctrl+C để dừng. Không đặt interval quá ngắn hoặc chạy truy vấn nặng liên tục.

!!! note "Quyền monitoring"

    Role thông thường chỉ xem đầy đủ một số thông tin session của chính mình. Cân nhắc cấp `pg_read_all_stats` cho role monitoring chuyên biệt sau khi đánh giá quyền truy cập dữ liệu truy vấn nhạy cảm.

## 10. Troubleshooting

| Hiện tượng | Hướng xử lý |
| --- | --- |
| `psql: command not found` | Kiểm tra cài đặt, PATH |
| `connection refused` | Kiểm tra host, port, listener, tunnel |
| Connection timeout | Kiểm tra route, firewall, security group, DNS |
| `password authentication failed` | Kiểm tra role, password, pgpass và phương thức xác thực |
| `no pg_hba.conf entry` | Kiểm tra rule HBA, địa chỉ client, TLS; managed DB dùng cơ chế quản lý riêng |
| `relation does not exist` | Kiểm tra database, schema, search_path, chữ hoa/thường |
| `current transaction is aborted` | ROLLBACK hoặc rollback tới savepoint phù hợp |
| `extra command-line argument ... ignored` | Kiểm tra quoting và cách truyền argument |
| `permission denied` | Kiểm tra role, quyền schema/table; không cấp superuser để chữa lỗi |

## 11. Bài tập và checklist

- [ ] Kết nối database lab và xác nhận `\conninfo`.
- [ ] Liệt kê schema, table, index và quyền.
- [ ] Thực hiện UPDATE có RETURNING rồi ROLLBACK.
- [ ] Xuất báo cáo CSV bằng `\copy`.
- [ ] Tạo script có `ON_ERROR_STOP` và thử một SQL sai trên lab.
- [ ] Kiểm tra connection, transaction idle và blocking session.
- [ ] Kiểm tra execution plan của truy vấn lab.

??? example "Bài tập mở rộng: mô phỏng lock"

    Mở hai session trên database lab. Session A chạy `BEGIN;` rồi `UPDATE psql_lab.bookings SET status = 'CONFIRMED' WHERE id = 1;`. Session B chạy `SET lock_timeout = '5s';` rồi UPDATE cùng dòng. Quan sát blocking bằng session thứ ba trong khoảng thời gian chờ. Kết thúc bằng `ROLLBACK;` ở session A, reset timeout ở B bằng `RESET lock_timeout;`. Không mô phỏng lock trên production.

## 12. Cấu hình Material for MkDocs

Gộp các extension sau vào cấu hình hiện có, không tạo hai khóa `markdown_extensions` trùng nhau.

```yaml
theme:
  name: material
  features:
    - content.code.copy
markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
  - pymdownx.tasklist:
      custom_checkbox: true
  - tables
```

!!! tip "Nếu admonition không hiển thị"

    Kiểm tra extension `admonition`, `pymdownx.details` và indent nội dung bằng 4 dấu cách. Đặt một dòng trống sau tiêu đề admonition. Không bọc toàn bộ bài viết trong code fence Markdown.

Kiểm tra bằng `mkdocs build --strict` và `mkdocs serve` trong project.

## 13. Tài liệu tham khảo

- [PostgreSQL 18 — psql](https://www.postgresql.org/docs/18/app-psql.html)
- [PostgreSQL — Password file](https://www.postgresql.org/docs/18/libpq-pgpass.html)
- [PostgreSQL — Connection parameters](https://www.postgresql.org/docs/18/libpq-connect.html)
- [PostgreSQL — Monitoring statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL — EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)
- [AWS — Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

*Phạm vi kiểm chứng: các cú pháp dựa trên tài liệu chính thức PostgreSQL 18; ví dụ chưa được thực thi trên database hoặc build trong project MkDocs của người đọc. Thay hostname, role, database và đường dẫn mẫu trước khi sử dụng.*

