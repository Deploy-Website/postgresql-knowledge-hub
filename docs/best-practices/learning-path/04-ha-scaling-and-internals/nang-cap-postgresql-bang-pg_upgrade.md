---
title: Nâng cấp PostgreSQL bằng pg_upgrade
description: Cơ chế, phương thức chuyển dữ liệu, runbook nâng cấp major version và rollback trên production.
---

# Nâng cấp PostgreSQL bằng pg_upgrade

## 1. Tổng quan

`pg_upgrade` là công cụ nâng cấp **major version** của PostgreSQL bằng cách tạo system catalog tương thích với phiên bản mới và tái sử dụng các file dữ liệu người dùng, thay vì phải xuất và nhập lại toàn bộ dữ liệu dưới dạng logical backup.

| Tình huống | Ví dụ | Cách xử lý |
| --- | --- | --- |
| Minor upgrade | 17.2 → 17.3 | Cập nhật binary theo hướng dẫn bản phân phối |
| Major upgrade | 17.x → 18.x | `pg_upgrade`, dump/restore hoặc logical replication |

!!! info "Phạm vi tài liệu"
    Ví dụ dùng PostgreSQL 17 → 18 trên Linux self-managed, cài từ package PGDG kiểu RHEL, với data directory mặc định. Đây là ví dụ cố định, không phải khẳng định 18 là phiên bản mới nhất. Với Aurora PostgreSQL, sử dụng quy trình AWS ở phần riêng.

## 2. Tại sao pg_upgrade nhanh?

Một database có hàng trăm GB dữ liệu không nhất thiết phải chuyển từng bản ghi thành SQL rồi thực thi lại SQL. PostgreSQL có thể sử dụng lại phần lớn file relation nếu định dạng lưu trữ tương thích.

```mermaid
flowchart LR
    A[Cluster PostgreSQL 17] --> B[Kiểm tra tương thích]
    B --> C[Tạo catalog PostgreSQL 18]
    A --> D[File dữ liệu người dùng]
    D --> E[Copy / Link / Clone]
    C --> F[Cluster PostgreSQL 18]
    E --> F
    F --> G[Kiểm tra và tối ưu sau upgrade]
```

Công cụ xử lý việc chuyển metadata, trạng thái nội bộ cần thiết và relation files giữa hai cluster. Không được tự sao chép thư mục `PGDATA` của phiên bản cũ vào phiên bản mới rồi khởi động server.

!!! note "Cluster trong PostgreSQL"
    Cluster ở đây là tập hợp các database thuộc một PostgreSQL instance, không phải AWS Aurora DB cluster. `pg_upgrade` nâng cấp cả PostgreSQL cluster, không chỉ một schema hoặc một database.

## 3. Các phương án nâng cấp

<div class="grid cards" markdown>

-   **pg_upgrade**

    ---
    Phù hợp nâng cấp tại chỗ khi có quyền truy cập hệ điều hành và file dữ liệu.

-   **Dump / Restore**

    ---
    Phù hợp migration sang host khác hoặc tái cấu trúc logical database.

-   **Logical Replication**

    ---
    Phù hợp khi cần giảm thời gian gián đoạn cutover; phải xử lý DDL, sequence và các đối tượng không được replicate tự động.

-   **Managed Upgrade**

    ---
    Sử dụng quy trình của nhà cung cấp như Aurora hoặc RDS thay vì tự chạy binary trên DB host.

</div>

| Tiêu chí | pg_upgrade | Dump / Restore | Logical Replication |
| --- | --- | --- | --- |
| Downtime | Trong quá trình upgrade | Thường cao nếu dừng ghi toàn bộ | Có thể thấp khi cutover |
| Tái sử dụng file dữ liệu | Có | Không | Không |
| Di chuyển sang host khác | Không phải mục tiêu trực tiếp | Có | Có |
| Độ phức tạp vận hành | Trung bình | Thấp đến trung bình | Cao |
| Đổi encoding / cấu trúc lưu trữ | Hạn chế | Linh hoạt | Phụ thuộc thiết kế |

Không có phương án luôn tối ưu. Cần đo theo RTO, RPO, dung lượng và số lượng đối tượng database thực tế.

## 4. Các chế độ chuyển file

=== "Copy (mặc định)"

    ```bash
    pg_upgrade --copy ...
    ```

    Tạo bản sao file dữ liệu. Cần thêm dung lượng tương ứng với dữ liệu được sao chép. Cluster cũ vẫn độc lập về file dữ liệu.

=== "Link"

    ```bash
    pg_upgrade --link ...
    ```

    Tạo hard link, giảm việc sao chép dữ liệu. Hai data directory phải đáp ứng yêu cầu filesystem của hard link. Sau khi server mới được khởi động, không được khởi động lại cluster cũ dựa trên các file chia sẻ.

=== "Clone"

    ```bash
    pg_upgrade --clone ...
    ```

    Sử dụng reflink/copy-on-write trên filesystem hỗ trợ, ví dụ XFS có reflink hoặc Btrfs. Tiết kiệm thời gian sao chép ban đầu, đồng thời giữ cluster cũ độc lập về mặt logic. Cần dự phòng dung lượng khi các block bị thay đổi.

| Mode | Chi phí I/O chuyển file | Dung lượng bổ sung ban đầu | Giữ cluster cũ độc lập |
| --- | --- | --- | --- |
| Copy | Theo tổng dung lượng file | Cao | Có |
| Link | Chủ yếu thao tác metadata | Thấp | Không sau khi chạy cluster mới |
| Clone | Chủ yếu thao tác metadata nếu hỗ trợ | Thấp | Có |

!!! danger "Rollback với --link"
    Không lựa chọn `--link` chỉ vì tốc độ nếu chưa có backup độc lập đã kiểm thử. Sau khi cluster mới được khởi động, việc bật lại cluster cũ có thể làm hỏng dữ liệu. Tham khảo mục Reverting to old cluster trong tài liệu chính thức.

!!! tip "Lựa chọn mặc định"
    Chọn copy nếu đủ dung lượng và maintenance window. Chọn clone nếu đã xác nhận hỗ trợ filesystem và kiểm thử. Link chỉ phù hợp khi có kế hoạch phục hồi độc lập.

PostgreSQL 18 còn có `--copy-file-range` và `--swap`; khả năng hỗ trợ và hệ quả rollback phụ thuộc mode và nền tảng. Không đưa các mode này vào runbook mặc định.

## 5. Production runbook: PostgreSQL 17 → 18

### 5.1. Chuẩn bị và kiểm tra

- [ ] Đọc release notes và mục Migration của mọi major version đi qua.
- [ ] Đo thời gian nâng cấp trên bản sao gần giống production.
- [ ] Kiểm tra PostgreSQL extensions, thư viện native, JDBC driver, locale/collation và cấu hình replication.
- [ ] Kiểm thử backup và restore; xác định RTO/RPO và thời điểm quyết định rollback.
- [ ] Chuẩn bị binary phiên bản mới, thư mục data và dung lượng trống.
- [ ] Kiểm tra các job Spring Batch, scheduler, PMS/API và mọi nguồn ghi dữ liệu.

```sql title="Kiểm tra phiên bản và cấu hình nguồn"
SELECT version();
SHOW data_directory;
SHOW server_encoding;
SHOW lc_collate;
SHOW lc_ctype;
SHOW data_checksums;
SHOW shared_preload_libraries;
```

```sql title="Kiểm tra từng database"
SELECT extname, extversion FROM pg_extension ORDER BY extname;
SELECT gid, prepared, owner, database FROM pg_prepared_xacts;
SELECT slot_name, slot_type, active FROM pg_replication_slots;
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE datallowconn;
```

Kiểm tra extension trong từng database; danh sách replication slot cần được đánh giá theo loại slot và phiên bản nguồn/đích. Không tự động xóa slot hoặc prepared transaction đang phục vụ nghiệp vụ.

### 5.2. Cài phiên bản mới và khởi tạo cluster

Ví dụ giả định package PostgreSQL 17/18 đã được cài song song, có các binary và systemd service tương ứng. Cài package theo hướng dẫn repository của hệ điều hành trước khi thực hiện.

```bash title="Kiểm tra binary và ổ đĩa"
/usr/pgsql-17/bin/postgres --version
/usr/pgsql-18/bin/postgres --version
sudo du -sh /var/lib/pgsql/17/data
df -hT /var/lib/pgsql
```

Khởi tạo cluster mới bằng `initdb` của phiên bản mới hoặc công cụ của package. Đảm bảo các tùy chọn tương thích nguồn: encoding, locale provider, locale, checksum và các đặc tính build. PostgreSQL 18 bật data checksums mặc định; nếu nguồn tắt thì cần chỉ định `--no-data-checksums` khi khởi tạo.

```bash title="Ví dụ minh họa: chỉ khi nguồn dùng locale C, UTF8, checksum tắt"
sudo -u postgres /usr/pgsql-18/bin/initdb \
  -D /var/lib/pgsql/18/data \
  --locale-provider=libc --locale=C --encoding=UTF8 \
  --no-data-checksums
```

!!! warning "Không sao chép nguyên cấu hình cũ"
    Rà soát `postgresql.conf`, `pg_hba.conf`, TLS, port, extension libraries, tablespace, service configuration và các tham số bị thay đổi. Không chạy initdb trên thư mục đã chứa dữ liệu. Cài binary extension phù hợp phiên bản mới nhưng không tạo trước extension trong cluster đích nếu quy trình pg_upgrade sẽ chuyển chúng.

### 5.3. Chạy precheck

Chạy dưới OS user postgres, tại thư mục làm việc riêng có quyền ghi. Cluster mới phải dừng. Có thể chạy `--check` khi cluster cũ đang hoạt động nếu dùng port khác nhau và xác định đúng port thực tế.

```bash title="Chuẩn bị thư mục làm việc"
sudo install -d -m 700 -o postgres -g postgres /var/lib/pgsql/upgrade-17-18
sudo -iu postgres
cd /var/lib/pgsql/upgrade-17-18
```

```bash title="Precheck với PostgreSQL 18 binary"
/usr/pgsql-18/bin/pg_upgrade \
  --old-bindir=/usr/pgsql-17/bin \
  --new-bindir=/usr/pgsql-18/bin \
  --old-datadir=/var/lib/pgsql/17/data \
  --new-datadir=/var/lib/pgsql/18/data \
  --old-port=5432 --new-port=50433 \
  --username=postgres --copy --check
```

Chạy precheck với đúng transfer mode dự kiến. Xử lý mọi lỗi và đọc các báo cáo được sinh ra. Kiểm tra thành công không đồng nghĩa ứng dụng tương thích hoàn toàn.

### 5.4. Maintenance window

```mermaid
flowchart TD
    A[Thông báo maintenance] --> B[Dừng nguồn ghi và drain connection]
    B --> C[Chốt backup phục hồi]
    C --> D[Dừng cluster cũ và mới]
    D --> E[pg_upgrade check]
    E --> F{Check thành công?}
    F -->|Không| R[Hủy upgrade và xử lý lỗi]
    F -->|Có| G[pg_upgrade]
    G --> H[Khởi động và kiểm tra cluster mới]
    H --> I{Đạt tiêu chí go-live?}
    I -->|Có| J[Mở lại traffic]
    I -->|Không| K[Rollback theo runbook]
```

Dừng hoặc chặn toàn bộ nguồn ghi, bao gồm worker chạy độc lập, scheduler và kết nối trực tiếp. Chốt backup nhất quán có khả năng phục hồi về trạng thái trước upgrade; không dùng bản sao file thông thường của cluster đang chạy làm backup.

```bash title="Chạy bằng tài khoản quản trị OS"
sudo systemctl stop postgresql-17
sudo systemctl stop postgresql-18
sudo systemctl is-active postgresql-17 postgresql-18
```

Xác nhận hai server đã dừng và không có cơ chế tự khởi động lại. Trở về user postgres và thư mục làm việc ở bước trước.

```bash title="Chạy pg_upgrade ở chế độ copy"
/usr/pgsql-18/bin/pg_upgrade \
  --old-bindir=/usr/pgsql-17/bin \
  --new-bindir=/usr/pgsql-18/bin \
  --old-datadir=/var/lib/pgsql/17/data \
  --new-datadir=/var/lib/pgsql/18/data \
  --old-port=50432 --new-port=50433 \
  --username=postgres --copy --jobs=4 --check
```

Nếu precheck cuối thành công, chạy lại câu lệnh trên, bỏ `--check`, thêm `--retain` nếu muốn giữ thêm artifact chẩn đoán. Chỉ tiếp tục khi exit code bằng 0. `--jobs=4` là giá trị ví dụ, cần benchmark theo CPU, IOPS, số database và tablespace.

!!! failure "Không dùng --no-sync trên production"
    Tùy chọn này bỏ qua việc đợi đồng bộ file an toàn xuống ổ đĩa và làm tăng rủi ro hỏng cluster nếu OS gặp sự cố.

### 5.5. Post-upgrade

Trước khi start, hoàn thiện cấu hình phiên bản mới, port phục vụ, authentication, TLS và giới hạn truy cập để chỉ nhóm kiểm thử được kết nối.

```bash
sudo systemctl start postgresql-18
sudo systemctl status postgresql-18
```

```sql title="Xác minh cluster đích"
SELECT version();
SELECT current_database(), pg_is_in_recovery();
SHOW port;
SELECT extname, extversion FROM pg_extension;
```

Thực hiện các script hoặc hướng dẫn do pg_upgrade sinh ra (rebuild/reindex, cập nhật extension, statistics...). Không mở traffic trước khi xử lý các đối tượng được đánh dấu cần sửa chữa. PostgreSQL 18 có thể chuyển optimizer statistics; vẫn cần làm theo hướng dẫn cuối của công cụ, bao gồm cập nhật statistics còn thiếu nếu cần.

```bash title="Ví dụ làm mới optimizer statistics khi cần"
/usr/pgsql-18/bin/vacuumdb --all --analyze-in-stages \
  --jobs=4 --port=5432 --username=postgres
```

Lệnh giả định cluster mới được cấu hình port phục vụ 5432. Có thể tạo tải I/O và CPU; điều chỉnh parallelism dựa trên benchmark. Không mặc định REINDEX toàn bộ nếu không có yêu cầu.

## 6. Validation và monitoring

| Nhóm | Kiểm tra | Tiêu chí |
| --- | --- | --- |
| Data integrity | Database/schema/table, đối soát số liệu nghiệp vụ | Không sai lệch ngoài thay đổi dự kiến |
| Application | JDBC, login, API, đồng bộ tồn kho, batch | Smoke test thành công |
| Performance | p95 latency, TPS, CPU, I/O, lock waits | Trong ngưỡng SLO đã thống nhất |
| Availability | Kết nối, replica, backup mới | Hoạt động đúng thiết kế |
| Security | Roles, grants, TLS, pg_hba.conf | Không mở rộng quyền ngoài dự kiến |

```sql title="Kiểm tra index chưa valid trong từng database"
SELECT n.nspname, c.relname, i.indisvalid, i.indisready
FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE NOT i.indisvalid OR NOT i.indisready;
```

Đối chiếu với baseline trước upgrade. Với database multi-tenant, chọn mẫu tenant quan trọng và đối soát tổng hợp nghiệp vụ thay vì COUNT(*) mọi bảng lớn trên production.

## 7. Rollback

| Trạng thái | Phương án |
| --- | --- |
| Precheck thất bại | Hủy nâng cấp, tiếp tục cluster cũ nếu an toàn |
| Copy/clone thành công nhưng chưa nhận ghi mới | Dừng cluster mới, xác minh và khởi động cluster cũ, chuyển endpoint/traffic |
| Link và cluster mới đã khởi động | Khôi phục từ backup độc lập; không bật cluster cũ dùng file chia sẻ |
| Cluster mới đã nhận ghi | Cần kế hoạch đồng bộ lại dữ liệu phát sinh hoặc chấp nhận RPO đã phê duyệt |

!!! danger "Rollback không phải downgrade"
    `pg_upgrade` không phải công cụ nâng cấp ngược major version. Bản cũ được giữ lại không tự nhận dữ liệu mới. Không chạy đồng thời hai cluster như hai writer độc lập.

Chỉ xóa cluster cũ và chạy script cleanup do công cụ tạo sau khi hết rollback window, backup mới đã được kiểm thử và có phê duyệt vận hành.

## 8. AWS Aurora PostgreSQL

Aurora sử dụng `pg_upgrade` trong quy trình nâng cấp do AWS quản lý. Người vận hành không có quyền chạy công cụ này trực tiếp trên filesystem DB instance.

```mermaid
flowchart LR
    A[Aurora production] --> B[Snapshot hoặc clone kiểm thử]
    B --> C[Managed major upgrade]
    C --> D[Test application và query plan]
    D --> E[Maintenance production]
    E --> F[Upgrade qua RDS API]
    F --> G[Validation và monitoring]
```

=== "AWS CLI: Linux"

    ```bash
    aws rds describe-db-engine-versions \
      --engine aurora-postgresql \
      --engine-version "$CURRENT_VERSION" \
      --region ap-northeast-1 \
      --query 'DBEngineVersions[].ValidUpgradeTarget[?IsMajorVersionUpgrade == `true`].EngineVersion' \
      --output text
    ```

=== "AWS Console"

    RDS → Databases → chọn DB cluster → Modify → chọn engine version được hỗ trợ → kiểm tra parameter groups và lịch áp dụng → xác nhận thay đổi.

Đặt `CURRENT_VERSION` bằng engine version thực tế. Kiểm tra upgrade targets theo region; không suy diễn phiên bản hỗ trợ từ PostgreSQL community.

Chuẩn bị DB cluster parameter group và DB instance parameter group đúng family, kiểm tra extension, prepared transactions, replication slots, precheck logs và query plans. Thử trên clone/snapshot restore trước. Với yêu cầu downtime thấp, đánh giá AWS Blue/Green Deployments nếu cấu hình và phiên bản đủ điều kiện.

!!! warning "Rollback Aurora"
    Không giả định có thể đổi engine version về phiên bản cũ ngay tại chỗ. Kế hoạch phục hồi có thể cần restore snapshot thành cluster khác, thay đổi endpoint và xử lý dữ liệu ghi sau thời điểm snapshot. Đo thời gian phục hồi thực tế trước khi cam kết RTO.

## 9. Troubleshooting

??? question "New cluster data directory is not empty"
    Dùng cluster đích mới, chưa chứa dữ liệu ứng dụng. Không xóa thư mục khi chưa xác minh chính xác đường dẫn và backup.

??? question "Missing loadable libraries"
    Cài extension binaries tương thích với target major version. Kiểm tra shared_preload_libraries và báo cáo pg_upgrade.

??? question "Data checksum hoặc locale không tương thích"
    Kiểm tra thiết lập nguồn và cách initdb cluster đích. Không thay đổi tùy tiện trên production để vượt precheck.

??? question "Ứng dụng chậm sau upgrade"
    Kiểm tra statistics, execution plan, index, extension và parameter changes. So sánh EXPLAIN với baseline và đo tải thực tế trước khi thay đổi cấu hình.

## 10. Tài liệu chính thức

- [PostgreSQL 18 – pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html)
- [PostgreSQL 18 – Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/18/upgrading.html)
- [PostgreSQL 18 – initdb](https://www.postgresql.org/docs/18/app-initdb.html)
- [PostgreSQL 18 – Release notes](https://www.postgresql.org/docs/18/release-18.html)
- [AWS – Aurora PostgreSQL major version upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html)
- [Material for MkDocs – Reference](https://squidfunk.github.io/mkdocs-material/reference/)

!!! success "Takeaway"
    Tối ưu downtime bằng pg_upgrade chỉ là một phần của major upgrade. Backup có thể restore, precheck, kiểm thử ứng dụng, kiểm soát nguồn ghi và rollback mới quyết định mức độ an toàn của production deployment.

