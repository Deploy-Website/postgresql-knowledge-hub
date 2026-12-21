# Expression Indexes trong PostgreSQL

Một hệ thống cho phép đăng nhập bằng `User321` hoặc `USER321`. Trong cùng một tổ chức, hai cách viết phải trỏ tới **cùng một tài khoản**. Hai tổ chức khác nhau vẫn được dùng tên đó. Bài này dùng một expression index để vừa tra cứu vừa bảo đảm quy tắc duy nhất, sau đó xét trường hợp nên viết lại điều kiện thời gian.

## Khi nào cần lưu kết quả biểu thức?

B-tree trên `login` sắp theo giá trị gốc. Khi truy vấn so sánh `lower(login)`, thứ tự đó không nhất thiết trùng với thứ tự sau khi chuyển chữ thường. **Expression index** lưu kết quả tính sẵn, chẳng hạn cặp `(tenant_id, lower(login))`. PostgreSQL có thể dùng kết quả làm khóa tìm kiếm và vẫn giữ cách viết ban đầu trong bảng.

| Yêu cầu | Khóa nên thử | Điểm cần thống nhất |
| --- | --- | --- |
| Tên chính xác trong tổ chức | `(tenant_id, login)` | Quy tắc so sánh của kiểu và collation |
| Bỏ qua hoa thường | `(tenant_id, lower(login))` | Cùng phép chuyển chữ ở hai vế |
| Bỏ cả khoảng trắng ở hai đầu | `(tenant_id, lower(btrim(login)))` | Quy tắc xử lý khoảng trắng khi ghi và khi đọc |
| Tìm theo một ngày địa phương | `(created_at)` với hai biên thời gian | Múi giờ áp dụng cho ngày báo cáo |

Tên hàm gọi trực tiếp như `lower(login)` không cần cặp ngoặc riêng ngoài ngoặc danh sách khóa. Với biểu thức tổng quát, bọc cả biểu thức trong ngoặc, như phép ép kiểu ngày ở cuối bài.

## Thực hành đăng nhập theo tổ chức

Chạy tuần tự trong cùng phiên PostgreSQL 15 trở lên, trên database thử nghiệm. Kết quả minh họa lấy từ PostgreSQL 16.15 với locale `C` và tên ASCII. Dùng `ROLLBACK` nếu muốn dừng giữa chừng.

### 1. Đã có index trên tên gốc

Mỗi tổ chức có 10.000 tài khoản, từ `User0` đến `User9999`. Hãy dự đoán phần nào của điều kiện xuất hiện trong `Index Cond`.

```sql
BEGIN;
CREATE TEMP TABLE login_accounts (
    id integer PRIMARY KEY,
    tenant_id integer NOT NULL,
    login text NOT NULL,
    created_at timestamptz NOT NULL
);

INSERT INTO login_accounts
SELECT n, 1 + (n - 1) % 10, 'User' || ((n - 1) / 10),
       timestamptz '2026-01-01 00:00+00' + n * interval '1 minute'
FROM generate_series(1, 100000) AS g(n);

CREATE INDEX login_raw ON login_accounts (tenant_id, login);
ANALYZE login_accounts;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM login_accounts
WHERE tenant_id = 7 AND lower(login) = lower('USER321');
```

Ở lần đo, `Bitmap Index Scan` dùng được `tenant_id = 7`, trả 10.000 vị trí. `Bitmap Heap Scan` đến 726 trang heap và loại 9.999 dòng bằng `Filter`. Việc thấy tên `login_raw` trong plan mới xác nhận PostgreSQL tận dụng được một phần khóa.

### 2. Kiểm tra xung đột trước khi thêm UNIQUE

Nếu đang có hai tài khoản khác nhau chỉ ở hoa thường, việc tạo unique index sẽ thất bại. Chạy truy vấn nhóm theo **đúng khóa dự định dùng**. Nếu có kết quả trên dữ liệu thật, xác minh chủ tài khoản và các bản ghi liên quan trước khi hợp nhất hoặc đổi tên.

```sql
SELECT tenant_id, lower(login) AS normalized, count(*)
FROM login_accounts
GROUP BY tenant_id, lower(login)
HAVING count(*) > 1;

CREATE UNIQUE INDEX login_ci ON login_accounts (tenant_id, lower(login));
ANALYZE login_accounts;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM login_accounts
WHERE tenant_id = 7 AND lower(login) = lower('USER321');
```

Dữ liệu mẫu không có nhóm trùng. `ANALYZE` sau khi tạo index giúp planner có thống kê về biểu thức. Plan mới cho thấy cả hai vế đã tham gia tìm kiếm.

```text
Index Scan using login_ci on login_accounts
  Index Cond: ((tenant_id = 7) AND (lower(login) = 'user321'::text))
  Buffers: local hit=1 read=3
```

Truy vấn trả một dòng, `id = 3217`. Tổng lượt truy cập buffer cục bộ tại node trên cùng giảm từ 768 xuống 4. Đối chiếu số dòng và điều kiện trước khi so thời gian chạy vì cache có thể khác giữa hai lần.

!!! warning "Kiểm tra trước vẫn có thể gặp ghi đồng thời"
    Hai phiên có thể cùng thấy một tên còn trống. Dùng unique index để phân xử khi ghi và xử lý xung đột ở ứng dụng. Với bảng thường đang nhận ghi, lập kế hoạch cho `CREATE UNIQUE INDEX CONCURRENTLY` ngoài transaction block và kiểm tra trạng thái nếu lệnh thất bại.

### 3. Kiểm thử ghi trùng và thay đổi nhỏ trong ORM

Lệnh đầu mô phỏng đăng ký trùng. Lệnh sau mô phỏng phiên bản ứng dụng vừa thêm bước cắt khoảng trắng.

```sql
INSERT INTO login_accounts VALUES (100001, 7, 'uSeR321', now())
ON CONFLICT (tenant_id, lower(login)) DO NOTHING
RETURNING id;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id FROM login_accounts
WHERE tenant_id = 7 AND lower(btrim(login)) = 'user321';
```

- `RETURNING` trả 0 dòng. Tên `uSeR321` thuộc cùng tổ chức và có cùng khóa chuẩn hóa. `DO NOTHING` giữ nguyên tài khoản cũ.
- Với `lower(btrim(login))`, lần chạy vẫn dùng `login_ci` nhưng chỉ dùng phần `tenant_id` để tìm kiếm. `Rows Removed by Filter` trở lại 9.999. Dữ liệu mẫu tình cờ không có khoảng trắng, planner không thể giả định hai biểu thức luôn tương đương.

Nếu chỉ cần bỏ khoảng trắng ở **đầu vào**, chuẩn hóa tham số và giữ `lower(login)` ở phía cột. Nếu quy tắc áp dụng cả cho dữ liệu đã lưu, kiểm tra lại trùng lặp theo quy tắc mới rồi đồng bộ truy vấn, index và đích `ON CONFLICT`.

!!! note "Xác định thế nào là hai tên giống nhau"
    `lower` phụ thuộc quy tắc chữ hoa thường theo locale. Nó không tự bỏ dấu, chuẩn hóa Unicode hay cắt khoảng trắng. Kiểm thử bộ tên thực và collation của database đích. Bài dùng `NOT NULL` vì unique index mặc định cho phép nhiều giá trị `NULL`.

## Thực hành báo cáo theo ngày

### Phương án A — giữ cột thời gian nguyên dạng

Cần đếm tài khoản tạo trong ngày 01/02/2026 theo giờ Việt Nam. Biểu diễn ngày bằng khoảng **từ đầu ngày đến trước đầu ngày kế tiếp**. Cách này dùng được cho báo cáo theo giờ và nhiều múi giờ chỉ bằng cách thay hai biên.

```sql
CREATE INDEX login_created ON login_accounts (created_at);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT count(*) FROM login_accounts
WHERE created_at >= timestamptz '2026-02-01 00:00 Asia/Ho_Chi_Minh'
  AND created_at <  timestamptz '2026-02-02 00:00 Asia/Ho_Chi_Minh';
```

Cả hai biên xuất hiện trong `Index Cond` của `login_created`. Tránh cận trên `23:59:59` vì còn phần lẻ giây. `BETWEEN` với đầu ngày tiếp theo lại nhận cả đúng thời điểm đó. Với vùng có đổi giờ mùa hè, tính từng mốc nửa đêm theo lịch địa phương, đừng mặc định mọi ngày dài 24 giờ.

### Phương án B — cố định ngày nghiệp vụ trong index

Với `timestamptz`, kết quả `created_at::date` phụ thuộc `TimeZone` của phiên. PostgreSQL yêu cầu hàm và toán tử trong định nghĩa index có tính `IMMUTABLE`. Chuyển sang giờ địa phương tại múi giờ cụ thể trước khi lấy ngày.

```sql
CREATE INDEX login_day ON login_accounts
    (((created_at AT TIME ZONE 'Asia/Ho_Chi_Minh')::date));
ANALYZE login_accounts;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT count(*) FROM login_accounts
WHERE (created_at AT TIME ZONE 'Asia/Ho_Chi_Minh')::date = DATE '2026-02-01';

ROLLBACK;
```

Lần đo dùng `Index Scan` trên `login_day`. Ở cả hai phương án, node quét trả 1.440 dòng cho `Aggregate`. Nếu chỉ nhìn `actual rows=1` ở node tổng hợp, bạn sẽ bỏ qua số dòng thật sự được đếm.

Ưu tiên thử A khi đã có index thời gian dùng chung. Cân nhắc B khi truy vấn lặp lại đúng biểu thức theo một múi giờ cố định. Đổi sang ngày UTC làm thay đổi cả khóa cần tìm lẫn ý nghĩa báo cáo.

## Chi phí vận hành

- Mỗi lần chèn và mỗi cập nhật không dùng được HOT đều có chi phí tính biểu thức cho index. Thay đổi `login` có thể làm mất cơ hội HOT kể cả khi chỉ đổi chữ hoa. Kiểm tra thông lượng ghi và tỷ lệ `n_tup_hot_upd / n_tup_upd` theo cùng khoảng đo.
- Không gắn nhãn `IMMUTABLE` cho hàm đọc bảng cấu hình hoặc thời gian hiện tại để vượt qua kiểm tra DDL. Khi kết quả thay đổi mà dòng gốc không đổi, khóa đã lưu có thể sai. Nếu đổi logic hàm tự viết, rà các index phụ thuộc và lập kế hoạch xây lại.
- Trước khi bỏ `login_raw`, kiểm tra cả truy vấn phân biệt hoa thường và yêu cầu sắp xếp theo tên gốc. `login_ci` bảo đảm một quy tắc duy nhất khác.

## Câu hỏi phỏng vấn

??? question "Tên hàm phải giống từng ký tự trong SQL mới dùng được index?"
    Planner so khớp biểu thức sau khi phân tích và biến đổi truy vấn. Khoảng trắng trong cú pháp hay bí danh bảng không phải vấn đề. Thêm hàm, đổi kiểu hoặc collation có thể làm thay đổi biểu thức hoặc toán tử so sánh. Xem `Index Cond` và `Filter` trong SQL thực do ORM sinh.

??? question "Tạo UNIQUE (tenant_id, login) rồi chỉ dùng lower khi SELECT có đủ không?"
    Với `text` và collation phân biệt hoa thường trong bài, hai cách viết có thể cùng được ghi. Khi đó truy vấn đăng nhập có thể trả hai tài khoản. Cần thực thi tính duy nhất trên đúng giá trị đã chuẩn hóa.

??? question "Nếu chỉ cần cải thiện ước lượng cho biểu thức thì có cần thêm index?"
    Có thể thử `CREATE STATISTICS` trên biểu thức rồi `ANALYZE`. Thống kê giúp planner ước lượng số dòng nhưng không cung cấp đường tìm kiếm hay bảo đảm duy nhất. So sánh ước lượng với số dòng thực trước khi quyết định.

## Liên quan

- [Multicolumn Indexes](multicolumn-indexes.md) · [Partial Indexes](partial-indexes.md) · [Ngày giờ trong PostgreSQL](../../sql/data-types/datetime-types.md)
- [PostgreSQL – Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html) · [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · [INSERT và ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [AT TIME ZONE](https://www.postgresql.org/docs/current/functions-datetime.html#FUNCTIONS-DATETIME-ZONECONVERT) · [CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html) · [Heap-Only Tuples](https://www.postgresql.org/docs/current/storage-hot.html)
