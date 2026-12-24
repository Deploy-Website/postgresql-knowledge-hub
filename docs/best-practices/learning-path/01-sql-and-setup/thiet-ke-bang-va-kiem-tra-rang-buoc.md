# Thiết kế bảng và kiểm tra ràng buộc — Best Practices

!!! abstract "Mục tiêu"

    Thiết kế bảng PostgreSQL không chỉ là chọn cột và kiểu dữ liệu. Mục tiêu là bảo vệ tính toàn vẹn dữ liệu ngay tại database, hỗ trợ truy vấn hiệu quả và cho phép thay đổi schema an toàn khi hệ thống đang vận hành.

    Bài viết sử dụng PostgreSQL 18 và ví dụ Hotel Channel Manager. Phần lớn ví dụ cũng áp dụng cho PostgreSQL 15–17; các điểm khác biệt phiên bản được ghi chú.

## 1. Tư duy thiết kế bảng

Một hệ thống đặt phòng phải đảm bảo booking thuộc đúng khách sạn, số phòng không âm, ngày trả phòng sau ngày nhận phòng và một booking từ PMS không được nhập hai lần. Nếu chỉ kiểm tra trong Java, một batch job hoặc SQL script có thể bỏ qua toàn bộ quy tắc đó.

```mermaid
flowchart TD
    A[API / Spring Boot] --> D[PostgreSQL]
    B[AWS Batch / PMS Sync] --> D
    C[SQL Migration] --> D
    D --> E{Constraints}
    E -->|Hợp lệ| F[Lưu dữ liệu]
    E -->|Vi phạm| G[Từ chối ghi]
```

| Lớp | Trách nhiệm |
| --- | --- |
| API / Bean Validation | Kiểm tra đầu vào, phản hồi thân thiện |
| Service | Quy tắc nghiệp vụ, phân quyền, orchestration |
| Database | Invariant dữ liệu, quan hệ, uniqueness, concurrency |

!!! tip "Defense in depth"

    Validation ở application và constraint ở database bổ sung cho nhau. Không bỏ constraint chỉ vì ứng dụng đã kiểm tra dữ liệu.

## 2. Quy trình thiết kế schema

1. Xác định entity, vòng đời và quan hệ.
2. Xác định phạm vi tenant và business key.
3. Chọn primary key, kiểu dữ liệu và nullability.
4. Chuẩn hóa dữ liệu, thông thường hướng đến 3NF.
5. Khai báo invariant bằng constraint phù hợp.
6. Thiết kế index theo truy vấn thực tế.
7. Kiểm thử dữ liệu sai, concurrency và migration.

### 2.1 Chuẩn hóa và denormalization

Không lưu tên khách sạn lặp lại trong mọi bản ghi tồn kho nếu có thể tham chiếu `property_id`. Tuy nhiên, giá phòng tại thời điểm booking là dữ liệu lịch sử cần lưu riêng, không nên tính lại từ giá hiện hành.

Denormalization có chủ đích phù hợp với bảng tổng hợp báo cáo hoặc read model; phải xác định cách cập nhật và khôi phục khi dữ liệu lệch.

### 2.2 Quy ước đặt tên

| Đối tượng | Quy ước | Ví dụ |
| --- | --- | --- |
| Table | snake_case, nhất quán số ít hoặc số nhiều | `booking` |
| Primary key | `pk_<table>` | `pk_booking` |
| Foreign key | `fk_<table>_<purpose>` | `fk_booking_room_type` |
| Unique | `uq_<table>_<purpose>` | `uq_booking_external` |
| Check | `ck_<table>_<rule>` | `ck_booking_dates` |
| Index | `ix_<table>_<purpose>` | `ix_booking_room_type` |

Tránh identifier cần dấu ngoặc kép, từ khóa SQL và tên quá dài (giới hạn mặc định PostgreSQL là 63 byte). Đặt tên constraint ổn định để dễ xử lý lỗi trong ứng dụng.

## 3. Chọn kiểu dữ liệu

| Dữ liệu | Kiểu đề xuất | Lưu ý |
| --- | --- | --- |
| ID nội bộ | `bigint GENERATED ALWAYS AS IDENTITY` | Nhỏ gọn, sequence có thể có khoảng trống |
| ID phân tán | `uuid` | PostgreSQL 18 có `uuidv7()`; không dùng ID làm cơ chế phân quyền |
| Tiền | `numeric(p,s)` hoặc `bigint` theo minor unit | Không dùng floating-point cho số tiền chính xác |
| Ngày lưu trú | `date` | Ngày nghiệp vụ tại khách sạn |
| Thời điểm đồng bộ | `timestamptz` | Biểu diễn thời điểm tuyệt đối; không giữ tên múi giờ ban đầu |
| Múi giờ cơ sở | `text` | Lưu tên IANA như `Asia/Tokyo` |
| Chuỗi | `text` | Dùng `varchar(n)` khi giới hạn độ dài là nghiệp vụ |
| Số lượng | `integer` | Kèm CHECK theo miền hợp lệ |
| Trạng thái | `text` + CHECK hoặc bảng danh mục | ENUM thích hợp với tập giá trị tương đối ổn định |
| Payload PMS | `jsonb` | Không thay thế các cột quan hệ cần constraint |

=== "Khóa số"

    ```sql
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY
    ```

=== "UUID"

    ```sql
    id uuid DEFAULT uuidv7() PRIMARY KEY
    ```

    `uuidv7()` được tích hợp từ PostgreSQL 18. Với phiên bản cũ có thể dùng `gen_random_uuid()` nếu phù hợp.

!!! warning "DEFAULT không phải constraint"

    `DEFAULT now()` chỉ áp dụng khi bỏ qua cột hoặc yêu cầu DEFAULT. Nó không ngăn NULL nếu thiếu NOT NULL, cũng không tự cập nhật `updated_at` khi UPDATE.

## 4. Lab: Hotel Channel Manager

Chạy trên database thử nghiệm. Schema sử dụng tenant chung theo `property_id`, không phải schema riêng cho mỗi khách sạn.

```sql
CREATE SCHEMA hotel_lab;

CREATE TABLE hotel_lab.property (
    id bigint GENERATED ALWAYS AS IDENTITY,
    code text NOT NULL,
    name text NOT NULL,
    timezone text NOT NULL DEFAULT 'Asia/Tokyo',
    CONSTRAINT pk_property PRIMARY KEY (id),
    CONSTRAINT uq_property_code UNIQUE (code),
    CONSTRAINT ck_property_code CHECK (btrim(code) <> '')
);

CREATE TABLE hotel_lab.room_type (
    id bigint GENERATED ALWAYS AS IDENTITY,
    property_id bigint NOT NULL,
    code text NOT NULL,
    capacity integer NOT NULL,
    CONSTRAINT pk_room_type PRIMARY KEY (id),
    CONSTRAINT uq_room_type_property_id UNIQUE (property_id, id),
    CONSTRAINT uq_room_type_code UNIQUE (property_id, code),
    CONSTRAINT fk_room_type_property FOREIGN KEY (property_id)
        REFERENCES hotel_lab.property (id) ON DELETE RESTRICT,
    CONSTRAINT ck_room_type_capacity CHECK (capacity > 0)
);

CREATE TABLE hotel_lab.booking (
    id bigint GENERATED ALWAYS AS IDENTITY,
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    source_system text NOT NULL,
    external_booking_id text NOT NULL,
    check_in date NOT NULL,
    check_out date NOT NULL,
    status text NOT NULL DEFAULT 'confirmed',
    total_amount numeric(14,2) NOT NULL,
    currency text NOT NULL DEFAULT 'JPY',
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT pk_booking PRIMARY KEY (id),
    CONSTRAINT fk_booking_room_type
        FOREIGN KEY (property_id, room_type_id)
        REFERENCES hotel_lab.room_type (property_id, id)
        ON DELETE RESTRICT,
    CONSTRAINT uq_booking_external
        UNIQUE (property_id, source_system, external_booking_id),
    CONSTRAINT ck_booking_dates CHECK (check_out > check_in),
    CONSTRAINT ck_booking_amount CHECK (
        total_amount >= 0 AND total_amount <> 'NaN'::numeric
    ),
    CONSTRAINT ck_booking_currency CHECK (currency ~ '^[A-Z]{3}$'),
    CONSTRAINT ck_booking_status CHECK (
        status IN ('confirmed', 'cancelled', 'checked_in', 'checked_out')
    )
);

CREATE INDEX ix_booking_room_type
    ON hotel_lab.booking (property_id, room_type_id);

CREATE TABLE hotel_lab.inventory (
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    total_rooms integer NOT NULL,
    available_rooms integer NOT NULL,
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT pk_inventory PRIMARY KEY
        (property_id, room_type_id, stay_date),
    CONSTRAINT fk_inventory_room_type FOREIGN KEY
        (property_id, room_type_id)
        REFERENCES hotel_lab.room_type (property_id, id),
    CONSTRAINT ck_inventory_quantity CHECK (
        total_rooms >= 0 AND available_rooms BETWEEN 0 AND total_rooms
    )
);
```

```mermaid
erDiagram
    PROPERTY ||--o{ ROOM_TYPE : owns
    ROOM_TYPE ||--o{ BOOKING : receives
    ROOM_TYPE ||--o{ INVENTORY : tracks
```

!!! info "Giả định nghiệp vụ"

    Mỗi booking minh họa thuộc một loại phòng; hệ thống có booking nhiều loại phòng nên tách booking header và booking item. Kiểu tiền giả định tối đa hai chữ số thập phân; cần điều chỉnh theo currency và quy tắc kế toán thực tế. Regex currency chỉ kiểm tra hình thức, không xác minh mã ISO hợp lệ. Hệ thống không cho phép overbooking trong ví dụ inventory.

## 5. Các loại constraint và best practice

| Constraint | Vai trò | Index tự sinh |
| --- | --- | --- |
| NOT NULL | Bắt buộc có giá trị | Không |
| CHECK | Điều kiện trên dòng | Không |
| PRIMARY KEY | Định danh duy nhất | Unique B-tree |
| UNIQUE | Business key duy nhất | Unique B-tree |
| FOREIGN KEY | Toàn vẹn tham chiếu | Không trên bảng con |
| EXCLUDE | Ngăn xung đột theo toán tử | Có, theo access method |

### 5.1 NOT NULL và CHECK

CHECK chấp nhận biểu thức TRUE hoặc UNKNOWN (NULL), chỉ từ chối FALSE. Do đó phải kết hợp NOT NULL khi dữ liệu bắt buộc.

=== "Sai nếu số lượng bắt buộc"

    ```sql
    available_rooms integer CHECK (available_rooms >= 0)
    ```

=== "Đúng"

    ```sql
    available_rooms integer NOT NULL CHECK (available_rooms >= 0)
    ```

Không dùng CHECK để truy vấn bảng khác, tính SUM toàn bảng hoặc áp đặt điều kiện phụ thuộc thời gian hiện tại như `check_in >= CURRENT_DATE`. Dữ liệu có thể thay đổi tính hợp lệ theo thời gian mà không có UPDATE. Dùng FK, UNIQUE, EXCLUDE hoặc cơ chế transaction phù hợp. CHECK dựa vào hàm cần giữ ngữ nghĩa ổn định; sửa hàm có thể đòi hỏi kiểm tra lại dữ liệu.

### 5.2 Primary key và business key

Surrogate key giúp quan hệ ổn định; business key ngăn trùng dữ liệu nghiệp vụ. Identity không tự đảm bảo uniqueness nếu không khai báo PK/UNIQUE.

`UNIQUE (property_id, source_system, external_booking_id)` chống nhập trùng từ PMS kể cả khi nhiều worker ghi đồng thời. Nếu PMS tái sử dụng ID hoặc phạm vi ID khác, điều chỉnh business key theo contract tích hợp.

### 5.3 UNIQUE và NULL

Mặc định UNIQUE cho phép nhiều NULL. Từ PostgreSQL 15 có thể dùng:

```sql
CREATE TABLE hotel_lab.integration_slot (
    property_id bigint NOT NULL REFERENCES hotel_lab.property(id),
    channel_code text,
    CONSTRAINT uq_integration_slot UNIQUE NULLS NOT DISTINCT
        (property_id, channel_code)
);
```

Mỗi property chỉ có tối đa một dòng channel_code NULL. Chỉ chọn khi NULL thực sự biểu thị cùng một giá trị nghiệp vụ.

### 5.4 Partial unique index và soft delete

```sql
CREATE TABLE hotel_lab.channel_mapping (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL REFERENCES hotel_lab.property(id),
    channel_code text NOT NULL,
    external_code text NOT NULL,
    deleted_at timestamptz
);

CREATE UNIQUE INDEX uq_channel_mapping_active
    ON hotel_lab.channel_mapping (property_id, channel_code, external_code)
    WHERE deleted_at IS NULL;
```

Chỉ bản ghi active phải duy nhất. Khi khôi phục bản ghi soft-delete có thể xảy ra lỗi uniqueness; partial unique index không phải đích FK hợp lệ và không được gắn thành UNIQUE constraint thông thường bằng USING INDEX.

### 5.5 Foreign key và multi-tenancy

FK đơn `room_type_id` chỉ chứng minh loại phòng tồn tại. FK ghép `(property_id, room_type_id)` còn chứng minh nó thuộc đúng khách sạn. Các cột FK trong lab đều NOT NULL để tránh bỏ qua kiểm tra theo MATCH SIMPLE mặc định.

| ON DELETE | Khi dùng |
| --- | --- |
| NO ACTION (mặc định) | Không cho xóa khi còn tham chiếu; có thể trì hoãn nếu constraint deferrable |
| RESTRICT | Từ chối thao tác xóa ngay, không trì hoãn |
| CASCADE | Dữ liệu con thực sự phụ thuộc vòng đời cha |
| SET NULL | Quan hệ tùy chọn, cột phải cho phép NULL hoặc chỉ định tập cột phù hợp |
| SET DEFAULT | Có default hợp lệ thỏa FK |

!!! danger "Không lạm dụng CASCADE"

    Xóa property không nên kéo theo mất booking, thanh toán hoặc dữ liệu audit nếu nghiệp vụ cần lưu lịch sử. Xóa hàng loạt có thể giữ lock lâu và sinh nhiều WAL.

PostgreSQL không tự tạo index cho cột FK bảng con. Tạo index theo nhu cầu join và thao tác trên bảng cha; kiểm tra index hiện có trước khi tạo. FK bảo vệ quan hệ, không thay thế authorization hoặc Row Level Security.

### 5.6 EXCLUSION — ngăn đặt trùng phòng vật lý

Với hệ thống có gán phòng vật lý, hai booking active không được chồng lấn khoảng lưu trú của cùng phòng. Không áp dụng constraint này trực tiếp lên room type vì một loại phòng có nhiều phòng vật lý.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE hotel_lab.physical_room (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL REFERENCES hotel_lab.property(id),
    room_number text NOT NULL,
    UNIQUE (property_id, room_number)
);

CREATE TABLE hotel_lab.room_allocation (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id bigint NOT NULL REFERENCES hotel_lab.physical_room(id),
    check_in date NOT NULL,
    check_out date NOT NULL,
    cancelled_at timestamptz,
    CONSTRAINT ck_room_allocation_dates CHECK (check_out > check_in),
    CONSTRAINT ex_room_allocation_overlap EXCLUDE USING gist (
        room_id WITH =,
        daterange(check_in, check_out, '[)') WITH &&
    ) WHERE (cancelled_at IS NULL)
);
```

Khoảng `[)` bao gồm ngày check-in, không gồm ngày check-out. Booking tiếp theo được phép bắt đầu đúng ngày trả phòng. `btree_gist` cần có sẵn và quyền cài extension; kiểm tra hỗ trợ trên managed database. Mô hình độc lập này chưa liên kết allocation với booking; production cần bổ sung quan hệ phù hợp.

### 5.7 DEFERRABLE

Dùng cho trường hợp đặc biệt cần tạm vi phạm FK/UNIQUE/PK/EXCLUDE trong một transaction rồi khôi phục tính hợp lệ trước commit. Không áp dụng cho CHECK hoặc NOT NULL. Không mặc định bật cho mọi constraint; unique constraint deferrable không dùng làm arbiter của ON CONFLICT.

## 6. Concurrency và idempotency

=== "Không an toàn"

    ```sql
    SELECT available_rooms FROM hotel_lab.inventory
    WHERE property_id = 1 AND room_type_id = 1
      AND stay_date = DATE '2027-01-01';
    -- Application kiểm tra rồi UPDATE bằng giá trị đã đọc.
    ```

    Hai worker có thể đọc cùng giá trị và cùng nghĩ còn phòng.

=== "Atomic conditional UPDATE"

    ```sql
    UPDATE hotel_lab.inventory
    SET available_rooms = available_rooms - 1,
        updated_at = now()
    WHERE property_id = 1 AND room_type_id = 1
      AND stay_date = DATE '2027-01-01'
      AND available_rooms >= 1
    RETURNING available_rooms;
    ```

    Nếu không trả dòng, không được coi là đã giữ phòng. Với READ COMMITTED, PostgreSQL kiểm tra lại điều kiện trên phiên bản dòng mới sau khi chờ concurrent UPDATE.

Đặt thao tác trừ tồn kho và ghi booking trong cùng transaction; booking nhiều ngày phải kiểm tra đủ số dòng cập nhật, rollback nếu thiếu, khóa các ngày theo thứ tự nhất quán và xử lý deadlock/retry. Khi đồng bộ PMS, cần version hoặc timestamp có quy tắc so sánh rõ ràng để event cũ không ghi đè event mới.

```sql
INSERT INTO hotel_lab.booking (
    property_id, room_type_id, source_system, external_booking_id,
    check_in, check_out, total_amount
) VALUES (1, 1, 'PMS_A', 'B001', '2027-01-01', '2027-01-03', 20000)
ON CONFLICT ON CONSTRAINT uq_booking_external DO NOTHING
RETURNING id;
```

Đây là insert idempotent, không phải chiến lược cập nhật đầy đủ. Nếu không trả dòng, kiểm tra bản ghi hiện hữu và xử lý theo nghiệp vụ; không trừ tồn kho lần nữa.

## 7. Kiểm tra constraint và dữ liệu hiện có

### 7.1 psql

```text
\d+ hotel_lab.booking
\di+ hotel_lab.*
```

### 7.2 System catalog

```sql
SELECT n.nspname AS schema_name,
       t.relname AS table_name,
       c.conname,
       c.contype,
       c.convalidated,
       c.condeferrable,
       pg_get_constraintdef(c.oid) AS definition
FROM pg_constraint c
JOIN pg_class t ON t.oid = c.conrelid
JOIN pg_namespace n ON n.oid = t.relnamespace
WHERE n.nspname = 'hotel_lab'
ORDER BY t.relname, c.conname;
```

`contype`: p = primary key, u = unique, f = foreign key, c = check, x = exclusion, n = not-null (table NOT NULL được lưu trong pg_constraint từ PostgreSQL 18). Với phiên bản cũ, kiểm tra NOT NULL qua information_schema.columns hoặc pg_attribute.attnotnull.

```sql
SELECT table_name, column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'hotel_lab'
ORDER BY table_name, ordinal_position;
```

### 7.3 Tìm dữ liệu sai trước migration

```sql
-- Duplicate business key
SELECT property_id, source_system, external_booking_id, count(*)
FROM hotel_lab.booking
GROUP BY property_id, source_system, external_booking_id
HAVING count(*) > 1;

-- Orphan hoặc tham chiếu chéo tenant
SELECT b.id
FROM hotel_lab.booking b
WHERE NOT EXISTS (
    SELECT 1 FROM hotel_lab.room_type r
    WHERE r.property_id = b.property_id AND r.id = b.room_type_id
);

-- CHECK/NOT NULL violation
SELECT id FROM hotel_lab.booking
WHERE check_in IS NULL OR check_out IS NULL OR check_out <= check_in;
```

Các truy vấn trên không thay thế validation thực sự; dữ liệu có thể thay đổi giữa thời điểm kiểm tra và thời điểm thêm constraint. Chạy trên bảng legacy tương ứng trước migration, không kỳ vọng có lỗi trên lab đã bật constraint.

## 8. Migration an toàn trên production

```mermaid
flowchart TD
    A[Audit dữ liệu và lock] --> B[Deploy app tương thích]
    B --> C[Thêm constraint / index theo giai đoạn]
    C --> D[Backfill và xử lý vi phạm]
    D --> E[Validate]
    E --> F[Theo dõi và hoàn tất migration]
```

### 8.1 CHECK và FK với NOT VALID

Ví dụ thêm yêu cầu external ID không rỗng cho bảng booking đang hoạt động:

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE hotel_lab.booking
    ADD CONSTRAINT ck_booking_external_nonblank
    CHECK (btrim(external_booking_id) <> '') NOT VALID;
COMMIT;
```

Sau khi xử lý các bản ghi legacy sai:

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
SET LOCAL statement_timeout = '30min';
ALTER TABLE hotel_lab.booking
    VALIDATE CONSTRAINT ck_booking_external_nonblank;
COMMIT;
```

NOT VALID bỏ qua quét dữ liệu cũ ở bước thêm constraint nhưng vẫn kiểm tra dữ liệu ghi mới/cập nhật theo constraint. VALIDATE quét bảng với lock SHARE UPDATE EXCLUSIVE; FK validation còn lấy lock trên bảng tham chiếu. Bước thêm CHECK vẫn cần ACCESS EXCLUSIVE; thêm FK thường cần SHARE ROW EXCLUSIVE trên cả hai bảng. Không đồng nghĩa zero downtime.

### 8.2 Thêm NOT NULL theo giai đoạn

Ví dụ bảng legacy có cột nullable cần chuyển sang bắt buộc. Trên PostgreSQL 12+ có thể dùng CHECK đã validate để tránh quét lại bảng khi SET NOT NULL:

```sql
ALTER TABLE hotel_lab.channel_mapping
    ADD CONSTRAINT ck_mapping_external_nn
    CHECK (external_code IS NOT NULL) NOT VALID;
ALTER TABLE hotel_lab.channel_mapping
    VALIDATE CONSTRAINT ck_mapping_external_nn;
ALTER TABLE hotel_lab.channel_mapping
    ALTER COLUMN external_code SET NOT NULL;
ALTER TABLE hotel_lab.channel_mapping
    DROP CONSTRAINT ck_mapping_external_nn;
```

Trong lab cột đã NOT NULL nên ví dụ chỉ minh họa quy trình. Trên PostgreSQL 18 còn hỗ trợ NOT NULL NOT VALID theo cú pháp constraint của phiên bản này. SET NOT NULL vẫn có thể cần lock mạnh. Không drop CHECK trong cùng lệnh SET NOT NULL nếu muốn dùng CHECK làm bằng chứng.

### 8.3 UNIQUE với CREATE INDEX CONCURRENTLY

UNIQUE/PK không dùng quy trình NOT VALID như CHECK. Ví dụ thêm uniqueness cho tên property nếu nghiệp vụ yêu cầu (không phải mặc định khuyến nghị):

```sql
-- Chạy ngoài transaction block, sau khi kiểm tra duplicate.
CREATE UNIQUE INDEX CONCURRENTLY uq_property_name
    ON hotel_lab.property (name);
```

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE hotel_lab.property
    ADD CONSTRAINT uq_property_name UNIQUE USING INDEX uq_property_name;
COMMIT;
```

Index phải phù hợp để gắn constraint (unique B-tree, không partial, không expression, ordering mặc định). CREATE INDEX CONCURRENTLY không chặn ghi thông thường như tạo index chuẩn, nhưng có thêm chi phí quét, chờ transaction và có thể thất bại để lại invalid index. Không chạy trong transaction tự động của Flyway/Liquibase; cấu hình migration tương ứng. Bước attach vẫn cần lock mạnh ngắn hạn.

```sql
SELECT indexrelid::regclass AS index_name, indisvalid, indisready
FROM pg_index
WHERE indrelid = 'hotel_lab.property'::regclass;
```

!!! warning "Giới hạn và rollback"

    Các ví dụ migration là trên bảng thường, không phải bảng partitioned. Không drop index lỗi một cách mù quáng; xác minh dependency, trạng thái và tải hệ thống trước khi xử lý. Rollback DDL không khôi phục dữ liệu đã bị xóa hoặc chuyển đổi mất thông tin. Chuẩn bị backup/PITR và kiểm thử restore.

## 9. Kiểm thử thực hành

### 9.1 Dữ liệu mẫu

Chạy một lần trên schema vừa tạo:

```sql
INSERT INTO hotel_lab.property (code, name)
VALUES ('TOKYO', 'Tokyo Hotel'), ('OSAKA', 'Osaka Hotel');
INSERT INTO hotel_lab.room_type (property_id, code, capacity)
VALUES (1, 'DOUBLE', 2), (2, 'DOUBLE', 2);
INSERT INTO hotel_lab.inventory VALUES
    (1, 1, '2027-01-01', 10, 5, now());
INSERT INTO hotel_lab.booking (
    property_id, room_type_id, source_system, external_booking_id,
    check_in, check_out, total_amount
) VALUES (1, 1, 'PMS_A', 'B001', '2027-01-01', '2027-01-03', 20000);
```

Mỗi test sau chạy riêng, kết quả mong đợi là lỗi. Nếu dùng transaction, rollback sau lỗi; không đưa cả nhóm vào script ON_ERROR_STOP rồi kỳ vọng chạy hết.

??? example "Test 1 — CHECK: tồn kho âm"

    ```sql
    UPDATE hotel_lab.inventory SET available_rooms = -1
    WHERE property_id = 1 AND room_type_id = 1;
    ```

    SQLSTATE `23514`.

??? example "Test 2 — FK: tham chiếu chéo khách sạn"

    ```sql
    UPDATE hotel_lab.booking SET room_type_id = 2 WHERE id = 1;
    ```

    SQLSTATE `23503`.

??? example "Test 3 — UNIQUE: booking PMS trùng"

    ```sql
    INSERT INTO hotel_lab.booking (
        property_id, room_type_id, source_system, external_booking_id,
        check_in, check_out, total_amount
    ) VALUES (1, 1, 'PMS_A', 'B001', '2027-01-01', '2027-01-03', 20000);
    ```

    SQLSTATE `23505`.

??? example "Test 4 — NOT NULL và ngày sai"

    ```sql
    UPDATE hotel_lab.booking SET check_in = NULL WHERE id = 1;
    ```

    SQLSTATE `23502`.

    ```sql
    UPDATE hotel_lab.booking SET check_out = check_in WHERE id = 1;
    ```

    SQLSTATE `23514`.

??? example "Test 5 — EXCLUDE: phòng bị trùng lịch"

    ```sql
    INSERT INTO hotel_lab.physical_room (property_id, room_number)
    VALUES (1, '101');
    INSERT INTO hotel_lab.room_allocation (room_id, check_in, check_out)
    VALUES (1, '2027-01-01', '2027-01-03');
    -- Hợp lệ: khoảng liền kề
    INSERT INTO hotel_lab.room_allocation (room_id, check_in, check_out)
    VALUES (1, '2027-01-03', '2027-01-04');
    -- Bị từ chối: khoảng chồng lấn
    INSERT INTO hotel_lab.room_allocation (room_id, check_in, check_out)
    VALUES (1, '2027-01-02', '2027-01-04');
    ```

    Lệnh cuối có SQLSTATE `23P01`.

### 9.2 Test concurrency bằng hai psql session

Đặt tồn kho về 1 trên lab trước khi bắt đầu. Session A chạy BEGIN và atomic UPDATE ở mục 6, chưa commit. Session B chạy cùng UPDATE, sẽ chờ khóa dòng. A COMMIT; B tiếp tục và trả 0 dòng ở READ COMMITTED. Nếu A rollback, B có thể giữ phòng. Kiểm thử cả hai nhánh.

Trong CI nên dùng PostgreSQL thật (ví dụ Testcontainers với Spring Boot), chạy migration từ schema rỗng và từ phiên bản cũ, kiểm thử boundary và race condition. Không dùng H2 làm bằng chứng rằng constraint đặc thù PostgreSQL hoạt động đúng.

### 9.3 Xử lý SQLSTATE

| SQLSTATE | Vi phạm | Hướng xử lý |
| --- | --- | --- |
| 23502 | NOT NULL | Kiểm tra input hoặc mapping |
| 23503 | FK | Kiểm tra quan hệ, thứ tự ghi |
| 23505 | UNIQUE | Xử lý duplicate/idempotency |
| 23514 | CHECK | Từ chối dữ liệu không hợp lệ |
| 23P01 | EXCLUDE | Báo xung đột lịch |
| 40001 | Serialization failure | Retry toàn transaction có giới hạn |
| 40P01 | Deadlock | Retry toàn transaction có giới hạn |

Spring thường dịch lỗi integrity thành `DataIntegrityViolationException`; kiểm tra SQLSTATE và constraint name từ nguyên nhân gốc khi cần phân loại. Không parse chuỗi lỗi bản địa hóa, không trả thông tin schema nhạy cảm ra API. Sau lỗi SQL trong transaction PostgreSQL, rollback hoặc rollback về savepoint trước khi tiếp tục.

## 10. Hiệu năng và vận hành

- PK/UNIQUE đã có index: tránh tạo index trùng.
- B-tree thường có chi phí tìm kiếm theo chiều cao cây, nhưng tổng chi phí ghi còn phụ thuộc I/O, số index, WAL, contention và cache; không coi mọi constraint có chi phí O(1).
- FK thiếu index bảng con có thể khiến xóa/cập nhật khóa cha phải quét nhiều dữ liệu.
- EXCLUDE dùng GiST có chi phí phụ thuộc phân bố dữ liệu và xung đột.
- Tránh CHECK gọi hàm nặng trên mỗi dòng.
- Partitioning không phải mặc định: PK/UNIQUE trên bảng partitioned thường phải gồm mọi cột partition key; không giả định global uniqueness nếu business key không chứa partition key.
- Dùng EXPLAIN (ANALYZE, BUFFERS) trên truy vấn phù hợp; ANALYZE thực sự chạy câu lệnh, không chạy DML tùy tiện trên production.
- Theo dõi lock wait, transaction kéo dài, WAL, replica lag, CPU, I/O và tỷ lệ lỗi integrity trong application.

```sql
SELECT pid, state, wait_event_type, wait_event,
       now() - xact_start AS transaction_age,
       pg_blocking_pids(pid) AS blocked_by
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid()
  AND (xact_start IS NOT NULL OR wait_event_type = 'Lock')
ORDER BY xact_start NULLS LAST;
```

## 11. Production readiness checklist

- [ ] Mỗi bảng nghiệp vụ có định danh rõ ràng và business key thích hợp.
- [ ] NOT NULL cho dữ liệu bắt buộc; NULL có ý nghĩa cụ thể.
- [ ] CHECK bao phủ miền giá trị, ngày tháng và số lượng.
- [ ] FK ngăn quan hệ sai, kể cả cross-tenant khi cần.
- [ ] Hành vi ON DELETE được xác định theo vòng đời dữ liệu.
- [ ] Không có index dư thừa; index FK được đánh giá.
- [ ] Quy tắc liên dòng được bảo vệ khi ghi đồng thời.
- [ ] Có test positive, negative, boundary và concurrency.
- [ ] Migration có timeout, kế hoạch backfill, validation và rollback.
- [ ] Backup đã được kiểm thử restore; có monitoring sau deploy.
- [ ] Application role không có quyền ALTER/DROP hoặc bypass quy tắc không cần thiết.
- [ ] Không dùng `spring.jpa.hibernate.ddl-auto=update` thay cho migration được review trên production; ưu tiên Flyway/Liquibase và `validate` khi thích hợp.

!!! success "Ghi nhớ"

    Thiết kế tốt là thiết kế mà trạng thái dữ liệu sai khó hoặc không thể được ghi vào database, ngay cả khi có nhiều ứng dụng và worker hoạt động đồng thời. Constraint phải phản ánh đúng invariant nghiệp vụ, không phải mọi quy tắc UI hay workflow đều nên chuyển xuống database.

## 12. Cấu hình Material for MkDocs

Gộp các extension vào cấu hình hiện có, không tạo hai khóa markdown_extensions. Nội dung admonition và tab được thụt đúng bốn dấu cách.

```yaml
theme:
  name: material
markdown_extensions:
  - admonition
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
  - tables
```

## 13. Tài liệu chính thức

- [PostgreSQL 18 — Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html)
- [CREATE TABLE](https://www.postgresql.org/docs/18/sql-createtable.html)
- [ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html)
- [CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html)
- [Unique indexes](https://www.postgresql.org/docs/18/indexes-unique.html)
- [SET CONSTRAINTS](https://www.postgresql.org/docs/18/sql-set-constraints.html)
- [pg_constraint](https://www.postgresql.org/docs/18/catalog-pg-constraint.html)
- [Range types](https://www.postgresql.org/docs/18/rangetypes.html)
- [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [SQLSTATE error codes](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [Material for MkDocs — Reference](https://squidfunk.github.io/mkdocs-material/reference/)
- [Material for MkDocs — Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)

Các ví dụ sử dụng schema giả lập, không phải schema production hiện có. Chưa chạy integration test trên PostgreSQL hoặc build trong dự án MkDocs thực tế.

