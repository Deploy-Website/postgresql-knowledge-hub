---
description: Production runbook khôi phục bảng PostgreSQL bị DROP,
  TRUNCATE hoặc DELETE nhầm bằng Point-in-Time Recovery.
tags:
- PostgreSQL
- PITR
- Aurora PostgreSQL
- Backup & Recovery
title: Khôi phục bảng đã xóa bằng PITR
---

# Khôi phục bảng đã xóa bằng PITR

!!! abstract "Mục tiêu"
    Khôi phục một bảng bị xóa nhầm mà không rollback toàn bộ production database về thời điểm
    trước sự cố. Cách an toàn là PITR sang một cluster/instance độc lập, trích xuất bảng từ bản
    phục hồi, kiểm tra rồi mới đưa dữ liệu cần thiết trở lại production.

!!! danger "Nguyên tắc quan trọng"
    PITR của PostgreSQL là cơ chế phục hồi ở cấp **database cluster**, không phải lệnh khôi phục
    riêng một table. Không restore đè production chỉ để lấy lại một bảng vì sẽ làm mất các
    transaction hợp lệ phát sinh sau thời điểm PITR.

## 1. Bản chất vấn đề

### 1.1. PITR là gì?

Point-in-Time Recovery (PITR) là kỹ thuật phục hồi database về một thời
điểm xác định bằng cách kết hợp:

- **Base backup:** bản backup nền làm điểm khởi đầu.
- **WAL (Write-Ahead Log):** chuỗi log ghi nhận thay đổi của database.
- **Recovery target:** thời điểm hoặc vị trí mà quá trình replay WAL
  phải dừng lại.

PostgreSQL replay WAL từ base backup để dựng lại trạng thái database.
Trên Aurora PostgreSQL, AWS quản lý backup và log liên tục, cho phép tạo
cluster mới tại thời điểm nằm trong backup retention period.

### 1.2. Vì sao không thể PITR trực tiếp một bảng?

WAL ghi nhận thay đổi ở cấp storage/transaction của cluster. PITR cần
replay WAL để dựng lại trạng thái nhất quán của toàn cluster; PostgreSQL
không cung cấp native recovery chỉ cho một table.

Vì vậy, quy trình khôi phục một bảng gồm hai pha:

1.  **Recover:** dựng một bản database phụ tại thời điểm trước sự cố.
2.  **Extract & restore:** lấy đúng table hoặc row cần thiết từ bản phụ
    và đưa vào production hiện tại.

### 1.3. Kiến trúc khôi phục

``` mermaid
flowchart TD
    A["Production PostgreSQL / Aurora"] --> B["Xác định thời điểm DROP / DELETE"]
    B --> C["PITR sang Recovery Cluster riêng"]
    C --> D["Kiểm tra table và dữ liệu"]
    D --> E["pg_dump / COPY dữ liệu cần lấy"]
    E --> F["Restore vào staging"]
    F --> G["Đối chiếu schema, FK, sequence, row count"]
    G --> H{"Validation đạt?"}
    H -- "Không" --> D
    H -- "Có" --> I["Import có kiểm soát vào Production"]
    I --> J["Kiểm tra ứng dụng và dữ liệu"]
```

!!! tip "Mô hình an toàn"
    Recovery cluster nên có identifier, security group, subnet và endpoint riêng. Không trỏ ứng
    dụng production vào cluster này; chỉ cấp quyền cho DBA hoặc recovery job.

## 2. Xác định đúng thời điểm phục hồi

### 2.1. Thu thập bằng chứng

Trước khi PITR, xác định:

- Thời điểm phát hiện sự cố.
- Query log, audit log, application log hoặc migration log.
- Role/người dùng thực hiện thao tác.
- Câu lệnh gây sự cố: `DROP TABLE`, `TRUNCATE` hay `DELETE`.
- Transaction đã commit hay rollback.
- Timezone của log và timezone dùng khi nhập recovery target.

Ví dụ timeline:

| Thời điểm (UTC) | Sự kiện                                |
|-----------------|----------------------------------------|
| 02:50:00        | Database bình thường                   |
| 02:59:30        | Bắt đầu transaction có thao tác xóa    |
| 03:00:12        | `DROP TABLE public.orders` được commit |
| 03:08:00        | Phát hiện lỗi                          |
| 03:10:00        | Bắt đầu recovery                       |

Với ví dụ này, chọn recovery target **trước thời điểm transaction xóa
được commit**, chẳng hạn `02:59:00 UTC`. Không chọn thời điểm phát hiện
lỗi vì table đã bị xóa trước đó.

!!! warning "Chú ý transaction"
    `DROP TABLE` và `TRUNCATE` là transactional trong PostgreSQL. Nếu transaction rollback thì
    thay đổi không được commit. Nếu transaction đã commit, cần phục hồi về thời điểm trước
    commit. Khi không xác định chính xác timestamp, chọn mốc sớm hơn có buffer rồi kiểm tra dữ
    liệu trên recovery cluster.

### 2.2. Kiểm tra khoảng PITR trên Aurora

Aurora cung cấp hai mốc:

- `EarliestRestorableTime`: thời điểm sớm nhất còn có thể phục hồi.
- `LatestRestorableTime`: thời điểm mới nhất có thể phục hồi.

``` bash
aws rds describe-db-clusters \
  --db-cluster-identifier liberty-prod-aurora \
  --region ap-northeast-1 \
  --query 'DBClusters[0].{
    Earliest: EarliestRestorableTime,
    Latest: LatestRestorableTime,
    RetentionDays: BackupRetentionPeriod
  }' \
  --output table
```

Đảm bảo target nằm trong khoảng được hỗ trợ. Kiểm tra đúng AWS account,
Region và retention period trước khi thực hiện.

### 2.3. Chuẩn hóa timezone

AWS CLI nhận timestamp có timezone. Nên chuẩn hóa recovery target sang
UTC (`Z`) để tránh nhầm giờ Việt Nam (UTC+7) và Nhật Bản (UTC+9).

| Múi giờ  | Thời điểm tương ứng        |
|----------|----------------------------|
| Việt Nam | 2026-12-23 10:00:00 +07:00 |
| Nhật Bản | 2026-12-23 12:00:00 +09:00 |
| UTC      | 2026-12-23 03:00:00 Z      |

Ba thời điểm trên là cùng một thời điểm. Không cộng/trừ timezone nếu
timestamp nguồn đã có offset.

## 3. Khôi phục trên AWS Aurora PostgreSQL

> Ví dụ: source cluster `liberty-prod-aurora`, Region `ap-northeast-1`,
> database `liberty`, table `public.orders`. Thay identifier, class,
> subnet và security group theo môi trường thực tế.

### 3.1. Bước 1 – Tạo recovery cluster bằng PITR

``` bash
aws rds restore-db-cluster-to-point-in-time \
  --source-db-cluster-identifier liberty-prod-aurora \
  --db-cluster-identifier liberty-prod-pitr-recovery \
  --restore-to-time "2026-12-23T02:59:00Z" \
  --region ap-northeast-1
```

Lệnh tạo **cluster mới**, không rollback cluster production hiện tại.

Có thể chỉ định thêm DB subnet group, VPC security groups và DB cluster
parameter group. Không mặc định cluster mới đã có đúng network/security
configuration production; phải kiểm tra lại sau restore.

!!! warning "Network isolation"
    Kiểm tra VPC, subnet group, security group, parameter group, encryption và quyền truy cập.
    Chỉ cho phép nguồn quản trị/recovery truy cập cluster phụ.

### 3.2. Bước 2 – Chờ cluster và tạo writer instance

Khi dùng AWS CLI/API, PITR tạo DB cluster nhưng cần tạo DB instance
writer riêng. Console có thể tự tạo primary instance; với CLI cần thực
hiện bước này.

``` bash
aws rds wait db-cluster-available \
  --db-cluster-identifier liberty-prod-pitr-recovery \
  --region ap-northeast-1
```

Tạo writer:

``` bash
aws rds create-db-instance \
  --db-instance-identifier liberty-prod-pitr-recovery-writer \
  --db-cluster-identifier liberty-prod-pitr-recovery \
  --engine aurora-postgresql \
  --db-instance-class db.r7g.large \
  --region ap-northeast-1
```

Chờ instance sẵn sàng:

``` bash
aws rds wait db-instance-available \
  --db-instance-identifier liberty-prod-pitr-recovery-writer \
  --region ap-northeast-1
```

`db.r7g.large` chỉ là ví dụ. Chọn class được hỗ trợ bởi engine version
và cấu hình cluster thực tế.

### 3.3. Bước 3 – Lấy endpoint và kết nối

``` bash
aws rds describe-db-clusters \
  --db-cluster-identifier liberty-prod-pitr-recovery \
  --region ap-northeast-1 \
  --query 'DBClusters[0].{
    Status:Status,
    EngineVersion:EngineVersion,
    Endpoint:Endpoint,
    Port:Port
  }' \
  --output table
```

Kết nối đến **writer endpoint của recovery cluster**, không sử dụng
production endpoint:

``` bash
psql \
  "host=<RECOVERY_WRITER_ENDPOINT> \
   port=5432 \
   dbname=liberty \
   user=<RECOVERY_DB_USER> \
   sslmode=verify-full"
```

Cấu hình CA certificate theo chính sách TLS. Không đưa password trực
tiếp vào shell history; ưu tiên secret manager hoặc cơ chế credential an
toàn của tổ chức.

### 3.4. Bước 4 – Xác nhận table và dữ liệu

``` sql
SELECT
    schemaname,
    tablename,
    tableowner
FROM pg_tables
WHERE schemaname = 'public'
  AND tablename = 'orders';
```

Kiểm tra số lượng dữ liệu:

``` sql
SELECT COUNT(*) AS row_count
FROM public.orders;
```

Nếu có cột timestamp:

``` sql
SELECT
    MIN(created_at) AS min_created_at,
    MAX(created_at) AS max_created_at,
    COUNT(*) AS row_count
FROM public.orders;
```

Thay `created_at` bằng cột thực tế. Đối chiếu với log nghiệp vụ hoặc dữ
liệu tham chiếu trước khi export.

### 3.5. Bước 5 – Export riêng bảng cần khôi phục

Dùng custom archive format:

``` bash
pg_dump \
  --host=<RECOVERY_WRITER_ENDPOINT> \
  --port=5432 \
  --username=<DB_USER> \
  --dbname=liberty \
  --format=custom \
  --table='public.orders' \
  --file=orders_recovery.dump
```

Kiểm tra archive:

``` bash
pg_restore --list orders_recovery.dump
```

Custom format (`-Fc`) cho phép xem danh sách object và chọn nội dung khi
restore.

!!! warning "Dependency của table"
    `pg_dump --table` không tự động đảm bảo lấy toàn bộ object phụ thuộc. Kiểm tra type/enum,
    sequence, function, extension, foreign key, trigger, partition, policy và object liên quan.
    Nếu cần, export thêm dependency hoặc schema/database phù hợp. Không giả định một file dump
    riêng table luôn đủ để dựng lại toàn bộ nghiệp vụ.

### 3.6. Bước 6 – Restore thử vào staging

Khuyến nghị tạo database recovery/staging riêng để thử restore và xác
minh archive trước khi tác động production.

``` sql
CREATE DATABASE liberty_recovery_test;
```

``` bash
pg_restore \
  --host=<RECOVERY_TARGET_ENDPOINT> \
  --port=5432 \
  --username=<DB_USER> \
  --dbname=liberty_recovery_test \
  --no-owner \
  --no-acl \
  --exit-on-error \
  --verbose \
  orders_recovery.dump
```

Kiểm tra:

- Table definition, column type và default.
- Primary key, unique constraint và foreign key.
- Index, trigger, partition và sequence.
- Row count và tổng kiểm tra nghiệp vụ.
- Owner, grants, RLS policy và quyền truy cập.
- Extension và object phụ thuộc.

Không chạy restore thử nghiệm trực tiếp lên production.

### 3.7. Bước 7 – Đưa dữ liệu về production

Cách đưa dữ liệu về production phụ thuộc trạng thái hiện tại của bảng.

**Trường hợp A – Table vẫn chưa được tạo lại**

Sau khi xác minh schema/dependency và có phê duyệt, có thể restore
archive vào database production:

``` bash
pg_restore \
  --host=<PRODUCTION_WRITER_ENDPOINT> \
  --port=5432 \
  --username=<DB_USER> \
  --dbname=liberty \
  --no-owner \
  --no-acl \
  --exit-on-error \
  --verbose \
  orders_recovery.dump
```

Chỉ thực hiện khi chắc chắn table không tồn tại và dependency đã sẵn
sàng. Kiểm tra owner/grants sau restore; `--no-owner --no-acl` không
phục hồi owner/privilege từ archive.

**Trường hợp B – Table đã được tạo lại hoặc chỉ mất một phần row**

Không restore toàn bộ table một cách mù quáng. Phục hồi vào staging, so
sánh theo primary key/business key, sau đó insert các row cần thiết.

Ví dụ nguyên tắc merge:

``` sql
BEGIN;

INSERT INTO public.orders (
    id,
    property_id,
    status,
    created_at
)
SELECT
    s.id,
    s.property_id,
    s.status,
    s.created_at
FROM recovery_staging.orders AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM public.orders AS p
    WHERE p.id = s.id
);

-- Kiểm tra số row được thêm và dữ liệu liên quan.
-- Chỉ COMMIT sau khi xác minh kết quả.

COMMIT;
```

Ví dụ giả định có thể truy vấn `recovery_staging.orders` từ database
đích, chẳng hạn qua `postgres_fdw` hoặc cơ chế staging phù hợp.
PostgreSQL không hỗ trợ truy vấn trực tiếp table của database khác chỉ
bằng cú pháp `database.schema.table`.

Nếu dùng CSV/`COPY`, cần bảo đảm mapping column, encoding, NULL,
timestamp, delimiter và thứ tự cột chính xác.

!!! danger "Không dùng ON CONFLICT DO NOTHING mặc định"
    Cách này có thể che giấu xung đột hoặc bỏ qua row cần đối soát. Phải xác định khóa nghiệp
    vụ, quy tắc merge và cách xử lý các bản ghi đã được cập nhật sau thời điểm PITR.

## 4. Đồng bộ sequence sau phục hồi

Nếu bảng sử dụng `SERIAL` hoặc `IDENTITY`, kiểm tra sequence sau khi
import dữ liệu cũ vào production.

Ví dụ với sequence gắn với cột `id` theo cấu hình thông thường:

``` sql
SELECT setval(
    pg_get_serial_sequence('public.orders', 'id'),
    COALESCE((SELECT MAX(id) FROM public.orders), 1),
    EXISTS (SELECT 1 FROM public.orders)
);
```

Xác nhận tên sequence, ownership và cách sử dụng thực tế trước khi chạy.
Với sequence dùng chung hoặc cấu hình đặc biệt, không tự động áp dụng
công thức này.

## 5. Validation sau phục hồi

| Hạng mục     | Cách kiểm tra                           |
|--------------|-----------------------------------------|
| Row count    | `COUNT(*)` và đối chiếu nguồn           |
| Primary key  | Kiểm tra trùng lặp/thiếu khóa           |
| Foreign key  | Kiểm tra orphan records                 |
| Business key | Đối chiếu mã đơn hàng, property, tenant |
| Timestamp    | Kiểm tra timezone và khoảng thời gian   |
| Sequence     | So sánh giá trị sequence với dữ liệu    |
| Index        | Kiểm tra index và constraint hợp lệ     |
| Permissions  | Owner, GRANT, RLS policy                |
| Application  | Kiểm tra API, batch và luồng nghiệp vụ  |

Ví dụ kiểm tra orphan records:

``` sql
SELECT COUNT(*) AS orphan_count
FROM public.orders o
LEFT JOIN public.properties p
    ON p.id = o.property_id
WHERE p.id IS NULL;
```

Thay bảng và khóa theo schema thực tế.

Sau khi import, kiểm tra API đọc/ghi, Spring Batch/AWS Batch, tenant
isolation, SQL constraint, connection pool và log ứng dụng.

## 6. Phân biệt DROP TABLE, TRUNCATE và DELETE

=== “DROP TABLE”

    Table và dữ liệu không còn trong production.

    - PITR sang cluster phụ.
    - Export schema và data.
    - Kiểm tra dependency.
    - Tạo lại table hoặc restore có kiểm soát.

=== “TRUNCATE”

    Table còn nhưng dữ liệu đã bị xóa toàn bộ.

    - PITR sang cluster phụ.
    - Trích xuất dữ liệu trước TRUNCATE.
    - Import vào staging.
    - Kiểm tra dữ liệu phát sinh sau sự cố.
    - Merge hoặc thay thế theo quyết định nghiệp vụ.

=== “DELETE”

    Một phần hoặc toàn bộ row bị xóa.

    - PITR sang cluster phụ.
    - Lấy row tại thời điểm trước DELETE.
    - So sánh với production hiện tại bằng primary key.
    - Chỉ bổ sung row được xác nhận bị mất.
    - Không ghi đè row đã được cập nhật hợp lệ sau sự cố.

## 7. PITR trên PostgreSQL self-managed

Với PostgreSQL tự quản lý, PITR cần base backup hợp lệ và chuỗi WAL
archive liên tục. `pg_dump` không thay thế được base backup cho WAL
recovery.

### 7.1. Cấu hình WAL archiving

Ví dụ minh họa trong `postgresql.conf`:

``` ini
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
```

Đây chỉ là ví dụ lab. Production cần thiết kế archive storage, quyền
truy cập, giám sát lỗi, chống ghi đè và bảo vệ WAL.

### 7.2. Khôi phục vào data directory riêng

1.  Dừng PostgreSQL recovery instance.
2.  Khôi phục base backup vào data directory riêng.
3.  Cấu hình `restore_command` để lấy WAL archive.
4.  Cấu hình recovery target.
5.  Tạo file `recovery.signal`.
6.  Khởi động instance recovery và kiểm tra trạng thái.

Ví dụ cấu hình:

``` ini
restore_command = 'cp /archive/%f %p'
recovery_target_time = '2026-12-23 02:59:00+00'
recovery_target_action = 'pause'
```

Tạo signal file trong data directory:

``` bash
touch "$PGDATA/recovery.signal"
```

Khởi động PostgreSQL recovery instance. Cấu hình thực tế cần tuân thủ
đúng phiên bản PostgreSQL và quy trình backup/WAL archive của hệ thống.

!!! warning "Không phục hồi trên data directory production đang hoạt động"
    Dùng data directory và port riêng cho recovery instance. Xác minh recovery target đã đạt
    trước khi mở kết nối để export dữ liệu.

## 8. Troubleshooting

| Vấn đề                                 | Nguyên nhân / Hướng xử lý                                      |
|----------------------------------------|----------------------------------------------------------------|
| Target time ngoài retention            | Kiểm tra `EarliestRestorableTime` và retention                 |
| Recovery cluster không kết nối         | Kiểm tra VPC, subnet, SG, route, NACL, endpoint                |
| PITR xong nhưng chưa có writer         | Tạo DB instance writer khi dùng CLI/API                        |
| `pg_restore` báo object already exists | Restore vào staging hoặc kiểm tra trạng thái table             |
| Thiếu type/function/extension          | Bổ sung dependency trước khi restore                           |
| Duplicate primary key                  | So sánh dữ liệu và chọn chiến lược merge                       |
| Sequence thấp hơn MAX(id)              | Đồng bộ sequence sau import                                    |
| Thiếu permission                       | Kiểm tra owner, GRANT, RLS                                     |
| Lệch thời gian                         | Chuẩn hóa timestamp về UTC và kiểm tra offset                  |
| Restore lâu                            | Đánh giá dung lượng, network, instance class và archive format |

## 9. Production Runbook Checklist

### Trước khi PITR

- [ ] Xác nhận AWS account, Region và source cluster.
- [ ] Xác định thao tác gây mất dữ liệu và thời điểm commit.
- [ ] Chọn recovery target có buffer.
- [ ] Kiểm tra earliest/latest restorable time.
- [ ] Xác nhận retention period đủ bao phủ sự cố.
- [ ] Chuẩn bị recovery cluster identifier.
- [ ] Chuẩn bị VPC, subnet, security group và IAM.
- [ ] Xác định database, schema, table và dependency.

### Trong khi phục hồi

- [ ] Tạo recovery cluster độc lập.
- [ ] Tạo writer instance nếu dùng CLI/API.
- [ ] Xác nhận engine version và endpoint.
- [ ] Xác nhận table và dữ liệu trên recovery cluster.
- [ ] Export table vào archive an toàn.
- [ ] Restore thử vào staging/recovery database.
- [ ] Kiểm tra schema, row count, sequence, FK và grants.

### Trước khi đưa dữ liệu về production

- [ ] Có phê duyệt của người phụ trách dữ liệu.
- [ ] Có backup/snapshot production trước thay đổi.
- [ ] Đánh giá dữ liệu phát sinh sau recovery target.
- [ ] Chọn restore hoặc merge phù hợp.
- [ ] Kiểm tra transaction, lock và ảnh hưởng ứng dụng.
- [ ] Có kế hoạch rollback nếu import sai.
- [ ] Theo dõi API, batch và log sau phục hồi.

### Sau khi hoàn tất

- [ ] Đối chiếu dữ liệu với nguồn nghiệp vụ.
- [ ] Kiểm tra ứng dụng và batch job.
- [ ] Ghi lại thời điểm, người thực hiện, archive và kết quả.
- [ ] Giữ recovery cluster đến khi hết thời gian xác minh.
- [ ] Xóa recovery resource sau khi được phê duyệt.

## 10. Chi phí và dọn dẹp recovery cluster

PITR tạo cluster mới và writer instance mới. Trong thời gian giữ
recovery environment, cần tính chi phí instance, storage, I/O và tài
nguyên liên quan theo loại Aurora/cấu hình.

Chỉ xóa recovery cluster sau khi dữ liệu đã được import, đối chiếu, xác
nhận thành công và không còn nhu cầu điều tra.

``` bash
aws rds delete-db-cluster \
  --db-cluster-identifier liberty-prod-pitr-recovery \
  --skip-final-snapshot \
  --region ap-northeast-1
```

`--skip-final-snapshot` chỉ dùng khi recovery cluster là bản tạm, dữ
liệu không cần giữ và đã được xác nhận không còn cần thiết. Nếu cần lưu
trạng thái recovery để kiểm toán, tạo snapshot trước khi xóa.

## 11. Tóm tắt và Best Practices

!!! success "Quy trình khuyến nghị"
    **Production → PITR Recovery Cluster → Extract Table → Staging → Validate → Controlled
    Import → Production**

| Nguyên tắc                                | Lý do                              |
|-------------------------------------------|------------------------------------|
| Không PITR đè production để lấy một table | Tránh mất transaction mới          |
| Restore sang cluster độc lập              | Cô lập recovery và giảm rủi ro     |
| Chọn target trước commit destructive      | Đảm bảo table còn tồn tại          |
| Trích xuất table có kiểm soát             | Hạn chế ảnh hưởng dữ liệu khác     |
| Validate dependency và sequence           | Tránh lỗi cấu trúc và ghi dữ liệu  |
| Merge theo khóa nghiệp vụ                 | Bảo toàn thay đổi hợp lệ sau sự cố |
| Test quy trình định kỳ                    | Đảm bảo RTO/RPO thực tế            |

**Kết luận:** PITR phục hồi trạng thái database theo thời gian. Để khôi
phục riêng một bảng, hãy dựng một bản database phụ, trích xuất đúng phần
dữ liệu cần thiết, rồi import có kiểm soát. Đây là cách giảm thiểu tác
động đến production và bảo toàn transaction hợp lệ phát sinh sau sự cố.

## 12. Tài liệu tham khảo

- [PostgreSQL – Continuous Archiving and Point-in-Time
  Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [PostgreSQL –
  pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
- [PostgreSQL –
  pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [AWS – Restoring an Aurora DB Cluster to a Point in
  Time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)
- [AWS CLI –
  restore-db-cluster-to-point-in-time](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-cluster-to-point-in-time.html)
- [AWS CLI –
  create-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html)
- [AWS – Aurora Backup and
  Restore](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html)
- [Material for MkDocs –
  Reference](https://squidfunk.github.io/mkdocs-material/reference/)

## 13. Gợi ý vị trí trong MkDocs

``` yaml
nav:
  - Database:
      - PostgreSQL:
          - SQL Dump: database/postgresql/postgresql-sql-dump.md
          - pg_upgrade: database/postgresql/postgresql-pg-upgrade.md
          - postgresql.conf & pg_hba.conf: database/postgresql/postgresql-conf-pg-hba-conf.md
          - Khôi phục bảng bằng PITR: database/postgresql/postgresql-pitr-table-recovery.md
```

Các ví dụ AWS sử dụng Region Tokyo (`ap-northeast-1`) và Aurora
PostgreSQL. Cần điều chỉnh identifier, engine version, instance class,
network và quyền IAM theo môi trường thực tế.

