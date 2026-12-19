# Index Types trong PostgreSQL

Khi tra một vận đơn, ta cần tìm **một mã bằng chính xác** giá trị đã nhập. Khi điều phối giao hàng, ta lại cần biết **khung giờ nào giao nhau**, **địa chỉ nào gần nhất** hoặc **kiện hàng nào chứa một nhãn**. Mỗi phép tìm kiếm cần một cách tổ chức dữ liệu khác nhau.

Bài này so sánh sáu phương thức truy cập index tích hợp trong PostgreSQL bằng cùng một bộ 60.000 vận đơn. Mỗi thí nghiệm giữ nguyên truy vấn trước và sau khi tạo index để thấy phần công việc PostgreSQL có thể bỏ qua.

## Chọn index từ truy vấn

| Nhu cầu | Toán tử hoặc mẫu truy vấn | Loại nên thử | Công việc có thể tránh |
| --- | --- | --- | --- |
| Lấy 5 mức phí thấp nhất từ một ngưỡng | `>=`, `ORDER BY ... LIMIT` | B-tree | Đọc hết các dòng khớp rồi sắp xếp |
| Tra đúng mã vận đơn | `=` | B-tree hoặc Hash | Duyệt toàn bảng để tìm mã |
| Tìm lịch giao chồng lấn | `tstzrange && tstzrange` | GiST | Xét từng khoảng thời gian |
| Tìm 3 điểm gần nhất trên mặt phẳng | `ORDER BY point <-> point LIMIT 3` | SP-GiST hoặc GiST | Tính khoảng cách cho mọi điểm |
| Tìm kiện có nhãn cụ thể | `text[] @> text[]` | GIN | Đọc và kiểm tra từng mảng |
| Lọc theo thời gian trên dữ liệu ghi nối tiếp | `>=` và `<` | BRIN hoặc B-tree | Đọc các vùng dữ liệu ngoài thời gian cần tìm |

### Phân biệt phương thức, lớp toán tử và kế hoạch đọc

Trong `USING spgist (destination quad_point_ops)`, mỗi thành phần trả lời một câu hỏi riêng.

- **Access method** (`spgist`) xác định cách tổ chức và truy cập index. Nếu bỏ `USING`, PostgreSQL chọn B-tree.
- **Operator class** (`quad_point_ops`) quy định các phép tìm kiếm và hàm hỗ trợ cho kiểu dữ liệu cụ thể. PostgreSQL dùng lớp mặc định nếu có và bạn không chỉ định tên lớp.
- **Scan node** như `Index Scan` hoặc `Bitmap Index Scan` là cách executor dùng index trong một kế hoạch cụ thể. Cùng một B-tree có thể xuất hiện trong cả hai kiểu scan.

Ví dụ, `&&` trên mảng kiểm tra có phần tử chung, còn `&&` trên hai khoảng kiểm tra giao nhau. Cần đọc cả kiểu của hai toán hạng khi chọn index.

!!! note "Phạm vi bài viết"
    Sáu loại dưới đây có sẵn trong PostgreSQL. Extension có thể bổ sung phương thức khác, chẳng hạn [bloom](https://www.postgresql.org/docs/current/bloom.html). Các thuật ngữ như partial index hay expression index mô tả cách định nghĩa index và có thể kết hợp với một phương thức phù hợp.

## Chuẩn bị thí nghiệm

Chạy các khối SQL **theo thứ tự trong cùng một phiên** PostgreSQL 15 trở lên, trên database thử nghiệm có quyền tạo bảng tạm. Khối cuối đo dung lượng rồi `ROLLBACK`. Nếu dừng giữa chừng, chạy `ROLLBACK` trước khi bắt đầu lại.

```sql
BEGIN;
SET LOCAL enable_seqscan = on;
SET LOCAL TIME ZONE 'UTC';

CREATE TEMP TABLE shipments AS
SELECT n AS id,
       (n * 37) % 60001 AS fee,
       'PKG-' || lpad(n::text, 8, '0') AS tracking,
       tstzrange(t, t + interval '30 minutes', '[)') AS slot,
       point((n - 1) % 300, (n - 1) / 300) AS destination,
       CASE WHEN n % 1000 = 0 THEN ARRAY['parcel', 'fragile']
            ELSE ARRAY['parcel'] END AS tags,
       t AS created_at
FROM generate_series(1, 60000) AS g(n)
CROSS JOIN LATERAL (
    SELECT TIMESTAMPTZ '2026-01-01 00:00+00' + n * interval '1 minute' AS t
) AS clock
ORDER BY n;

ANALYZE shipments;
```

Mỗi phút có một vận đơn mới. Khung giao kéo dài 30 phút, địa chỉ nằm trên lưới 300 × 200 điểm. Mọi kiện có nhãn `parcel` và cứ 1.000 kiện mới có một kiện `fragile`. Phí được tạo theo thứ tự khác thời gian để dùng làm đối chứng ở phần BRIN.

`ANALYZE` thu thập thống kê. `SET LOCAL enable_seqscan = on` cho phép planner cân nhắc quét tuần tự. Các index được tạo lần lượt trên những cột khác nhau. Riêng phần Hash sẽ tạo rồi bỏ một B-tree đối chứng trên cùng cột.

!!! tip "Cách đọc số liệu"
    Kết quả dưới đây ghi nhận trên PGlite dùng PostgreSQL 17.5. `EXPLAIN ANALYZE` chạy truy vấn thật. `TIMING OFF` bỏ đo thời gian từng node. Với bảng tạm, `local hit` và `local read` đếm lượt truy cập buffer cục bộ. Lấy số ở node trên cùng của kế hoạch thực thi, không cộng lại các node con vì số của node cha đã bao gồm chúng. Kế hoạch, dung lượng và số trang có thể khác trên máy bạn.

## 1. B-tree — tìm theo thứ tự

### Cơ chế hoạt động

B-tree là cây cân bằng có nhiều nhánh. Trang gốc và trang trung gian chứa khóa phân cách để chọn trang con. Ở tầng lá, các mục được sắp theo khóa và dẫn đến vị trí dòng trong heap. Các trang lá liên kết với nhau để tiếp tục đọc theo thứ tự mà không phải quay về gốc cho từng khóa.

Với điều kiện `fee >= 59000`, PostgreSQL có thể đi thẳng đến khóa đầu tiên đạt ngưỡng. Nếu truy vấn cũng yêu cầu `ORDER BY fee LIMIT 5`, hệ thống có thể dừng ngay khi tìm đủ 5 dòng hiển thị.

### Thực nghiệm lấy 5 vận đơn vừa đạt ngưỡng phí

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, fee FROM shipments
WHERE fee >= 59000 ORDER BY fee LIMIT 5;

CREATE INDEX ship_fee_idx ON shipments USING btree (fee);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, fee FROM shipments
WHERE fee >= 59000 ORDER BY fee LIMIT 5;
```

| Quan sát | Trước | Sau |
| --- | --- | --- |
| Đường đọc từ dưới lên | `Seq Scan → Sort → Limit` | `Index Scan → Limit` |
| Dòng node scan trả lên | 1.001 | 5 |
| Lượt truy cập buffer | 1.088 | 7 |

Trước khi có index, `top-N heapsort` chỉ giữ nhóm ứng viên tốt nhất nhưng vẫn phải nhận đủ 1.001 dòng từ scan để biết đâu là 5 phí thấp nhất. Sau khi tạo index, `Index Cond: (fee >= 59000)` xác định điểm bắt đầu và node `Sort` biến mất. Năm mức phí là 59.000 đến 59.004.

### Khi nào chọn B-tree?

- **Ưu điểm.** Hỗ trợ so sánh bằng, khoảng, đọc xuôi hoặc ngược và sắp xếp thông thường theo khóa. Trong sáu loại tích hợp, B-tree là loại hỗ trợ `CREATE UNIQUE INDEX`.
- **Giới hạn.** Khi trang lá đầy, thao tác chèn có thể phải tách trang và cập nhật tầng trên. Nếu cần hầu hết dòng và phải đến heap lấy thêm cột, planner có thể chọn quét tuần tự.
- **Áp dụng.** Tra mã đơn duy nhất, truy vấn theo khoảng giá hoặc lấy các giao dịch mới nhất. Khi nhiều dòng có cùng giá và cần kết quả ổn định, thêm tiêu chí phân xử như `ORDER BY fee, id` rồi kiểm tra lại kế hoạch.

Tham khảo [B-tree](https://www.postgresql.org/docs/current/btree.html) và [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html).

## 2. Hash — tra cứu bằng chính xác

### Cơ chế hoạt động

PostgreSQL tính mã băm 32 bit từ giá trị cần tìm và xác định **bucket** chứa các mục ứng viên. Mỗi mục lưu mã băm cùng vị trí dòng. Hai giá trị khác nhau có thể có cùng mã băm, vì vậy executor phải đối chiếu giá trị thật trong heap trước khi trả kết quả.

Khi bucket hết chỗ, PostgreSQL có thể nối thêm trang tràn (overflow page). Tra cứu phải đi qua các trang này. Nếu một giá trị lặp lại trên hàng chục nghìn dòng, các mục của nó cùng tập trung vào một bucket.

### Thực nghiệm đối chứng với B-tree trên cùng mã

Trong bước này, `DROP INDEX` chỉ bỏ index đối chứng vừa tạo trên bảng tạm. Nhờ đó planner chỉ có một trong hai phương án index cho `tracking` tại mỗi lần đo.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tracking = 'PKG-00012345';

CREATE INDEX ship_ref_btree ON shipments USING btree (tracking);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tracking = 'PKG-00012345';
SELECT pg_size_pretty(pg_relation_size('ship_ref_btree')) AS btree_size;
DROP INDEX ship_ref_btree;

CREATE INDEX ship_tracking_idx ON shipments USING hash (tracking);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tracking = 'PKG-00012345';
```

| Phương án | Kế hoạch | Lượt truy cập buffer | Dung lượng index |
| --- | --- | ---: | ---: |
| Chưa có index | `Seq Scan`, loại 59.999 dòng | 1.088 | — |
| B-tree | `Index Scan using ship_ref_btree` | 4 | 1.872 kB |
| Hash | `Index Scan using ship_tracking_idx` | 3 | 2.064 kB |

Cả ba lần tìm được vận đơn 12345. Trong lần thử này, Hash dùng ít hơn một lượt truy cập nhưng chiếm thêm 192 kB. Chỉ riêng việc lưu mã băm 4 byte không quyết định dung lượng toàn index vì còn có cấu trúc bucket và khoảng trống trong trang.

### Khi nào chọn Hash?

- **Ưu điểm.** Có thể định vị trực tiếp bucket khi tra bằng trên một cột. Đáng đo thử với khóa dài, phân bố đều và truy vấn chỉ dùng `=`.
- **Giới hạn.** Không phục vụ tìm theo khoảng, thứ tự khóa hoặc ràng buộc duy nhất. Do không giữ giá trị gốc, Hash không thể phục vụ index-only scan.
- **Áp dụng.** Nếu mã vận đơn bắt buộc duy nhất, ưu tiên `UNIQUE (tracking)` và tận dụng B-tree được tạo sẵn. Chỉ thêm Hash nếu phép đo trên tải thật chứng minh lợi ích bù được chi phí duy trì cả hai.

Tham khảo [Hash Indexes](https://www.postgresql.org/docs/current/hash-index.html).

## 3. GiST — tìm các khoảng giao nhau

### Cơ chế hoạt động

GiST (Generalized Search Tree) là khung xây dựng cây tìm kiếm cân bằng. Operator class xác định cách tóm tắt một nhóm giá trị, cách kiểm tra một nhánh có thể chứa kết quả và cách phân chia khi trang đầy.

Với khoảng thời gian, có thể hình dung mỗi nhánh bằng một khoảng bao trùm các khoảng con. Khi tìm lịch giao từ 10:00 đến 10:15, nhánh có toàn bộ lịch kết thúc trước 10:00 được bỏ qua. Nếu khoảng bao giao với truy vấn, PostgreSQL phải đi sâu hơn.

Ví dụ, một nhánh chỉ chứa lịch 08:00–09:00 và 11:00–12:00 vẫn có khoảng bao từ 08:00 đến 12:00. Điều kiện ở tầng trên giữ nhánh đó dù cuối cùng không có lịch nào khớp. Đây là lý do mức độ chồng lấn của các vùng bao ảnh hưởng đến lượng công việc.

### Thực nghiệm tìm lịch đang diễn ra trong 15 phút

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments
WHERE slot && tstzrange('2026-01-02 10:00+00', '2026-01-02 10:15+00', '[)');

CREATE INDEX ship_slot_idx ON shipments USING gist (slot);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments
WHERE slot && tstzrange('2026-01-02 10:00+00', '2026-01-02 10:15+00', '[)');
```

Ban đầu `Seq Scan` loại 59.956 dòng. Sau khi tạo GiST, `Bitmap Index Scan` tìm 44 vị trí ứng viên. `Bitmap Heap Scan` đọc 2 trang heap và trả 44 dòng.

**Vì sao có 44 lịch thay vì 15?** Các khoảng dùng quy ước `[)`, gồm đầu và loại cuối. Lịch 09:30 kết thúc đúng 10:00 nên bị loại. Lịch 09:31 đã giao với khoảng tìm kiếm. Lịch cuối cùng khớp bắt đầu lúc 10:14. Từ 09:31 đến 10:14 có 44 mốc cách nhau một phút.

### Khi nào chọn GiST?

- **Ưu điểm.** Biểu diễn trực tiếp quan hệ giao nhau, chứa nhau và tìm lân cận với lớp toán tử phù hợp. Có thể dùng trong ràng buộc `EXCLUDE` để ngăn các khoảng xung đột.
- **Giới hạn.** Khi vùng bao chồng lấn rộng, truy vấn phải duyệt thêm nhánh. Khả năng hỗ trợ từng toán tử phụ thuộc kiểu và operator class.
- **Áp dụng.** Đặt phòng, lịch sử hiệu lực hợp đồng, ca làm việc. Index GiST thường chỉ hỗ trợ tìm kiếm. Nếu cần chặn đặt trùng trong giao dịch đồng thời, hãy thiết kế exclusion constraint theo tài nguyên và khoảng thời gian.

Tham khảo [GiST](https://www.postgresql.org/docs/current/gist.html) và [Range Types](https://www.postgresql.org/docs/current/rangetypes.html).

## 4. SP-GiST — chia không gian để tìm điểm gần nhất

### Cơ chế hoạt động

SP-GiST (Space-Partitioned GiST) hỗ trợ các cấu trúc chia không gian tìm kiếm như quadtree, k-d tree và radix tree. Với `quad_point_ops`, một điểm mốc chia mặt phẳng thành bốn vùng. Mỗi vùng lại có thể được chia tiếp. Một điểm dữ liệu đi theo nhánh tương ứng với vị trí của nó.

GiST có thể gom các đối tượng vào những vùng bao chồng lấn. SP-GiST trong ví dụ này phân chia không gian thành các vùng riêng. Khi tìm k điểm gần nhất (k-nearest neighbors, KNN), PostgreSQL dùng cận dưới khoảng cách tới các vùng để ưu tiên những vùng có khả năng chứa điểm gần hơn.

### Thực nghiệm tìm 3 điểm giao gần tài xế

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, destination FROM shipments
ORDER BY destination <-> point(120.2, 80.1) LIMIT 3;

CREATE INDEX ship_destination_idx ON shipments USING spgist (destination quad_point_ops);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, destination FROM shipments
ORDER BY destination <-> point(120.2, 80.1) LIMIT 3;

SELECT id, destination FROM shipments
ORDER BY destination <-> point(120.2, 80.1) LIMIT 3;
```

Trước khi có index, `Seq Scan` cung cấp 60.000 dòng cho bước chọn 3 điểm gần nhất. Sau khi tạo SP-GiST, kế hoạch có dạng sau.

```text
Limit
  -> Index Scan using ship_destination_idx on shipments
       Order By: (destination <-> '(120.2,80.1)'::point)
```

Dấu hiệu quan trọng là `Order By` ngay trong `Index Scan`. Truy vấn không có `WHERE` nhưng index vẫn hữu ích vì nó có thể trả dòng theo khoảng cách. Node scan trả 3 dòng cho `Limit` và toàn kế hoạch truy cập 9 buffer trong lần thử.

| Thứ tự | Mã vận đơn | Điểm giao |
| ---: | ---: | --- |
| 1 | 24121 | (120, 80) |
| 2 | 24122 | (121, 80) |
| 3 | 24421 | (120, 81) |

### Khi nào chọn SP-GiST?

- **Ưu điểm.** Phù hợp dữ liệu có quy tắc chia vùng hoặc tiền tố. Ngoài điểm, PostgreSQL còn có các lớp cho địa chỉ mạng và chuỗi.
- **Giới hạn.** KNN cần lớp hỗ trợ toán tử khoảng cách. Với kiểu `point`, cả `quad_point_ops` và `kd_point_ops` hỗ trợ `<->`. Kết quả đo trên lưới đều có thể khác khi tọa độ tập trung ở vài cụm.
- **Áp dụng.** Tìm vị trí gần nhất trong sơ đồ kho, khu công nghiệp hoặc bản đồ phẳng. Nếu GiST và SP-GiST đều hỗ trợ truy vấn, thử cả hai với phân bố điểm thật và các giá trị `LIMIT` ứng dụng sử dụng.

!!! warning "Đơn vị khoảng cách"
    `point` ở đây dùng khoảng cách Euclid trên mặt phẳng. Nhập trực tiếp kinh độ và vĩ độ sẽ cho khoảng cách theo đơn vị tọa độ, không phải số mét hay quãng đường lái xe.

Tham khảo [SP-GiST và các lớp toán tử tích hợp](https://www.postgresql.org/docs/current/spgist.html).

## 5. GIN — tra ngược từ thành phần đến dòng

### Cơ chế hoạt động

GIN (Generalized Inverted Index) tách một giá trị thành các khóa theo operator class. Với mảng nhãn, mỗi nhãn là một khóa. GIN lưu các vị trí dòng chứa khóa đó trong một **posting list**. Khi danh sách không còn vừa trong mục index, PostgreSQL có thể chuyển sang **posting tree**.

Có thể hình dung dữ liệu mẫu theo chiều ngược lại như sau. Sơ đồ dùng mã đơn thay cho vị trí vật lý để dễ đọc.

```text
parcel  → 1, 2, 3, ..., 60000
fragile → 1000, 2000, 3000, ..., 60000
```

Nếu yêu cầu mảng chứa cả hai nhãn, PostgreSQL có thể kết hợp các danh sách ứng viên để tìm dòng chung. Với một nhãn có mặt ở mọi dòng, bản thân danh sách đó không giúp loại trang heap nào.

### Thực nghiệm so sánh nhãn hiếm và nhãn phổ biến

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tags @> ARRAY['fragile'];

CREATE INDEX ship_tags_idx ON shipments USING gin (tags);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tags @> ARRAY['fragile'];

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments WHERE tags @> ARRAY['parcel'];
```

| Điều kiện | Kế hoạch trong lần thử | Số dòng trả về |
| --- | --- | ---: |
| `fragile` trước khi có GIN | `Seq Scan` | 60 |
| `fragile` sau khi có GIN | `Bitmap Index Scan → Bitmap Heap Scan` | 60 |
| `parcel` sau khi có GIN | `Seq Scan` | 60.000 |

Với `fragile`, kế hoạch sau khi tạo index có `Heap Blocks: exact=60`. Các kiện dễ vỡ cách nhau 1.000 dòng nên nằm trên 60 trang khác nhau. Với `parcel`, mọi dòng đều khớp, đọc bảng tuần tự tránh được bước duyệt danh sách vị trí của toàn bộ bảng.

### Khi nào chọn GIN?

- **Ưu điểm.** Tìm theo thành phần của [mảng](../sql/data-types/arrays.md), [JSONB](../sql/data-types/json-jsonb.md) hoặc từ đã chuẩn hóa trong `tsvector`. Với mảng, `@>` kiểm tra chứa đủ và `&&` kiểm tra có phần tử chung.
- **Giới hạn.** Một dòng có thể sinh ra nhiều khóa cần cập nhật. GIN không cung cấp thứ tự sắp xếp thông thường. Với JSONB, `jsonb_ops` hỗ trợ kiểm tra tồn tại khóa bằng `?`, còn `jsonb_path_ops` không hỗ trợ toán tử đó.
- **Áp dụng.** Lọc danh sách nhãn hàng hóa, tìm thuộc tính sản phẩm hoặc tìm kiếm toàn văn. Nếu chỉ tra bằng một giá trị vô hướng đã tách thành cột, hãy so sánh với B-tree.

!!! note "Vì sao độ trễ ghi có thể tăng theo đợt?"
    Khi `fastupdate` bật, GIN có thể gom các mục mới vào pending list trước khi nhập vào cấu trúc chính. Truy vấn phải kiểm tra cả danh sách này. Nếu danh sách vượt `gin_pending_list_limit`, lệnh ghi có thể phải thực hiện bước dọn. Kiểm tra hoạt động autovacuum và độ trễ ghi trước khi thay đổi cấu hình.

Tham khảo [GIN](https://www.postgresql.org/docs/current/gin.html) và [JSONB Indexing](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING).

## 6. BRIN — loại trừ các vùng trang

### Cơ chế hoạt động

BRIN (Block Range Index) chia heap thành các nhóm trang vật lý liên tiếp. Với lớp min/max trên `timestamptz`, mỗi nhóm được tóm tắt bằng thời điểm nhỏ nhất và lớn nhất. Đơn vị của `pages_per_range` là **trang heap**, không phải số dòng hay số phút.

Giả sử một nhóm chỉ chứa thời điểm từ 08:00 đến 09:00. Truy vấn từ 10:00 đến 10:15 có thể bỏ cả nhóm. Nếu nhóm chứa dữ liệu từ 08:00 đến 18:00, BRIN phải giữ lại các trang ứng viên, kể cả khi thực tế không có dòng nào trong 15 phút cần tìm.

### Thực nghiệm A với dữ liệu ghi theo thời gian

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments
WHERE created_at >= TIMESTAMPTZ '2026-01-02 10:00+00'
  AND created_at <  TIMESTAMPTZ '2026-01-02 10:15+00';

CREATE INDEX ship_time_idx ON shipments USING brin (created_at) WITH (pages_per_range = 16);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM shipments
WHERE created_at >= TIMESTAMPTZ '2026-01-02 10:00+00'
  AND created_at <  TIMESTAMPTZ '2026-01-02 10:15+00';
```

Trước khi tạo BRIN, `Seq Scan` loại 59.985 dòng. Sau khi tạo index, phần đáng chú ý của kế hoạch là node đọc heap.

```text
Bitmap Heap Scan on shipments  (actual rows=15 loops=1)
  Rows Removed by Index Recheck: 913
  Heap Blocks: lossy=16
  -> Bitmap Index Scan on ship_time_idx
```

BRIN chọn 16 trang có khả năng chứa kết quả. Executor xét 928 dòng trên các trang đó, loại 913 và trả đúng 15. `lossy` nghĩa là bitmap ở đây chỉ xác định được trang cần xét. Đọc số dòng kết quả ở `Bitmap Heap Scan` thay vì suy từ số `rows` của `Bitmap Index Scan`.

### Thực nghiệm B với cùng dữ liệu nhưng đổi thứ tự vật lý

Tạo bản sao sắp theo phí để các thời điểm cách xa nhau nằm xen kẽ. Giữ nguyên số dòng, độ rộng cột, điều kiện thời gian và `pages_per_range`.

```sql
CREATE TEMP TABLE mixed_shipments AS
SELECT * FROM shipments ORDER BY fee;
CREATE INDEX mixed_time_idx ON mixed_shipments
USING brin (created_at) WITH (pages_per_range = 16);
ANALYZE mixed_shipments;

SELECT tablename, round(correlation::numeric, 3) AS correlation
FROM pg_stats
WHERE schemaname = (pg_my_temp_schema())::regnamespace::text
  AND tablename IN ('shipments', 'mixed_shipments')
  AND attname = 'created_at'
ORDER BY tablename;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM mixed_shipments
WHERE created_at >= TIMESTAMPTZ '2026-01-02 10:00+00'
  AND created_at <  TIMESTAMPTZ '2026-01-02 10:15+00';
```

| Quan sát | Theo thời gian | Theo phí |
| --- | ---: | ---: |
| `pg_stats.correlation` xấp xỉ | 1,000 | 0,027 |
| Trang heap cần kiểm tra lại | 16 | 1.040 |
| Dòng bị loại khi kiểm tra lại | 913 | 59.985 |
| Dòng trả về | 15 | 15 |

Với bản sao, mỗi vùng thường bao phủ một khoảng thời gian rộng. Lần chạy thử vẫn dùng BRIN nhưng phải xét lại cả 60.000 dòng. **Thấy tên index trong kế hoạch chưa đủ để kết luận nó tiết kiệm công việc.** Nếu máy bạn chọn `Seq Scan` cho bản sao, hãy đối chiếu số dòng bị loại ở `Filter`.

`correlation` đo tương quan giữa thứ tự vật lý và thứ tự giá trị cột. Do `ANALYZE` có thể lấy mẫu ngẫu nhiên, hai lần chạy trên bản sao cho kết quả 0,025 và 0,027. Cả hai đều gần 0. Giá trị gần −1 cũng có thể phù hợp với min/max vì dữ liệu được lưu theo chiều ngược. Hãy kiểm tra thêm số trang thực tế phải đọc vì khả năng loại vùng phụ thuộc độ rộng min/max trong từng nhóm trang.

### Khi nào chọn BRIN?

- **Ưu điểm.** Chỉ lưu tóm tắt cho từng vùng. Phù hợp bảng sự kiện, log hoặc số đo ghi nối tiếp theo thời gian khi các truy vấn thường chỉ cần một khoảng nhỏ của lịch sử.
- **Giới hạn.** Nạp bù dữ liệu cũ vào các trang mới có thể làm rộng khoảng min/max. Với tra cứu từng mã ngẫu nhiên, B-tree thường là ứng viên đáng thử trước.
- **Điều chỉnh.** Giảm `pages_per_range` tạo thêm bản tóm tắt và có thể giảm số trang đọc thừa. Tăng tham số này làm giảm số bản tóm tắt. Giá trị 16 trong bài phục vụ thí nghiệm, không phải cấu hình tối ưu cho mọi bảng.
- **Bảo trì.** Các vùng mới chưa được tóm tắt không thể bị loại an toàn. `VACUUM` có thể tóm tắt các vùng này. Với bảng thường ghi nối tiếp, có thể cân nhắc `autosummarize` hoặc gọi `brin_summarize_new_values` sau đợt nạp dữ liệu.

Tham khảo [BRIN](https://www.postgresql.org/docs/current/brin.html) và [pg_stats](https://www.postgresql.org/docs/current/view-pg-stats.html).

## Đối chiếu cấu trúc và dung lượng

Truy vấn dưới đây xem phương thức, lớp toán tử của khóa đầu tiên và dung lượng từng index trên bảng gốc. Các index của bài đều có một khóa. `ROLLBACK` cuối khối dọn cả hai bảng tạm và các index vừa tạo.

```sql
SELECT i.indexrelid::regclass AS index_name, am.amname AS method,
       op.opcname AS operator_class,
       pg_size_pretty(pg_relation_size(i.indexrelid)) AS size
FROM pg_index AS i
JOIN pg_class AS c ON c.oid = i.indexrelid
JOIN pg_am AS am ON am.oid = c.relam
JOIN pg_opclass AS op ON op.oid = i.indclass[0]
WHERE i.indrelid = 'shipments'::regclass
ORDER BY am.amname;

ROLLBACK;
```

| Phương thức | Cột | Operator class | Dung lượng lần chạy thử |
| --- | --- | --- | ---: |
| B-tree | `fee` | `int4_ops` | 1.328 kB |
| Hash | `tracking` | `text_ops` | 2.064 kB |
| GiST | `slot` | `range_ops` | 4.752 kB |
| SP-GiST | `destination` | `quad_point_ops` | 2.824 kB |
| GIN | `tags` | `array_ops` | 88 kB |
| BRIN | `created_at` | `timestamptz_minmax_ops` | 24 kB |

Các cột có kiểu, độ dài và số giá trị phân biệt khác nhau. Bảng này cho biết chi phí lưu trữ của sáu index cụ thể. Chỉ thí nghiệm Hash và B-tree trên `tracking` so sánh hai phương thức với cùng dữ liệu đầu vào.

## Checklist áp dụng vào hệ thống thật

1. **Ghi lại truy vấn đầy đủ.** Giữ cả toán tử, kiểu tham số, `ORDER BY`, `LIMIT` và các cột cần trả về. Xác định có cần bảo đảm duy nhất hoặc ngăn chồng lấn hay không.
2. **Chọn phương thức có lớp toán tử phù hợp.** Nếu có hai ứng viên, tạo từng index riêng trên cùng bản sao dữ liệu như thí nghiệm mã vận đơn.
3. **Đo với nhiều giá trị tham số.** Thử cả khóa hiếm và phổ biến. So sánh số dòng thực, số trang heap, lượt truy cập buffer và bước sắp xếp. `Recheck Cond` xuất hiện trong plan chưa chứng minh có dòng bị loại. Xem thêm `Rows Removed by Index Recheck`.
4. **Đo chi phí ghi.** So sánh dung lượng, thông lượng nhập liệu và độ trễ p95 khi cập nhật trên bảng thường với tải đại diện. Bảng tạm trong bài chưa kiểm tra ghi WAL, tranh chấp khóa hoặc tác động của autovacuum như bảng production.
5. **Lên kế hoạch triển khai.** Với bảng thường cần tiếp tục nhận ghi, cân nhắc `CREATE INDEX CONCURRENTLY`. Lệnh này thực hiện thêm công việc và phải chạy ngoài transaction block. Không thay trực tiếp vào giao dịch thực hành ở trên.

## Liên quan

- [Tổng quan về Indexes](indexes/overview.md) · [Đọc EXPLAIN ANALYZE](explain.md)
- [PostgreSQL – Index Types](https://www.postgresql.org/docs/current/indexes-types.html) · [Operator Classes](https://www.postgresql.org/docs/current/indexes-opclass.html)
- [PostgreSQL – Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
