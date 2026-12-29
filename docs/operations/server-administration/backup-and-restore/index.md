# Backup and Restore
Bài này dùng snapshot Aurora để dựng cluster tạm, sau đó chuyển dữ liệu bằng logical dump. Directory format hỗ trợ nhiều worker khi dump và restore. Mức cải thiện phụ thuộc phân bố kích thước bảng, CPU, I/O và giới hạn kết nối.

## Tổng quan luồng xử lý

```mermaid
flowchart LR
    A[Aurora Snapshot] -->|Restore snapshot| B[Cluster tạm]
    B -->|pg_dump -Fd -j 8| C[EC2 cùng region/VPC<br/>/data/dump_dir]
    C -->|aws s3 sync| D[(S3 bucket)]
    D -->|aws s3 sync| E[Máy local<br/>./dump_dir]
    E -->|pg_restore -j N| F[(PostgreSQL local)]
```

## Tóm tắt thao tác

Thay các ký hiệu trong dấu ngoặc nhọn trước khi chạy bằng Bash. Dùng prefix S3 riêng cho từng bản sao và thư mục đích mới. Chỉ tiếp tục sau khi lệnh trước trả mã 0. Khi đồng bộ lại, kiểm tra đủ file và đối chiếu checksum trước khi phục hồi.

??? tip "Lệnh cho database lab mới"

    ```bash title="Trên EC2 (cùng VPC với cluster tạm)"
    set -eo pipefail
    pg_dump -h <tmp-cluster-endpoint> -U <user> -d <dbname> \
      -Fd -j 8 -Z 6 --no-owner --no-privileges \
      -f /data/dump_dir 2>&1 | tee /data/dump.log
    aws s3 sync /data/dump_dir s3://<bucket>/dump_dir/
    ```

    ```bash title="Trên máy local"
    set -eo pipefail
    aws s3 sync s3://<bucket>/dump_dir/ ./dump_dir/
    createdb -U postgres -T template0 mydb
    pg_restore -U postgres -d mydb -j 2 --exit-on-error --no-owner --no-privileges \
      -v ./dump_dir 2>&1 | tee restore.log
    vacuumdb -U postgres -d mydb --analyze-in-stages -j 2
    ```

---

## I. Restore file snapshot Aurora PostgreSQL trên AWS về local

### Phần 1: Tạo file backup trên AWS

#### Bước 1: Restore snapshot thành cluster tạm

Từ file snapshot trên hệ thống (có thể là thủ công hoặc tự động), chọn **Restore snapshot** → tạo **DB cluster identifier** mới.

=== "AWS Console"

    1. Vào **RDS → Snapshots** → chọn snapshot (tab *Manual* hoặc *System*).
    2. **Actions → Restore snapshot**.
    3. Đặt **DB cluster identifier** mới, ví dụ `tmp-dump-cluster`.
    4. Chọn **VPC / Subnet group / Security group** sao cho EC2 dùng để dump kết nối được (port `5432`).
    5. Chờ trạng thái cluster và instance là **Available**, ghi lại **Writer endpoint**.

=== "AWS CLI"

    ```bash
    # 1. Restore cluster từ snapshot (lệnh này CHƯA tạo instance)
    aws rds restore-db-cluster-from-snapshot \
      --db-cluster-identifier tmp-dump-cluster \
      --snapshot-identifier <snapshot-id> \
      --engine aurora-postgresql \
      --db-subnet-group-name <subnet-group> \
      --vpc-security-group-ids <sg-id>

    # 2. Tạo instance cho cluster
    aws rds create-db-instance \
      --db-instance-identifier tmp-dump-instance-1 \
      --db-cluster-identifier tmp-dump-cluster \
      --db-instance-class db.r6g.xlarge \
      --engine aurora-postgresql

    # 3. Chờ sẵn sàng và lấy endpoint
    aws rds wait db-instance-available --db-instance-identifier tmp-dump-instance-1
    aws rds describe-db-clusters --db-cluster-identifier tmp-dump-cluster \
      --query 'DBClusters[0].Endpoint' --output text
    ```

!!! tip "Mẹo"

    - Cluster tạm không phục vụ traffic nào khác, nên có thể dump với `-j` cao mà không ảnh hưởng production.
    - Chọn instance class đủ CPU/RAM nếu muốn tăng `-j`.

#### Bước 2: Dump trên EC2 cùng region/VPC

Chạy trên EC2 có đường mạng riêng tới endpoint Aurora. Thiết lập xác thực, kiểm tra dung lượng và phiên bản client theo hướng dẫn bên dưới trước khi dump. Chỉ tiếp tục khi pipeline trả mã 0.

```bash
set -o pipefail
pg_dump \
  -h <tmp-cluster-endpoint> -U <user> -d <dbname> \
  -Fd -j 8 -Z 6 \
  --no-owner --no-privileges \
  -f /data/dump_dir 2>&1 | tee /data/dump.log
```

| Tham số             | Ý nghĩa                                                                |
| ------------------- | ---------------------------------------------------------------------- |
| `-Fd`               | Format directory (nén sẵn, hỗ trợ dump/restore song song)              |
| `-j 8`              | Số worker song song (tăng theo CPU và khả năng chịu tải của Aurora)    |
| `-Z 6`              | Mức nén (0–9). Cao hơn → file nhỏ hơn nhưng tốn CPU hơn                |
| `--no-owner`        | Với archive, đặt --no-owner lúc pg_restore để bỏ ownership |
| `--no-privileges`   | Không dump `GRANT/REVOKE`                                              |
| `-f /data/dump_dir` | Thư mục output (pg_dump tự tạo, **không được tồn tại sẵn**)            |
| `2>&1 \| tee`       | Vừa hiện log ra màn hình vừa ghi vào file                              |

!!! info "Chạy trong `tmux` hoặc `nohup` để không bị mất khi rớt SSH"
    Đo thời lượng trên cluster tạm. Tốc độ phụ thuộc số bảng, tốc độ đọc, mức nén và băng thông tới EC2.

=== "tmux"

    ```bash
    tmux new -s dump               # chạy lệnh pg_dump trong tmux, thoát bằng Ctrl+B rồi D
    tmux attach -t dump            # vào lại session
    watch -n 10 'du -sh /data/dump_dir'   # theo dõi tiến độ
    tail -f /data/dump.log         # log chi tiết (từng bảng đang dump)
    ```

=== "nohup"

    ```bash
    nohup pg_dump -h <tmp-cluster-endpoint> -U <user> -d <dbname> \
      -Fd -j 8 -Z 6 --no-owner --no-privileges -v \
      -f /data/dump_dir > /data/dump.log 2>&1 &

    tail -f /data/dump.log
    ```

??? note "Chuẩn bị trước khi dump (nên kiểm tra)"

    **1. Phiên bản `pg_dump` phải ≥ phiên bản server**

    ```bash
    pg_dump --version
    psql -h <tmp-cluster-endpoint> -U <user> -d <dbname> -c "SELECT version();"
    ```

    **2. Không để `pg_dump` hỏi mật khẩu** (quan trọng khi chạy nền/tmux) – dùng file `~/.pgpass`:

    ```bash
    umask 077
    touch ~/.pgpass
    chmod 600 ~/.pgpass
    # Mở bằng trình soạn thảo và thêm host:port:database:user:password
    vi ~/.pgpass
    ```

    **3. Đủ dung lượng đĩa** cho thư mục `/data` (đo trên một mẫu đại diện, dự phòng thêm chỗ cho file tar nếu dùng):

    ```bash
    df -h /data
    ```

    **4. `-j 8` mở 9 kết nối** (1 leader + 8 worker), đảm bảo `max_connections` của cluster đủ.

#### Bước 3: Đẩy lên S3 và tải về

Nén thành file trước khi upload lên S3 (tuỳ chọn):

```bash
tar -czvf ten_file_nen.tar.gz /duong/dan/den/thu_muc
```

Đồng bộ thư mục lên S3 và tải về local:

```bash
aws s3 sync /data/dump_dir s3://<bucket>/dump_dir/

# trên máy local
aws s3 sync s3://<bucket>/dump_dir/ ./dump_dir/
```

!!! tip "Kiểm tra sau khi truyền"

    Với directory format, chạy lại `aws s3 sync` có thể bỏ qua file đã đồng bộ. Không dựa vào số lượng file để kết luận nội dung toàn vẹn. Tạo manifest SHA-256 trên EC2 sau khi pg_dump kết thúc thành công, lưu manifest ở vị trí bảo vệ riêng và chuyển đến máy nhận qua kênh tin cậy.

    ```bash
    # EC2 Linux
    (cd /data/dump_dir && find . -type f -print0 | sort -z | xargs -0 sha256sum) > dump.sha256
    # Linux local, sau khi nhận cả manifest và thư mục dump_dir
    (cd ./dump_dir && sha256sum -c ../dump.sha256)
    ```

    Kiểm tra mã thoát và mọi dòng FAILED. Dùng quyền S3 giới hạn theo prefix cho role upload và role download. Nếu kho dùng KMS, xác nhận quyền với đúng key trước khi bắt đầu. File đã được nén bằng pg_dump thường không cần nén thêm bằng tar.

### Phần 2: Restore file backup sau khi đã đẩy lên S3

#### Bước 1: Download backup từ S3 và giải nén

Download backup từ S3 về, giải nén sao cho **bên trong thư mục có file `toc.dat` + nhiều file `*.dat.gz`**.

```bash
# Nếu đã upload dạng thư mục
aws s3 sync s3://<bucket>/dump_dir/ ./dump_dir/

# Nếu đã upload dạng file tar
tar -xzvf ten_file_nen.tar.gz      # hoặc: tar -xvf ten_file.tar

# Kiểm tra cấu trúc
ls ./dump_dir | head
# toc.dat  4012.dat.gz  4013.dat.gz  ...
```

!!! warning "Đường dẫn khi giải nén tar"

    Nếu lúc nén dùng đường dẫn tuyệt đối (`/data/dump_dir`), tar sẽ giải nén thành `./data/dump_dir`.
    Đường dẫn đưa vào `pg_restore` phải là thư mục **trực tiếp chứa `toc.dat`**.

#### Bước 2. Kiểm tra đích trước khi restore

Dùng máy cách ly dành cho dữ liệu đã được phép sao chép. Với dữ liệu thật, kiểm soát quyền đọc kho, mã hóa khi lưu và truyền, thời hạn lưu và quy trình ẩn danh trước khi cấp quyền cho nhóm phát triển. Chỉ restore dump từ nguồn tin cậy vì archive có thể chứa mã do chủ đối tượng trên nguồn định nghĩa.

Ví dụ Bash dùng dịch vụ PostgreSQL local qua socket mặc định. Xác minh server đích trước khi tạo database. Thay tài khoản theo môi trường lab.

```bash
psql -X -U postgres -d postgres -c "SELECT version(), current_setting('data_directory')"
pg_restore --version
pg_restore --list ./dump_dir > restore.toc
grep -E 'EXTENSION|TABLE DATA|SEQUENCE SET' restore.toc | head -n 20
```

Kiểm tra extension và phiên bản có trên máy đích. Một số tính năng chỉ có trong Aurora cần phương án tương thích riêng. Đảm bảo volume chứa dữ liệu, index và WAL đủ trống. Dung lượng archive đã nén chưa phản ánh dung lượng cần cho quá trình restore.

#### Bước 3. Nạp vào database mới

Giữ nguyên fsync, full_page_writes và autovacuum. Mở đầu với hai worker để đo mức sử dụng CPU, I/O và bộ nhớ. Các worker có thể tạo nhiều index cùng lúc nên phải tính ngân sách bộ nhớ cho các tác vụ chạy đồng thời. Thử mức khác trên một database mới khi có dữ liệu đo.

```bash
set -o pipefail
createdb -U postgres -T template0 mydb &&
pg_restore -U postgres -d mydb -j 2 --exit-on-error \
  --no-owner --no-privileges -v ./dump_dir 2>&1 | tee restore.log
```

Nếu createdb báo database đã tồn tại, dừng để chọn tên mới. Bash với pipefail trả lỗi pipeline khi pg_restore thất bại dù tee ghi log thành công. Khi có lỗi, xem lỗi đầu tiên và sửa nguyên nhân trước khi chạy lại vào một database mới. Restore song song có thể để lại đối tượng đã nạp một phần.

Hai tùy chọn bỏ ownership và ACL phù hợp cho lab dùng role riêng. Chúng không phục hồi mô hình phân quyền gốc. Trước khi bàn giao, thiết lập owner, giới hạn quyền PUBLIC và thử lại với role ứng dụng, kể cả những thao tác dự kiến bị từ chối.

#### Bước 4. Kiểm tra sau restore

```bash
vacuumdb -U postgres -d mydb --analyze-in-stages -j 2
```

Ghi thời gian từ lúc bắt đầu tải tới lúc ứng dụng đọc và ghi thành công. Đối chiếu số liệu với cluster tạm được dựng từ cùng snapshot thay vì so với production đang tiếp tục thay đổi.

Checklist kiểm tra:

- [ ] `fsync`, `full_page_writes`, `autovacuum` vẫn bật (`SHOW fsync;` → `on`)
- [ ] Xác nhận đúng cluster đích, owner và quyền của ứng dụng
- [ ] Đã chạy `ANALYZE` / `vacuumdb --analyze-in-stages`
- [ ] `restore.log` không có lỗi nghiêm trọng
- [ ] Số lượng bản ghi các bảng quan trọng khớp với nguồn
- [ ] Đã xác minh mã giao dịch, thời gian snapshot và quyền truy cập, sau đó dọn tài nguyên tạm theo quy trình AWS của dự án

```sql title="Kiểm tra nhanh dữ liệu"
-- Dung lượng DB
SELECT pg_size_pretty(pg_database_size('mydb'));

-- Top bảng theo số dòng (ước lượng kể cả sau ANALYZE)
SELECT schemaname, relname, n_live_tup
FROM pg_stat_user_tables
ORDER BY n_live_tup DESC
LIMIT 20;

-- Đếm chính xác bảng quan trọng
SELECT count(*) FROM schema_name.ten_bang;
```

---

## II. Một số xử lý liên quan

### 1. Restore một hoặc nhiều bảng chỉ định của schema bất kỳ

Chỉ lấy dữ liệu hoặc chỉ cấu trúc:

=== "Windows"

    ```powershell
    # Chỉ cấu trúc bảng (không có dữ liệu)
    pg_restore -U postgres -d mydb -n schema_name -t ten_bang --schema-only -v "D:\restore\dump_dir"

    # Chỉ dữ liệu (bảng phải đã tồn tại ở DB đích)
    pg_restore -U postgres -d mydb -n schema_name -t ten_bang --data-only -v "D:\restore\dump_dir"
    ```

=== "Linux / macOS"

    ```bash
    # Chỉ cấu trúc bảng (không có dữ liệu)
    pg_restore -U postgres -d mydb -n schema_name -t ten_bang --schema-only -v /path/to/dump_dir

    # Chỉ dữ liệu (bảng phải đã tồn tại ở DB đích)
    pg_restore -U postgres -d mydb -n schema_name -t ten_bang --data-only -v /path/to/dump_dir
    ```

!!! tip "Nhiều bảng cùng lúc"

    Lặp lại tham số `-t`: `-t bang_1 -t bang_2 -t bang_3`.
    `-t` chỉ nhận **tên bảng** (không ghi `schema.bang`), schema chỉ định bằng `-n`.

!!! warning "Lưu ý"

    `-t` chỉ restore **bảng và dữ liệu** – không kéo theo index, primary key, foreign key, sequence.
    Kiểm tra danh sách đối tượng và các bảng phụ thuộc trước khi dùng cách bên dưới.

### 2. Chọn đối tượng theo mục lục khi restore

Dùng **TOC list** (`-l` để xuất danh sách, `-L` để restore theo danh sách):

```bash
pg_restore -l /path/to/dump_dir | grep -i "airbnb_property_listings" > list_airbnb.txt
cat list_airbnb.txt   # kiểm tra có đủ TABLE, SEQUENCE, OWNED BY, SEQUENCE SET, TABLE DATA, CONSTRAINT
pg_restore -U postgres -d mydb -L list_airbnb.txt --no-owner --no-privileges -v /path/to/dump_dir
```

??? example "Ví dụ nội dung `list_airbnb.txt`"

    ```text
    245; 1259 16390 TABLE public airbnb_property_listings admin
    246; 1259 16389 SEQUENCE public airbnb_property_listings_id_seq admin
    4321; 0 0 SEQUENCE OWNED BY public airbnb_property_listings_id_seq admin
    4120; 0 16390 TABLE DATA public airbnb_property_listings admin
    4330; 0 0 SEQUENCE SET public airbnb_property_listings_id_seq admin
    3980; 2606 16395 CONSTRAINT public airbnb_property_listings airbnb_property_listings_pkey admin
    3990; 1259 16400 INDEX public idx_airbnb_property_listings_city admin
    ```

!!! tip "Mẹo khi làm việc với TOC list"

    - Nhiều bảng: `grep -iE "bang_1|bang_2"`.
    - Bỏ qua một dòng: thêm dấu `;` ở đầu dòng đó trong file list.
    - `pg_restore -L` restore **theo đúng thứ tự trong file**, `grep` giữ thứ tự nhưng có thể làm mất phụ thuộc.
    - `grep` theo tên bảng có thể **bỏ sót** những object có tên khác (index đặt tên tùy ý, trigger, sequence không theo quy tắc `<bang>_<cot>_seq`) hoặc **lấy thừa** bảng có tên chứa chuỗi đó (`airbnb_property_listings_history`). Luôn `cat` kiểm tra lại.
    - `FK CONSTRAINT` tham chiếu tới bảng khác sẽ lỗi nếu bảng kia chưa tồn tại ở DB đích – restore bảng cha trước hoặc bỏ dòng đó.

---

## III. Lệnh bổ sung hữu ích

### Xem nội dung một bản dump

```bash
pg_restore -l /path/to/dump_dir | less                       # toàn bộ TOC
pg_restore -l /path/to/dump_dir | grep "TABLE DATA" | wc -l  # số bảng có dữ liệu
```

### Dump một phần database

```bash
# Chỉ một schema
pg_dump -h <host> -U <user> -d <dbname> -Fd -j 4 -n schema_name -f ./dump_schema

# Chỉ một số bảng (dạng schema.bang)
pg_dump -h <host> -U <user> -d <dbname> -Fd -j 4 \
  -t 'public.bang_1' -t 'public.bang_2' -f ./dump_tables

# Bỏ dữ liệu các bảng log/audit lớn nhưng vẫn giữ cấu trúc
pg_dump -h <host> -U <user> -d <dbname> -Fd -j 8 \
  --exclude-table-data='public.audit_log*' -f ./dump_dir
```

### Export / import CSV nhanh một bảng

```sql
-- Trong psql (chạy phía client, không cần quyền superuser)
\copy schema_name.ten_bang TO 'ten_bang.csv' WITH (FORMAT csv, HEADER)
\copy schema_name.ten_bang FROM 'ten_bang.csv' WITH (FORMAT csv, HEADER)

-- Export theo câu query
\copy (SELECT * FROM orders WHERE created_at >= '2026-01-01') TO 'orders_2026.csv' WITH (FORMAT csv, HEADER)
```

### DB nhỏ: dump ra file SQL thuần

```bash
pg_dump -h <host> -U <user> -d <dbname> --no-owner --no-privileges -f dump.sql
psql -U postgres -d mydb -f dump.sql
```

### Xử lý lỗi thường gặp

| Lỗi                                                        | Nguyên nhân / cách xử lý                                                                                              |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `unsupported version (x.y) in file header`                 | `pg_restore` cũ hơn `pg_dump` đã tạo bản dump → nâng cấp client PostgreSQL ở local                                    |
| `server version mismatch` khi dump                         | `pg_dump` cũ hơn server Aurora → cài client đúng hoặc mới hơn phiên bản server                                        |
| `role "xxx" does not exist`                                | Thiếu `--no-owner` / `--no-privileges`                                                                                |
| `extension "xxx" is not available`                         | Cài extension tương ứng ở máy local trước khi restore                                                                 |
| `out of shared memory` + gợi ý `max_locks_per_transaction` | DB có rất nhiều bảng, `pg_dump` khóa từng bảng → tăng `max_locks_per_transaction` qua parameter group của cluster tạm |
| `too many clients already`                                 | Giảm `-j` hoặc tăng `max_connections`                                                                                 |
| `directory "/data/dump_dir" exists`                        | Thư mục output của `pg_dump -Fd` phải chưa tồn tại → xóa hoặc đổi tên                                                 |
| Restore xong nhưng query rất chậm                          | Chưa chạy `ANALYZE` / `vacuumdb --analyze-in-stages`                                                                  |

## Tài liệu tham khảo

- [pg_dump và định dạng archive](https://www.postgresql.org/docs/current/app-pgdump.html)
- [pg_restore và giới hạn của bộ lọc](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [Kiểm thử phục hồi](restore-testing.md)
