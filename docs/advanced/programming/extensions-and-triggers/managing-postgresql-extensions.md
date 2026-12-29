---
title: Managing PostgreSQL Extensions
description: Quản lý vòng đời PostgreSQL Extension an toàn trên production, Linux, Docker và Aurora PostgreSQL.
tags:
  - PostgreSQL
  - Extensions
  - Database Administration
  - Production
---

# Managing PostgreSQL Extensions

## 1. Bản chất vấn đề

!!! abstract "Mục tiêu"
    Quản lý extension không chỉ là chạy `CREATE EXTENSION`. DBA cần kiểm soát phiên bản phần mềm trên server, phiên bản SQL object trong từng database, quyền truy cập, dependency, cấu hình runtime và khả năng khôi phục.

Extension là một tập hợp database object được PostgreSQL quản lý như một đơn vị có tên và phiên bản. Ví dụ `pg_trgm` cung cấp toán tử và operator class phục vụ tìm kiếm gần đúng; `pg_stat_statements` cung cấp thống kê truy vấn.

Có ba lớp trạng thái cần phân biệt:

| Lớp | Ví dụ | Cách kiểm tra |
| --- | --- | --- |
| Phần mềm có sẵn trên server | Control file, SQL script, shared library | `pg_available_extensions` |
| Extension đã đăng ký trong database | `pg_trgm` phiên bản 1.x | `pg_extension` |
| Cấu hình runtime | `shared_preload_libraries` | `pg_settings` |

Một extension có thể có sẵn nhưng chưa được cài trong database; cũng có thể đã được cài nhưng thiếu cấu hình runtime hoặc thư viện tương thích.

```mermaid
flowchart TD
    A[Server package or managed engine] --> B[Available extension versions]
    B --> C[CREATE EXTENSION in database]
    C --> D[Functions types operators views]
    E[Runtime configuration] --> D
    B --> F[ALTER EXTENSION UPDATE]
    C --> F
```

!!! info "Phạm vi"
    Các ví dụ hướng tới PostgreSQL 16–18. Phiên bản extension, quyền và yêu cầu restart phụ thuộc engine và môi trường. Extension được đăng ký theo từng database, không phải toàn bộ cluster; một số cấu hình preload lại có phạm vi server hoặc instance.

## 2. Các extension thường dùng trên production

| Extension | Nghiệp vụ | Lưu ý vận hành |
| --- | --- | --- |
| `pg_stat_statements` | Phân tích query latency và I/O | Cần preload và restart khi thêm vào cấu hình |
| `pg_trgm` | Tìm kiếm tên khách sạn, tên khách | GIN/GiST làm tăng chi phí ghi và dung lượng |
| `btree_gist` | Exclusion constraint cho lịch đặt phòng | Kiểm tra xung đột dữ liệu trước khi thêm constraint |
| `pgcrypto` | Hàm mật mã, digest | Không thay thế quản lý secret hoặc mã hóa toàn hệ thống |
| `postgres_fdw` | Truy vấn PostgreSQL từ xa | Kiểm soát user mapping, network và timeout |
| `pg_partman` | Quản lý vòng đời partition | Cần tổ chức job bảo trì và kiểm tra phiên bản |
| `pgaudit` | Audit database | Có thể tăng đáng kể log volume |
| `pg_repack` | Tái tổ chức bảng/index | Cần client tương thích, dung lượng và kế hoạch lock |
| `postgis` | Dữ liệu địa lý | Kiểm tra dependency và hướng dẫn nâng cấp riêng |
| `vector` | Vector similarity search | Kiểm tra index, RAM và phiên bản hỗ trợ |

!!! tip "Nguyên tắc lựa chọn"
    Chỉ cài extension giải quyết nhu cầu đã xác định. Mỗi extension bổ sung một bề mặt bảo mật, dependency và trách nhiệm nâng cấp. Không cài toàn bộ extension chỉ vì chúng có sẵn.

## 3. Inventory và kiểm tra phiên bản

### 3.1. Extension đã cài

```sql
SELECT e.extname AS extension_name,
       e.extversion AS installed_version,
       n.nspname AS target_schema,
       pg_get_userbyid(e.extowner) AS owner,
       e.extrelocatable AS relocatable
FROM pg_extension AS e
JOIN pg_namespace AS n ON n.oid = e.extnamespace
ORDER BY e.extname;
```

Trong psql có thể dùng `\dx` và `\dx+ pg_trgm`. Schema trong `extnamespace` là schema đích của extension, không nhất thiết là nơi chứa mọi object của extension không relocatable.

### 3.2. Extension có sẵn và version drift

```sql
SELECT name, default_version, installed_version, comment
FROM pg_available_extensions
ORDER BY name;
```

```sql
SELECT e.extname, e.extversion AS installed_version,
       a.default_version,
       CASE
           WHEN a.name IS NULL THEN 'NOT_AVAILABLE'
           WHEN e.extversion = a.default_version THEN 'MATCH'
           ELSE 'REVIEW_REQUIRED'
       END AS status
FROM pg_extension e
LEFT JOIN pg_available_extensions a ON a.name = e.extname
ORDER BY e.extname;
```

!!! warning "Default không đồng nghĩa với mới nhất"
    Version là chuỗi do tác giả extension định nghĩa. Không dùng so sánh chuỗi hoặc `MAX(version)` để xác định phiên bản mới nhất. Khác default version không tự động có nghĩa là cần nâng cấp.

### 3.3. Metadata của từng phiên bản

```sql
SELECT name, version, installed, superuser, trusted,
       relocatable, schema, requires
FROM pg_available_extension_versions
WHERE name IN ('pg_trgm', 'pg_stat_statements', 'btree_gist')
ORDER BY name, version;
```

`requires` mô tả các extension tiên quyết của phiên bản được cung cấp; nó không thay thế việc kiểm tra dependency thực tế trong catalog.

### 3.4. Inventory nhiều database

Chạy từ máy quản trị có `psql` và thông tin kết nối qua `PGHOST`, `PGPORT`, `PGUSER`, `.pgpass` hoặc cơ chế xác thực phù hợp. Không lưu password trực tiếp trong script.

```bash
#!/usr/bin/env bash
set -euo pipefail

psql -X -d postgres -At -v ON_ERROR_STOP=1 -c \
  "SELECT datname FROM pg_database
   WHERE datallowconn AND NOT datistemplate
     AND has_database_privilege(datname, 'CONNECT')
   ORDER BY datname" |
while IFS= read -r db; do
  printf '\n=== %s ===\n' "$db"
  PGDATABASE="$db" psql -X -v ON_ERROR_STOP=1 -c \
    'SELECT extname, extversion FROM pg_extension ORDER BY extname;'
done
```

Script giả định tên database thông thường không chứa newline. Chạy inventory bằng tài khoản chỉ có quyền đọc phù hợp; nếu database không truy cập được, ghi nhận đó là thiếu phạm vi kiểm tra.

## 4. Cài đặt extension

=== "Linux / Self-managed"

    Cài package tương ứng với major version PostgreSQL từ repository tin cậy. Tên package khác nhau theo distribution và extension. Kiểm tra binary và thư mục share bằng `pg_config` đúng phiên bản:

    ```bash
    pg_config --version
    pg_config --sharedir
    pg_config --pkglibdir
    ```

    Sau đó kết nối database đích và chạy `CREATE EXTENSION`. Với hệ thống HA, bảo đảm các node có package/library tương thích trước khi failover.

=== "Docker"

    Dùng image đã chứa extension hoặc build image riêng từ Dockerfile. Pin image version/digest theo quy trình release. Không cài package thủ công vào container đang chạy vì thay đổi có thể mất khi recreate.

    ```bash
    docker exec -it postgres psql -U postgres -d hotel_db
    ```

=== "Aurora PostgreSQL"

    Không truy cập filesystem server để cài package tùy ý. Kiểm tra extension được AWS hỗ trợ trên engine version hiện tại, sau đó chạy SQL trên writer endpoint. Custom extension có thể cần `pg_tle` nếu phù hợp với giới hạn của dịch vụ.

### 4.1. Lab: cài pg_trgm

!!! danger "Chỉ thực hành trên database thử nghiệm"
    Các lệnh tạo và xóa schema, table, extension trong bài lab không được chạy nguyên trạng trên production. Cần database mới và `pg_trgm` chưa được cài.

```sql
CREATE SCHEMA ext;
CREATE SCHEMA hotel;
REVOKE CREATE ON SCHEMA ext FROM PUBLIC;

CREATE EXTENSION pg_trgm WITH SCHEMA ext;

CREATE TABLE hotel.property (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL
);

INSERT INTO hotel.property (name)
VALUES ('Tokyo Garden Hotel'), ('Tokyo Grand Hotel'),
       ('Osaka Riverside Inn');

CREATE INDEX property_name_trgm_idx
ON hotel.property USING gin (name ext.gin_trgm_ops);

SELECT id, name, ext.similarity(name, 'Tokyo Garden') AS score
FROM hotel.property
WHERE name OPERATOR(ext.%) 'Tokyo Garden'
ORDER BY score DESC;
```

Dữ liệu nhỏ chỉ để kiểm tra chức năng, không chứng minh index nhanh hơn sequential scan. Để benchmark cần dữ liệu và phân bố tương tự production.

### 4.2. Kiểm soát quyền

```sql
-- Giả định role hotel_app đã tồn tại.
GRANT USAGE ON SCHEMA ext TO hotel_app;
GRANT USAGE ON SCHEMA hotel TO hotel_app;
GRANT SELECT ON hotel.property TO hotel_app;
```

Quyền USAGE schema không tự cấp EXECUTE function hoặc quyền bảng. Kiểm tra ACL từng object và chỉ cấp quyền cần thiết. Các function thường có EXECUTE cho PUBLIC theo mặc định, nhưng extension có thể thiết lập khác.

!!! warning "Trusted không đồng nghĩa an toàn tuyệt đối"
    Trusted extension cho phép người có CREATE trên database cài extension trong điều kiện PostgreSQL quy định. Vẫn cần kiểm soát nguồn package, quyền CREATE schema và review release notes. Không cấp superuser cho application role.

`CREATE EXTENSION IF NOT EXISTS` chỉ bỏ qua lỗi khi tên extension đã tồn tại; không xác nhận version, schema hay tính tương thích. `CASCADE` có thể tự cài dependency với default version, vì vậy nên kiểm tra và cài dependency rõ ràng nếu cần pin version.

## 5. Quản lý dependency

### 5.1. Danh sách object thuộc extension

```sql
SELECT e.extname,
       pg_describe_object(d.classid, d.objid, d.objsubid) AS member
FROM pg_depend d
JOIN pg_extension e ON e.oid = d.refobjid
WHERE d.refclassid = 'pg_extension'::regclass
  AND d.deptype = 'e'
  AND e.extname = 'pg_trgm'
ORDER BY member;
```

### 5.2. Extension phụ thuộc extension khác

```sql
SELECT child.extname AS dependent_extension,
       parent.extname AS required_extension,
       d.deptype
FROM pg_depend d
JOIN pg_extension child ON child.oid = d.objid
JOIN pg_extension parent ON parent.oid = d.refobjid
WHERE d.classid = 'pg_extension'::regclass
  AND d.refclassid = 'pg_extension'::regclass
ORDER BY 1, 2;
```

### 5.3. Object bên ngoài phụ thuộc trực tiếp vào member

```sql
WITH members AS (
    SELECT d.classid, d.objid, d.objsubid
    FROM pg_depend d
    JOIN pg_extension e ON e.oid = d.refobjid
    WHERE d.refclassid = 'pg_extension'::regclass
      AND d.deptype = 'e'
      AND e.extname = 'pg_trgm'
)
SELECT DISTINCT
       pg_describe_object(d.classid, d.objid, d.objsubid) AS dependent,
       pg_describe_object(d.refclassid, d.refobjid, d.refobjsubid) AS referenced,
       d.deptype
FROM pg_depend d
JOIN members m ON m.classid = d.refclassid
              AND m.objid = d.refobjid
              AND m.objsubid = d.refobjsubid
WHERE NOT EXISTS (
    SELECT 1 FROM members x
    WHERE x.classid = d.classid AND x.objid = d.objid
)
ORDER BY 1, 2;
```

Đây là inventory dependency trực tiếp, không phải danh sách đầy đủ mọi tác động. Catalog không phát hiện mọi lời gọi qua dynamic SQL, mã Java, job scheduler hay query bên ngoài database. Kiểm tra repository ứng dụng và dependency bắc cầu trước khi thay đổi.

### 5.4. ADD/DROP membership

```sql
-- Ví dụ cú pháp cho extension do đội dự án tự quản lý.
ALTER EXTENSION hotel_utils ADD FUNCTION hotel_ext.normalize_name(text);
ALTER EXTENSION hotel_utils DROP FUNCTION hotel_ext.normalize_name(text);
```

`DROP FUNCTION` trong câu `ALTER EXTENSION ... DROP` chỉ bỏ membership, không xóa function. Không dùng để sửa tùy tiện extension bên thứ ba. Nếu thêm object thủ công mà installation script không tái tạo nó, backup/restore có thể mất object đó.

## 6. Nâng cấp extension an toàn

Nâng cấp package hoặc engine không đồng nghĩa nâng cấp SQL object của extension. `ALTER EXTENSION UPDATE` cần đường nâng cấp do extension cung cấp.

```mermaid
flowchart TD
    A[Inventory current versions] --> B[Review release notes and compatibility]
    B --> C[Backup and test restore]
    C --> D[Deploy compatible package or engine]
    D --> E{Update path exists?}
    E -->|No| F[Stop and follow vendor instructions]
    E -->|Yes| G[Upgrade on staging]
    G --> H[Functional and load tests]
    H --> I[Production maintenance]
    I --> J[Verify versions and application]
```

### 6.1. Kiểm tra đường nâng cấp

```sql
SELECT p.source, p.target, p.path
FROM pg_extension e
CROSS JOIN LATERAL pg_extension_update_paths(e.extname::text) p
WHERE e.extname = 'pg_trgm'
  AND p.source = e.extversion
ORDER BY p.target;
```

`path IS NULL` nghĩa là không có đường nâng cấp tương ứng. Không tự sửa `pg_extension.extversion` để vượt qua lỗi.

### 6.2. Nâng cấp có kiểm soát

Ví dụ psql với `target_version` là version được DBA phê duyệt từ kết quả kiểm tra, không phải giá trị mặc định tùy ý:

```sql
-- psql: nhập version thực tế đã được phê duyệt.
\prompt 'Approved pg_trgm target version: ' target_version
\set ON_ERROR_STOP on

BEGIN;
SET LOCAL lock_timeout = '5s';
SET LOCAL statement_timeout = '5min';
ALTER EXTENSION pg_trgm UPDATE TO :'target_version';
COMMIT;
```

Các timeout chỉ là ví dụ cho lab, cần điều chỉnh theo kích thước dữ liệu và SLO. Nếu lỗi trong transaction, rollback trước khi tiếp tục. Tuân thủ quy trình riêng của extension nếu yêu cầu thao tác ngoài transaction hoặc restart.

```sql
SELECT extname, extversion FROM pg_extension
WHERE extname = 'pg_trgm';
```

!!! warning "Không có rollback version mặc định"
    PostgreSQL chỉ có thể chuyển về version cũ nếu tác giả cung cấp đường downgrade phù hợp. Sau commit, rollback thông thường không thể đảo ngược upgrade. Cần kế hoạch restore/PITR hoặc forward fix, đồng thời cân nhắc dữ liệu phát sinh sau backup.

### 6.3. Kiểm tra lock trong lúc nâng cấp

```sql
SELECT pid, application_name, state, wait_event_type, wait_event,
       now() - query_start AS query_age,
       pg_blocking_pids(pid) AS blockers,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid()
  AND (wait_event_type = 'Lock' OR query ILIKE '%ALTER EXTENSION%');
```

Chạy từ phiên quản trị thứ hai. Cần quyền thích hợp để thấy query của session khác. Không tự động terminate blocker khi chưa đánh giá transaction nghiệp vụ.

## 7. Schema relocation và search_path

```sql
SELECT extname, extrelocatable
FROM pg_extension WHERE extname = 'pg_trgm';
```

Nếu extension cho phép relocation và dependency tương thích:

```sql
-- Chỉ dùng trong môi trường thử nghiệm, sau khi review.
CREATE SCHEMA ext_v2;
REVOKE CREATE ON SCHEMA ext_v2 FROM PUBLIC;
ALTER EXTENSION pg_trgm SET SCHEMA ext_v2;
```

Relocation có thể ảnh hưởng SQL gọi function/operator theo schema cũ. Kiểm tra application SQL, search_path, quyền USAGE và migration. Nếu đã chạy ví dụ này, dùng `ext_v2` thay `ext` trong các truy vấn lab tiếp theo.

!!! tip "Bảo mật search_path"
    Không cho untrusted role quyền CREATE trong schema có mặt trong search_path của privileged session. Ưu tiên schema-qualified name cho các object quan trọng. Với SECURITY DEFINER, cần search_path an toàn, gồm schema tin cậy và pg_temp ở cuối nếu dùng.

## 8. Gỡ extension

```sql
DROP EXTENSION pg_trgm RESTRICT;
```

Trong lab, lệnh có thể báo lỗi vì index `property_name_trgm_idx` phụ thuộc operator class. Đây là cơ chế bảo vệ cần giữ trên production.

=== "Gỡ dependency có chủ đích"

    ```sql
    DROP INDEX hotel.property_name_trgm_idx;
    DROP EXTENSION pg_trgm RESTRICT;
    ```

    Trên production, nếu index lớn và phù hợp điều kiện, cân nhắc `DROP INDEX CONCURRENTLY` trong câu lệnh riêng ngoài transaction block. Đánh giá tác động latency trước khi xóa.

=== "CASCADE — không khuyến nghị mặc định"

    ```sql
    -- Minh họa cú pháp; không thực thi tùy tiện.
    DROP EXTENSION pg_trgm CASCADE;
    ```

    Có thể xóa object nghiệp vụ phụ thuộc extension, ví dụ index, view, hoặc cột dùng custom data type. Không chỉ xóa code extension.

!!! danger "Không gỡ package trước extension"
    Gỡ package/library khỏi server khi database vẫn tham chiếu extension có thể làm query, backup/restore hoặc failover thất bại. Kiểm tra tất cả database và các node trước khi gỡ package.

## 9. Backup, restore và disaster recovery

`pg_dump` thường ghi nhận extension bằng lệnh CREATE EXTENSION thay vì dump riêng từng member object. Configuration tables được extension đăng ký bằng `pg_extension_config_dump` có cơ chế dump dữ liệu riêng.

```bash
pg_dump -Fc -f hotel_db.dump hotel_db
pg_restore --list hotel_db.dump > hotel_db.toc
pg_restore --schema-only --file=hotel_schema.sql hotel_db.dump
```

Lưu manifest version cùng backup:

```bash
psql -X -d hotel_db -v ON_ERROR_STOP=1 -c \
  "COPY (SELECT extname, extversion FROM pg_extension ORDER BY extname) TO STDOUT WITH CSV HEADER" \
  > hotel_db.extensions.csv
```

Trước restore, kiểm tra extension/package có sẵn và version tương thích tại đích. Không giả định dump luôn pin chính xác extension version nguồn; kiểm tra SQL được sinh ra, chuẩn bị version đích phù hợp và thử restore đầy đủ.

```bash
# Chỉ chạy trên database khôi phục mới.
createdb hotel_db_restore
pg_restore --exit-on-error -d hotel_db_restore hotel_db.dump
```

Nếu cần version chính xác, chuẩn bị trước extension theo quy trình restore đã kiểm thử và đối chiếu schema, owner, ACL, configuration data; không bỏ qua lỗi restore một cách tùy tiện.

!!! warning "Backup không bao gồm mọi thứ"
    Logical backup không đóng gói shared library, package hệ điều hành, cấu hình preload hoặc service bên ngoài. Cần lưu image/package manifest, parameter group, cấu hình scheduler và bí mật theo quy trình riêng.

## 10. pg_stat_statements: quản lý extension có preload

Đây là trường hợp điển hình cần quản lý cả runtime configuration và database object.

```sql
SELECT name, setting, context, pending_restart
FROM pg_settings
WHERE name IN ('shared_preload_libraries', 'compute_query_id');
```

=== "Self-managed"

    Thêm `pg_stat_statements` vào danh sách `shared_preload_libraries` trong cấu hình server, giữ nguyên các module hiện có. Restart có kiểm soát nếu thay đổi danh sách preload.

=== "Aurora PostgreSQL"

    Kiểm tra DB cluster parameter group và DB parameter group theo phạm vi tham số được engine hỗ trợ. Nếu cần thay đổi static parameter, lập kế hoạch reboot theo hướng dẫn AWS và xác nhận `pending_restart` sau thay đổi.

Sau khi preload có hiệu lực:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Giả định extension nằm trong schema `public`:

```sql
SELECT queryid, calls,
       round(total_exec_time::numeric, 2) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       shared_blks_read, temp_blks_written,
       left(query, 160) AS query
FROM public.pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 20;
```

Đây là thống kê tích lũy, không phải latency của riêng khoảng thời gian hiện tại. Dùng snapshot delta và theo dõi thời điểm reset; tránh reset thống kê chung chỉ để benchmark. Query text của user khác cần quyền phù hợp như `pg_read_all_stats`.

## 11. Aurora PostgreSQL production runbook

AWS quản lý package extension và công bố compatibility theo engine version. Kiểm tra [ma trận extension](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/AuroraPostgreSQL.Extensions.html) trước khi chọn target engine.

```sql
SELECT version();
SELECT name, setting, pending_restart
FROM pg_settings
WHERE name IN ('rds.extensions', 'rds.allowed_extensions', 'shared_preload_libraries');
```

Nếu parameter không xuất hiện, kiểm tra engine version, quyền và tài liệu AWS. `rds.allowed_extensions` kiểm soát việc cài extension nếu được hỗ trợ; không mặc định vô hiệu hóa mọi extension đã cài khi thay đổi allowlist.

| Giai đoạn | Công việc |
| --- | --- |
| Trước engine upgrade | Inventory mọi database, kiểm tra precheck và compatibility của target |
| Staging | Restore hoặc clone thử nghiệm; làm theo trình tự upgrade riêng của từng extension |
| Production | Snapshot/PITR, maintenance window, nâng cấp engine và extension theo kế hoạch |
| Sau upgrade | Kiểm tra version, preload, ACL, functional tests, latency và log |

!!! important "Engine upgrade và extension upgrade là hai vòng đời khác nhau"
    Aurora không tự nâng cấp tất cả SQL extension khi nâng cấp engine. Một số extension cần xử lý trước engine upgrade, một số sau; AWS có quy trình riêng cho `pg_repack` và các extension đặc thù. Không áp dụng một câu ALTER EXTENSION cho mọi trường hợp.

### Theo dõi sau triển khai

- CloudWatch: DatabaseConnections, CPUUtilization, FreeableMemory, lỗi và log database.
- Query latency, lock waits, deadlock, error rate và throughput của Spring Boot.
- Kiểm tra worker đồng bộ PMS/OTA, job định kỳ và chức năng tìm kiếm.
- Với extension audit, kiểm tra log volume và chi phí ingest/retention.

## 12. Quản lý bằng Flyway và CI/CD

Tách hai lớp triển khai: infrastructure cung cấp package/engine/preload; database migration kích hoạt SQL extension theo version được phê duyệt. Không cấp quyền quản lý extension cho runtime application role.

```text
infra/
  postgres-image/
  parameter-groups/
  extension-compatibility.md
db/migration/
  V100__create_pg_trgm.sql
  V101__create_property_search_index.sql
  V102__upgrade_pg_trgm.sql
```

Ví dụ migration kiểm tra drift, dùng `1.6` chỉ như version minh họa cần xác nhận có sẵn trước khi sử dụng:

```sql
CREATE SCHEMA IF NOT EXISTS ext;
CREATE EXTENSION IF NOT EXISTS pg_trgm WITH SCHEMA ext VERSION '1.6';

DO $$
BEGIN
    IF NOT EXISTS (
        SELECT 1 FROM pg_extension e
        JOIN pg_namespace n ON n.oid = e.extnamespace
        WHERE e.extname = 'pg_trgm'
          AND e.extversion = '1.6'
          AND n.nspname = 'ext'
    ) THEN
        RAISE EXCEPTION 'pg_trgm version/schema drift';
    END IF;
END;
$$;
```

Bảo đảm schema `ext` thuộc owner tin cậy và không cho untrusted role CREATE trước migration. Không sửa migration đã áp dụng; tạo migration mới cho upgrade. Nếu Flyway chạy bằng role ứng dụng không đủ quyền, tách provisioning DBA và migration kiểm tra version.

## 13. Troubleshooting

| Triệu chứng | Nguyên nhân có thể | Hướng kiểm tra |
| --- | --- | --- |
| extension is not available | Thiếu control file hoặc engine không hỗ trợ | `pg_available_extensions` và package/engine |
| permission denied | Thiếu quyền hoặc allowlist | Owner, trusted flag, role và AWS parameters |
| no update path | Thiếu script hoặc version không tương thích | `pg_extension_update_paths()` |
| could not access file | Thiếu shared library | Package, major version, node consistency |
| must be loaded via shared_preload_libraries | Thiếu preload | `pg_settings`, restart |
| function does not exist | Sai schema, signature hoặc version | `\dx+`, `\df`, search_path |
| cannot drop extension because other objects depend on it | Có dependency | Catalog và source code; giữ RESTRICT |
| lock timeout | DDL tranh chấp lock | `pg_stat_activity`, `pg_blocking_pids()` |

??? info "Extension đã cài nhưng không thấy trong pg_available_extensions?"
    Kiểm tra đúng server, đúng database và package/control file. Catalog SQL vẫn có thể ghi nhận extension dù package không còn sẵn. Không sửa trực tiếp system catalog; khôi phục package tương thích hoặc thực hiện quy trình vendor hỗ trợ.

## 14. Production checklist

- [ ] Inventory extension và version trong tất cả database liên quan.
- [ ] Xác nhận package, engine và target version được hỗ trợ.
- [ ] Review release notes, dependency, ACL và search_path.
- [ ] Kiểm tra upgrade path, yêu cầu restart và thứ tự thao tác.
- [ ] Backup, lưu manifest và thử restore.
- [ ] Test staging với workload đại diện và kiểm tra downtime.
- [ ] Chuẩn bị maintenance window, timeout, phương án rollback/forward fix.
- [ ] Chạy migration trên writer với role quản trị phù hợp.
- [ ] Smoke test và kiểm tra hiệu năng, log, locks.
- [ ] Lưu lại version thực tế và cập nhật tài liệu vận hành.

!!! success "Takeaway"
    Quản lý extension an toàn là quản lý đồng thời package, database catalog, runtime configuration và application compatibility. Ưu tiên version được phê duyệt, dependency rõ ràng, backup có kiểm thử và không dùng CASCADE như biện pháp xử lý lỗi mặc định.

## 15. Tài liệu chính thức

- [PostgreSQL 18 — CREATE EXTENSION](https://www.postgresql.org/docs/18/sql-createextension.html)
- [PostgreSQL 18 — ALTER EXTENSION](https://www.postgresql.org/docs/18/sql-alterextension.html)
- [PostgreSQL 18 — DROP EXTENSION](https://www.postgresql.org/docs/18/sql-dropextension.html)
- [PostgreSQL 18 — Packaging Related Objects into an Extension](https://www.postgresql.org/docs/18/extend-extensions.html)
- [PostgreSQL 18 — pg_available_extension_versions](https://www.postgresql.org/docs/18/view-pg-available-extension-versions.html)
- [PostgreSQL 18 — pg_depend](https://www.postgresql.org/docs/18/catalog-pg-depend.html)
- [PostgreSQL 18 — pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [PostgreSQL 18 — pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html)
- [AWS — Upgrading PostgreSQL extensions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.Upgrading.ExtensionUpgrades.html)
- [AWS — Working with extensions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)

## Phụ lục: Cấu hình Material for MkDocs

Gộp các extension sau vào `mkdocs.yml` hiện có, không ghi đè cấu hình dự án:

```yaml
markdown_extensions:
  - admonition
  - attr_list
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
```

Các khối admonition và content tab dùng indentation 4 dấu cách. Nếu muốn nút tải ngay trên website, đặt một bản sao của file này trong `docs/assets/downloads/` và điều chỉnh URL theo vị trí trang, ví dụ:

```markdown
[Tải tài liệu Markdown](../assets/downloads/postgresql-managing-extensions.md){ .md-button .md-button--primary download="postgresql-managing-extensions.md" }
```

URL minh họa giả định trang nguồn nằm trong `docs/postgresql/`; cần xác nhận link sau khi build. Không dùng sandbox URL trong website triển khai.

*Các ví dụ chưa được chạy trên PostgreSQL/Aurora thực tế; không có số liệu benchmark giả lập được trình bày như kết quả đo.*
