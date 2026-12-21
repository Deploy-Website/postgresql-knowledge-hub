# Deadlocks trong PostgreSQL

Kho 10 và kho 20 đều có 100 sản phẩm. A muốn chuyển 10 sản phẩm từ kho 10 sang 20. B đồng thời chuyển 5 sản phẩm theo chiều ngược lại. Nếu mỗi bên trừ kho nguồn trước rồi mới cộng kho đích, chúng có thể chờ nhau vô hạn nếu không có cơ chế phá vòng.

Bài này cho dừng kịch bản ở đúng lúc chỉ có **một cạnh chờ**, quan sát từ phiên C rồi chủ động tạo vòng. Sau đó chạy lại bằng chiến lược khóa theo cùng thứ tự và kiểm tra cả số lượng từng kho lẫn tổng tồn.

## Nhận diện vòng chờ

Quy ước `A → B` nghĩa là A cần một khóa mà B đang ngăn A lấy.

| Trạng thái | Đồ thị chờ | Điều gì giúp tiếp tục? |
| --- | --- | --- |
| Chờ khóa thông thường | `A → B` | B kết thúc hoặc nhả khóa phù hợp |
| Chuỗi chờ | `C → A → B` | Xử lý cạnh chặn ở đầu chuỗi |
| Deadlock | `A → B → A` | Phải phá ít nhất một cạnh. PostgreSQL hủy một transaction khi phát hiện deadlock |

`deadlock_timeout` là khoảng chờ trước khi PostgreSQL kiểm tra deadlock, mặc định 1 giây trên PostgreSQL 16. Đây không phải thời hạn tối đa của mọi lock wait. Sau lần kiểm tra không thấy vòng, phiên có thể tiếp tục đợi. Với `log_lock_waits` bật, mốc này cũng được dùng để ghi log chờ khóa.

## Thực hành 1 — Tạo vòng chờ có kiểm soát

Dùng ba kết nối A, B và C theo [hướng dẫn chung](index.md). Bật autocommit, dùng `READ COMMITTED` mặc định. Trên cụm thử PostgreSQL 16.15, `lock_timeout` và `statement_timeout` đều bằng 0. Nếu môi trường có giới hạn ngắn hơn thời gian chuyển cửa sổ, bài có thể dừng ở lỗi timeout trước khi hình thành vòng. Chỉ chạy trên database thử nghiệm.

### 1. Mỗi bên giữ một dòng

**Bước 1 · Phiên A — trừ 10 ở kho nguồn và giữ transaction mở**

```sql
CREATE TABLE public.cc_bins (
    id integer PRIMARY KEY,
    units integer NOT NULL CHECK (units >= 0)
);
INSERT INTO public.cc_bins VALUES (10, 100), (20, 100);
BEGIN;
UPDATE public.cc_bins SET units = units - 10 WHERE id = 10;
```

**Bước 2 · Phiên B — trừ 5 ở kho nguồn còn lại**

```sql
BEGIN;
UPDATE public.cc_bins SET units = units - 5 WHERE id = 20;
```

`CHECK` bảo vệ số lượng không âm của từng kho. Việc trừ và cộng phải cùng transaction để không thể commit nửa giao dịch. Cả hai câu lệnh trên đều thành công vì chạm hai dòng khác nhau.

### 2. Dừng lại ở một cạnh chờ

**Bước 3 · Phiên A — chờ B, chuyển ngay sang C**

```sql
UPDATE public.cc_bins SET units = units + 10 WHERE id = 20;
```

**Bước 4 · Phiên C — kiểm tra khi B chưa xin khóa thứ hai**

```sql
SELECT a.pid, a.state, a.wait_event_type, a.wait_event,
       pg_blocking_pids(a.pid) AS blocked_by,
       l.locktype, l.mode, l.granted, l.transactionid
FROM pg_stat_activity AS a
JOIN pg_locks AS l ON l.pid = a.pid
WHERE a.datname = current_database() AND NOT l.granted
  AND a.pid IN (SELECT pid FROM pg_locks
                WHERE relation = 'public.cc_bins'::regclass);
```

Trong lần thử, C quan sát được các trường sau. PID và transaction ID sẽ thay đổi giữa các lần chạy.

| Trường | Giá trị đo | Cách đọc |
| --- | --- | --- |
| `pid` và `blocked_by` | `16340` và `{1636}` | A đang chờ B |
| `state` | `active` | Câu lệnh đang thực thi, có thể đang đợi thay vì dùng CPU |
| `wait_event_type / wait_event` | `Lock / transactionid` | A cần biết kết quả transaction của B |
| `mode / granted` | `ShareLock / false` | Chưa được cấp khóa trên XID 766 |

Khóa dòng thường được ghi trong tuple. `pg_locks` có thể cho thấy A đang chờ **transaction ID** của B thay vì liệt kê một khóa cho mỗi dòng B đã sửa. `ShareLock` trên XID ở đây không có nghĩa A đang xin `LOCK TABLE … IN SHARE MODE`.

### 3. Khép vòng và quan sát lỗi

**Bước 5 · Phiên B — đòi dòng do A giữ, rồi xem kết quả ở cả hai cửa sổ**

```sql
UPDATE public.cc_bins SET units = units + 5 WHERE id = 10;
```

Lúc này A có khóa dòng 10 và muốn dòng 20. B có khóa dòng 20 và muốn dòng 10. Hai lần chạy trên PostgreSQL 16.15 với cùng thứ tự gửi lệnh cho kết quả khác nhau.

| Lượt thử | A ở bước 3 | B ở bước 5 |
| --- | --- | --- |
| 1 | `40P01 — deadlock detected` | Cập nhật được 1 dòng |
| 2 | Cập nhật được 1 dòng | `40P01 — deadlock detected` |

Ứng dụng phải xử lý lỗi ở cả hai luồng. **Lệnh của bên còn lại chạy xong chưa có nghĩa transaction đó đã commit.**

!!! warning "Đợi cả hai lệnh có kết quả trước khi tiếp tục"
    Bước tiếp theo cố ý hủy cả giao dịch còn sống để đưa dữ liệu về cùng mốc ban đầu. Trong ứng dụng thật, chỉ transaction lỗi cần chạy lại nếu yêu cầu còn hiệu lực. Không giả định bên bắt đầu sau luôn bị hủy.

**Bước 6 · Phiên A**

```sql
ROLLBACK;
```

**Bước 7 · Phiên B**

```sql
ROLLBACK;
```

**Bước 8 · Phiên C — xác nhận hai kho đều còn 100**

```sql
SELECT * FROM public.cc_bins ORDER BY id;
```

## Thực hành 2 — Khóa theo ID, chuyển theo nghiệp vụ

Tách **thứ tự lấy khóa** khỏi **chiều chuyển hàng**. Cả hai bên khóa dòng có ID nhỏ trước, bất kể kho nào là nguồn. Dùng ID bất biến. Nếu tập kho cần cập nhật được xác định động, thu thập và sắp xếp toàn bộ tập khóa trước khi ghi.

**Bước 9 · Phiên A — khóa kho 10 rồi 20**

```sql
BEGIN;
SELECT id, units FROM public.cc_bins
WHERE id IN (10, 20) ORDER BY id FOR UPDATE;
```

**Bước 10 · Phiên B — chờ ở kho 10, chuyển về A**

```sql
BEGIN;
SELECT id, units FROM public.cc_bins
WHERE id IN (20, 10) ORDER BY id FOR UPDATE;
```

`IN (20, 10)` chỉ diễn đạt tập ID. Chính `ORDER BY id` trên câu đọc khóa xác định thứ tự, không dựa vào thứ tự phần tử trong `IN` hoặc kế hoạch của `UPDATE`. B chưa giữ dòng 20 nên A có thể hoàn tất.

Trước mỗi lệnh chuyển, kiểm tra câu khóa trả **đúng hai dòng**, nguồn khác đích, số chuyển dương và kho nguồn đủ hàng. Nếu thiếu điều kiện, rollback thay vì chạy bước ghi. Dữ liệu mẫu đã thỏa các điều kiện này.

**Bước 11 · Phiên A — chuyển 10 sản phẩm và commit**

```sql
UPDATE public.cc_bins
SET units = units + CASE id WHEN 10 THEN -10 ELSE 10 END
WHERE id IN (10, 20);
COMMIT;
```

Bước 10 của B kết thúc, trả `(10, 90)` và `(20, 110)`. B dùng số tồn sau khi chờ để xác nhận kho 20 đủ 5 sản phẩm.

**Bước 12 · Phiên B — chuyển 5 sản phẩm theo chiều ngược lại**

```sql
UPDATE public.cc_bins
SET units = units + CASE id WHEN 20 THEN -5 ELSE 5 END
WHERE id IN (10, 20);
COMMIT;
```

**Bước 13 · Phiên C — đối soát rồi dọn bảng**

```sql
SELECT id, units, sum(units) OVER () AS total FROM public.cc_bins ORDER BY id;
DROP TABLE public.cc_bins;
```

| Kho | Ban đầu | Sau A | Sau cả hai |
| --- | ---: | ---: | ---: |
| 10 | 100 | 90 | 95 |
| 20 | 100 | 110 | 105 |
| Tổng | 200 | 200 | 200 |

Kiểm tra riêng từng kho vì chỉ nhìn tổng 200 sẽ không phát hiện trường hợp cả hai giao dịch đều bị bỏ qua. Quy ước này loại vòng chờ do hai dòng trên gây ra. Trigger, khóa ngoại, advisory lock hoặc luồng ghi bảng khác vẫn có thể tạo vòng nếu thứ tự truy cập không thống nhất.

## Điều tra khi sự cố đã qua

1. **Tìm log ở thời điểm lỗi.** Vòng thường đã biến mất khi mở `pg_locks`. Tìm `40P01`, phần `DETAIL` mô tả PID, tài nguyên và quan hệ chờ. Đối chiếu timestamp, tên ứng dụng, transaction và mã request. Bảo vệ giá trị tham số nhạy cảm khi thu thập log.
2. **Dựng lại các câu trước đó.** Câu bị chặn chỉ cho biết khóa đang xin. Trong bài, chính các lệnh trừ ở bước 1 và 2 tạo ra khóa mà bên kia cần. Kiểm tra thêm trigger, FK và thứ tự truy cập nhiều bảng.
3. **Sửa thứ tự và giảm thời gian giữ khóa.** Tất cả đường ghi cùng theo một quy ước. Nếu biết chắc cần cập nhật, tránh để cả hai phiên lấy `FOR SHARE` rồi cùng nâng lên `FOR UPDATE`. Chuyển I/O bên ngoài ra khỏi đoạn giữ khóa.
4. **Đo lại.** Lấy chênh lệch `deadlocks` của `pg_stat_database` theo database trong hai mốc không reset, kết hợp tỷ lệ retry, độ trễ p95 và số yêu cầu thất bại. Một bộ đếm toàn database không xác định được cặp câu lệnh gây lỗi.

## Retry ở tầng ứng dụng

Ví dụ giả mã dưới dùng tối đa ba lần thực hiện tính cả lần đầu. Chọn số lần và thời gian nghỉ theo ngân sách request. Bắt lỗi cả ở `COMMIT` và trả kết nối sạch cho pool trước khi nghỉ.

```text
Lặp tối đa 3 lần
    Mượn kết nối và bắt đầu transaction mới
    Thử thực hiện
        Kiểm tra mã yêu cầu, khóa các kho theo id
        Đọc lại tồn kho, xác nhận điều kiện và ghi cả hai phía
        Ghi kết quả theo mã yêu cầu trong cùng transaction
        Commit, trả kết nối và trả kết quả
    Khi gặp lỗi
        Lưu lỗi gốc, rollback nếu transaction còn mở
        Trả kết nối sạch cho pool hoặc loại kết nối đã hỏng
        Nếu SQLSTATE không thuộc {40P01, 40001} thì chuyển lỗi cho tầng gọi
        Nếu hết số lần thử hoặc không đủ thời gian thì trả lỗi
        Nghỉ với backoff có jitter rồi thử lại
```

Khi mất kết nối trong lúc commit, kết quả có thể chưa xác định. Đối chiếu bằng mã yêu cầu duy nhất trước khi gửi lại. Với email, lệnh gửi hàng hoặc event, dùng outbox trong cùng transaction và xử lý trùng ở phía nhận.

## Câu hỏi phỏng vấn

??? question "Vì sao đôi khi log chỉ có 55P03 dù code lấy khóa theo thứ tự ngược nhau?"
    `lock_timeout` có thể hết trước khi vòng hình thành hoặc trước lần kiểm tra deadlock. `NOWAIT` cũng trả `55P03`. Kiểm tra thông báo gốc, cấu hình theo phiên và lịch chạy. Mã này không chứng minh đã có vòng.

??? question "Có thể chỉ retry lệnh cộng kho đang bị lỗi 40P01?"
    Trong transaction của bài, lần trừ kho nguồn cũng đã bị hủy ở phía nạn nhân. Chỉ chạy lại lệnh cộng sẽ tạo thêm hàng. Cần transaction mới và quyết định lại từ đầu.

??? question "Chuyển sang SERIALIZABLE có hết deadlock?"
    Không. Transaction serializable vẫn phải lấy khóa để ghi. Có thể gặp cả `40P01` do vòng chờ lẫn `40001` do xung đột tuần tự hóa. Sắp thứ tự khóa và thiết kế retry giải quyết hai phần khác nhau.

## Liên quan

- [Explicit Locking](explicit-locking.md) · [Data Consistency](data-consistency.md) · [Truy vấn chờ lock](../../../troubleshooting/locking.md) · [Transactional outbox](../transactions.md)
- [PostgreSQL – Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS) · [pg_locks](https://www.postgresql.org/docs/current/view-pg-locks.html) · [Lock Management](https://www.postgresql.org/docs/current/runtime-config-locks.html)
- [Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html) · [SQLSTATE](https://www.postgresql.org/docs/current/errcodes-appendix.html)
