# Tạo dữ liệu thử nghiệm quy mô lớn

!!! abstract "Mục tiêu"

    Tạo dữ liệu giả lập từ hàng trăm nghìn đến hàng triệu dòng trong PostgreSQL để kiểm thử SQL, index, migration, connection pool và transaction đồng thời. Bài viết sử dụng PostgreSQL 18 và mô hình Hotel Channel Manager giả lập.

## 1. Bản chất vấn đề

Một truy vấn nhanh với 100 dòng chưa chắc nhanh với 10 triệu dòng. Khi dữ liệu tăng, planner có thể đổi execution plan, index lớn hơn cache, sort tràn ra đĩa và các transaction cạnh tranh tài nguyên.

Dữ liệu thử nghiệm tốt không chỉ **đủ lớn**, mà còn có phân phối, quan hệ, độ rộng bản ghi và tỷ lệ đọc/ghi gần với production. Không cần sao chép thông tin cá nhân của khách hàng để đạt mục tiêu này.

| Loại kiểm thử | Mục tiêu | Quy mô khởi đầu minh họa |
| --- | --- | ---: |
| Functional test | Kiểm tra nghiệp vụ và constraint | 100–1.000 dòng |
| Integration test | Kiểm tra API, migration | 10.000 dòng |
| Performance test | Đo query latency và index | 1.000.000 dòng |
| Load test | Đo throughput và concurrency | 1–10 triệu dòng |
| Stress test | Tìm giới hạn hệ thống | Tăng dần đến ngưỡng an toàn |

!!! danger "Chỉ thực hiện trên môi trường cô lập"

    Không chạy script sinh dữ liệu, pgbench hoặc thao tác xóa dữ liệu trên production. Sử dụng database riêng, quyền hạn giới hạn, ngân sách tài nguyên và ngưỡng dừng đã thống nhất. Trên Aurora, cả I/O, storage, CPU và backup đều có thể làm tăng chi phí.

## 2. Lựa chọn công cụ

| Phương pháp | Phù hợp nhất | Hạn chế |
| --- | --- | --- |
| `generate_series()` + `INSERT SELECT` | Sinh dữ liệu quan hệ ngay trong PostgreSQL | Cần tự mô hình hóa phân phối |
| `COPY` / `\\copy` | Import dữ liệu CSV lớn | Cần nguồn dữ liệu và kiểm tra định dạng |
| Python Faker + COPY | Tên, địa chỉ, payload đa dạng | Chi phí sinh dữ liệu và truyền mạng |
| `pgbench` | Benchmark SQL đồng thời | Không tự mô phỏng nghiệp vụ ứng dụng |
| Testcontainers | Integration test có thể tái lập | Không thay thế môi trường benchmark đủ lớn |
| k6 / JMeter | Load test qua HTTP API | Cần triển khai ứng dụng và kịch bản |

!!! tip "Giải pháp mặc định"

    Ưu tiên SQL set-based với `generate_series()` cho dữ liệu nghiệp vụ đơn giản. Dùng COPY khi dữ liệu được sinh bên ngoài database. Dùng pgbench để đo database và k6/JMeter để đo toàn bộ API.

```mermaid
flowchart LR
    A[Data model] --> B[Generate synthetic data]
    B --> C[Bulk load]
    C --> D[Build indexes and ANALYZE]
    D --> E[Validate distribution]
    E --> F[Benchmark]
    F --> G[Compare metrics]
```

## 3. Chuẩn bị môi trường

=== "Linux"

    ```bash
    createdb hotel_load_lab
    psql -X -d hotel_load_lab
    ```

=== "Docker"

    ```bash
    docker run -d --name pg-load-lab \
      --env POSTGRES_PASSWORD=local_lab_only \
      --env POSTGRES_DB=hotel_load_lab \
      -p 127.0.0.1:55432:5432 \
      -v pg-load-lab-data:/var/lib/postgresql \
      postgres:18

    docker exec -it pg-load-lab psql -U postgres -d hotel_load_lab
    ```

    Mật khẩu trên chỉ dùng cho lab cục bộ. PostgreSQL 18 official image sử dụng layout volume khác các phiên bản cũ.

Kiểm tra đích kết nối trước khi chạy bất kỳ script nào:

```sql
SELECT current_database(), current_user, version();
```

```text
\conninfo
```

## 4. Thiết kế bộ dữ liệu Hotel Channel Manager

Bộ dữ liệu minh họa gồm 100 khách sạn, 10 loại phòng mỗi khách sạn, 365 ngày tồn kho và số lượng booking có thể điều chỉnh. Mỗi booking là một giao dịch giả lập; dữ liệu tồn kho được sinh độc lập để phục vụ benchmark, không phải sổ cái tồn kho được đối soát với booking.

```mermaid
erDiagram
    PROPERTY ||--o{ ROOM_TYPE : owns
    ROOM_TYPE ||--o{ BOOKING : receives
    ROOM_TYPE ||--o{ INVENTORY : tracks
```

### 4.1. Khởi tạo schema

Lưu thành `01-schema.sql`. Chỉ chạy lần đầu trên database lab trống.

```sql
CREATE SCHEMA load_lab;
SET search_path = load_lab, public;

CREATE TABLE property (
    id integer PRIMARY KEY,
    code text NOT NULL UNIQUE
);

CREATE TABLE room_type (
    property_id integer REFERENCES property(id),
    id integer NOT NULL,
    capacity integer NOT NULL CHECK (capacity > 0),
    PRIMARY KEY (property_id, id)
);

CREATE TABLE booking (
    id bigint PRIMARY KEY,
    property_id integer NOT NULL,
    room_type_id integer NOT NULL,
    check_in date NOT NULL,
    check_out date NOT NULL,
    status text NOT NULL CHECK (status IN ('CONFIRMED','CANCELLED','PENDING')),
    amount numeric(12,2) NOT NULL CHECK (amount >= 0),
    created_at timestamptz NOT NULL,
    FOREIGN KEY (property_id, room_type_id)
        REFERENCES room_type(property_id, id),
    CHECK (check_out > check_in)
);

CREATE TABLE inventory (
    property_id integer NOT NULL,
    room_type_id integer NOT NULL,
    stay_date date NOT NULL,
    total_rooms integer NOT NULL CHECK (total_rooms >= 0),
    available_rooms integer NOT NULL,
    PRIMARY KEY (property_id, room_type_id, stay_date),
    FOREIGN KEY (property_id, room_type_id)
        REFERENCES room_type(property_id, id),
    CHECK (available_rooms BETWEEN 0 AND total_rooms)
);
```

### 4.2. Sinh dữ liệu danh mục và tồn kho

Lưu thành `02-reference.sql`.

```sql
SET search_path = load_lab, public;

INSERT INTO property
SELECT i, 'HOTEL-' || lpad(i::text, 3, '0')
FROM generate_series(1, 100) AS g(i);

INSERT INTO room_type
SELECT p.id, r.id, 20
FROM property p
CROSS JOIN generate_series(1, 10) AS r(id);

INSERT INTO inventory
SELECT r.property_id, r.id,
       DATE '2026-01-01' + d.n,
       r.capacity,
       (r.property_id + r.id + d.n) % (r.capacity + 1)
FROM room_type r
CROSS JOIN generate_series(0, 364) AS d(n);
```

Kết quả dự kiến: 100 property, 1.000 room type và 365.000 inventory.

### 4.3. Sinh booking quy mô lớn theo batch

Lưu thành `03-booking.sql`. Các biến `start_id`, `end_id` được truyền từ psql. Dùng công thức xác định theo ID để có thể tái tạo dữ liệu. Phép nhân dùng bigint và phù hợp với phạm vi ID minh họa (tối đa 10 triệu).

```sql
SET search_path = load_lab, public;

WITH src AS (
    SELECT i,
           CASE WHEN i % 10 < 7
                THEN 1 + ((i / 10 * 17) % 20)::int
                ELSE 21 + ((i / 10 * 19) % 80)::int
           END AS property_id,
           1 + ((i * 37 + i / 13) % 10)::int AS room_type_id,
           DATE '2026-01-01' + ((i * 53 + i / 11) % 365)::int AS check_in,
           1 + ((i * 7 + i / 17) % 5)::int AS nights
    FROM generate_series(:start_id::bigint, :end_id::bigint) AS g(i)
)
INSERT INTO booking
SELECT i, property_id, room_type_id,
       check_in, check_in + nights,
       CASE WHEN (i * 13 + i / 7) % 100 < 10 THEN 'CANCELLED'
            WHEN (i * 13 + i / 7) % 100 < 15 THEN 'PENDING'
            ELSE 'CONFIRMED' END,
       (5000 + (i * 7919 % 25000)) * nights,
       (check_in - (1 + (i % 60)::int))::timestamp AT TIME ZONE 'UTC'
FROM src;
```

!!! info "Data skew và reproducibility"

    Khoảng 70% booking thuộc 20 khách sạn đầu tiên, mô phỏng tenant lớn. Công thức xác định giúp lặp lại benchmark và chia batch mà không phụ thuộc trạng thái random. Phân phối này vẫn mang tính giả lập và có thể tạo tương quan nhân tạo giữa các cột; cần đo histogram và thay bằng phân phối thực tế đã tổng hợp nếu cần.

### 4.4. Chạy script

=== "Bash"

    ```bash
    set -euo pipefail
    export PGDATABASE=hotel_load_lab
    psql -X -v ON_ERROR_STOP=1 -f 01-schema.sql
    psql -X -v ON_ERROR_STOP=1 -f 02-reference.sql

    TOTAL=1000000
    BATCH=100000
    for ((start=1; start<=TOTAL; start+=BATCH)); do
      end=$((start+BATCH-1))
      if ((end>TOTAL)); then end=$TOTAL; fi
      psql -X -v ON_ERROR_STOP=1 -v start_id="$start" \
        -v end_id="$end" -f 03-booking.sql
    done
    ```

=== "PowerShell"

    ```powershell
    $env:PGDATABASE = 'hotel_load_lab'
    foreach ($file in @('01-schema.sql','02-reference.sql')) {
        psql -X -v ON_ERROR_STOP=1 -f $file
        if ($LASTEXITCODE -ne 0) { throw "Failed: $file" }
    }
    $total = 1000000
    $batch = 100000
    for ($start = 1; $start -le $total; $start += $batch) {
        $end = [Math]::Min($start + $batch - 1, $total)
        psql -X -v ON_ERROR_STOP=1 -v "start_id=$start" `
            -v "end_id=$end" -f 03-booking.sql
        if ($LASTEXITCODE -ne 0) { throw "Failed batch $start" }
    }
    ```

Mỗi batch booking là một transaction riêng theo chế độ autocommit mặc định. Nếu lỗi, các batch trước vẫn tồn tại. Kiểm tra `MAX(id)` và số dòng trước khi tiếp tục từ batch chưa hoàn thành; không chạy lại toàn bộ script trên schema đã có dữ liệu.

!!! tip "Kích thước batch"

    100.000 dòng chỉ là baseline. Giảm batch khi WAL, disk, lock hoặc bộ nhớ tăng quá mức. Không giả định batch lớn luôn nhanh hơn.

## 5. Các phương pháp bulk load khác

### 5.1. COPY từ CSV

```sql
-- Trong psql; file nằm trên máy chạy psql
\copy load_lab.booking(id,property_id,room_type_id,check_in,check_out,status,amount,created_at) FROM 'booking.csv' WITH (FORMAT csv, HEADER true)
```

`COPY FROM '/path/file.csv'` đọc file trên server, cần quyền thích hợp. `\copy` đọc file phía client thông qua psql, thích hợp với Aurora hoặc database private qua tunnel. COPY vẫn kiểm tra constraint và chạy trigger phù hợp.

### 5.2. Python streaming CSV

Ví dụ sinh một triệu dòng cho **schema lab chưa có booking**, thay cho bước 4.3. Không giữ toàn bộ dataset trong RAM.

```python
import csv
from datetime import date, timedelta, datetime, timezone
from random import Random

rng = Random(42)
base = date(2026, 1, 1)
with open('booking.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(['id', 'property_id', 'room_type_id', 'check_in',
                     'check_out', 'status', 'amount', 'created_at'])
    for i in range(1, 1_000_001):
        property_id = rng.randint(1, 20) if rng.random() < .7 else rng.randint(21, 100)
        check_in = base + timedelta(days=rng.randrange(365))
        nights = rng.randint(1, 5)
        created = datetime.combine(check_in - timedelta(days=rng.randint(1, 60)),
                                   datetime.min.time(), tzinfo=timezone.utc)
        writer.writerow([i, property_id, rng.randint(1, 10), check_in,
                         check_in + timedelta(days=nights),
                         rng.choices(['CONFIRMED', 'CANCELLED', 'PENDING'], [85, 10, 5])[0],
                         rng.randint(5000, 30000) * nights, created.isoformat()])
```

Độ phức tạp sinh dữ liệu là O(N), bộ nhớ phía Python O(1) theo số dòng; file CSV cần O(N) dung lượng. Với `INSERT SELECT`, executor có thể cần thêm bộ nhớ tùy plan; không khẳng định tổng bộ nhớ database là O(1).

### 5.3. So sánh chiến lược ghi

| Cách ghi | Network round trip | Khuyến nghị |
| --- | --- | --- |
| INSERT từng dòng, mỗi dòng commit | Rất nhiều | Tránh khi nạp dữ liệu lớn |
| JDBC batch / multi-row INSERT | Giảm đáng kể | Khi cần logic ứng dụng |
| INSERT SELECT | Ít, dữ liệu sinh trên server | Dữ liệu tổng hợp bằng SQL |
| COPY | Streaming theo lần nạp | Dữ liệu file hoặc pipeline |

??? example "Tối ưu bulk load cho database lab mới"

    Tạo secondary index sau khi nạp dữ liệu thường hiệu quả hơn duy trì index trong mỗi lần INSERT. Có thể cân nhắc nạp vào staging table rồi validate trước khi chuyển vào bảng đích. Không bỏ constraint trên bảng production đang phục vụ traffic.

    `UNLOGGED` giảm WAL cho dữ liệu bảng nhưng không crash-safe, không được replicate sang standby; chỉ cân nhắc với dữ liệu lab có thể tái tạo. Không tắt `fsync`, `full_page_writes` hoặc thay đổi `wal_level` trên production để tăng tốc test.

## 6. Tạo index và cập nhật statistics

```sql
CREATE INDEX ix_booking_property_checkin
    ON load_lab.booking (property_id, check_in, id);

CREATE INDEX ix_booking_confirmed_property_checkin
    ON load_lab.booking (property_id, check_in)
    INCLUDE (amount)
    WHERE status = 'CONFIRMED';

ANALYZE load_lab.booking;
ANALYZE load_lab.inventory;
```

Hai index phục vụ workload khác nhau; không mặc định cần cả hai trên production. Đo chi phí ghi và kích thước trước khi lựa chọn. Nếu muốn benchmark trước/sau index, chạy baseline trước khi tạo index, giữ nguyên dữ liệu và điều kiện tải.

## 7. Kiểm tra chất lượng dữ liệu

```sql
SELECT count(*) AS booking_count, min(id), max(id)
FROM load_lab.booking;

SELECT status, count(*) FROM load_lab.booking GROUP BY status;

SELECT property_id, count(*) AS bookings
FROM load_lab.booking GROUP BY property_id ORDER BY bookings DESC;

SELECT date_trunc('month', check_in::timestamp)::date AS month,
       count(*) FROM load_lab.booking GROUP BY 1 ORDER BY 1;

SELECT count(*) FILTER (WHERE property_id <= 20) * 100.0
       / NULLIF(count(*), 0) AS hot_tenant_percent
FROM load_lab.booking;

SELECT count(*) AS invalid_inventory
FROM load_lab.inventory
WHERE available_rooms < 0 OR available_rooms > total_rooms;
```

Kỳ vọng `invalid_inventory = 0`, hot tenant khoảng 70%, và booking count đúng quy mô đã chọn. Kiểm tra thêm NULL, duplicate, orphan, phân phối ngày, tương quan cột và các edge case theo nghiệp vụ. Constraint không thay thế kiểm tra đối soát xuyên bảng.

!!! warning "Dữ liệu lớn nhưng không thực tế"

    Dữ liệu phân phối đều dễ che giấu hot tenant và lock contention. Dữ liệu chỉ gồm cột số nhỏ cũng không đại diện cho bảng có JSONB, text lớn hoặc TOAST. Nếu production có những đặc điểm này, bổ sung payload giả lập với kích thước và tỷ lệ NULL tương ứng; không sao chép PII.

## 8. Dung lượng và giám sát quá trình load

```sql
SELECT pg_size_pretty(pg_database_size(current_database())) AS db_size;

SELECT pg_size_pretty(pg_table_size('load_lab.booking')) AS table_size,
       pg_size_pretty(pg_indexes_size('load_lab.booking')) AS index_size,
       pg_size_pretty(pg_total_relation_size('load_lab.booking')) AS total_size;

SELECT pid, relid::regclass, command, bytes_processed, tuples_processed
FROM pg_stat_progress_copy;

SELECT pid, relid::regclass, phase, blocks_done, blocks_total
FROM pg_stat_progress_create_index;

SELECT wal_bytes, wal_records FROM pg_stat_wal;
```

`pg_stat_progress_copy` chỉ hiển thị COPY đang chạy, không phải tiến độ INSERT SELECT. WAL statistics là tích lũy toàn instance; lấy chênh lệch giữa hai thời điểm và lưu ý hoạt động khác.

Ước tính sơ bộ: nếu pilot 100.000 dòng booking sau khi tạo index chiếm 25 MiB, 1 triệu dòng có thể khoảng 250 MiB và 10 triệu khoảng 2.500 MiB, **chỉ là phép ngoại suy minh họa**, chưa gồm WAL, temp files, backup và bloat. Đo lại ở mỗi quy mô.

Theo dõi CPU, available memory, IOPS, throughput, free storage, WAL generation, replication lag và lock waits. Với Aurora, theo dõi thêm database load, VolumeReadIOPs, VolumeWriteIOPs và VolumeBytesUsed; chọn ngưỡng theo ngân sách và baseline môi trường.

## 9. Benchmark truy vấn

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, check_in, amount
FROM load_lab.booking
WHERE property_id = 1
  AND check_in >= DATE '2026-06-01'
  AND check_in < DATE '2026-07-01'
ORDER BY check_in, id
LIMIT 100;
```

Đọc actual rows, estimated rows, loops, buffer hits/reads, sort method và execution time. Lặp lại với tenant nhỏ và truy vấn báo cáo nhiều dòng. `EXPLAIN ANALYZE` thực thi câu lệnh thật; không dùng tùy tiện với DML trên production.

## 10. Benchmark đồng thời bằng pgbench

Không cần `pgbench -i` khi chạy custom script trên các bảng lab đã khởi tạo. `-i` tạo lại các bảng chuẩn pgbench và có thể xóa các bảng pgbench cũ.

### 10.1. Read workload

Lưu thành `read-booking.sql`:

```sql
\set property_id random(1, 100)
\set day_offset random(0, 334)
SELECT id, check_in, amount
FROM load_lab.booking
WHERE property_id = :property_id
  AND check_in >= DATE '2026-01-01' + :day_offset
  AND check_in < DATE '2026-01-01' + :day_offset + 30
ORDER BY check_in, id
LIMIT 100;
```

### 10.2. Write workload

Lưu thành `write-inventory.sql`:

```sql
\set property_id random(1, 20)
\set room_type_id random(1, 10)
\set day_offset random(0, 364)
BEGIN;
UPDATE load_lab.inventory
SET available_rooms = CASE WHEN available_rooms = 0
                           THEN total_rooms ELSE available_rooms - 1 END
WHERE property_id = :property_id
  AND room_type_id = :room_type_id
  AND stay_date = DATE '2026-01-01' + :day_offset;
COMMIT;
```

Đây là workload ghi tổng hợp có vòng lặp tồn kho, không phải logic đặt phòng. Để kiểm tra overbooking, dùng atomic conditional UPDATE và kiểm tra affected rows trong một test riêng.

### 10.3. Chạy mixed workload

```bash
pgbench -n -c 10 -j 2 -T 60 -P 10 \
  -f read-booking.sql@8 -f write-inventory.sql@2 \
  -M prepared -r hotel_load_lab
```

| Tham số | Ý nghĩa |
| --- | --- |
| `-n` | Không VACUUM các bảng chuẩn pgbench trước test |
| `-c 10` | 10 client đồng thời |
| `-j 2` | 2 worker thread phía pgbench |
| `-T 60` | Thời gian test 60 giây |
| `-P 10` | Báo tiến độ mỗi 10 giây |
| `-f ...@8` | Trọng số chọn script; ở đây 80% đọc, 20% ghi theo lượt chọn |
| `-M prepared` | Sử dụng prepared protocol |
| `-r` | Báo latency trung bình từng statement |

Để mô phỏng hot row, tạo script riêng giới hạn ngày và room type. Tăng client từ 5, 10, 20, 40 theo khả năng môi trường; không vượt ngân sách connection. Dừng khi latency, lỗi hoặc tài nguyên vượt ngưỡng đã định.

!!! tip "Đo latency percentile"

    Chạy với `-l` để ghi transaction log và tính p95/p99 bằng công cụ phân tích phù hợp. TPS và latency trung bình không đủ phản ánh tail latency. Log benchmark cũng chiếm dung lượng; giới hạn thời gian và kiểm tra ổ đĩa.

## 11. Phương pháp benchmark có thể tái lập

1. Ghi lại version, instance type, cấu hình PostgreSQL, schema, index và số dòng.
2. Chạy pilot, cập nhật statistics và kiểm tra dữ liệu.
3. Warm-up riêng, không gộp kết quả warm-up vào số liệu đo chính thức.
4. Chạy baseline nhiều lần với cùng workload và concurrency.
5. Thay đổi một yếu tố, ví dụ một index, rồi chạy lại.
6. Reset dữ liệu ghi giữa các lượt nếu cần so sánh công bằng; phân biệt warm cache và cold cache. Không xóa cache hệ điều hành trên production.
7. So sánh TPS, p50/p95/p99, tỷ lệ lỗi, CPU, I/O, WAL và lock wait.

| Metric | Baseline | Sau tối ưu |
| --- | --- | --- |
| TPS | Điền kết quả đo | Điền kết quả đo |
| p95 latency | — | — |
| p99 latency | — | — |
| Error rate | — | — |
| CPU / I/O | — | — |

Không có số liệu benchmark thực nghiệm trong bài này. Kết quả phụ thuộc hardware, cache, dữ liệu, connection pool và workload.

## 12. Dọn dẹp môi trường

!!! danger "Xóa dữ liệu lab"

    Chỉ thực hiện sau khi xác nhận đúng database và không còn cần dữ liệu. `CASCADE` có thể xóa các đối tượng phụ thuộc ngoài schema.

```sql
SELECT current_database(), current_user;
```

Với database lab chuyên dụng, ngắt kết nối đến database đó rồi dùng `dropdb hotel_load_lab` từ terminal sau khi kiểm tra host và quyền. Với Docker, `docker stop pg-load-lab` dừng container nhưng giữ volume; chỉ xóa volume khi thực sự muốn mất dữ liệu lab.

## 13. Production readiness checklist

- [ ] Database lab cô lập, không chứa PII.
- [ ] Quy mô và phân phối dữ liệu đại diện cho workload.
- [ ] Constraint, quan hệ và edge case đã được kiểm tra.
- [ ] Có pilot và dự toán disk/WAL trước khi tăng quy mô.
- [ ] Batch có cơ chế phát hiện lỗi và resume.
- [ ] Statistics được cập nhật sau bulk load.
- [ ] Benchmark có warm-up, baseline và nhiều lần lặp.
- [ ] Có p95/p99, TPS, error rate và metrics tài nguyên.
- [ ] Có giới hạn concurrency, thời gian và chi phí.
- [ ] Có kế hoạch dọn dẹp dữ liệu thử nghiệm.

## 14. Cấu hình Material for MkDocs

Gộp các extension sau vào `mkdocs.yml` hiện tại; không tạo khóa `markdown_extensions` trùng lặp. Admonition và nội dung tab phải thụt 4 dấu cách; code fence bên trong cũng cần thụt tương ứng.

```yaml
markdown_extensions:
  - admonition
  - tables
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

## 15. Tài liệu tham khảo

- [PostgreSQL 18 — Set Returning Functions](https://www.postgresql.org/docs/18/functions-srf.html)
- [PostgreSQL 18 — Populating a Database](https://www.postgresql.org/docs/18/populate.html)
- [PostgreSQL 18 — COPY](https://www.postgresql.org/docs/18/sql-copy.html)
- [PostgreSQL 18 — pgbench](https://www.postgresql.org/docs/18/pgbench.html)
- [PostgreSQL 18 — Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html)
- [PostgreSQL 18 — Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
- [PostgreSQL 18 — CREATE TABLE](https://www.postgresql.org/docs/18/sql-createtable.html)
- [Material for MkDocs — Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
- [Material for MkDocs — Content Tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)
- [Material for MkDocs — Diagrams](https://squidfunk.github.io/mkdocs-material/reference/diagrams/)

!!! success "Ghi nhớ"

    Dữ liệu lớn chỉ là điều kiện cần. Phân phối dữ liệu thực tế, tính tái lập, workload đại diện và phép đo khách quan mới quyết định chất lượng của performance test.

