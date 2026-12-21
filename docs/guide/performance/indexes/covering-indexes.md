# Covering Indexes và Index Only Scan

Màn hình đối soát cần mã biên lai, số tiền và loại tiền của 50 giao dịch. Sau khi thêm `INCLUDE`, truy vấn có `Index Only Scan` và `Heap Fetches: 0`. Nhân viên chỉ sửa ghi chú, một cột nằm ngoài index, nhưng truy vấn lại phải đến heap 50 lần. Vì sao?

Bài này tách hai vấn đề khi thiết kế index cho báo cáo. **Index có đủ dữ liệu để trả kết quả không? PostgreSQL có thể xác nhận dòng hiển thị mà không đọc heap không?**

## Khóa tìm kiếm và cột đi kèm

Một index được gọi là **covering index** đối với một truy vấn khi nó cung cấp đủ dữ liệu mà truy vấn cần từ bảng. Cùng index có thể bao phủ màn hình danh sách nhưng thiếu cột cho màn hình chi tiết.

Với B-tree `(merchant_id, id) INCLUDE (amount, currency)`, các trang lá có cả khóa và các giá trị đi kèm, gọi là *payload*.

| Khả năng | Khóa `merchant_id, id` | Cột `INCLUDE` |
| --- | --- | --- |
| Dẫn đường đến phạm vi cần quét | Có, tùy điều kiện và thứ tự khóa | Không |
| Cung cấp thứ tự cho `ORDER BY` | Có, nếu thứ tự khớp | Không |
| Cung cấp giá trị cho kết quả hoặc kiểm tra `Filter` | Có | Có |
| Tham gia kiểm tra duy nhất nếu khai báo `UNIQUE` | Có | Không |

B-tree hỗ trợ index-only scan. GiST và SP-GiST có thể hỗ trợ tùy operator class. GIN lưu thành phần của giá trị nên không hỗ trợ kiểu scan này. Ngay cả với B-tree, planner còn so chi phí với các phương án khác.

## Tại sao vẫn cần heap?

Theo MVCC, hai transaction có thể thấy các phiên bản khác nhau của cùng một dòng. B-tree thông thường không lưu đủ thông tin để tự quyết định phiên bản nào hiển thị với snapshot hiện tại.

1. Executor tìm mục phù hợp trong index và xác định trang heap tương ứng.
2. Executor tra **visibility map**. Nếu bit `all-visible` của trang đã bật, các dòng trên trang được biết là hiển thị với mọi transaction cần xét. Executor có thể lấy giá trị ngay từ index.
3. Nếu bit chưa bật, executor đến heap để kiểm tra. `Heap Fetches` đếm các lần cần làm việc này, kể cả khi trang đã có trong buffer.

`UPDATE` có thể xóa bit của cả trang. `VACUUM` có thể đánh dấu lại khi đủ điều kiện. Vì bit thuộc về **trang**, sửa một dòng còn có thể ảnh hưởng tới việc đọc các dòng khác cùng trang.

## Thực hành với sổ biên lai

!!! warning "Chạy với autocommit bật"
    Dùng một phiên thử nghiệm PostgreSQL 15 trở lên với `track_counts` bật. Gửi từng câu lệnh riêng, đặc biệt là `VACUUM`. Trong psql có thể chạy tệp SQL bằng `\i` với autocommit mặc định. Không bọc cả bài trong một transaction vì `VACUUM` phải chạy bên ngoài. Chỉ bước 6 mở transaction riêng. Bảng tạm được xóa ở cuối bài hoặc khi đóng phiên.

### 1. Đo chi phí với khóa tìm kiếm

Mỗi điểm bán có 100 biên lai nằm rải trong 100.000 dòng. `fillfactor = 80` chừa khoảng trống trên trang cho thí nghiệm cập nhật. `VACUUM (ANALYZE)` tạo điều kiện ban đầu thuận lợi cho việc bỏ qua heap và thu thập thống kê.

```sql
CREATE TEMP TABLE cv_receipts (
    id integer PRIMARY KEY,
    merchant_id integer NOT NULL,
    amount integer NOT NULL,
    currency text NOT NULL,
    note text NOT NULL
) WITH (fillfactor = 80);

INSERT INTO cv_receipts
SELECT n, 1 + (n - 1) % 1000, 10000 + n % 7000, 'VND', repeat('x', 80)
FROM generate_series(1, 100000) AS g(n);

CREATE INDEX cv_key ON cv_receipts (merchant_id, id);
VACUUM (ANALYZE) pg_temp.cv_receipts;

SELECT pg_size_pretty(pg_relation_size('cv_key')) AS key_size;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, amount, currency FROM cv_receipts
WHERE merchant_id = 42 ORDER BY id LIMIT 50;
```

Dù vừa chạy `VACUUM`, `cv_key` vẫn thiếu `amount` và `currency`. PostgreSQL 16.15 dùng `Index Scan` để lấy hai giá trị này từ heap. Nếu chỉ cần `id`, khóa hiện tại đã có đủ dữ liệu cho truy vấn đó.

### 2. Giữ nguyên truy vấn và thêm hai cột trả về

```sql
DROP INDEX pg_temp.cv_key;
CREATE INDEX cv_cover ON cv_receipts (merchant_id, id)
INCLUDE (amount, currency);

SELECT pg_size_pretty(pg_relation_size('cv_cover')) AS cover_size;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, amount, currency FROM cv_receipts
WHERE merchant_id = 42 ORDER BY id LIMIT 50;
```

Quan sát tên node và cả dòng ngay dưới `Index Cond`.

```text
Index Only Scan using cv_cover on cv_receipts
  Index Cond: (merchant_id = 42)
  Heap Fetches: 0
  Buffers: local hit=1 read=3
```

Ở lần đo này, các trang chứa 50 dòng đều đã được đánh dấu. Index tăng từ 2.208 kB lên 3.104 kB, thêm 896 kB, khoảng 41%. Đổi lại, tổng `local hit + local read` ở node `Limit` giảm từ 52 xuống 4. Dung lượng trên đo riêng từng index, không bao gồm primary key.

### 3. Sửa ghi chú rồi đọc ngay

```sql
UPDATE pg_temp.cv_receipts SET note = 'checked' WHERE merchant_id = 42;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, amount, currency FROM cv_receipts
WHERE merchant_id = 42 ORDER BY id LIMIT 50;
```

100 biên lai vừa đổi ghi chú. Cả `SELECT` lẫn `cv_cover` đều không dùng `note`. Tuy nhiên, việc cập nhật tạo phiên bản dòng mới và làm mất đánh dấu all-visible trên các trang liên quan. Plan vẫn ghi `Index Only Scan` nhưng `Heap Fetches` tăng lên 50.

### 4. Chạy VACUUM và đối chiếu

```sql
VACUUM pg_temp.cv_receipts;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, amount, currency FROM cv_receipts
WHERE merchant_id = 42 ORDER BY id LIMIT 50;
```

| Mốc đo trên PostgreSQL 16.15 | Node đọc | `Heap Fetches` | Lượt truy cập buffer cục bộ tại `Limit` |
| --- | --- | ---: | ---: |
| Chỉ có khóa, sau vacuum | `Index Scan` | Không có trường này | 52 |
| Thêm `INCLUDE` | `Index Only Scan` | 0 | 4 |
| Vừa sửa ghi chú | `Index Only Scan` | 50 | 54 |
| Sau vacuum lần hai | `Index Only Scan` | 0 | 4 |

Kết quả không bảo đảm cho bảng thường đang nhận ghi. Khi trang tiếp tục thay đổi hoặc snapshot cũ còn cần phiên bản trước, `VACUUM` có thể chưa đặt lại bit. `ANALYZE` riêng chỉ cập nhật thống kê phục vụ planner. Autovacuum không xử lý bảng tạm của phiên, nên bài chủ động chạy `VACUUM`.

### 5. Thêm điều kiện trên cột đi kèm

Bộ phận đối soát muốn xem 5 giao dịch theo mã tăng dần có số tiền từ 16.000 trở lên. Dự đoán vị trí của `amount` trong plan rồi chạy truy vấn.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, amount, currency FROM cv_receipts
WHERE merchant_id = 42 AND amount >= 16000
ORDER BY id LIMIT 5;
```

Lần đo có `Index Cond: (merchant_id = 42)`, `Filter: (amount >= 16000)` và `Rows Removed by Filter: 30`. Dù `Heap Fetches: 0`, executor đã kiểm tra 35 ứng viên để lấy 5 kết quả.

Nếu đặt `amount` vào khóa `(merchant_id, amount, id)`, executor có thể khoanh vùng theo số tiền nhưng các dòng sẽ được nhóm theo số tiền trước `id`. Đo thêm chi phí sắp xếp cho đúng yêu cầu `ORDER BY id LIMIT 5`, đặc biệt ở ngưỡng lọc hiếm và ngưỡng lọc phổ biến.

### 6. So sánh hai lần ghi trên cùng 100 biên lai

**Heap-Only Tuple (HOT)** cho phép PostgreSQL tạo phiên bản dòng mới trên cùng trang mà không thêm mục vào các B-tree khi dữ liệu được index không đổi và trang còn chỗ. Thử đổi lần lượt ghi chú và số tiền, đọc bộ đếm trong cùng transaction rồi hoàn tác cả hai thay đổi.

```sql
BEGIN;
CREATE TEMP VIEW cv_updates AS
SELECT n_tup_upd, n_tup_hot_upd
FROM pg_stat_xact_user_tables
WHERE relid = 'pg_temp.cv_receipts'::regclass;

SELECT 'before' AS step, * FROM cv_updates;

UPDATE pg_temp.cv_receipts SET note = 'audited' WHERE merchant_id = 42;
SELECT 'after_note' AS step, * FROM cv_updates;

UPDATE pg_temp.cv_receipts SET amount = amount + 1 WHERE merchant_id = 42;
SELECT 'after_amount' AS step, * FROM cv_updates;
ROLLBACK;

DROP TABLE pg_temp.cv_receipts;
```

Lấy số sau mỗi lệnh trừ số ngay trước nó, kể cả khi mốc `before` khác 0. `n_tup_upd` đếm số dòng cập nhật, `n_tup_hot_upd` đếm phần trong số đó dùng HOT.

| Thay đổi | Tăng `n_tup_upd` | Tăng `n_tup_hot_upd` |
| --- | ---: | ---: |
| `note` nằm ngoài index | 100 | 100 |
| `amount` thuộc `INCLUDE` | 100 | 0 |

Khi sửa ghi chú, dữ liệu trong cả hai B-tree không đổi và trang còn đủ chỗ. Khi sửa số tiền, giá trị nằm ở trang lá của `cv_cover` phải đổi theo. Kết quả 100 lần HOT ở dòng đầu phụ thuộc vào chỗ trống thực tế. Trên bảng vừa được nạp kín trang, ngay cả sửa ghi chú cũng có thể không dùng được HOT.

## Khi nào đáng thêm INCLUDE?

- **Báo cáo kỳ đã khóa sổ.** Đo `Heap Fetches` trên kỳ cũ lẫn kỳ đang nhận giao dịch. Tỷ lệ trang all-visible của toàn bảng có thể che khuất việc truy vấn chỉ chạm vùng mới nhất.
- **Cột thường xuyên thay đổi.** Đối chiếu tỷ lệ HOT trước và sau khi thêm cột đi kèm. HOT tiết kiệm việc ghi index nhưng vẫn làm thay đổi trang heap và có thể xóa bit all-visible.
- **Dữ liệu rộng.** Tránh đưa nguyên hóa đơn JSONB hoặc ghi chú dài vào index chỉ để phục vụ `SELECT *`. B-tree có cột đi kèm không dùng deduplication. Một mục vượt giới hạn kích thước của index có thể làm thao tác ghi thất bại.
- **Đo trên tải thật.** So p95 của báo cáo, độ trễ ghi, dung lượng, lượng WAL và mức sử dụng buffer trên bảng thường với cùng cơ cấu thao tác. Bảng tạm ở đây chỉ minh họa cơ chế đọc. Đừng suy ra mức tăng thông lượng từ 52 và 4 lượt truy cập.

## Câu hỏi phỏng vấn

??? question "Nếu đặt UNIQUE (merchant_id, id) INCLUDE (amount), có chèn được cùng cặp khóa với số tiền khác không?"
    Không. `amount` không tham gia so sánh duy nhất. Đưa `amount` thành khóa thứ ba sẽ thay đổi quy tắc duy nhất của chính index đó. Khi đánh giá, còn phải xét các ràng buộc khác như primary key trên `id` trong bài.

??? question "Heap Fetches bằng 50 có nghĩa là đọc 50 trang từ ổ đĩa?"
    Không. Các lần kiểm tra có thể cùng trang hoặc trúng cache. Ngay sau `UPDATE` trong bài, cả 54 lượt truy cập đều là `local hit`. Ngay cả buffer read cũng có thể được phục vụ từ cache của hệ điều hành.

??? question "Vì sao không chạy VACUUM sau mỗi lần ghi để giữ Heap Fetches bằng 0?"
    Vacuum có chi phí duyệt trang và dọn phiên bản. Ghi mới có thể xóa bit ngay sau đó. Hãy kiểm tra nhịp ghi, thời gian giữ snapshot, lịch autovacuum và vùng dữ liệu truy vấn chạm tới. Nếu phần lớn truy vấn đọc dòng vừa cập nhật, so lại với index chỉ có khóa.

## Liên quan

- [Thứ tự khóa B-tree](multicolumn-indexes.md) · [Partial Indexes](partial-indexes.md) · [Kiểm tra cách sử dụng index](examining-index-usage.md)
- [PostgreSQL – Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) · [CREATE INDEX và INCLUDE](https://www.postgresql.org/docs/current/sql-createindex.html)
- [Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html) · [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) · [Heap-Only Tuples](https://www.postgresql.org/docs/current/storage-hot.html)
