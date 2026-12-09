# Transaction & MVCC

Transaction là một đơn vị công việc gồm một hoặc nhiều câu lệnh SQL. Bài này giải thích PostgreSQL quyết định phiên bản dữ liệu nào mỗi truy vấn nhìn thấy, cách chọn isolation level và cách xử lý tranh chấp khi nhiều phiên cùng thao tác.

## Tổng quan

Khi xác nhận thanh toán, ứng dụng cần đổi trạng thái đơn hàng và ghi sự kiện cho hệ thống giao hàng. Nếu thao tác ghi sự kiện thất bại, trạng thái đơn hàng cần quay về giá trị cũ. Đặt hai thao tác trong cùng transaction giúp chúng có chung kết quả commit hoặc rollback.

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

### Xác nhận thanh toán và ghi transactional outbox

Chạy phần thiết lập trong một phiên trên database thử nghiệm. Bảng tạm giữ dữ liệu mẫu trong phiên đó. Trong ứng dụng, dùng bảng thường để tiến trình phát sự kiện có thể đọc outbox sau commit.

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

Tiếp tục trên cùng phiên sau ví dụ thanh toán. Chạy lần lượt từng câu lệnh trong client cho phép tiếp tục sau lỗi. Ví dụ giữ đơn `1002` và bỏ qua dòng nhập trùng ID.

```sql
BEGIN;
INSERT INTO tx_orders (id, status) VALUES (1002, 'PENDING');

SAVEPOINT before_optional_row;
INSERT INTO tx_orders (id, status) VALUES (1001, 'PENDING');
-- Lỗi dự kiến 23505 do khóa chính 1001 đã tồn tại.

ROLLBACK TO SAVEPOINT before_optional_row;
RELEASE SAVEPOINT before_optional_row;
COMMIT;

SELECT id, status FROM tx_orders WHERE id = 1002;
-- Kết quả: 1002 | PENDING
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

## Lưu ý khi vận hành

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

- [Cơ chế MVCC](../../operations/high-level-database-concepts/co-che-mvcc.md) và [Write-Ahead Log](../../operations/high-level-database-concepts/co-che-write-ahead-log-wal.md)
- [Xử lý idle in transaction](../../best-practices/issues/xu-ly-bay-idle-in-transaction.md) và [Chẩn đoán lock](../../troubleshooting/locking.md)
- PostgreSQL Documentation — [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html), [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) và [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- PostgreSQL Documentation — [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html), [Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html), [WAL settings](https://www.postgresql.org/docs/current/runtime-config-wal.html) và [PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
