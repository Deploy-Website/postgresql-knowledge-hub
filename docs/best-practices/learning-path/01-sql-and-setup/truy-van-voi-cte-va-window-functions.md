# Truy vấn với CTE và Window Functions

!!! abstract "Mục tiêu"

    Hiểu cách tổ chức truy vấn phức tạp bằng CTE, phân tích dữ liệu bằng Window Functions và kết hợp hai kỹ thuật để giải quyết các bài toán báo cáo, đặt phòng, đồng bộ tồn kho trên PostgreSQL production.

    Tài liệu sử dụng PostgreSQL 18 làm phiên bản tham chiếu, đồng nhất với các bài trước.

## 1. Tổng quan

**Common Table Expression (CTE)** là một tập kết quả được đặt tên bằng `WITH`, có phạm vi trong một câu lệnh SQL. **Window Function** tính toán trên các dòng liên quan đến dòng hiện tại mà không gộp chúng thành một dòng như `GROUP BY`.

| Kỹ thuật | Mục đích | Số dòng đầu ra |
| --- | --- | --- |
| CTE | Chia truy vấn thành các bước logic | Tùy truy vấn |
| GROUP BY | Tổng hợp theo nhóm | Một dòng mỗi nhóm |
| Window Function | Xếp hạng, so sánh, tích lũy | Giữ số dòng đầu vào của bước window |
| Subquery | Biểu diễn truy vấn lồng nhau | Tùy truy vấn |

```mermaid
flowchart LR
    A[Du lieu goc] --> B[CTE: Loc va tong hop]
    B --> C[Window: Xep hang va so sanh]
    C --> D[SELECT: Loc ket qua]
```

## 2. Chuẩn bị dữ liệu thực hành

!!! warning "Môi trường thực hành"

    Chạy trong database sandbox riêng, không chạy các lệnh tạo hoặc xóa bảng trên database production. Script giả định schema `cte_lab` chưa tồn tại.

```sql title="setup.sql"
CREATE SCHEMA cte_lab;
SET search_path TO cte_lab, public;

CREATE TABLE booking (
    booking_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    booking_date date NOT NULL,
    amount numeric(12,2) NOT NULL CHECK (amount >= 0),
    status text NOT NULL CHECK (status IN ('CONFIRMED', 'CANCELLED'))
);

INSERT INTO booking (property_id, booking_date, amount, status) VALUES
    (101, '2026-12-01', 100, 'CONFIRMED'),
    (101, '2026-12-02', 200, 'CONFIRMED'),
    (101, '2026-12-03', 200, 'CONFIRMED'),
    (101, '2026-12-04', 400, 'CANCELLED'),
    (102, '2026-12-01', 150, 'CONFIRMED'),
    (102, '2026-12-03', 300, 'CONFIRMED');

CREATE TABLE inventory_event (
    event_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    property_id bigint NOT NULL,
    room_type_id bigint NOT NULL,
    stay_date date NOT NULL,
    available_rooms integer NOT NULL CHECK (available_rooms >= 0),
    synced_at timestamptz NOT NULL
);

INSERT INTO inventory_event
    (property_id, room_type_id, stay_date, available_rooms, synced_at)
VALUES
    (101, 1, '2026-12-25', 10, '2026-12-01 09:00+09'),
    (101, 1, '2026-12-25', 8,  '2026-12-01 10:00+09'),
    (101, 1, '2026-12-25', 8,  '2026-12-01 11:00+09'),
    (101, 1, '2026-12-25', 5,  '2026-12-01 12:00+09'),
    (102, 1, '2026-12-25', 7,  '2026-12-01 09:00+09');
```

Các ví dụ sau giả định cùng session hoặc đã thiết lập lại `search_path`. Doanh thu trong bài là tổng giá trị booking xác nhận theo ngày tạo booking, không phải doanh thu kế toán đã ghi nhận.

## 3. Common Table Expression (CTE)

### 3.1. Cú pháp và phạm vi

```sql
WITH confirmed AS (
    SELECT property_id, amount
    FROM booking
    WHERE status = 'CONFIRMED'
)
SELECT property_id, SUM(amount) AS total_amount
FROM confirmed
GROUP BY property_id
ORDER BY property_id;
```

| property_id | total_amount |
| --- | ---: |
| 101 | 500 |
| 102 | 450 |

CTE không phải bảng tạm tồn tại qua nhiều câu lệnh, không tự tạo index và không phải cache dùng chung giữa các session.

### 3.2. Nhiều CTE: Báo cáo doanh thu theo cơ sở

```sql
WITH daily_sales AS (
    SELECT property_id, booking_date, SUM(amount) AS revenue
    FROM booking
    WHERE status = 'CONFIRMED'
    GROUP BY property_id, booking_date
), property_sales AS (
    SELECT property_id, SUM(revenue) AS total_revenue
    FROM daily_sales
    GROUP BY property_id
)
SELECT * FROM property_sales
WHERE total_revenue >= 500
ORDER BY property_id;
```

!!! tip "Clean SQL"

    Đặt tên CTE theo ý nghĩa nghiệp vụ, xác định grain (mỗi dòng đại diện cho đối tượng nào) ở từng bước và chỉ lấy những cột cần thiết.

### 3.3. MATERIALIZED và NOT MATERIALIZED

Từ PostgreSQL 12, CTE SELECT không đệ quy, không có side effect và được tham chiếu một lần thường có thể được planner gộp vào truy vấn cha. Nếu được tham chiếu nhiều lần, mặc định thường được tính riêng. Hai từ khóa dưới đây cho phép điều chỉnh hành vi với CTE đủ điều kiện.

=== "Mặc định"

    ```sql
    WITH b AS (SELECT * FROM booking)
    SELECT * FROM b WHERE property_id = 101;
    ```

=== "MATERIALIZED"

    ```sql
    WITH b AS MATERIALIZED (SELECT * FROM booking)
    SELECT * FROM b WHERE property_id = 101;
    ```

=== "NOT MATERIALIZED"

    ```sql
    WITH b AS NOT MATERIALIZED (SELECT * FROM booking)
    SELECT * FROM b WHERE property_id = 101;
    ```

| Lựa chọn | Khi cân nhắc | Rủi ro |
| --- | --- | --- |
| Mặc định | Hầu hết truy vấn | Planner có thể chọn kế hoạch chưa phù hợp workload |
| MATERIALIZED | Tái sử dụng phép tính đắt đỏ trong cùng câu lệnh | Hạn chế pushdown, tăng dữ liệu trung gian |
| NOT MATERIALIZED | Các nhánh chỉ đọc phần nhỏ của CTE | Có thể lặp phép tính |

!!! warning

    Không ép materialization chỉ vì truy vấn chậm. So sánh execution plan và buffers với dữ liệu đại diện trước khi quyết định. NOT MATERIALIZED không áp dụng cho CTE đệ quy hoặc không đủ điều kiện gộp.

### 3.4. Recursive CTE: Cây cơ sở và chi nhánh

```sql
WITH RECURSIVE org (id, parent_id, name) AS (
    VALUES (1, NULL::integer, 'Group'),
           (2, 1, 'Tokyo'), (3, 1, 'Osaka'), (4, 2, 'Hotel A')
), tree AS (
    SELECT id, parent_id, name, 0 AS depth, ARRAY[id] AS path
    FROM org WHERE parent_id IS NULL
    UNION ALL
    SELECT o.id, o.parent_id, o.name, t.depth + 1, t.path || o.id
    FROM org o JOIN tree t ON o.parent_id = t.id
    WHERE NOT (o.id = ANY(t.path)) AND t.depth < 20
)
SELECT id, name, depth FROM tree ORDER BY path;
```

Anchor tạo tập ban đầu; recursive term mở rộng từng tầng. Điều kiện path ngăn lặp trên cùng đường đi; giới hạn depth là chính sách minh họa, có thể làm thiếu kết quả nếu cây sâu hơn. PostgreSQL cũng hỗ trợ `SEARCH` và `CYCLE` từ phiên bản 14. Với cây thật, index trên `parent_id` thường hữu ích.

### 3.5. Data-modifying CTE

Ví dụ chuyển dữ liệu đã hủy sang bảng lưu trữ bằng một câu lệnh:

```sql
-- Chỉ minh họa trong sandbox, rollback để giữ dữ liệu lab.
BEGIN;
CREATE TABLE booking_archive (LIKE booking INCLUDING DEFAULTS);
WITH moved AS (
    DELETE FROM booking
    WHERE status = 'CANCELLED'
      AND booking_date < DATE '2026-12-05'
    RETURNING booking_id, property_id, booking_date, amount, status
)
INSERT INTO booking_archive
    (booking_id, property_id, booking_date, amount, status)
SELECT booking_id, property_id, booking_date, amount, status FROM moved;
ROLLBACK;
```

!!! danger "Cẩn trọng với DML"

    Các nhánh DML trong WITH dùng cùng snapshot; không dựa vào thứ tự thực hiện giữa chúng. Trao đổi kết quả bằng RETURNING, tránh sửa cùng một dòng hai lần. Với bảng lớn, cần chia batch, kiểm soát lock, WAL và kiểm tra tính toàn vẹn dữ liệu trước khi commit.

## 4. Window Functions

### 4.1. Cấu trúc OVER

```sql
SELECT booking_id, property_id, amount,
       AVG(amount) OVER (PARTITION BY property_id) AS property_avg
FROM booking WHERE status = 'CONFIRMED'
ORDER BY property_id, booking_id;
```

`PARTITION BY` chia nhóm; `ORDER BY` bên trong OVER quy định thứ tự tính toán; frame giới hạn tập dòng được dùng bởi các hàm nhạy với frame. ORDER BY ngoài cùng mới đảm bảo thứ tự hiển thị.

=== "GROUP BY"

    ```sql
    SELECT property_id, AVG(amount)
    FROM booking WHERE status = 'CONFIRMED'
    GROUP BY property_id;
    ```

    Trả về 2 dòng.

=== "Window Function"

    ```sql
    SELECT booking_id, property_id, amount,
           AVG(amount) OVER (PARTITION BY property_id)
    FROM booking WHERE status = 'CONFIRMED';
    ```

    Trả về 5 dòng, giữ thông tin từng booking.

### 4.2. Các hàm phổ biến

| Hàm | Ứng dụng |
| --- | --- |
| ROW_NUMBER() | Chọn bản ghi mới nhất, top N chính xác |
| RANK() | Xếp hạng có khoảng trống khi đồng hạng |
| DENSE_RANK() | Xếp hạng liên tục |
| LAG() / LEAD() | So sánh lần đồng bộ trước/sau |
| SUM() / AVG() / COUNT() OVER | Tổng tích lũy, trung bình trượt, tỷ trọng |
| FIRST_VALUE() / LAST_VALUE() | Giá trị đầu/cuối frame |
| NTH_VALUE() | Giá trị thứ N trong frame |
| NTILE(n) | Chia dòng thành n nhóm gần bằng nhau |
| PERCENT_RANK() / CUME_DIST() | Phân tích vị trí tương đối, phân phối |

### 4.3. ROW_NUMBER, RANK và DENSE_RANK

```sql
SELECT booking_id, amount,
    ROW_NUMBER() OVER (ORDER BY amount DESC, booking_id) AS rn,
    RANK() OVER (ORDER BY amount DESC) AS rnk,
    DENSE_RANK() OVER (ORDER BY amount DESC) AS dense_rnk
FROM booking
WHERE property_id = 101 AND status = 'CONFIRMED'
ORDER BY amount DESC, booking_id;
```

| booking_id | amount | rn | rnk | dense_rnk |
| --- | ---: | ---: | ---: | ---: |
| 2 | 200 | 1 | 1 | 1 |
| 3 | 200 | 2 | 1 | 1 |
| 1 | 100 | 3 | 3 | 2 |

!!! tip "Tie-breaker"

    Dùng khóa duy nhất làm tiêu chí phụ cho ROW_NUMBER để kết quả ổn định. Không đưa khóa duy nhất vào ORDER BY của RANK nếu muốn giữ đồng hạng theo amount.

### 4.4. Window frame: ROWS, RANGE, GROUPS

| Frame | Ý nghĩa |
| --- | --- |
| ROWS | Đếm dòng vật lý trong thứ tự window |
| RANGE | Theo khoảng giá trị của khóa sắp xếp hoặc nhóm peer |
| GROUPS | Đếm nhóm dòng đồng hạng theo ORDER BY |

```sql
SELECT booking_id, amount,
    SUM(amount) OVER (
        ORDER BY amount
    ) AS default_sum,
    SUM(amount) OVER (
        ORDER BY amount, booking_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS row_sum
FROM booking
WHERE property_id = 101 AND status = 'CONFIRMED'
ORDER BY amount, booking_id;
```

| booking_id | amount | default_sum | row_sum |
| --- | ---: | ---: | ---: |
| 1 | 100 | 100 | 100 |
| 2 | 200 | 500 | 300 |
| 3 | 200 | 500 | 500 |

Khi có ORDER BY, frame mặc định là RANGE từ đầu partition tới peer cuối cùng của dòng hiện tại. Nếu cần tính tích lũy từng dòng, khai báo ROWS và thứ tự ổn định.

### 4.5. Bẫy LAST_VALUE

```sql
SELECT booking_id, amount,
    LAST_VALUE(amount) OVER (
        PARTITION BY property_id ORDER BY booking_date, booking_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS final_amount
FROM booking WHERE status = 'CONFIRMED';
```

!!! warning

    LAST_VALUE với frame mặc định thường không trả giá trị cuối partition. Nếu mục tiêu là giá trị cuối toàn nhóm, khai báo UNBOUNDED FOLLOWING. PostgreSQL dùng RESPECT NULLS cho LAG, LEAD, FIRST_VALUE, LAST_VALUE và NTH_VALUE; không hỗ trợ IGNORE NULLS trong PostgreSQL 18.

## 5. Kết hợp CTE và Window Functions trong production

### 5.1. Lấy bản ghi tồn kho mới nhất theo từng cơ sở, loại phòng, ngày lưu trú

```sql title="Latest inventory snapshot"
WITH ranked AS (
    SELECT e.*, ROW_NUMBER() OVER (
        PARTITION BY property_id, room_type_id, stay_date
        ORDER BY synced_at DESC, event_id DESC
    ) AS rn
    FROM inventory_event e
    WHERE stay_date = DATE '2026-12-25'
)
SELECT property_id, room_type_id, stay_date, available_rooms, synced_at
FROM ranked WHERE rn = 1
ORDER BY property_id, room_type_id, stay_date;
```

Kết quả: cơ sở 101 còn 5 phòng, cơ sở 102 còn 7 phòng. Nếu chỉ lấy một bản ghi mỗi nhóm, PostgreSQL có lựa chọn ngắn gọn hơn:

```sql
SELECT DISTINCT ON (property_id, room_type_id, stay_date)
    property_id, room_type_id, stay_date, available_rooms, synced_at
FROM inventory_event
WHERE stay_date = DATE '2026-12-25'
ORDER BY property_id, room_type_id, stay_date, synced_at DESC, event_id DESC;
```

`DISTINCT ON` là cú pháp riêng PostgreSQL; các biểu thức DISTINCT ON phải khớp phần đầu ORDER BY. Không mặc định nó luôn nhanh hơn ROW_NUMBER: cần đo execution plan.

### 5.2. Phát hiện thay đổi tồn kho giữa các lần đồng bộ

```sql
WITH changes AS (
    SELECT e.*, LAG(available_rooms) OVER (
        PARTITION BY property_id, room_type_id, stay_date
        ORDER BY synced_at, event_id
    ) AS previous_rooms
    FROM inventory_event e
)
SELECT event_id, property_id, previous_rooms, available_rooms,
       available_rooms - previous_rooms AS delta
FROM changes
WHERE previous_rooms IS NOT NULL
  AND available_rooms IS DISTINCT FROM previous_rooms
ORDER BY property_id, synced_at, event_id;
```

| event_id | property_id | previous_rooms | available_rooms | delta |
| --- | --- | ---: | ---: | ---: |
| 2 | 101 | 10 | 8 | -2 |
| 4 | 101 | 8 | 5 | -3 |

!!! warning "Biên thời gian"

    Nếu lọc synced_at trước LAG, dòng đầu trong khoảng sẽ mất mốc so sánh trước đó. Để báo cáo chính xác, lấy thêm bản ghi ngay trước khoảng thời gian cho mỗi nhóm hoặc tính LAG trước rồi lọc ngoài. Khi phân tích audit, xác định rõ dùng thời gian sự kiện hay thời gian ghi nhận; event_id chỉ là tie-breaker kỹ thuật, không đảm bảo thứ tự nghiệp vụ khi dữ liệu đến muộn.

### 5.3. Top N booking mỗi cơ sở

```sql
WITH ranked AS (
    SELECT booking_id, property_id, amount,
        ROW_NUMBER() OVER (
            PARTITION BY property_id
            ORDER BY amount DESC, booking_id
        ) AS rn
    FROM booking WHERE status = 'CONFIRMED'
)
SELECT * FROM ranked WHERE rn <= 2 ORDER BY property_id, rn;
```

Dùng DENSE_RANK nếu nghiệp vụ yêu cầu top N mức giá khác nhau, có thể trả hơn N dòng. Với số nhóm nhỏ và index phù hợp, JOIN LATERAL kết hợp LIMIT có thể tránh đọc toàn bộ lịch sử mỗi nhóm.

### 5.4. Doanh thu tích lũy và trung bình trượt 7 ngày

Cần tạo date spine để ngày không có booking vẫn xuất hiện. Ví dụ dưới dùng 7 ngày lịch, không phải 7 ngày có giao dịch.

```sql
WITH dates AS (
    SELECT DATE '2026-12-01' + n AS day
    FROM generate_series(0, 6) AS g(n)
), properties AS (
    SELECT DISTINCT property_id FROM booking
), daily AS (
    SELECT property_id, booking_date, SUM(amount) AS revenue
    FROM booking
    WHERE status = 'CONFIRMED'
      AND booking_date >= DATE '2026-12-01'
      AND booking_date < DATE '2026-12-08'
    GROUP BY property_id, booking_date
), filled AS (
    SELECT p.property_id, d.day, COALESCE(s.revenue, 0) AS revenue
    FROM properties p CROSS JOIN dates d
    LEFT JOIN daily s ON s.property_id = p.property_id
                     AND s.booking_date = d.day
)
SELECT property_id, day, revenue,
    SUM(revenue) OVER (
        PARTITION BY property_id ORDER BY day
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS cumulative_revenue,
    ROUND(AVG(revenue) OVER (
        PARTITION BY property_id ORDER BY day
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ), 2) AS moving_avg_7d
FROM filled ORDER BY property_id, day;
```

Ngày 07/12, cơ sở 101 có tổng tích lũy 500 và trung bình 71.43. Sáu ngày đầu dùng frame chưa đủ 7 ngày; với báo cáo production cần lấy thêm 6 ngày lịch trước ngày bắt đầu hiển thị để tính trung bình đầy đủ. Danh sách cơ sở nên lấy từ bảng master thay vì bảng booking để bao gồm cơ sở chưa phát sinh giao dịch.

### 5.5. Tỷ trọng doanh thu và xếp hạng cơ sở

```sql
WITH totals AS (
    SELECT property_id, SUM(amount) AS revenue
    FROM booking WHERE status = 'CONFIRMED'
    GROUP BY property_id
)
SELECT property_id, revenue,
    ROUND(100 * revenue / NULLIF(SUM(revenue) OVER (), 0), 2) AS share_pct,
    DENSE_RANK() OVER (ORDER BY revenue DESC) AS revenue_rank
FROM totals ORDER BY revenue_rank, property_id;
```

Kết quả dự kiến: 101 = 52.63%, 102 = 47.37%. NULLIF tránh chia cho 0.

### 5.6. Tái sử dụng định nghĩa window

```sql
SELECT property_id, event_id, available_rooms,
    LAG(available_rooms) OVER w AS prev_rooms,
    LEAD(available_rooms) OVER w AS next_rooms
FROM inventory_event
WINDOW w AS (
    PARTITION BY property_id, room_type_id, stay_date
    ORDER BY synced_at, event_id
);
```

## 6. Thứ tự xử lý logic

```mermaid
flowchart TD
    A[FROM / JOIN] --> B[WHERE]
    B --> C[GROUP BY / Aggregate]
    C --> D[HAVING]
    D --> E[Window Functions]
    E --> F[SELECT output]
    F --> G[DISTINCT / ORDER BY / LIMIT]
```

Sơ đồ mô tả quan hệ logic đơn giản, không phải thứ tự vật lý của execution plan. Window Functions chỉ được dùng trực tiếp trong SELECT list và ORDER BY của truy vấn; muốn lọc kết quả window, dùng CTE hoặc subquery.

=== "Sai"

    ```sql
    SELECT * FROM booking
    WHERE ROW_NUMBER() OVER (PARTITION BY property_id ORDER BY booking_id) = 1;
    ```

=== "Đúng"

    ```sql
    WITH ranked AS (
        SELECT *, ROW_NUMBER() OVER (
            PARTITION BY property_id ORDER BY booking_id
        ) AS rn
        FROM booking
    )
    SELECT * FROM ranked WHERE rn = 1;
    ```

## 7. Tối ưu hiệu năng

### 7.1. Index theo access pattern

```sql
CREATE INDEX idx_inventory_latest
ON inventory_event (stay_date, property_id, room_type_id,
                    synced_at DESC, event_id DESC)
INCLUDE (available_rooms);

CREATE INDEX idx_booking_confirmed_property_amount
ON booking (property_id, amount DESC, booking_id)
WHERE status = 'CONFIRMED';

ANALYZE inventory_event;
ANALYZE booking;
```

Index đầu tiên phục vụ truy vấn theo stay_date cố định, sau đó theo nhóm và thứ tự thời gian. Nếu truy vấn chủ yếu lọc property_id, cần đánh giá lại thứ tự cột. Index INCLUDE có thể giúp index-only scan nhưng còn phụ thuộc visibility map và cột thực sự được đọc. Partial index chỉ hữu ích khi planner chứng minh được điều kiện truy vấn phù hợp predicate; prepared statement có generic plan có thể không dùng được.

!!! warning "Triển khai index"

    Trên bảng production đang ghi dữ liệu, cân nhắc CREATE INDEX CONCURRENTLY (không chạy trong transaction block). Vẫn phát sinh I/O, CPU, WAL và có thể phải chờ transaction khác. Index làm tăng chi phí ghi và dung lượng; không tạo chỉ vì có Window Function.

### 7.2. EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS)
WITH ranked AS (
    SELECT property_id, room_type_id, stay_date, available_rooms,
           synced_at, event_id,
           ROW_NUMBER() OVER (
               PARTITION BY property_id, room_type_id, stay_date
               ORDER BY synced_at DESC, event_id DESC
           ) AS rn
    FROM inventory_event
    WHERE stay_date = DATE '2026-12-25'
)
SELECT * FROM ranked WHERE rn = 1;
```

| Dấu hiệu | Ý nghĩa cần kiểm tra |
| --- | --- |
| WindowAgg | Bước tính window |
| Sort / Incremental Sort | Chi phí sắp xếp |
| Sort Method: external merge | Sort tràn ra đĩa |
| temp read / written | I/O dữ liệu tạm |
| CTE Scan | Đọc kết quả CTE được tính riêng |
| actual rows và estimated rows | Chênh lệch thống kê |
| shared hit / read | Mức sử dụng buffer và đọc block |

!!! danger "EXPLAIN ANALYZE thực sự chạy SQL"

    Không chạy tùy tiện trên UPDATE/DELETE/INSERT production. ROLLBACK không hoàn tác mọi side effect (ví dụ sequence hoặc tác động bên ngoài). Ngay cả SELECT nặng cũng có thể tăng tải hệ thống.

### 7.3. work_mem và tài nguyên

```sql
BEGIN READ ONLY;
SET LOCAL statement_timeout = '30s';
SET LOCAL lock_timeout = '2s';
SET LOCAL work_mem = '32MB';
-- Chạy truy vấn báo cáo đã được kiểm tra tại đây.
COMMIT;
```

32MB chỉ là ví dụ, không phải khuyến nghị cấu hình chung. Nhiều node sort/hash, parallel worker và session đồng thời có thể nhân mức tiêu thụ bộ nhớ. Đừng tăng work_mem toàn hệ thống để sửa một truy vấn đơn lẻ.

### 7.4. Độ phức tạp và lựa chọn giải pháp

| Giải pháp | Chi phí điển hình (giả định) | Lưu ý |
| --- | --- | --- |
| Window với dữ liệu đã sắp thứ tự | Duyệt O(N) cho các hàm đơn giản như ROW_NUMBER | Có thể cần buffer tùy hàm/frame |
| Window cần sort | Sort so sánh thường O(N log N) | Có thể spill ra disk |
| Correlated subquery không index | Có thể O(N²) | Planner đôi khi decorrelate được |
| LATERAL + LIMIT có index | Có thể hiệu quả khi ít nhóm, N nhỏ mỗi lần lấy | Phụ thuộc số nhóm, index và random I/O |

Không có một độ phức tạp chung cho mọi window function hoặc CTE. N là số dòng đi vào bước tính toán, không nhất thiết là kích thước toàn bảng. Tối ưu bằng lọc phù hợp nghiệp vụ, giảm cột, pre-aggregate, index và đo thực tế.

## 8. Checklist production

- [ ] Xác định grain và khóa phân nhóm, bao gồm property_id/tenant_id khi cần cách ly dữ liệu.
- [ ] Có tie-breaker ổn định cho ROW_NUMBER, LAG và LEAD.
- [ ] Phân biệt frame theo dòng và theo khoảng thời gian.
- [ ] Kiểm tra ngày không phát sinh dữ liệu, NULL và mẫu số bằng 0.
- [ ] Kiểm tra biên thời gian trước khi lọc dữ liệu lịch sử.
- [ ] So sánh EXPLAIN với dữ liệu và concurrency đại diện.
- [ ] Kiểm tra temp I/O, work_mem, pg_stat_statements và thời gian thực thi.
- [ ] Xác minh kết quả với nghiệp vụ trước khi triển khai.

## 9. Bài tập thực hành

??? example "Bài 1 — Booking đắt nhất mỗi cơ sở"

    Viết truy vấn trả toàn bộ booking đồng hạng cao nhất, chỉ lấy CONFIRMED.

    ```sql
    WITH r AS (
        SELECT *, RANK() OVER (
            PARTITION BY property_id ORDER BY amount DESC
        ) AS rnk
        FROM booking WHERE status = 'CONFIRMED'
    )
    SELECT booking_id, property_id, amount FROM r
    WHERE rnk = 1 ORDER BY property_id, booking_id;
    ```

    Kết quả: booking 2, 3 và 6.

??? example "Bài 2 — Đếm số lần đồng bộ không thay đổi tồn kho"

    ```sql
    WITH e AS (
        SELECT *, LAG(available_rooms) OVER (
            PARTITION BY property_id, room_type_id, stay_date
            ORDER BY synced_at, event_id
        ) AS prev_rooms
        FROM inventory_event
    )
    SELECT property_id, COUNT(*) FILTER (
        WHERE available_rooms = prev_rooms
    ) AS unchanged_count
    FROM e GROUP BY property_id ORDER BY property_id;
    ```

    Kết quả: 101 có 1 lần, 102 có 0 lần; không tính lần đầu tiên.

## 10. Cấu hình Material for MkDocs

Bổ sung các extension còn thiếu vào cấu hình hiện tại (không thay thế toàn bộ `mkdocs.yml`).

```yaml title="mkdocs.yml"
markdown_extensions:
  - admonition
  - tables
  - pymdownx.details
  - pymdownx.highlight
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
```

!!! tip "Quy tắc indentation"

    Nội dung bên trong admonition, collapsible block và content tab phải thụt ít nhất 4 dấu cách so với dòng khai báo. Chừa dòng trống trước nội dung. Không bọc toàn bộ bài trong code fence.

## 11. Tổng kết

CTE giúp chia nhỏ logic nghiệp vụ; Window Functions giúp phân tích dữ liệu mà giữ được chi tiết từng dòng. Kết hợp hai kỹ thuật để xây dựng truy vấn latest snapshot, top N, audit thay đổi và báo cáo tích lũy. Hiệu năng phụ thuộc execution plan, số dòng và tài nguyên chứ không phụ thuộc đơn thuần việc có dùng WITH hay OVER.

## 12. Tài liệu tham khảo

- [PostgreSQL 18 — WITH Queries](https://www.postgresql.org/docs/18/queries-with.html)
- [PostgreSQL 18 — Window Functions Tutorial](https://www.postgresql.org/docs/18/tutorial-window.html)
- [PostgreSQL 18 — Window Functions Reference](https://www.postgresql.org/docs/18/functions-window.html)
- [PostgreSQL 18 — EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)
- [PostgreSQL 18 — SELECT](https://www.postgresql.org/docs/18/sql-select.html)
- [PostgreSQL 18 — Indexes](https://www.postgresql.org/docs/18/indexes.html)
- [Material for MkDocs — Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
- [Material for MkDocs — Content Tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)
- [Material for MkDocs — Diagrams](https://squidfunk.github.io/mkdocs-material/reference/diagrams/)

