# Page-Level Locking trong PostgreSQL

Hai kết nối cập nhật hai dòng nằm trên cùng một heap page. Phiên đầu chưa commit. Phiên sau có phải đợi không? Bài này dùng `ctid` để xác nhận vị trí dòng, so sánh với trường hợp cùng sửa một dòng, rồi dùng tám kết nối `pgbench` để quan sát tranh chấp trong shared buffers.

## Ba cơ chế thường bị nhầm

PostgreSQL đọc và ghi theo các khối dữ liệu gọi là **page** hoặc **block**. Kích thước mặc định thường là 8 KiB, kiểm tra bằng `SHOW block_size;`. Một trang heap có thể chứa phiên bản của nhiều dòng. Index có các trang riêng.

Khi một backend thay đổi cấu trúc trong trang đang nằm ở shared buffers, các backend khác cần phối hợp để không đọc trúng lúc nội dung đang thay đổi dở. PostgreSQL sử dụng khóa nội bộ chia sẻ hoặc độc quyền trong thời gian thao tác trên trang. Phần bảo vệ nội dung này có thể kết thúc từ lâu trước khi transaction commit.

| Cơ chế | Bảo vệ điều gì? | Dấu hiệu có thể thấy |
| --- | --- | --- |
| Row lock và khóa transaction | Quyền sửa hoặc khóa một dòng đang bị transaction khác giữ | `Lock / transactionid`, đôi khi `Lock / tuple` |
| Buffer content lock | Nội dung một trang trong bộ nhớ khi backend đọc hoặc sửa | `LWLock / BufferContent` |
| Buffer pin | Giữ buffer không bị tái sử dụng cho trang khác khi còn người dùng | `BufferPin / BufferPin` khi cần pin độc quyền và phải chờ |

Một backend có thể giữ pin trong khi không còn giữ content lock. Tương tự, một transaction có thể giữ row lock trong khi backend đã xử lý xong trang. Ứng dụng không có cú pháp `SELECT … FOR PAGE UPDATE` để giữ nội dung trang đến cuối transaction.

!!! note "Từ page còn xuất hiện trong pg_locks"
    `pg_locks.locktype = 'page'` mô tả một đối tượng khóa trong lock manager. Một `SIReadLock` cấp trang còn có thể là dấu vết đọc của `SERIALIZABLE`. Không dùng số dòng `locktype = 'page'` để đếm thời gian chờ `LWLock / BufferContent`.

## Thực hành 1 — Giữ nguyên trang, thay dòng đích

Dùng ba phiên A, B và C như [hướng dẫn chung](index.md). Các bước chạy trên PostgreSQL 16.15, cùng database thử nghiệm và autocommit bật. Bảng mới có tám dòng ngắn, mô phỏng tám bộ đếm. Nếu chỉ học phần SQL, có thể bỏ qua bước 8–9 và dọn bảng ở bước 10.

### 1. Xác nhận vị trí

**Bước 1 · Phiên A**

```sql
CREATE TABLE public.cc_slots (
    id integer PRIMARY KEY,
    hits integer NOT NULL DEFAULT 0
);
INSERT INTO public.cc_slots (id) SELECT generate_series(1, 8);
SELECT id, ctid FROM public.cc_slots ORDER BY id;
```

Trong lần chạy thử, `ctid` lần lượt là `(0,1)` đến `(0,8)`. Thành phần đầu là số block, bắt đầu từ 0. Thành phần sau là số thứ tự của con trỏ tới phiên bản trong trang. Chỉ tiếp tục kết luận về cùng trang nếu hai dòng 1 và 2 thật sự cùng block trên máy bạn.

### 2. Cập nhật hai dòng khác nhau

**Bước 2 · Phiên A — sửa dòng 1 và chưa commit**

```sql
BEGIN;
UPDATE public.cc_slots SET hits = hits + 1 WHERE id = 1 RETURNING id, ctid;
```

**Bước 3 · Phiên B — sửa dòng 2 khi A còn mở**

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
UPDATE public.cc_slots SET hits = hits + 1 WHERE id = 2 RETURNING id, ctid;
```

A trả `1 | (0,9)` và B trả `2 | (0,10)`. B hoàn tất lệnh trước khi A commit. Hai phiên bản mới cùng ở block 0. Khóa bảo vệ nội dung trang khi thực hiện thay đổi của A đã được nhả, dù quyền sửa dòng 1 vẫn đang thuộc A.

### 3. Chuyển sang cập nhật cùng dòng

**Bước 4 · Phiên B — chờ A, chuyển ngay sang C**

```sql
UPDATE public.cc_slots SET hits = hits + 1 WHERE id = 1 RETURNING id, hits;
```

**Bước 5 · Phiên C — xác định kiểu chờ**

```sql
SELECT a.pid, a.wait_event_type, a.wait_event,
       pg_blocking_pids(a.pid) AS blockers, l.locktype, l.mode
FROM pg_stat_activity AS a
JOIN pg_locks AS l ON l.pid = a.pid AND NOT l.granted
WHERE a.datname = current_database()
  AND a.pid IN (SELECT pid FROM pg_locks
                WHERE relation = 'public.cc_slots'::regclass);
```

Lần thử cho `Lock | transactionid`, `blockers` chứa PID của A và `mode = ShareLock` trên XID. B đang chờ kết quả transaction của A để tiếp tục sửa dòng 1. Cả hai dòng vẫn ở cùng block như bước trước.

**Bước 6 · Phiên A — giải phóng B**

```sql
COMMIT;
```

**Bước 7 · Phiên B — sau khi bước 4 trả về, commit rồi đối chiếu**

```sql
COMMIT;
SELECT id, hits, ctid FROM public.cc_slots ORDER BY id;
```

| Dòng | Giá trị cuối | `ctid` lần đo | Diễn giải |
| --- | ---: | --- | --- |
| 1 | 2 | `(0,11)` | B chờ A, sau đó áp dụng `hits + 1` trên phiên bản mới ở `READ COMMITTED` |
| 2 | 1 | `(0,10)` | B sửa được trước khi A commit |
| 3–8 | 0 | `(0,3)` đến `(0,8)` | Không tham gia cập nhật |

Thử nghiệm cho thấy **cùng trang không đồng nghĩa phải chờ đến commit**. Nó chưa đo được các lần chờ ngắn bên trong thao tác trên trang. Để quan sát loại chờ đó, cần các backend cùng chạy thay vì một phiên mở transaction rồi đứng yên.

## Thực hành 2 — Tạo tải ngắn trên một trang

Phần tùy chọn này dùng `pgbench` trên máy thử nghiệm riêng, cùng primary vừa tạo bảng. Chuẩn bị xác thực để các client kết nối được. Kiểm tra đúng host, port, role và database. Không dùng `pgbench -i` vì bài sử dụng bảng và kịch bản riêng.

### Tệp tải và lệnh shell

**Bước 8 · Tệp `slots.sql` — lưu đúng một dòng sau vào tệp văn bản**

```sql
SELECT id FROM public.cc_slots WHERE id = :client_id + 1 FOR NO KEY UPDATE;
```

Đây là script của **pgbench**. Biến `:client_id` do pgbench cấp, từ 0 đến 7 khi có tám client. Mỗi client khóa một ID khác nhau. Lệnh khóa dòng có thể sửa thông tin khóa trong tuple và phát sinh WAL dù không đổi giá trị `hits`. Mỗi lượt chạy gồm một câu trong transaction tự động.

Trong terminal riêng, thay các tham số kết nối mẫu bằng thông tin database thử nghiệm. Chuẩn bị trước câu quan sát ở bước 9 vì tải chỉ kéo dài 5 giây.

```shell
pgbench -h 127.0.0.1 -p 5432 -U lab_user -c 8 -j 2 -T 5 -n -f slots.sql lab_db
```

`-c 8` mở tám client, `-j 2` dùng hai luồng phía công cụ, `-T 5` chạy trong năm giây, `-n` bỏ bước vacuum mặc định của pgbench. Giữ đúng tám client vì tệp ánh xạ một client vào một dòng trong tám dòng đã tạo.

### Quan sát từ một kết nối khác

**Bước 9 · Phiên C — lấy mẫu khi pgbench đang chạy**

```sql
SELECT wait_event_type, wait_event, count(*) AS sessions
FROM pg_stat_activity
WHERE datname = current_database() AND application_name = 'pgbench'
  AND state = 'active'
GROUP BY wait_event_type, wait_event
ORDER BY sessions DESC;
```

Trong psql, chạy `\watch 0.1` sau truy vấn để lặp lại khoảng mỗi 100 ms, dùng Ctrl+C để dừng lặp. Nếu đã đặt `PGAPPNAME`, kiểm tra tên ứng dụng thực tế và điều chỉnh bộ lọc. Chạy bên ngoài một transaction dài để tránh giữ ảnh thống kê cũ.

| Kết quả quan sát | Cách diễn giải |
| --- | --- |
| `LWLock / BufferContent` | Backend đang chờ truy cập nội dung một trang trong bộ nhớ |
| `LWLock / BufferMapping` | Đang chờ thao tác ánh xạ block vào buffer |
| `LWLock / WALWrite` hoặc `IO / WALWrite` | Cần phân tích thêm đường ghi WAL, không quy toàn bộ độ trễ cho trang heap |
| Hai cột wait để trống | Lúc lấy mẫu không có wait event được báo cáo cho các backend đó |
| Không có dòng | Kiểm tra cửa sổ thời gian, database, tên ứng dụng và điều kiện `state = 'active'` |

Hai lần chạy trên PostgreSQL 16.15 đều dùng tám client trong 5 giây. Chương trình kiểm thử gửi lại câu quan sát sau mỗi lần nghỉ 25 ms, thường xuyên hơn ví dụ `\watch` ở trên. Mỗi lần lấy mẫu cộng số backend trong từng nhóm.

| Lượt thử | Transaction hoàn tất | Transaction lỗi | Lượt thấy `LWLock / BufferContent` | Lượt thấy `LWLock / WALWrite` |
| --- | ---: | ---: | ---: | ---: |
| 1 | 90.096 | 0 | 17 | 601 |
| 2 | 100.398 | 0 | 6 | 620 |

Dù dùng cùng kịch bản, số lượt thấy `BufferContent` thay đổi từ 17 xuống 6. Một lần chờ kéo dài có thể được đếm ở nhiều mẫu, một lần chờ ngắn có thể không lọt vào mẫu nào. Hai lượt đo này chưa đủ để kết luận nguyên nhân chênh lệch thông lượng.

!!! warning "Giới hạn của phép đo"
    Số mẫu không phải số lần xin khóa, số transaction chậm hay thời gian chờ tính bằng ms. `pg_stat_activity` cũng không cho biết chính xác block hoặc relation nào gây `BufferContent`. Tải còn chạm index, thông tin transaction và WAL. Không kết luận heap block 0 là nút thắt duy nhất. Trên máy khác, có thể không bắt gặp mẫu `BufferContent` nào.

**Bước 10 · Phiên A — dọn bảng sau khi pgbench và vòng quan sát đã dừng**

```sql
DROP TABLE public.cc_slots;
```

## Chẩn đoán trên production

1. **Phân loại wait theo thời gian.** Nếu là `Lock / transactionid`, kiểm tra PID chặn và transaction đang giữ dòng. Với `LWLock / BufferContent`, `pg_blocking_pids` có thể rỗng vì hàm này truy vấn lock manager. Không suy ra hệ thống hết tranh chấp chỉ vì mảng PID rỗng.
2. **Thu hẹp truy vấn.** Nhóm mẫu theo database, ứng dụng và `query_id` khi có. Đối chiếu khoảng tăng p95 với số client đang hoạt động, thông lượng ghi, WAL, I/O và các bảng có tần suất cập nhật cao. Truy vấn xuất hiện ở trạng thái chờ có thể là bên chịu ảnh hưởng.
3. **Đặt giả thuyết kiểm chứng được.** Ví dụ một bộ đếm tập trung gây tranh cùng dòng, nhiều bộ đếm liền kề gây cạnh tranh trên một trang, hoặc luồng insert theo khóa tăng dần dồn vào một vùng lá B-tree. Dùng cùng tải trên bản sao, chỉ đổi một yếu tố mỗi lượt.
4. **Đo hiệu quả và chi phí.** Thử giảm số writer đồng thời và so p95 với lượng việc hoàn thành mỗi giây. Nếu chia nhỏ bộ đếm, kiểm tra chi phí tổng hợp và yêu cầu chính xác tức thời. Nếu đổi `fillfactor`, đo lượng trang, tỷ lệ HOT và cache. Tham số này không tự sắp lại dữ liệu cũ.

## Câu hỏi phỏng vấn

??? question "Có thể tái hiện BufferContent bằng cách giữ BEGIN rồi chờ vài phút không?"
    Chỉ giữ transaction mở sau khi sửa dòng không giữ liên tục khóa nội dung trang. Cần các thao tác trên buffer thực sự chồng nhau. Bước 2–5 cho thấy chờ dài do cùng sửa dòng có loại sự kiện khác.

??? question "Tăng shared_buffers có giải quyết được BufferContent?"
    Nếu mọi writer đều cần sửa cùng một trang đã nằm trong bộ nhớ, cấp thêm bộ nhớ vẫn không cho phép hai bên cùng thay đổi nội dung trang đó tại một thời điểm. Phân biệt thiếu cache với tranh chấp truy cập trước khi đổi cấu hình.

??? question "Chia bảng thành nhiều partition có hết tranh chấp trang không?"
    Chỉ có tác dụng phân tán nếu luồng ghi thật sự đi đến các trang khác nhau. Partition theo tháng vẫn dồn toàn bộ giao dịch hôm nay vào cùng partition. Kiểm tra thêm index của từng partition và tác động lên truy vấn đọc.

## Liên quan

- [MVCC và ctid](../../../operations/high-level-database-concepts/co-che-mvcc.md) · [Explicit Locking](explicit-locking.md) · [Index Types](../../performance/indexes.md)
- [PostgreSQL – Page-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-PAGES) · [Locking and Indexes](https://www.postgresql.org/docs/current/locking-indexes.html) · [Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [Wait Events trên PostgreSQL 16](https://www.postgresql.org/docs/16/monitoring-stats.html) · [pgbench](https://www.postgresql.org/docs/current/pgbench.html) · [AWS – Phân tích BufferContent trên RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/wait-event.lwlockbuffercontent.html)
