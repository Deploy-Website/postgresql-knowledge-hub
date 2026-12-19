# Transactions và MVCC trong PostgreSQL

Transaction là một đơn vị công việc gồm một hoặc nhiều câu lệnh SQL. Bài này giải thích PostgreSQL quyết định phiên bản dữ liệu nào mỗi truy vấn nhìn thấy, cách chọn isolation level và cách xử lý tranh chấp khi nhiều phiên cùng thao tác.

## Tổng quan

Khi xác nhận thanh toán, ứng dụng cần đổi trạng thái đơn hàng và ghi sự kiện cho hệ thống giao hàng. Nếu thao tác ghi sự kiện thất bại, trạng thái đơn hàng cần quay về giá trị cũ. Đặt hai thao tác trong cùng transaction giúp chúng có chung kết quả commit hoặc rollback.

### Xác định ranh giới transaction

Trước khi viết SQL, hãy trả lời câu hỏi **những thay đổi nào phải cùng thành công để dữ liệu còn đúng?** Với đơn hàng, đó có thể là tạo đơn và giữ đủ hàng. Việc chờ khách xác nhận trên điện thoại nên diễn ra bên ngoài transaction để tránh giữ khóa trong suốt thời gian chờ.

1. Lấy một kết nối từ pool và mở transaction bằng `BEGIN`. Dùng chính kết nối đó cho mọi câu lệnh đến khi kết thúc transaction.
2. Kiểm tra kết quả từng thao tác bắt buộc. Ví dụ, nếu cần giữ đúng một sản phẩm, `UPDATE ... RETURNING` phải trả về đúng một dòng.
3. Nếu đủ điều kiện, gửi `COMMIT` và đợi xác nhận. Nếu thiếu hàng hoặc gặp lỗi không thể phục hồi tại chỗ, gửi `ROLLBACK` khi kết nối vẫn hoạt động.
4. Chỉ trả kết nối còn sử dụng được về pool khi transaction đã kết thúc. Nếu mất kết nối trong lúc commit, đối chiếu kết quả theo mã yêu cầu trước khi quyết định gửi lại.

!!! warning "UPDATE 0 vẫn là một câu lệnh SQL thành công"
    PostgreSQL không biết ứng dụng yêu cầu giữ hàng cho mọi đơn vừa tạo. Nếu `INSERT` tạo đơn thành công, `UPDATE` tồn kho không khớp dòng nào và ứng dụng vẫn `COMMIT`, đơn đó vẫn được lưu. Ứng dụng phải xử lý kết quả 0 dòng hoặc thiết kế câu lệnh chỉ tạo đơn khi giữ hàng thành công.

### Bốn thuộc tính ACID

| Thuộc tính ACID | Ý nghĩa trong PostgreSQL |
| --- | --- |
| **Atomicity** | Các thay đổi có tính giao dịch được xác nhận cùng nhau khi `COMMIT`, hoặc bị hủy khi `ROLLBACK`. |
| **Consistency** | PostgreSQL kiểm tra constraint như `UNIQUE`, `CHECK` và foreign key. Ứng dụng vẫn cần thiết kế cách bảo vệ các quy tắc nghiệp vụ chưa được biểu diễn bằng constraint. |
| **Isolation** | Isolation level quyết định transaction nhìn thấy thay đổi nào của các phiên khác và PostgreSQL xử lý những xung đột nào. |
| **Durability** | Với `fsync = on` và `synchronous_commit = on`, PostgreSQL đợi bản ghi WAL cần thiết được flush xuống lưu trữ cục bộ trước khi xác nhận commit của transaction ghi thông thường. Các trang dữ liệu có thể được ghi xuống đĩa sau đó. |

### Snapshot, MVCC và lock

Khi `UPDATE`, PostgreSQL tạo phiên bản mới của dòng. MVCC (Multiversion Concurrency Control) dùng **snapshot** để chọn phiên bản mà truy vấn được phép nhìn thấy. Transaction thấy các thay đổi do chính nó thực hiện trước đó. Phiên khác có thể tiếp tục thấy phiên bản cũ nếu đang dùng snapshot được lấy trước khi thay đổi commit.

`SELECT` thông thường có thể đọc phiên bản đã commit trong lúc transaction khác đang sửa dòng đó. Hai lệnh ghi cùng dòng có thể phải chờ nhau. Lệnh khóa chủ động như `SELECT ... FOR UPDATE` cũng có thể chờ và giữ row lock đến khi transaction kết thúc. Một số table lock, chẳng hạn `ACCESS EXCLUSIVE` của nhiều lệnh DDL, có thể chặn cả `SELECT` thông thường.

## Phân loại transaction

| Theo | Các chế độ | Khi dùng |
| --- | --- | --- |
| Ranh giới thực thi | Ngầm định với autocommit hoặc tường minh với `BEGIN` | Một câu lệnh gửi riêng khi bật autocommit vẫn chạy trong transaction. Dùng `BEGIN` khi nhiều câu lệnh cần commit hoặc rollback cùng nhau. Driver có thể tự mở transaction, tùy cấu hình. |
| Quyền truy cập | `READ WRITE` hoặc `READ ONLY` | Dùng `READ WRITE` cho nghiệp vụ có ghi dữ liệu. Dùng `READ ONLY` để ngăn ghi vào bảng thường trong tác vụ đọc. Chế độ này có một số ngoại lệ, chẳng hạn DML trên bảng tạm đã tồn tại. |
| Isolation level | `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE` | Chọn theo phạm vi dữ liệu cần bảo vệ và khả năng retry của ứng dụng. |
| Phạm vi commit | Transaction cục bộ hoặc two-phase commit (2PC) với bộ điều phối | Với 2PC, bộ điều phối dùng `PREPARE TRANSACTION` rồi quyết định `COMMIT PREPARED` hoặc `ROLLBACK PREPARED`. PostgreSQL cần bật `max_prepared_transactions`. Transaction đã prepare có thể giữ lock cho đến khi được giải quyết. |

### Isolation level trong PostgreSQL

- **Dirty read** xảy ra khi đọc dữ liệu chưa commit của phiên khác.
- **Non-repeatable read** xảy ra khi đọc lại cùng dòng và thấy giá trị đã được phiên khác thay đổi rồi commit.
- **Phantom read** xảy ra khi chạy lại cùng điều kiện lọc và thấy tập dòng khớp điều kiện thay đổi do phiên khác commit.
- **Serialization anomaly** xảy ra khi kết quả của các transaction đồng thời không thể thu được bằng bất kỳ thứ tự chạy tuần tự nào của các transaction đó.

| Isolation level | Snapshot | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
| --- | --- | --- | --- | --- | --- |
| `READ UNCOMMITTED` | Như `READ COMMITTED` | Không | Có thể | Có thể | Có thể |
| `READ COMMITTED` (mặc định) | `SELECT` thường lấy snapshot mới ở đầu mỗi câu lệnh | Không | Có thể | Có thể | Có thể |
| `REPEATABLE READ` | Dùng snapshot từ câu lệnh đầu tiên ngoài nhóm lệnh điều khiển transaction | Không | Không | Không | Có thể |
| `SERIALIZABLE` | Dùng snapshot như `REPEATABLE READ` và theo dõi phụ thuộc đọc–ghi bằng SSI | Không | Không | Không | Không với các transaction `SERIALIZABLE` đã commit |

Ở `READ COMMITTED`, nếu `UPDATE` chờ một phiên khác commit thay đổi trên cùng dòng, PostgreSQL kiểm tra lại `WHERE` trên phiên bản mới trước khi cập nhật. Vì vậy, điều kiện như `status = 'PENDING'` có thể loại dòng khỏi kết quả sau khi chờ. Ở `REPEATABLE READ`, thao tác ghi có thể báo `40001` nếu dòng cần sửa đã bị transaction khác thay đổi sau khi lấy snapshot. Ở `SERIALIZABLE`, PostgreSQL còn có thể báo `40001` khi phát hiện các phụ thuộc đồng thời có nguy cơ tạo kết quả không tuần tự, ngay cả khi các phiên ghi vào những dòng khác nhau.

## Cú pháp

| Lệnh | Tác dụng |
| --- | --- |
| `BEGIN` | Mở transaction tường minh. Có thể đặt chế độ ngay khi mở, ví dụ `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY`. |
| `COMMIT` | Xác nhận transaction đang hợp lệ. Ứng dụng chỉ báo nghiệp vụ thành công sau khi biết commit đã thành công. |
| `ROLLBACK` | Hủy toàn bộ transaction. |
| `SAVEPOINT ten` | Đánh dấu một điểm để có thể quay lại trong transaction hiện tại. PostgreSQL dùng savepoint để xử lý rollback từng phần. |
| `ROLLBACK TO SAVEPOINT ten` | Hủy các thay đổi sau savepoint và tiếp tục transaction hiện tại. |
| `RELEASE SAVEPOINT ten` | Xóa mốc savepoint. Các thay đổi vẫn phụ thuộc vào commit của transaction bên ngoài. |

!!! note "Khôi phục sau lỗi SQL"
    Sau một lỗi trong transaction tường minh, các câu lệnh thông thường tiếp theo có thể gặp `25P02` (`in_failed_sql_transaction`). Dùng `ROLLBACK` để kết thúc hoặc `ROLLBACK TO SAVEPOINT` nếu đã đặt savepoint trước câu lệnh lỗi. Driver cần hoàn tất việc khôi phục trước khi trả kết nối về pool.

## Ví dụ

### Tạo đơn rồi hủy khi không đủ hàng

Chạy các khối sau trong cùng một phiên mới trên database thử nghiệm. Hai bảng tạm tồn tại đến khi đóng phiên. Trước hết, tạo một sản phẩm chỉ còn một đơn vị và xác nhận dữ liệu ban đầu bằng một transaction riêng.

```sql
BEGIN;
CREATE TEMP TABLE tx_stock (
    sku text PRIMARY KEY,
    available integer NOT NULL CHECK (available >= 0)
);
CREATE TEMP TABLE tx_reservations (
    order_id bigint PRIMARY KEY,
    sku text NOT NULL REFERENCES tx_stock (sku),
    qty integer NOT NULL CHECK (qty > 0)
);
INSERT INTO tx_stock VALUES ('PEN', 1);
COMMIT;
```

Đơn 201 yêu cầu hai chiếc bút. Dùng số lượng đã ghi trên đơn để trừ kho, tránh truyền hai giá trị số lượng khác nhau cho cùng một yêu cầu.

```sql
BEGIN;
INSERT INTO tx_reservations VALUES (201, 'PEN', 2);

UPDATE tx_stock AS s
SET available = s.available - r.qty
FROM tx_reservations AS r
WHERE r.order_id = 201 AND r.sku = s.sku
  AND s.available >= r.qty
RETURNING s.sku, s.available;

SELECT count(*) AS pending_rows FROM tx_reservations;
ROLLBACK;

SELECT available FROM tx_stock WHERE sku = 'PEN';
SELECT count(*) AS saved_rows FROM tx_reservations;
```

`UPDATE` trả về **0 dòng** vì kho chỉ còn một chiếc. Câu `SELECT` trước `ROLLBACK` vẫn trả về `1`, chứng tỏ transaction còn hợp lệ và thấy đơn vừa thêm. Sau `ROLLBACK`, tồn kho vẫn là `1` và số đơn đã lưu là `0`.

Thử lại với đúng một chiếc. Lần này dùng kết quả `RETURNING` làm nguồn cho `INSERT`. Nếu không giữ được hàng, truy vấn con không trả về dòng nào để tạo đơn.

```sql
BEGIN;
WITH reserved AS (
    UPDATE tx_stock
    SET available = available - 1
    WHERE sku = 'PEN' AND available >= 1
    RETURNING sku
)
INSERT INTO tx_reservations (order_id, sku, qty)
SELECT 202, sku, 1 FROM reserved
RETURNING order_id, sku, qty;
COMMIT;

SELECT s.sku, s.available, r.order_id, r.qty
FROM tx_stock AS s
JOIN tx_reservations AS r ON r.sku = s.sku;
```

Kết quả là `PEN | 0 | 202 | 1`. Nếu `INSERT` vi phạm khóa chính, cả phần trừ kho trong cùng câu lệnh cũng bị hủy. Nếu lệnh trả về 0 dòng, ứng dụng vẫn phải báo rằng yêu cầu giữ hàng chưa thành công.

### Xác nhận thanh toán và ghi transactional outbox

Chạy phần thiết lập với autocommit bật trong một phiên trên database thử nghiệm. Bảng tạm giữ dữ liệu mẫu trong phiên đó. Trong ứng dụng, dùng bảng thường để tiến trình phát sự kiện có thể đọc outbox sau commit.

```sql
CREATE TEMP TABLE tx_orders (
    id bigint PRIMARY KEY,
    status text NOT NULL CHECK (status IN ('PENDING', 'PAID'))
);

CREATE TEMP TABLE tx_outbox (
    order_id bigint NOT NULL REFERENCES tx_orders (id),
    event_type text NOT NULL,
    PRIMARY KEY (order_id, event_type)
);

INSERT INTO tx_orders (id, status) VALUES (1001, 'PENDING');
```

Trong luồng mẫu, mỗi đơn hàng chỉ phát sinh một sự kiện `order.paid`. Dùng `UPDATE ... RETURNING` để chỉ ghi sự kiện khi đơn thực sự chuyển trạng thái.

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

WITH paid_order AS (
    UPDATE tx_orders
    SET status = 'PAID'
    WHERE id = 1001 AND status = 'PENDING'
    RETURNING id
)
INSERT INTO tx_outbox (order_id, event_type)
SELECT id, 'order.paid'
FROM paid_order
RETURNING order_id, event_type;

COMMIT;
```

Lần đầu trả về một dòng `(1001, order.paid)`. Chạy lại cả khối trả về 0 dòng vì đơn đã ở trạng thái `PAID`. Với API thực tế, kết quả 0 dòng có thể do đơn không tồn tại hoặc đã ở trạng thái khác. Ứng dụng cần phân loại theo quy tắc nghiệp vụ trước khi trả kết quả.

Lệnh `WITH ... INSERT` là một câu lệnh, nên bản thân nó đã chạy nguyên tử khi bật autocommit. Khối `BEGIN` và `COMMIT` trong ví dụ thể hiện ranh giới để có thể thêm các câu lệnh khác thuộc cùng nghiệp vụ.

Tiến trình phát sự kiện đọc bản ghi outbox đã commit rồi gửi đến message broker. Nếu tiến trình dừng sau khi gửi nhưng trước khi ghi nhận đã gửi, sự kiện có thể được phát lại. Consumer cần xử lý idempotent theo định danh sự kiện, ví dụ cặp `(order_id, event_type)` trong mô hình này. [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

### Quay lui một phần bằng savepoint

Tiếp tục trên cùng phiên sau ví dụ thanh toán. Chạy riêng từng khối trong client cho phép tiếp tục sau lỗi, với chế độ tự rollback khi gặp lỗi đã tắt. Ví dụ giữ đơn `1002` và bỏ qua dòng nhập trùng ID.

```sql
BEGIN;
INSERT INTO tx_orders (id, status) VALUES (1002, 'PENDING');

SAVEPOINT before_optional_row;
```

Gửi riêng câu lệnh sau. Dự kiến nhận `23505` (`unique_violation`) vì khóa chính 1001 đã tồn tại.

```sql
INSERT INTO tx_orders (id, status) VALUES (1001, 'PENDING');
```

Nếu gửi `SELECT 1;` lúc này, bạn sẽ nhận `25P02`. Gửi khối khôi phục bên dưới trên chính kết nối vừa gặp lỗi. `ROLLBACK TO` giữ lại mốc và các thay đổi trước mốc. `RELEASE` bỏ mốc khi không cần quay lại nữa.

```sql
ROLLBACK TO SAVEPOINT before_optional_row;
RELEASE SAVEPOINT before_optional_row;
COMMIT;

SELECT id, status FROM tx_orders WHERE id = 1002;
-- Kết quả: 1002 | PENDING
```

## Thực hành với hai phiên

Mở hai kết nối độc lập A và B tới cùng database thử nghiệm, cùng schema, bật autocommit. Các bài sau dùng bảng thường vì bảng tạm của A không xuất hiện trong B. Chỉ chạy khi tên bảng mẫu chưa tồn tại. Nếu tạo bảng thất bại, dừng bài tập để tránh sửa dữ liệu có sẵn.

### Hai người cùng giữ sản phẩm cuối cùng

Ở phiên A, tạo bảng dùng chung và nạp đúng một sản phẩm.

```sql
CREATE TABLE tx_demo_stock (
    sku text PRIMARY KEY,
    available integer NOT NULL CHECK (available >= 0)
);
INSERT INTO tx_demo_stock VALUES ('PEN', 1);
```

Chạy theo từng bước. **Ở bước 4, chuyển ngay sang A khi B đang chờ** để giải phóng khóa ở bước 5.

| Bước | Phiên A | Phiên B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL READ COMMITTED;` | `BEGIN ISOLATION LEVEL READ COMMITTED;` |
| 2 | `UPDATE tx_demo_stock SET available = available - 1 WHERE sku = 'PEN' AND available >= 1 RETURNING available;` → `0` | |
| 3 | | `SELECT available FROM tx_demo_stock WHERE sku = 'PEN';` → `1` |
| 4 | | `UPDATE tx_demo_stock SET available = available - 1 WHERE sku = 'PEN' AND available >= 1 RETURNING available;` → chờ A |
| 5 | `COMMIT;` | Lệnh ở bước 4 kết thúc, trả về **0 dòng** |
| 6 | | `ROLLBACK;` |

Ở bước 2, A nhận **một dòng có giá trị 0**, nghĩa là đã giữ được chiếc cuối cùng. Ở bước 3, B đọc phiên bản đã commit nên vẫn thấy 1. Khi A commit, B kiểm tra lại `available >= 1` trên phiên bản mới và không còn dòng phù hợp. Nếu ứng dụng chỉ dựa vào kết quả đọc ở bước 3 để thông báo thành công, cả hai người có thể cùng nhận xác nhận giữ hàng.

??? question "Nếu A hủy giao dịch thay vì commit thì sao?"
    Sau khi cả hai phiên đã kết thúc transaction, chạy `UPDATE tx_demo_stock SET available = 1 WHERE sku = 'PEN';` ở A. Lặp lại các bước 1–4, thay bước 5 bằng `ROLLBACK;` ở A. B sẽ nhận một dòng có giá trị `0`. Chạy `COMMIT;` ở B để giữ thay đổi này.

### So sánh snapshot khi đọc lại

Dùng lại bảng trên. Trước **mỗi lượt**, chạy `UPDATE tx_demo_stock SET available = 1 WHERE sku = 'PEN';` ở A ngoài transaction tường minh. Thực hiện lần lượt từng bước và chỉ đổi isolation level ở bước 1.

| Bước | Phiên A | Phiên B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL READ COMMITTED READ ONLY;` | |
| 2 | `SELECT available FROM tx_demo_stock WHERE sku = 'PEN';` → `1` | |
| 3 | | `UPDATE tx_demo_stock SET available = 0 WHERE sku = 'PEN';` |
| 4 | `SELECT available FROM tx_demo_stock WHERE sku = 'PEN';` | |
| 5 | `COMMIT;` | |

Ở bước 4, `READ COMMITTED` trả về `0` vì B đã commit. Đổi bước 1 thành `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;` thì bước 4 vẫn trả về `1`. Sau bước 5, truy vấn mới ở A thấy `0` trong cả hai lượt. Đây là lý do báo cáo gồm nhiều truy vấn có thể cần `REPEATABLE READ`.

Dọn bảng sau khi cả hai phiên đã kết thúc transaction.

```sql
DROP TABLE tx_demo_stock;
```

### Quan sát write skew với hai phiên

Quy tắc nghiệp vụ yêu cầu mỗi ca có ít nhất một bác sĩ trực. Hai bác sĩ có thể cùng đọc thấy hai người đang trực rồi lần lượt tự bỏ trực. Mỗi transaction sửa một dòng riêng, nên row lock của hai lệnh `UPDATE` không xung đột.

Tạo bảng thường và commit dữ liệu mẫu trên database thử nghiệm để cả hai phiên cùng truy cập được.

```sql
BEGIN;
CREATE TABLE tx_demo_on_call (
    doctor_id integer PRIMARY KEY,
    on_call boolean NOT NULL
);
INSERT INTO tx_demo_on_call (doctor_id, on_call)
VALUES (1, true), (2, true);
COMMIT;
```

Mở hai phiên trên cùng database. Chạy từng dòng của bảng theo thứ tự từ trên xuống và chỉ chuyển bước sau khi cả hai phiên chạy xong bước hiện tại. Trong ví dụ, mỗi bác sĩ chỉ chạy `UPDATE` nếu kết quả đếm ở bước 2 lớn hơn 1.

| Bước | Phiên A | Phiên B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |
| 2 | `SELECT count(*) FROM tx_demo_on_call WHERE on_call;` → `2` | `SELECT count(*) FROM tx_demo_on_call WHERE on_call;` → `2` |
| 3 | `UPDATE tx_demo_on_call SET on_call = false WHERE doctor_id = 1;` | `UPDATE tx_demo_on_call SET on_call = false WHERE doctor_id = 2;` |
| 4 | `COMMIT;` | `COMMIT;` |

Sau khi cả hai phiên commit, đếm lại trong transaction mới sẽ được `0`. Chạy `UPDATE tx_demo_on_call SET on_call = true;` và commit để đặt lại dữ liệu. Lặp lại với `SERIALIZABLE` ở cả hai phiên. Ít nhất một transaction nhận `40001` ở lúc ghi hoặc commit nếu cả hai đi theo lịch trên. Nếu lỗi xảy ra ở bước ghi, chạy `ROLLBACK` tại phiên gặp lỗi. Khi thử lại toàn bộ nghiệp vụ sau khi transaction kia commit, bước đếm trả về `1` và ứng dụng phải từ chối bỏ trực.

Khi cả hai phiên đã kết thúc transaction, dọn bảng vừa tạo trên database thử nghiệm.

```sql
DROP TABLE tx_demo_on_call;
```

## Lưu ý khi vận hành

### Giới hạn thời gian chờ trong một nghiệp vụ

Ví dụ sau dành cho một yêu cầu đọc có khóa. Các mốc 500 ms và 3 giây chỉ minh họa cách đặt giới hạn theo ngân sách thời gian của ứng dụng. Chạy trong phiên còn giữ bảng tạm `tx_orders` của ví dụ thanh toán.

```sql
BEGIN;
SET LOCAL lock_timeout = '500ms';
SET LOCAL statement_timeout = '3s';
SELECT id, status FROM tx_orders WHERE id = 1001 FOR UPDATE;
COMMIT;
```

`lock_timeout` giới hạn từng lần chờ lấy khóa. `statement_timeout` giới hạn thời gian của từng câu lệnh, tính cả thời gian chờ khóa. Cả hai không giới hạn tổng thời gian của chuỗi câu lệnh. `SET LOCAL` chỉ có hiệu lực trong transaction hiện tại nên không làm đổi cấu hình cho lượt mượn kết nối tiếp theo.

### Xử lý theo kết quả thực tế

Khi gặp `55P03` do hết thời gian chờ khóa hoặc `57014` do câu lệnh bị hủy, hãy kiểm tra nguyên nhân và thời gian còn lại của yêu cầu trước khi thử lại. `25P02` cho biết transaction đang ở trạng thái lỗi. Tìm lỗi đầu tiên trong log để xác định nguyên nhân.

| Tình huống | Cách xử lý |
| --- | --- |
| Trừ tồn kho trên một dòng | Dùng một `UPDATE` với điều kiện `available >= số_lượng` và `RETURNING` để biết có giữ hàng thành công hay không. Kết hợp `CHECK (available >= 0)` và kiểm tra số lượng yêu cầu lớn hơn 0. |
| Chuyển tiền giữa hai tài khoản | Thực hiện ghi nợ và ghi có trong cùng transaction. Khóa hai tài khoản theo cùng thứ tự ID ở mọi luồng chuyển tiền, kiểm tra số dư sau khi lấy lock và rollback nếu dữ liệu không hợp lệ. |
| Báo cáo gồm nhiều câu `SELECT` | Dùng `REPEATABLE READ READ ONLY` khi các truy vấn cần dùng cùng snapshot. Đóng transaction ngay khi đọc xong để tránh giữ snapshot trong lúc xuất file hoặc gọi dịch vụ khác. |
| Serialization failure (`40001`) hoặc deadlock (`40P01`) | Rollback nếu transaction còn mở, rồi chạy lại toàn bộ nghiệp vụ trên transaction mới, gồm cả các bước đọc và ra quyết định. Giới hạn số lần thử và dùng backoff có jitter để giảm xung đột lặp lại. |
| Mất kết nối trong khi `COMMIT` | Kết quả có thể chưa xác định ở phía client. Đọc lại theo idempotency key trên primary và dùng cùng key nếu cần gửi lại. Lưu key dưới unique constraint cùng kết quả nghiệp vụ trong một transaction. |
| Phiên `idle in transaction` | Kiểm tra `pg_stat_activity` qua `state`, `xact_start`, `backend_xmin` và dùng `pg_blocking_pids(pid)` khi có lock wait. Transaction bỏ mở có thể giữ lock. Nếu giữ snapshot cũ, nó có thể trì hoãn việc dọn các phiên bản dòng mà `VACUUM` cần loại bỏ. |

!!! warning "Phạm vi của ROLLBACK"
    Giá trị sequence đã lấy qua `nextval()` không được thu hồi khi rollback. HTTP request hoặc message đã gửi ra hệ thống bên ngoài cũng nằm ngoài phạm vi rollback của PostgreSQL.

## Câu hỏi phỏng vấn kỹ thuật cấp Senior

??? question "Hai request cùng chuyển một đơn từ PENDING sang PAID. READ COMMITTED có đủ không?"
    Đủ cho bước chuyển trạng thái trên một dòng nếu điều kiện `status = 'PENDING'` nằm trong chính `UPDATE`. Request thứ hai có thể chờ lock. Sau khi request đầu commit, PostgreSQL kiểm tra lại điều kiện và request thứ hai cập nhật 0 dòng. Dùng `RETURNING` để quyết định có ghi sự kiện hay xử lý yêu cầu lặp. Nếu quy tắc phụ thuộc vào dữ liệu ở nhiều dòng, cần đánh giá thêm cách bảo vệ quy tắc đó.

??? question "REPEATABLE READ chặn phantom read ở PostgreSQL. Vì sao vẫn có write skew?"
    Snapshot ổn định bảo đảm mỗi phiên đọc lại cùng tập dữ liệu, nhưng hai phiên vẫn có thể dựa trên cùng trạng thái cũ rồi cập nhật hai dòng khác nhau. Ví dụ ca trực vi phạm quy tắc tối thiểu một bác sĩ. Có thể dùng `SERIALIZABLE` kèm retry cho các luồng cùng thực thi quy tắc, hoặc buộc chúng khóa cùng một dòng đại diện ca trực trước khi kiểm tra dưới `READ COMMITTED`.

??? question "Khi nào dùng SELECT FOR UPDATE và khi nào dùng SERIALIZABLE?"
    Dùng `SELECT ... FOR UPDATE` khi có tập dòng hiện hữu xác định và cần đọc dữ liệu trước khi quyết định ghi. Các luồng liên quan phải tuân thủ cùng quy ước khóa. Nếu quy tắc trải trên một tập dòng theo điều kiện, kể cả các dòng chưa tồn tại, khóa các dòng hiện có có thể bỏ sót bản ghi được chèn đồng thời. `SERIALIZABLE` phù hợp khi các luồng liên quan có thể dùng cùng isolation level và chịu được việc chạy lại.

??? question "Deadlock khác lock wait và serialization failure ở điểm nào?"
    Lock wait xảy ra khi một phiên cần lock do phiên khác giữ. Deadlock có vòng chờ, PostgreSQL hủy một transaction với `40P01` để phá vòng. Serialization failure báo `40001` khi PostgreSQL không thể cho transaction tiếp tục dưới isolation level đã chọn. Lấy lock theo thứ tự nhất quán giúp giảm deadlock. Với cả hai lỗi, retry phải chạy lại các bước đọc và ghi trong transaction mới.

??? question "Client mất kết nối ngay sau khi gửi COMMIT. Làm sao tránh trừ tiền hai lần?"
    Việc mất phản hồi để ngỏ khả năng server đã commit. Client gửi lại cùng idempotency key. Server dùng unique constraint để gắn key với đúng một kết quả nghiệp vụ, trong cùng transaction với thao tác ghi nợ. Khi nhận lại key đã xử lý, server trả kết quả đã lưu và kiểm tra payload khớp với yêu cầu gốc.

??? question "COMMIT đã trả thành công nhưng primary bị crash. Giao dịch có thể mất không?"
    Cần hỏi cấu hình durability và máy chủ nào sẽ phục vụ sau sự cố. Với `fsync = on` và `synchronous_commit = on`, WAL cần thiết đã được flush cục bộ trước khi xác nhận commit của transaction ghi thông thường. Với `synchronous_commit = off`, một số transaction đã được xác nhận có thể mất khi crash. Nếu failover sang standby bất đồng bộ, standby có thể chưa nhận WAL của transaction dù WAL đã được flush trên primary.

## Liên quan

- [ACID](../../operations/high-level-database-concepts/aicd-concepts.md), [Foreign Keys và kiểm tra trì hoãn](language-and-advanced-features/foreign-keys.md) và [CRUD và JOIN](queries.md)
- PostgreSQL giải thích [ROLLBACK TO SAVEPOINT](https://www.postgresql.org/docs/current/sql-rollback-to.html), [giới hạn thời gian chờ](https://www.postgresql.org/docs/current/runtime-config-client.html) và [mã lỗi SQLSTATE](https://www.postgresql.org/docs/current/errcodes-appendix.html).

- [Cơ chế MVCC](../../operations/high-level-database-concepts/co-che-mvcc.md) và [Write-Ahead Log](../../operations/high-level-database-concepts/co-che-write-ahead-log-wal.md)
- [Xử lý idle in transaction](../../best-practices/issues/xu-ly-bay-idle-in-transaction.md) và [Chẩn đoán lock](../../troubleshooting/locking.md)
- PostgreSQL Documentation — [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html), [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) và [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- PostgreSQL Documentation — [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html), [Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html), [WAL settings](https://www.postgresql.org/docs/current/runtime-config-wal.html) và [PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
