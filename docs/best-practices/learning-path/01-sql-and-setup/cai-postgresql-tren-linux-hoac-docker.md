---
title: Cài PostgreSQL trên Linux hoặc Docker
description: Hướng dẫn triển khai PostgreSQL theo tiêu chuẩn vận hành production.
---

# Cài PostgreSQL trên Linux hoặc Docker

PostgreSQL là hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở, hỗ trợ ACID, MVCC, WAL, replication và phục hồi theo thời điểm (PITR). Trong production, cài đặt database chỉ là bước đầu; bảo mật, độ bền dữ liệu, backup và giám sát mới quyết định khả năng vận hành lâu dài.

!!! abstract "Mục tiêu"

    - Cài PostgreSQL bằng package manager trên Linux hoặc Docker Compose.
    - Tách tài khoản quản trị, migration và ứng dụng.
    - Thiết lập kết nối an toàn, persistent storage, backup và monitoring.
    - Hiểu cách lựa chọn mô hình triển khai phù hợp với production.

## 1. Lựa chọn mô hình triển khai

| Tiêu chí | Linux native | Docker Compose | Managed database |
| --- | --- | --- | --- |
| Quản lý tiến trình | systemd | Docker Engine | Nhà cung cấp |
| Dữ liệu | Filesystem/block storage | Persistent volume | Managed storage |
| Nâng cấp | Package manager, pg_upgrade | Image mới và quy trình migration | Công cụ của nhà cung cấp |
| HA | Tự xây dựng | Tự xây dựng | Tùy dịch vụ/cấu hình |
| Phù hợp | VM chuyên dụng, on-premise | Dev, staging, production tự quản lý | Production cloud cần giảm vận hành |

```mermaid
flowchart LR
    A[Spring Boot / API] --> B[Private network]
    B --> C[PostgreSQL]
    C --> D[(Persistent storage)]
    C --> E[Backup và WAL archive]
    C --> F[Monitoring]
    E --> G[(Offsite storage)]
```

!!! tip "Khuyến nghị thực tế"

    Với một ứng dụng Spring Boot triển khai trên AWS EC2, ưu tiên RDS PostgreSQL hoặc Aurora PostgreSQL khi cần HA, backup tự động và giảm công việc quản trị. Nếu phải tự quản lý, Linux native là lựa chọn đơn giản cho máy chủ database chuyên dụng; Docker Compose phù hợp khi đội ngũ đã chuẩn hóa vận hành container và persistent storage.

    Docker không tự cung cấp HA, replication hay backup. Một container trên một host vẫn là một điểm lỗi duy nhất (SPOF).

## 2. Chuẩn bị môi trường

Ví dụ sử dụng PostgreSQL **18**, Ubuntu 24.04 LTS hoặc Rocky Linux 9 (x86_64). Đây là phiên bản minh họa, không phải yêu cầu phải nâng cấp hệ thống hiện có. Kiểm tra tương thích driver JDBC, extension, công cụ backup và vòng đời hỗ trợ trước khi chọn major version.

| Hạng mục | Khuyến nghị |
| --- | --- |
| CPU/RAM | Bắt đầu theo workload, đo tải thực tế; ví dụ 2–4 vCPU, 8 GiB RAM cho hệ thống nhỏ |
| Storage | SSD, theo dõi IOPS, latency, dung lượng và tốc độ tăng WAL |
| Network | Private subnet; chỉ cho phép nguồn kết nối được phê duyệt |
| Port | TCP 5432 mặc định |
| OS | Linux còn được hỗ trợ, đồng bộ thời gian, cập nhật bảo mật |
| Backup | Xác định RPO/RTO và thử phục hồi trước go-live |

```bash
cat /etc/os-release
uname -m
free -h
lsblk
df -h
```

## 3. Cài PostgreSQL trên Linux

=== "Ubuntu / Debian (PGDG)"

    Sử dụng repository PostgreSQL chính thức để chủ động chọn major version.

    ```bash
    sudo apt update
    sudo apt install -y postgresql-common ca-certificates
    sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
    sudo apt update
    sudo apt install -y postgresql-18 postgresql-client-18
    sudo systemctl enable --now postgresql
    pg_lsclusters
    ```

    Trên Ubuntu/Debian, package thường tự tạo cluster mặc định. Nếu chưa có cluster, kiểm tra `pg_lsclusters` rồi mới chạy `sudo pg_createcluster 18 main --start`.

=== "Rocky Linux 9 / RHEL 9 (PGDG)"

    Ví dụ dành cho x86_64. Với ARM hoặc phiên bản OS khác, lấy URL repository phù hợp tại trang tải chính thức.

    ```bash
    sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
    sudo dnf -qy module disable postgresql
    sudo dnf install -y postgresql18-server
    sudo /usr/pgsql-18/bin/postgresql-18-setup initdb
    sudo systemctl enable --now postgresql-18
    sudo systemctl status postgresql-18
    ```

    Chỉ chạy `initdb` khi tạo cluster mới; không chạy trên thư mục dữ liệu đang sử dụng.

### 3.1. Kiểm tra cài đặt

```bash
sudo -u postgres psql -c 'SELECT version();'
sudo -u postgres psql -c 'SHOW data_directory;'
sudo -u postgres psql -c 'SHOW config_file;'
sudo -u postgres psql -c 'SHOW hba_file;'
pg_isready -h 127.0.0.1 -p 5432
```

| Đường dẫn thường gặp | Ubuntu / Debian | Rocky / RHEL PGDG |
| --- | --- | --- |
| Data | `/var/lib/postgresql/18/main` | `/var/lib/pgsql/18/data` |
| Config | `/etc/postgresql/18/main/postgresql.conf` | `/var/lib/pgsql/18/data/postgresql.conf` |
| HBA | `/etc/postgresql/18/main/pg_hba.conf` | `/var/lib/pgsql/18/data/pg_hba.conf` |

!!! note "Không phụ thuộc cứng vào đường dẫn"

    Luôn sử dụng `SHOW config_file`, `SHOW hba_file` và `SHOW data_directory` để xác định cấu hình của instance thực tế.

## 4. Cài PostgreSQL bằng Docker

### 4.1. Docker Compose cho môi trường tự quản lý

Cài Docker Engine và Compose plugin theo hướng dẫn chính thức của Docker. Kiểm tra `docker version` và `docker compose version`.

```bash
mkdir -p postgres-stack/secrets
cd postgres-stack
umask 077
openssl rand -hex 32 > secrets/postgres_password.txt
printf 'secrets/\n' >> .gitignore
```

Tạo file `compose.yaml`:

```yaml title="compose.yaml" linenums="1"
services:
  db:
    image: postgres:18-bookworm
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_DB: postgres
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
      POSTGRES_INITDB_ARGS: --auth-host=scram-sha-256
    secrets:
      - postgres_password
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U postgres -d postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    stop_grace_period: 60s
    shm_size: 256mb
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "5"

secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt

volumes:
  pgdata:
```

Không publish port mặc định. Ứng dụng cùng Compose network kết nối bằng hostname `db:5432`. Nếu ứng dụng chạy native trên cùng host, có thể bổ sung vào service `db`:

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

!!! warning "Thay đổi volume từ PostgreSQL 18"

    Image chính thức PostgreSQL 18 trở lên mặc định dùng PGDATA theo major version (ví dụ `/var/lib/postgresql/18/docker`) và mount tại `/var/lib/postgresql`. Image 17 trở xuống mặc định mount `/var/lib/postgresql/data`. Không đổi mount path hoặc major version tùy tiện trên database đang tồn tại.

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs --tail=100 db
docker compose exec db psql -U postgres -c 'SELECT version();'
```

??? info "Docker secrets có phải secret manager không?"

    Compose secret dạng file giúp tránh đặt password trực tiếp trong YAML hoặc biến môi trường thông thường. File nguồn vẫn nằm trên host; phải giới hạn quyền truy cập, bảo vệ backup và dùng secret manager phù hợp nếu cần quản lý vòng đời secret tập trung.

!!! danger "Không xóa volume production"

    `docker compose down -v` có thể xóa named volume của database. Không dùng lệnh này để restart hoặc nâng cấp production. `POSTGRES_PASSWORD_FILE` và các biến khởi tạo chỉ có tác dụng khi data directory trống; đổi file secret không tự đổi password trong database.

### 4.2. Quản lý phiên bản image

Không dùng `postgres:latest`. Tag `18-bookworm` cố định major và distro nhưng vẫn thay đổi theo bản cập nhật. Production nên triển khai bằng tag minor hoặc digest đã kiểm thử, có lịch cập nhật bảo mật. Đổi major version cần `pg_upgrade`, dump/restore hoặc logical replication theo kế hoạch; không chỉ thay image rồi khởi động lại.

## 5. Tạo database và phân quyền

Ví dụ ứng dụng quản lý khách sạn sử dụng database `hotel_db`, schema `hotel`, role migration `hotel_migrator` và role runtime `hotel_app`.

=== "Linux"

    ```bash
    sudo -u postgres psql -v ON_ERROR_STOP=1
    ```

=== "Docker"

    ```bash
    docker compose exec db psql -U postgres -v ON_ERROR_STOP=1
    ```

Thực hiện trong `psql`:

```sql
CREATE ROLE hotel_migrator LOGIN;
CREATE ROLE hotel_app LOGIN;
```

```text
\password hotel_migrator
\password hotel_app
```

```sql
CREATE DATABASE hotel_db OWNER hotel_migrator;
REVOKE CONNECT, TEMPORARY ON DATABASE hotel_db FROM PUBLIC;
GRANT CONNECT ON DATABASE hotel_db TO hotel_app;
```

```text
\connect hotel_db
```

```sql
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
CREATE SCHEMA hotel AUTHORIZATION hotel_migrator;
GRANT USAGE ON SCHEMA hotel TO hotel_app;
GRANT SELECT, INSERT, UPDATE, DELETE
    ON ALL TABLES IN SCHEMA hotel TO hotel_app;
GRANT USAGE, SELECT
    ON ALL SEQUENCES IN SCHEMA hotel TO hotel_app;

ALTER DEFAULT PRIVILEGES FOR ROLE hotel_migrator IN SCHEMA hotel
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO hotel_app;
ALTER DEFAULT PRIVILEGES FOR ROLE hotel_migrator IN SCHEMA hotel
    GRANT USAGE, SELECT ON SEQUENCES TO hotel_app;

ALTER ROLE hotel_app IN DATABASE hotel_db
    SET search_path = hotel;
ALTER ROLE hotel_migrator IN DATABASE hotel_db
    SET search_path = hotel;
```

!!! important "Least privilege"

    Flyway/Liquibase chạy bằng `hotel_migrator`; ứng dụng chạy bằng `hotel_app`. Các default privileges chỉ áp dụng cho object được tạo bởi role chỉ định. Điều chỉnh quyền CRUD theo nghiệp vụ; không cấp superuser cho ứng dụng.

## 6. Cấu hình bảo mật và kết nối

### 6.1. PostgreSQL native trên private network

Ví dụ DB có private IP `10.0.2.10`, application subnet `10.0.1.0/24`. Thay các địa chỉ theo hạ tầng thực tế. Nếu DB chỉ phục vụ ứng dụng cùng host, giữ listen trên localhost.

```ini title="postgresql.conf"
listen_addresses = 'localhost,10.0.2.10'
port = 5432
password_encryption = 'scram-sha-256'
ssl = on
ssl_cert_file = '/etc/postgresql/tls/server.crt'
ssl_key_file = '/etc/postgresql/tls/server.key'
```

Phải provision certificate có SAN khớp DNS private, CA tin cậy và private key với quyền truy cập phù hợp trước khi bật TLS. Đường dẫn trên là ví dụ. Với Docker, cấu hình TLS tương tự bằng file cấu hình/certificate mount phù hợp; Compose ở mục 4 chưa bật TLS.

```text title="pg_hba.conf — ví dụ các rule ứng dụng"
hostssl hotel_db hotel_app      10.0.1.0/24 scram-sha-256
hostssl hotel_db hotel_migrator 10.0.1.20/32 scram-sha-256
host    hotel_db all            0.0.0.0/0    reject
host    hotel_db all            ::/0         reject
```

Giữ rule local quản trị cần thiết; đặt rule cụ thể trước các rule rộng hơn. PostgreSQL dùng rule khớp đầu tiên, không thử rule tiếp theo nếu xác thực thất bại. Kiểm tra các rule hiện có để tránh chặn nhầm kết nối hoặc cho phép bypass TLS.

```sql
SELECT line_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules;
SELECT pg_reload_conf();
```

Thay đổi `listen_addresses` cần restart. Kiểm tra parameter còn chờ restart:

```sql
SELECT name, setting, pending_restart
FROM pg_settings WHERE pending_restart;
```

=== "Ubuntu / Debian"

    ```bash
    sudo systemctl restart postgresql@18-main
    ```

=== "Rocky / RHEL"

    ```bash
    sudo systemctl restart postgresql-18
    ```

!!! warning "Firewall và TLS"

    Chỉ mở TCP 5432 từ application security group/subnet được duyệt. Không mở `0.0.0.0/0` trên internet. Với Docker, không dựa riêng vào UFW để bảo vệ published ports. Restart có thể gây downtime; thực hiện trong maintenance window hoặc theo quy trình HA.

### 6.2. Spring Boot và HikariCP

```yaml title="application-production.yml"
spring:
  datasource:
    url: jdbc:postgresql://db.internal:5432/hotel_db?sslmode=verify-full&currentSchema=hotel
    username: hotel_app
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
```

Cấu hình CA tin cậy cho pgJDBC (ví dụ `sslrootcert` trỏ đến CA được mount). URL này dành cho DB đã bật TLS, không chạy nguyên trạng với Compose chưa cấu hình TLS. Password lấy từ secret manager hoặc cơ chế inject secret được bảo vệ.

Ví dụ 8 application instances × 10 connections = 80 connections tối đa từ web; cộng thêm batch, migration, monitoring và phần dự phòng quản trị. Không tăng `max_connections` vô điều kiện. Cân nhắc PgBouncer khi nhiều client hoặc job ngắn, kiểm thử tương thích transaction pooling.

## 7. Cấu hình tài nguyên và logging

Ví dụ baseline cho máy database chuyên dụng 8 GiB RAM, tải vừa phải; không phải cấu hình tối ưu cho mọi workload.

```ini title="postgresql.conf"
shared_buffers = 2GB
effective_cache_size = 5GB
work_mem = 4MB
maintenance_work_mem = 256MB
max_connections = 100
log_min_duration_statement = 1000
log_lock_waits = on
autovacuum = on
```

| Parameter | Ý nghĩa |
| --- | --- |
| `shared_buffers` | Bộ đệm PostgreSQL; khoảng 25% RAM là điểm bắt đầu cho server chuyên dụng |
| `effective_cache_size` | Ước lượng cache cho planner, không cấp phát RAM trực tiếp |
| `work_mem` | Giới hạn cơ sở cho từng thao tác sort/hash; nhiều thao tác và worker có thể nhân mức sử dụng |
| `maintenance_work_mem` | Bộ nhớ cho tác vụ bảo trì; cần xét các worker đồng thời |
| `max_connections` | Giới hạn kết nối, cần cân đối RAM và connection pool |
| `log_min_duration_statement` | Ghi log statement chạy từ 1 giây trong ví dụ; có thể chứa dữ liệu nhạy cảm |

!!! danger "Không đánh đổi tính bền vững dữ liệu để tăng tốc"

    Không tắt `fsync` hoặc `full_page_writes` trên production thông thường. Với container, tính cấu hình theo memory limit thực tế, không chỉ theo RAM của host. Giám sát OOM và độ trễ I/O trước khi tuning thêm.

## 8. Backup và phục hồi

=== "Linux native"

    ```bash
    umask 077
    sudo -u postgres pg_dump -Fc hotel_db > hotel_db.dump
    sudo -u postgres pg_dumpall --globals-only > globals.sql
    ```

=== "Docker Compose"

    ```bash
    umask 077
    docker compose exec -T db pg_dump -U postgres -Fc hotel_db > hotel_db.dump
    docker compose exec -T db pg_dumpall -U postgres --globals-only > globals.sql
    ```

Kiểm tra archive bằng `pg_restore --list hotel_db.dump` (dùng client cùng major hoặc tương thích). Thử restore vào một database riêng trên môi trường kiểm thử, có role nguồn phù hợp:

```bash
createdb -h test-db.internal -U restore_admin hotel_restore_test
pg_restore --exit-on-error -h test-db.internal -U restore_admin \
  -d hotel_restore_test hotel_db.dump
```

Tài khoản restore phải có đủ quyền và các role sở hữu object phải tồn tại; có thể dùng `--no-owner --no-acl` cho bài test độc lập nếu không cần tái hiện phân quyền.

| Công cụ | Use case production |
| --- | --- |
| pg_dump / pg_restore | Backup logical theo database, migration có chọn lọc |
| pgBackRest / Barman | Physical backup, WAL archiving, PITR |
| Object storage (S3) | Lưu backup offsite, retention, mã hóa |
| Managed snapshots | Phục hồi theo khả năng của dịch vụ managed |

!!! warning "Backup không đồng nghĩa với khả năng phục hồi"

    Volume Docker không phải backup. `pg_dump` không hỗ trợ PITR. Muốn PITR cần base backup và chuỗi WAL đầy đủ; kiểm thử restore định kỳ, theo dõi tuổi backup và lỗi archive. Bảo vệ file globals vì có thể chứa password hash. Không sao chép trực tiếp PGDATA đang chạy bằng `cp`/`tar` như một bản backup nhất quán.

## 9. Monitoring và vận hành

```sql title="Kiểm tra connection và transaction kéo dài"
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;

SELECT pid, usename, state, now() - xact_start AS transaction_age,
       wait_event_type, wait_event
FROM pg_stat_activity
WHERE xact_start IS NOT NULL AND pid <> pg_backend_pid()
ORDER BY transaction_age DESC;
```

```sql title="Theo dõi autovacuum"
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 20;
```

Để phân tích SQL theo tổng thời gian thực thi, thêm `pg_stat_statements` vào danh sách `shared_preload_libraries` hiện có, restart theo lịch, sau đó chạy `CREATE EXTENSION IF NOT EXISTS pg_stat_statements;` trong database cần truy vấn thống kê.

| Công cụ | Công dụng |
| --- | --- |
| Prometheus + postgres_exporter + Grafana | Metric, dashboard, cảnh báo |
| pg_stat_statements | Xác định SQL tiêu tốn tài nguyên |
| pgAdmin / DBeaver | Quản trị và kiểm tra database qua mạng riêng |
| CloudWatch Agent | Metric/log hệ điều hành trên EC2; cần cấu hình thêm cho DB metrics |
| Patroni + DCS | Điều phối HA tự quản lý, cần thiết kế quorum, fencing và routing |
| Flyway / Liquibase | Quản lý schema migration theo phiên bản |

### Cảnh báo khởi điểm

| Metric | Ví dụ ngưỡng ban đầu |
| --- | --- |
| Disk used | Warning 75%, critical 85%; thêm dự báo thời gian đầy |
| Connections | Warning 70%, critical 85% số slot sử dụng được |
| Memory | Theo dõi available memory, swap, OOM; không chỉ nhìn used RAM |
| Replication lag | Theo RPO và workload, nếu có replica |
| Backup / WAL archive | Cảnh báo khi backup quá hạn hoặc archive thất bại |

Các ngưỡng là baseline minh họa; hiệu chỉnh theo workload và SLO để giảm cảnh báo giả.

## 10. Troubleshooting

| Triệu chứng | Kiểm tra |
| --- | --- |
| Connection refused | Service, listen_addresses, port, Docker network |
| Connection timeout | Route, security group, firewall, DNS |
| no pg_hba.conf entry | IP nguồn, database, user, TLS và thứ tự HBA |
| password authentication failed | Secret thực tế, role, SCRAM; secret init Docker không tự rotate |
| too many clients | Pool size, idle transaction, max_connections |
| Container restart liên tục | `docker compose logs db`, quyền volume, OOM, disk |
| Database files incompatible | Major version và PGDATA; không initdb để sửa lỗi |

## 11. Production readiness checklist

- [ ] PostgreSQL major version còn được hỗ trợ, bản minor đã kiểm thử.
- [ ] Database không expose public internet; TLS verify-full cho kết nối từ xa.
- [ ] Tài khoản runtime không phải superuser; migration role riêng.
- [ ] Persistent storage được kiểm tra dung lượng, IOPS và quyền truy cập.
- [ ] Password không nằm trong Git; có quy trình rotation.
- [ ] Backup offsite, retention, PITR theo RPO/RTO; restore đã được kiểm thử.
- [ ] Monitoring CPU, memory, disk, connections, locks, WAL và autovacuum.
- [ ] Có quy trình minor update, major upgrade, rollback và maintenance window.
- [ ] Có thiết kế HA/failover nếu SLA yêu cầu; kiểm thử mất host hoặc AZ.

## 12. Tài liệu tham khảo

- [PostgreSQL Linux downloads](https://www.postgresql.org/download/linux/)
- [Ubuntu packages](https://www.postgresql.org/download/linux/ubuntu/)
- [Red Hat packages](https://www.postgresql.org/download/linux/redhat/)
- [PostgreSQL 18 documentation](https://www.postgresql.org/docs/18/)
- [PostgreSQL Docker Official Image](https://hub.docker.com/_/postgres)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Material for MkDocs reference](https://squidfunk.github.io/mkdocs-material/reference/)