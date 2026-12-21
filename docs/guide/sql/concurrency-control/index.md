# Concurrency Control trong PostgreSQL

Một báo cáo đọc xong nhưng chưa đóng transaction. Đội vận hành triển khai thêm một cột. Vài giây sau, cả truy vấn tra cứu đơn hàng cũng phải chờ dù chưa ai sửa đơn đó. Bài này dùng **ba phiên độc lập** để tìm nguyên nhân và giới thiệu cách chọn cơ chế kiểm soát truy cập đồng thời.

## Bắt đầu từ quy tắc phải giữ

Transaction gom các thay đổi thành một đơn vị cùng thành công hoặc cùng thất bại. Khi hai transaction chạy xen kẽ, cần quyết định thêm **mỗi phiên được nhìn thấy gì** và **thao tác nào được phép tiếp tục**.

| Câu hỏi khi thiết kế | Bài thực hành | Điều cần quan sát |
| --- | --- | --- |
| Vì sao hai phiên thấy hai giá của cùng một món? | [Introduction to MVCC](../../../operations/high-level-database-concepts/co-che-mvcc.md) | Snapshot, `xmin`, `xmax` và phiên bản dòng |
| Hai bộ phận cùng duyệt chi có thể vượt ngân sách không? | [Transaction Isolation](transaction-isolation.md) | Lost update, write skew và `40001` |
| Hai worker nhận việc mà không xử lý trùng bằng cách nào? | [Explicit Locking](explicit-locking.md) | `NOWAIT`, `SKIP LOCKED`, savepoint và advisory lock |
| Vì sao hai lệnh chuyển kho khóa lẫn nhau? | [Deadlocks](deadlocks.md) | Vòng chờ, `40P01` và thứ tự khóa |
| Làm sao ngăn lịch trùng khi chưa có dòng để khóa? | [Data Consistency](data-consistency.md) | Exclusion constraint, idempotency và snapshot của một câu lệnh |
| Hai dòng cùng trang có phải chờ nhau đến commit? | [Page-Level Locking](page-level-locking.md) | `Lock`, `LWLock`, `BufferContent` và cách lấy mẫu |

## Chuẩn bị cho cả chương

1. Dùng **database thử nghiệm riêng**, PostgreSQL 15 trở lên, cùng role có quyền tạo bảng trong schema `public`. Các kết quả trong chương được kiểm tra trên PostgreSQL 16.15 với cấu hình mặc định của cụm thử nghiệm. Mỗi bài tạo bảng thường tên `cc_…` riêng để các phiên nhìn thấy cùng dữ liệu.
2. Mở các kết nối trực tiếp A, B và C vào **cùng database trên cùng primary**. Dùng ba cửa sổ psql hoặc ba kết nối riêng trong công cụ SQL. Tránh qua pool đổi backend giữa các lệnh. Kiểm tra mỗi cửa sổ bằng `SELECT current_database(), current_user, pg_backend_pid();`. Database và role phải giống nhau, PID phải khác nhau.
3. Bật autocommit, gửi từng câu lệnh theo thứ tự đánh số, chỉ mở transaction ở nơi có `BEGIN`. Trong psql có thể dùng `\set VERBOSITY verbose` để thấy SQLSTATE. Khi một bước ghi **chờ**, gửi lệnh rồi chuyển ngay sang phiên chỉ định. Nếu công cụ tự rollback khi gặp lỗi, tắt hành vi đó trong phiên thử để quan sát đúng các bước phục hồi.
4. Kiểm tra tên bảng trước khi chạy. Nếu `CREATE TABLE` báo đã tồn tại, dừng và dùng database thử nghiệm sạch. Khi dừng giữa chừng, giải phóng transaction giữ khóa trước, chạy `ROLLBACK` ở các phiên còn transaction rồi chỉ dọn bảng do bài vừa tạo. Đóng kết nối sau mỗi bài.

!!! warning "Giới hạn an toàn"
    Các bài cố ý tạo tình huống chờ, deadlock, lỗi ràng buộc và có lệnh dọn dữ liệu. Không chạy trên hệ thống dùng chung cho nghiệp vụ. Nếu phiên chờ tự thoát trước bước kế tiếp, kiểm tra `SHOW lock_timeout;`, `SHOW statement_timeout;` và chính sách timeout của client.

## Thực hành — Vì sao một migration chặn cả truy vấn đọc?

`SELECT` thông thường lấy khóa bảng `ACCESS SHARE`. Các phiên đọc cùng tồn tại được. Lệnh `ALTER TABLE … ADD COLUMN` bên dưới cần `ACCESS EXCLUSIVE`, xung đột với mọi mức khóa bảng. Chỉ thêm cột nullable vẫn phải lấy khóa dù không cần viết lại toàn bộ dữ liệu.

### 1. Giữ transaction đọc mở

**Bước 1 · Phiên A — tạo dữ liệu và để autocommit hoàn tất**

```sql
CREATE TABLE public.cc_dispatch (
    id integer PRIMARY KEY,
    state text NOT NULL
);
INSERT INTO public.cc_dispatch VALUES (10, 'packed');
```

**Bước 2 · Phiên A — đọc được `packed`, chưa commit**

```sql
SET application_name = 'cc_reader';
BEGIN;
SELECT state FROM public.cc_dispatch WHERE id = 10;
```

Lệnh đọc đã xong, nhưng transaction còn giữ `ACCESS SHARE`. Lúc đang đợi người dùng gõ lệnh tiếp theo, A ở trạng thái `idle in transaction`.

### 2. Xếp hàng hai yêu cầu

**Bước 3 · Phiên B — migration chờ A, chuyển sang C**

```sql
SET application_name = 'cc_migration';
BEGIN;
ALTER TABLE public.cc_dispatch ADD COLUMN shipped_at timestamptz;
```

**Bước 4 · Phiên C — truy vấn API cũng chờ, chuyển sang A**

```sql
SET application_name = 'cc_api';
SELECT state FROM public.cc_dispatch WHERE id = 10;
```

C chỉ cần `ACCESS SHARE`, tương thích với khóa A đang giữ. Tuy vậy, yêu cầu `ACCESS EXCLUSIVE` của B đã đứng trước C trong hàng đợi. C không thể vượt qua yêu cầu xung đột đó.

### 3. Xác định phiên chặn trực tiếp và nguyên nhân ban đầu

**Bước 5 · Phiên A — xem chuỗi chờ khi B và C còn đang chạy**

```sql
SELECT w.application_name AS waiting, w.wait_event_type, w.wait_event,
       b.application_name AS blocker, b.state AS blocker_state
FROM pg_stat_activity AS w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS p(pid)
LEFT JOIN pg_stat_activity AS b ON b.pid = p.pid
WHERE w.datname = current_database()
  AND w.application_name IN ('cc_api', 'cc_migration')
ORDER BY waiting;
```

| Phiên đang chờ | Loại chờ | Phiên chặn trực tiếp | Nguyên nhân |
| --- | --- | --- | --- |
| `cc_api` | `Lock / relation` | `cc_migration` | B đứng trước trong hàng đợi, còn gọi là *soft block* |
| `cc_migration` | `Lock / relation` | `cc_reader` | A đã giữ khóa xung đột, còn gọi là *hard block* |

Ở lần đo, `blocker_state` của A là `active` vì chính A đang chạy truy vấn quan sát. Nếu dùng một phiên thứ tư để kiểm tra khi A đứng yên, bạn có thể thấy `idle in transaction`. Tên ứng dụng ở đây giúp nhận diện vai trò, trên hệ thống thật cần đối chiếu thêm PID, database và thời điểm mở transaction.

### 4. Giải phóng lần lượt

**Bước 6 · Phiên A — cho phép B lấy khóa**

```sql
COMMIT;
```

Đợi B nhận kết quả `ALTER TABLE`. **C vẫn chờ** vì B còn giữ `ACCESS EXCLUSIVE` trong transaction chưa kết thúc.

**Bước 7 · Phiên B — hủy thay đổi cấu trúc**

```sql
ROLLBACK;
```

C nhận `packed`. Ba phiên tạo một chuỗi chờ `C → B → A`. Không có cạnh từ A quay lại, nên cơ chế phát hiện deadlock sẽ không tự giải phóng chuỗi này.

**Bước 8 · Phiên A — dọn bảng sau khi C đọc xong**

```sql
DROP TABLE public.cc_dispatch;
RESET application_name;
```

**Bước 9 · Phiên B**

```sql
RESET application_name;
```

**Bước 10 · Phiên C**

```sql
RESET application_name;
```

## Cách xử lý khi triển khai thật

- **Trước migration**, kiểm tra transaction cũ trên bảng đích, chọn thời điểm và ngân sách chờ. Dùng `SET LOCAL lock_timeout` trong transaction migration phù hợp để giới hạn từng lần xin khóa. Kiểm tra framework có tự gói các bước DDL vào một transaction dài hay không.
- **Khi có hàng đợi**, lần theo `pg_blocking_pids` đến đầu chuỗi. Nếu migration chưa lấy được khóa, phối hợp với người triển khai để hủy lần thử và rollback khi cần. Trong tình huống trên, loại yêu cầu đang đợi của B cho phép C đọc ngay cả khi A vẫn còn mở.
- **Sau khi lấy được khóa**, kết thúc transaction ngay khi DDL cần thiết hoàn tất. Tách backfill theo lô nếu nghiệp vụ cho phép. Đừng để transaction giữ khóa trong lúc chờ phê duyệt, gọi HTTP hoặc xuất báo cáo.
- **Theo dõi kết quả**, so độ trễ p95 của API, số phiên chờ `Lock` và tuổi transaction trước, trong và sau migration. Tránh truy vấn `pg_blocking_pids` liên tục cho mọi PID vì hàm cần truy cập trạng thái dùng chung của lock manager.

## Tra nhanh khi một bước báo lỗi

Ưu tiên lưu SQLSTATE của lỗi đầu tiên cùng mã request, PID và tên thao tác. Đừng chỉ lưu thông báo của câu tiếp theo khi transaction đã lỗi.

| SQLSTATE | Tình huống | Cách xử lý đầu tiên |
| --- | --- | --- |
| `55P03` | `NOWAIT` gặp dòng bận hoặc hết `lock_timeout` | Phục hồi transaction, kiểm tra chính sách chờ hoặc chọn việc khác |
| `57014` | Câu lệnh bị hủy, có thể do `statement_timeout` | Kiểm tra nguồn hủy, thời gian đã dùng và thời hạn còn lại |
| `40P01` | Phát hiện deadlock | Dựng lại thứ tự khóa, thử lại cả transaction nếu còn phù hợp |
| `40001` | Không thể tiếp tục theo mức cô lập đã chọn | Mở transaction mới, đọc và ra quyết định lại |
| `23P01` hoặc `23505` | Vi phạm exclusion constraint hoặc unique constraint | Xác định ràng buộc bị vi phạm, kiểm tra lịch trùng hoặc mã yêu cầu lặp trước khi quyết định |
| `25P02` | Câu tiếp theo chạy trong transaction đã lỗi | Tìm lỗi gốc, `ROLLBACK` hoặc quay về savepoint còn hợp lệ |

## Câu hỏi phỏng vấn

??? question "MVCC cho phép đọc khi đang ghi. Vì sao SELECT ở C vẫn chờ?"
    MVCC giải quyết việc chọn phiên bản dòng. Quyền truy cập cấu trúc bảng vẫn cần khóa. Ở đây yêu cầu độc quyền của DDL đang xếp hàng nên cả phép đọc đến sau cũng bị chặn.

??? question "Một phiên không chạy SQL có thể là nguyên nhân sự cố không?"
    Có. Xem `state`, `xact_start` và khóa đang giữ. Lúc `idle in transaction`, cột `query` thường chứa câu vừa chạy. Hủy một câu lệnh đã kết thúc không đóng transaction còn mở.

??? question "Nếu chỉ có 20 dòng dữ liệu, có thể bỏ qua bước kiểm tra khóa trước migration?"
    Thời gian xử lý sau khi có khóa và thời gian chờ để lấy khóa là hai đại lượng khác nhau. Một transaction chưa đóng vẫn có thể chặn DDL trên bảng chỉ có một dòng như bài thử.

## Liên quan

- [Transactions và MVCC](../transactions.md) · [Truy vấn chờ lock](../../../troubleshooting/locking.md)
- [PostgreSQL – Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html) · [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) · [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [pg_blocking_pids](https://www.postgresql.org/docs/current/functions-info.html) · [Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html) · [PostgreSQL DBA Roadmap](https://roadmap.sh/postgresql-dba)
- [Mã lỗi PostgreSQL](https://www.postgresql.org/docs/current/errcodes-appendix.html) · [Cách xử lý serialization failure](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
