---
title: Packaging Related Objects into an Extension
description: Đóng gói, phân phối, nâng cấp và quản trị PostgreSQL Extension trên production.
---

# Packaging Related Objects into an Extension

!!! abstract "Mục tiêu"

    Hiểu cách PostgreSQL quản lý một nhóm SQL objects như một đơn vị triển khai có phiên bản; thực hành tạo SQL-only extension, cài đặt bằng PGXS, nâng cấp, kiểm tra dependency và backup/restore.

    Phạm vi: PostgreSQL 16–18, Linux/Docker và lưu ý riêng cho Aurora PostgreSQL.

## 1. Bản chất của Extension

Extension là một gói các đối tượng database liên quan (function, type, operator, view, table, trigger...) được PostgreSQL quản lý theo tên, phiên bản và quan hệ thành viên. Nó không phải một schema, một database hay một thư viện Java.

Ví dụ: nhiều hệ thống khách sạn cần chuẩn hóa khoảng ngày lưu trú, mã đặt phòng và các quy tắc tính toán. Thay vì sao chép hàng chục script SQL vào mỗi database, đội platform có thể phát hành một extension dùng chung với giao diện ổn định.

```mermaid
flowchart TD
    A[Source repository] --> B[Control file]
    A --> C[Installation SQL]
    A --> D[Upgrade SQL]
    B --> E[Server filesystem]
    C --> E
    D --> E
    E --> F[CREATE EXTENSION]
    F --> G[pg_extension]
    G --> H[Functions and types]
    G --> I[Views and configuration]
```

Có hai lớp triển khai độc lập:

| Lớp | Công việc | Phạm vi |
| --- | --- | --- |
| Distribution | Cài control, SQL và thư viện native nếu có | PostgreSQL server installation |
| Activation | `CREATE EXTENSION` | Từng database |
| Upgrade | Cài artifact mới, sau đó `ALTER EXTENSION UPDATE` | Từng database |

!!! tip "Tư duy như quản lý thư viện"

    Cài package lên server tương tự đưa thư viện vào môi trường runtime. CREATE EXTENSION tương tự kích hoạt thư viện cho database cụ thể. Chỉ copy file chưa tạo ra function trong database.

### Extension và migration khác nhau thế nào?

| Tiêu chí | Extension | Flyway/Liquibase |
| --- | --- | --- |
| Mục tiêu | Module database tái sử dụng | Tiến hóa schema ứng dụng |
| Quản lý thành viên | PostgreSQL catalog | Không quản lý như một extension |
| Phiên bản | `pg_extension.extversion` | Migration history |
| Phân phối | Artifact server hoặc cơ chế được managed service hỗ trợ | SQL từ pipeline ứng dụng |
| Phù hợp | Shared utilities, operators, indexing, platform features | Bảng booking, inventory, nghiệp vụ riêng |

Hai cách có thể phối hợp: Flyway chạy `CREATE EXTENSION` hoặc `ALTER EXTENSION UPDATE` sau khi artifact tương ứng đã được cung cấp.

## 2. Ứng dụng production phổ biến

| Extension | Ứng dụng |
| --- | --- |
| `pg_stat_statements` | Thống kê truy vấn chuẩn hóa để tối ưu SQL; cần cấu hình preload |
| `pg_trgm` | Tìm kiếm gần đúng và hỗ trợ index LIKE/ILIKE |
| `btree_gist` | Exclusion constraint cho khoảng thời gian kết hợp khóa định danh |
| `pgcrypto` | Các primitive mật mã trong database |
| `pg_partman` | Quản lý partition theo chính sách |
| `postgis` | Dữ liệu và truy vấn không gian |
| `vector` (pgvector) | Tìm kiếm vector similarity |

!!! note "Không nhất thiết tự viết extension"

    Ưu tiên extension được duy trì và hỗ trợ bởi nền tảng. Với logic chỉ thuộc một ứng dụng, migration thường đơn giản hơn. Không đóng gói bảng chứa booking hoặc tồn kho vào extension nếu vòng đời dữ liệu độc lập với vòng đời module.

## 3. Lab: xây dựng `hotel_utils`

Xây dựng SQL-only extension dùng chung cho các dịch vụ booking. Phiên bản 1.0 cung cấp hàm tính số đêm; 1.1 bổ sung hàm biểu diễn khoảng lưu trú dạng `daterange` (ngày trả phòng không chiếm tồn).

### 3.1. Cấu trúc project

```text
hotel_utils/
├── hotel_utils.control
├── hotel_utils--1.0.sql
├── hotel_utils--1.0--1.1.sql
├── Makefile
└── Dockerfile
```

### 3.2. Control file

```ini title="hotel_utils.control"
comment = 'Shared utilities for hotel reservations'
default_version = '1.1'
relocatable = true
superuser = true
trusted = false
```

| Tham số | Ý nghĩa |
| --- | --- |
| `comment` | Mô tả module |
| `default_version` | Phiên bản đích mặc định khi tạo hoặc update |
| `relocatable` | Cho phép chuyển schema sau khi cài nếu các object đáp ứng điều kiện |
| `schema` | Schema cố định nếu cần; không dùng với `relocatable = true` |
| `requires` | Danh sách extension phụ thuộc |
| `superuser` | Yêu cầu superuser cho thao tác cài/update thông thường |
| `trusted` | Cho phép ngoại lệ về quyền cài đặt theo cơ chế trusted extension |
| `module_pathname` | Giá trị thay thế `MODULE_PATHNAME` trong script native |
| `directory` | Vị trí script SQL thay cho mặc định |

Lab cố ý yêu cầu superuser để tách quyền triển khai khỏi role ứng dụng. Các hàm chỉ dùng built-in và không tham chiếu object cố định của schema extension, do đó phù hợp thiết kế relocatable.

### 3.3. Installation script 1.0

```sql title="hotel_utils--1.0.sql"
\echo Use "CREATE EXTENSION hotel_utils" to load this file. \quit

CREATE FUNCTION stay_nights(p_check_in date, p_check_out date)
RETURNS integer
LANGUAGE sql
IMMUTABLE
STRICT
PARALLEL SAFE
SET search_path = pg_catalog, pg_temp
AS $$
    SELECT CASE
        WHEN isfinite(p_check_in) AND isfinite(p_check_out)
             AND p_check_out > p_check_in
        THEN p_check_out - p_check_in
        ELSE NULL
    END;
$$;

REVOKE ALL ON FUNCTION stay_nights(date, date) FROM PUBLIC;
```

Quy ước: ngày không hợp lệ hoặc NULL trả về NULL; caller phải xử lý kết quả. Với bảng booking, dùng NOT NULL và CHECK riêng để bảo vệ tính hợp lệ. Khoảng ngày cực lớn có thể gây overflow integer; ứng dụng nên giới hạn phạm vi ngày nghiệp vụ.

### 3.4. Upgrade script 1.0 → 1.1

```sql title="hotel_utils--1.0--1.1.sql"
\echo Use "ALTER EXTENSION hotel_utils UPDATE" to load this file. \quit

CREATE FUNCTION stay_period(p_check_in date, p_check_out date)
RETURNS daterange
LANGUAGE sql
IMMUTABLE
STRICT
PARALLEL SAFE
SET search_path = pg_catalog, pg_temp
AS $$
    SELECT CASE
        WHEN isfinite(p_check_in) AND isfinite(p_check_out)
             AND p_check_out > p_check_in
        THEN daterange(p_check_in, p_check_out, '[)')
        ELSE NULL
    END;
$$;

REVOKE ALL ON FUNCTION stay_period(date, date) FROM PUBLIC;
```

!!! info "Cài mới phiên bản 1.1"

    PostgreSQL 16–18 có thể sử dụng script cài 1.0 và đường nâng cấp 1.0 → 1.1 để tạo phiên bản 1.1. Không cần duplicating toàn bộ script cho lab này. Với chuỗi nâng cấp dài, có thể phát hành thêm script cài trực tiếp đã được kiểm thử tương đương.

### 3.5. Makefile với PGXS

```makefile title="Makefile"
EXTENSION = hotel_utils
DATA = hotel_utils--1.0.sql hotel_utils--1.0--1.1.sql
PG_CONFIG ?= pg_config
PGXS := $(shell $(PG_CONFIG) --pgxs)
include $(PGXS)
```

PGXS là hạ tầng build và cài đặt extension của PostgreSQL. Với SQL-only extension không có mã C cần biên dịch.

## 4. Phân phối trên Linux hoặc Docker

=== "Linux (Debian/Ubuntu)"

    Ví dụ PostgreSQL 16 đã được cài đặt từ repository phù hợp:

    ```bash
    sudo apt-get install make postgresql-server-dev-16
    pg_config --version
    pg_config --sharedir
    make PG_CONFIG=/usr/lib/postgresql/16/bin/pg_config
    sudo make install PG_CONFIG=/usr/lib/postgresql/16/bin/pg_config
    ```

    Kiểm tra file trên chính máy chạy PostgreSQL server:

    ```bash
    ls /usr/share/postgresql/16/extension/hotel_utils*
    ```

=== "Docker (SQL-only)"

    Không cần PGXS nếu chỉ copy đúng ba artifact SQL/control vào image PostgreSQL.

    ```dockerfile title="Dockerfile"
    FROM postgres:16-bookworm
    COPY hotel_utils.control hotel_utils--1.0.sql hotel_utils--1.0--1.1.sql /usr/share/postgresql/16/extension/
    ```

    ```bash
    docker build -t hotel-postgres:16-lab .
    docker run --name hotel-pg-lab \
      -e POSTGRES_PASSWORD=lab_only_password \
      -d hotel-postgres:16-lab
    docker exec -it hotel-pg-lab psql -U postgres
    ```

    Chỉ dùng mật khẩu mẫu cho container lab không public port. Production cần secret management, image digest và persistent volume được quản lý.

!!! warning "Đúng server và đúng phiên bản"

    Cài file trên laptop chạy psql không có tác dụng đối với database remote. Với native extension, phải build đúng major version, OS, kiến trúc CPU và thư viện phụ thuộc. Cài artifact trên mọi node có khả năng trở thành primary hoặc cần thực thi extension.

## 5. Cài đặt và thực hành

Chạy bằng quản trị viên trong database lab riêng. Các role/schema dưới đây giả định chưa tồn tại.

```sql
CREATE DATABASE hotel_extension_lab;
```

```sql
\c hotel_extension_lab
SELECT name, default_version, installed_version
FROM pg_available_extensions WHERE name = 'hotel_utils';

CREATE SCHEMA hotel_ext;
REVOKE CREATE ON SCHEMA hotel_ext FROM PUBLIC;
CREATE ROLE hotel_app_lab NOLOGIN;

CREATE EXTENSION hotel_utils WITH SCHEMA hotel_ext VERSION '1.0';
GRANT USAGE ON SCHEMA hotel_ext TO hotel_app_lab;
GRANT EXECUTE ON FUNCTION hotel_ext.stay_nights(date, date)
TO hotel_app_lab;
```

```sql
SET ROLE hotel_app_lab;
SELECT hotel_ext.stay_nights(DATE '2026-12-25', DATE '2026-12-28');
SELECT hotel_ext.stay_nights(DATE '2026-12-28', DATE '2026-12-25') IS NULL;
RESET ROLE;
```

Kết quả dự kiến lần lượt là `3` và `true`.

### 5.1. Nâng cấp

```sql
SELECT * FROM pg_extension_update_paths('hotel_utils');

BEGIN;
SET LOCAL lock_timeout = '5s';
SET LOCAL statement_timeout = '60s';
ALTER EXTENSION hotel_utils UPDATE TO '1.1';
GRANT EXECUTE ON FUNCTION hotel_ext.stay_period(date, date)
TO hotel_app_lab;
COMMIT;
```

```sql
SET ROLE hotel_app_lab;
SELECT hotel_ext.stay_period(DATE '2026-12-25', DATE '2026-12-28');
SELECT hotel_ext.stay_period(DATE '2026-12-25', DATE '2026-12-28')
       && daterange(DATE '2026-12-28', DATE '2026-12-30', '[)');
RESET ROLE;
```

Kết quả dự kiến: `[2026-12-25,2026-12-28)` và `false` (hai lượt lưu trú liên tiếp không trùng nhau).

```mermaid
flowchart LR
    A[Installed 1.0] -->|Deploy artifact| B[1.1 files available]
    B -->|ALTER EXTENSION UPDATE| C[Installed 1.1]
    C --> D[Smoke test]
```

!!! danger "Không chỉnh sửa script đã phát hành"

    Không sửa nội dung 1.0 rồi giữ nguyên version. Database đã cài 1.0 sẽ không tự nhận thay đổi, gây drift giữa các môi trường. Mỗi thay đổi cần artifact bất biến và version mới. PostgreSQL không tự suy ra đường downgrade; cần script chiều ngược đã được kiểm thử hoặc phương án restore/forward fix.

### 5.2. Kiểm thử cài mới

Tạo database lab thứ hai bằng quản trị viên, tạo schema và chạy `CREATE EXTENSION hotel_utils WITH SCHEMA hotel_ext VERSION '1.1'`. Kiểm tra cả hai hàm tồn tại và có hành vi tương đương đường upgrade. Cấp quyền role ứng dụng riêng như bước trên.

## 6. Catalog và Dependency Management

```sql
SELECT e.extname, e.extversion, n.nspname AS object_schema,
       e.extrelocatable, pg_get_userbyid(e.extowner) AS owner
FROM pg_extension e
JOIN pg_namespace n ON n.oid = e.extnamespace
ORDER BY e.extname;
```

```sql
SELECT name, version, installed, superuser, trusted, relocatable, requires
FROM pg_available_extension_versions
WHERE name = 'hotel_utils';
```

Liệt kê các member object thông qua dependency loại `e`:

```sql
SELECT pg_describe_object(d.classid, d.objid, d.objsubid) AS member
FROM pg_depend d
JOIN pg_extension e ON e.oid = d.refobjid
WHERE d.refclassid = 'pg_extension'::regclass
  AND d.deptype = 'e'
  AND e.extname = 'hotel_utils'
ORDER BY member;
```

Các object được tạo trong script cài/update thông thường tự động trở thành thành viên. Đây là khác biệt quan trọng so với chạy file bằng `psql -f`.

### 6.1. Di chuyển schema

```sql
CREATE SCHEMA hotel_ext_v2;
ALTER EXTENSION hotel_utils SET SCHEMA hotel_ext_v2;
GRANT USAGE ON SCHEMA hotel_ext_v2 TO hotel_app_lab;
SELECT hotel_ext_v2.stay_nights(DATE '2026-12-25', DATE '2026-12-28');
-- Đưa về schema ban đầu để chạy các ví dụ tiếp theo.
ALTER EXTENSION hotel_utils SET SCHEMA hotel_ext;
DROP SCHEMA hotel_ext_v2;
```

Các lời gọi chứa tên schema cũ trong application SQL cần được cập nhật khi di chuyển thật. Extension name vẫn là `hotel_utils`, không phải `hotel_ext.hotel_utils`.

### 6.2. Phụ thuộc extension khác

Ví dụ một extension riêng cần `pg_trgm`:

```ini
requires = 'pg_trgm'
```

Cài dependency có chủ đích trước khi cài module; `CREATE EXTENSION ... CASCADE` cũng có thể tự cài dependency còn thiếu nhưng cần kiểm soát schema và phiên bản. `requires` không phải cơ chế ràng buộc khoảng version như Maven.

### 6.3. Chuyển object có sẵn thành member

```sql
-- Minh họa cú pháp, không chạy trên lab chính.
ALTER EXTENSION hotel_utils ADD FUNCTION hotel_ext.existing_helper(date);
ALTER EXTENSION hotel_utils DROP FUNCTION hotel_ext.existing_helper(date);
```

`DROP FUNCTION` trong cú pháp ALTER EXTENSION chỉ gỡ membership, không xóa function. Khi chuyển legacy objects, cần một baseline package có thể tái tạo chính xác các object đó khi restore; không chỉ thêm membership thủ công rồi quên cập nhật source.

## 7. Backup, Restore và Configuration Data

`pg_dump` quản lý extension khác với object thông thường: định nghĩa thành viên được tái tạo từ package thay vì dump từng DDL. Vì vậy phải giữ artifact tương thích với schema và dữ liệu cần restore, kể cả các phiên bản cũ. ACL có thể được dump dưới dạng thay đổi so với quyền ban đầu của extension.

!!! danger "Bảng dữ liệu thuộc extension"

    Dữ liệu trong bảng thành viên không được dump theo cách thông thường. Nếu module cần bảng cấu hình do người dùng chỉnh sửa, phải thiết kế configuration relation rõ ràng. Không dùng extension membership cho bảng giao dịch chỉ để tiện triển khai.

Ví dụ script của một extension cấu hình riêng (không chạy trong psql ngoài quá trình cài/update):

```sql
CREATE TABLE sync_policy (
    policy_key text PRIMARY KEY,
    interval_seconds integer NOT NULL CHECK (interval_seconds > 0)
);
SELECT pg_catalog.pg_extension_config_dump('sync_policy', '');
```

Chuỗi rỗng đánh dấu dump toàn bộ dữ liệu bảng. Nếu script tạo seed cố định, cần điều kiện lọc để tránh restore trùng seed; nếu cần lưu trạng thái sequence, đăng ký sequence tương ứng. Thiết kế khóa ngoại để restore được theo thứ tự dependency.

### Backup/restore drill

```bash
pg_dump -Fc -d hotel_extension_lab -f hotel_extension_lab.dump
createdb hotel_extension_restore
pg_restore --exit-on-error -d hotel_extension_restore hotel_extension_lab.dump
```

Trước restore, kiểm tra artifact, role và quyền trên target. Không giả định pg_dump luôn tái tạo đúng version cũ: kiểm tra script restore và default version khả dụng, chuẩn bị target phù hợp và xác minh `extversion` sau restore. Thử nghiệm cả configuration data và quyền ứng dụng.

## 8. Security Best Practices

- Dùng schema đáng tin cậy, không cấp CREATE cho role ứng dụng hoặc user không đáng tin.
- Chỉ DBA/deployment role được quản trị extension; app chỉ có USAGE/EXECUTE cần thiết.
- Ưu tiên `SECURITY INVOKER` mặc định. Nếu bắt buộc dùng `SECURITY DEFINER`, thiết lập search_path an toàn, qualify object, thu hồi EXECUTE mặc định từ PUBLIC trong cùng transaction.
- Không bật `trusted = true` chỉ để tránh lỗi permission. Cơ chế này có thể cho người có CREATE trên database cài module với đặc quyền cao hơn ở giai đoạn script.
- Không dùng `IMMUTABLE` cho function đọc dữ liệu thay đổi theo thời gian. Chỉ đánh dấu `PARALLEL SAFE` khi đã xác nhận hành vi thực sự an toàn.
- Kiểm tra source, license, dependency, checksum và tương thích trước khi phát hành.

??? warning "Rủi ro thay đổi function trực tiếp trên production"

    CREATE OR REPLACE FUNCTION có thể thay đổi hành vi member object mà extversion không đổi; định nghĩa sửa tay cũng không được dump như function độc lập. Hãy sửa qua upgrade script và kiểm tra index/constraint phụ thuộc nếu thay đổi semantics của hàm immutable.

## 9. Native extension và managed database

SQL-only extension không cần shared library. Native extension viết C có thể dùng PGXS với MODULES hoặc MODULE_big và cần binary tương thích server; nếu lỗi native nghiêm trọng có thể làm backend crash. Một số module yêu cầu preload và restart, nhưng không phải mọi extension đều cần.

### Aurora PostgreSQL / Amazon RDS

Không có quyền tùy ý ghi control, SQL hay `.so` vào filesystem của managed database. Cài PGXS trên EC2 kết nối Aurora không cung cấp artifact cho Aurora.

| Nhu cầu | Phương án |
| --- | --- |
| Extension có sẵn | Kiểm tra danh sách hỗ trợ theo engine version, quyền và cấu hình preload nếu cần |
| Module SQL/PL dùng chung | Xem xét Trusted Language Extensions (`pg_tle`) nếu được hỗ trợ |
| Logic nghiệp vụ riêng | Flyway/Liquibase |
| Native C tùy chỉnh không được hỗ trợ | Self-managed PostgreSQL hoặc thay đổi kiến trúc |

```sql
SELECT name, default_version, installed_version
FROM pg_available_extensions
WHERE name IN ('pg_tle', 'pg_trgm', 'pg_stat_statements');
SHOW shared_preload_libraries;
```

AWS cung cấp `pg_tle` để đăng ký module bằng API SQL thay vì tự đặt file. Cần kiểm tra engine version, `rds_superuser`, parameter group, yêu cầu restart và role `pgtle_admin`. Đây là cơ chế khác với lab PGXS, không giả định mọi khả năng native extension đều được hỗ trợ.

Xem [AWS: Requirements for TLE](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/PostgreSQL_trusted_language_extension-requirements.html) và [AWS: Creating TLE extensions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/PostgreSQL_trusted_language_extension-creating-TLE-extensions.html).

## 10. CI/CD và triển khai production

```mermaid
flowchart TD
    A[Git tag and review] --> B[Build immutable artifact]
    B --> C[Test clean install]
    B --> D[Test upgrade from supported versions]
    C --> E[Backup restore and security tests]
    D --> E
    E --> F[Deploy artifact to nodes]
    F --> G[Run migration on each database]
    G --> H[Smoke test and monitor]
    H --> I[Release application]
```

Ví dụ migration Flyway cho database đã ở 1.0, sau khi artifact 1.1 đã có trên server:

```sql title="V042__upgrade_hotel_utils.sql"
SET LOCAL lock_timeout = '5s';
ALTER EXTENSION hotel_utils UPDATE TO '1.1';
GRANT EXECUTE ON FUNCTION hotel_ext.stay_period(date, date) TO hotel_app_lab;
```

Giả định Flyway chạy migration trong transaction bằng role triển khai có đủ quyền. Tên role/schema cần điều chỉnh theo môi trường thật. Không dùng `IF NOT EXISTS` thay cho kiểm tra version vì nó không xác nhận package đang cài đúng định nghĩa.

### Đánh giá hiệu năng

Bản thân membership extension không làm hàm SQL chạy nhanh hơn. Hàm tính số đêm và tạo khoảng ngày trong lab có chi phí hằng số theo mỗi lời gọi; khi quét N dòng, phần tính toán là O(N). Hiệu năng thực tế còn phụ thuộc plan, số lời gọi, index và I/O. Đo với workload thực, `EXPLAIN (ANALYZE, BUFFERS)` và thống kê hệ thống.

Upgrade có thể chờ lock, thay đổi catalog hoặc rewrite bảng tùy script. Không có cam kết zero downtime. Nếu migration lớn, tách triển khai thành các giai đoạn tương thích ngược, backfill và cutover; không đặt `CREATE INDEX CONCURRENTLY` bên trong extension script chạy trong transaction.

### Production checklist

- [ ] Kiểm kê version trên từng database và node.
- [ ] Xác nhận dependency, quyền và compatibility matrix.
- [ ] Test clean install, upgrade từ tất cả version được hỗ trợ.
- [ ] Test restore, configuration data và ACL.
- [ ] Test failover và khả năng cung cấp artifact cho node mới.
- [ ] Kiểm tra application tương thích với cả version cũ và mới khi rolling deployment.
- [ ] Đo lock duration, execution time, error rate trên staging.
- [ ] Có backup/PITR và phương án forward fix hoặc downgrade đã kiểm thử.
- [ ] Xác nhận `extversion` và smoke test sau deployment.

## 11. Troubleshooting

| Triệu chứng | Kiểm tra / xử lý |
| --- | --- |
| Extension is not available | File trên server, đúng major, managed-service support |
| No installation script or update path | Tên file, version graph, `pg_extension_update_paths()` |
| Permission denied | Deployment role, database/schema privilege, superuser requirement |
| Could not access file `$libdir/...` | Binary native và thư viện phụ thuộc |
| Cannot drop because other objects depend on it | Kiểm kê dependency, giữ RESTRICT, không tùy tiện CASCADE |
| Function does not exist | Database hiện tại, version, schema, signature |
| Restore thất bại | Artifact, default version, role, dependency và configuration rows |

### Cleanup lab

```sql
-- Chỉ dùng trong database lab, sau khi kiểm tra dependency.
DROP EXTENSION hotel_utils RESTRICT;
DROP SCHEMA hotel_ext;
\c postgres
DROP DATABASE hotel_extension_lab;
-- Sau khi xóa các database lab khác và mọi quyền còn liên quan:
-- DROP ROLE hotel_app_lab;
```

!!! danger "DROP EXTENSION là thao tác phá hủy"

    Lệnh xóa cả member objects, kể cả bảng thành viên và dữ liệu trong chúng. CASCADE còn có thể xóa object bên ngoài phụ thuộc extension. Không dùng drop/recreate làm phương án upgrade thông thường.

## 12. Tổng kết

!!! success "Kiến thức cần ghi nhớ"

    - Extension quản lý vòng đời một tập hợp SQL objects bằng version và dependency.
    - Control file + installation script là nền tảng; upgrade script mô tả đường nâng cấp.
    - PGXS phân phối artifact; CREATE EXTENSION kích hoạt ở từng database.
    - Backup cần package tương thích, không chỉ file dump.
    - Với Aurora, chọn extension được hỗ trợ, pg_tle hoặc migration tùy bài toán.

## 13. Cấu hình Material for MkDocs

Gộp các extension dưới đây vào `mkdocs.yml` hiện tại, không ghi đè toàn bộ cấu hình dự án. Nội dung admonition và tab được indent 4 dấu cách.

```yaml title="mkdocs.yml"
theme:
  name: material
  features:
    - content.code.copy
    - content.tabs.link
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
```

## 14. Tài liệu chính thức

- [PostgreSQL 18: Packaging Related Objects into an Extension](https://www.postgresql.org/docs/18/extend-extensions.html)
- [PostgreSQL 16: Packaging Related Objects into an Extension](https://www.postgresql.org/docs/16/extend-extensions.html)
- [PostgreSQL 18: Extension Building Infrastructure (PGXS)](https://www.postgresql.org/docs/18/extend-pgxs.html)
- [PostgreSQL 18: CREATE EXTENSION](https://www.postgresql.org/docs/18/sql-createextension.html)
- [PostgreSQL 18: ALTER EXTENSION](https://www.postgresql.org/docs/18/sql-alterextension.html)
- [AWS: Trusted Language Extensions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/PostgreSQL_trusted_language_extension.html)
- [Material for MkDocs: Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
- [Material for MkDocs: Content tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)
- [Material for MkDocs: Diagrams](https://squidfunk.github.io/mkdocs-material/reference/diagrams/)

*Các kết quả lab là kết quả dự kiến; chưa thực thi trên PostgreSQL/Aurora trong môi trường soạn tài liệu.*
