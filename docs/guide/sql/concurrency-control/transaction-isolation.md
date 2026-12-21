# Transaction Isolation trong PostgreSQL

Hai nhóm quảng cáo và sự kiện dùng chung ngân sách 100 triệu đồng. Mỗi nhóm đề xuất chi 60 triệu. Cả hai đều thấy còn đủ ngân sách, mỗi nhóm cập nhật đúng dòng của mình. **Vì sao tổng chi vẫn có thể thành 120 triệu dù cả hai dùng REPEATABLE READ?**

Bài này tách hai lỗi cần cách xử lý khác nhau. *Lost update* xảy ra khi một lần ghi đè mất thay đổi trước trên cùng dòng. *Write skew* xảy ra khi các quyết định dựa trên cùng trạng thái cũ dẫn đến những thay đổi trên các dòng khác nhau, làm sai quy tắc chung.

## Mỗi mức cô lập bảo đảm điều gì?

| Mức PostgreSQL | Snapshot của SELECT thường | Đọc lại dòng hoặc tập dòng đã lọc | Rủi ro cần xử lý |
| --- | --- | --- | --- |
| `READ UNCOMMITTED` | Như `READ COMMITTED` | Có thể thấy dữ liệu mới commit | PostgreSQL không cho đọc dữ liệu chưa commit của phiên khác |
| `READ COMMITTED` | Mỗi câu lệnh lấy snapshot mới | Có thể đổi giá trị hoặc xuất hiện thêm dòng | Kết quả đọc trước có thể đã cũ khi ghi |
| `REPEATABLE READ` | Dùng chung snapshot từ câu đầu tiên cần snapshot | Không thấy thay đổi của phiên khác sau mốc này, kể cả phantom | Có thể gặp `40001` khi ghi cùng dòng, vẫn có thể write skew |
| `SERIALIZABLE` | Snapshot ổn định và theo dõi phụ thuộc đọc/ghi | Các transaction serializable commit thành công có kết quả tương đương một thứ tự chạy tuần tự | Có thể phải chạy lại cả transaction |

**Non-repeatable read** xảy ra khi đọc lại cùng một dòng và thấy giá trị đã đổi. **Phantom read** xảy ra khi chạy lại cùng điều kiện và tập dòng khớp thay đổi do transaction khác. PostgreSQL `REPEATABLE READ` ngăn cả hai. Ở mọi mức, phiên vẫn thấy các thay đổi trước đó của chính mình.

!!! note "Đừng lấy thời điểm BEGIN làm mốc duy nhất"
    Trong `REPEATABLE READ`, nếu A chỉ mới `BEGIN` và B đã commit trước câu đọc dữ liệu đầu tiên của A, thay đổi của B có thể nằm trong snapshot của A. Các bước dưới luôn có câu đọc cụ thể để cố định thứ tự.

## Thực hành — Cùng sửa một dòng

Mở hai kết nối A, B theo [hướng dẫn chung](index.md) trên database thử nghiệm. Bật autocommit và gửi từng câu riêng. Mỗi đơn vị `spent` là một triệu đồng. Bài có hai lỗi `40001` chủ đích, đã kiểm tra trên PostgreSQL 16.15.

**Bước 1 · Phiên A**

```sql
CREATE TABLE public.cc_budget (
    team text PRIMARY KEY,
    spent integer NOT NULL CHECK (spent >= 0)
);
INSERT INTO public.cc_budget VALUES ('ads', 0), ('events', 0);
```

### 1. READ COMMITTED và phép ghi đè từ giá trị cũ

A đọc được 0. Giả sử ứng dụng tính sẵn `0 + 20 = 20` và giữ con số này trong bộ nhớ.

**Bước 2 · Phiên A**

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT spent FROM public.cc_budget WHERE team = 'ads';
```

**Bước 3 · Phiên B — chi thêm 30, autocommit**

```sql
UPDATE public.cc_budget SET spent = spent + 30 WHERE team = 'ads';
```

**Bước 4 · Phiên A — đọc để quan sát, rồi mô phỏng lưu số đã tính trước**

```sql
SELECT spent FROM public.cc_budget WHERE team = 'ads';
UPDATE public.cc_budget SET spent = 20 WHERE team = 'ads' RETURNING spent;
COMMIT;
```

Câu đọc thứ hai trả 30 nhưng lệnh cập nhật trả 20. Lần đọc này chỉ để quan sát. Trong lỗi thực tế, ứng dụng thường gửi thẳng giá trị 20 đã tính từ bước 2. PostgreSQL đã thực thi đúng yêu cầu gán số tuyệt đối và khoản 30 bị ghi đè.

Với phép cộng độc lập, gửi `SET spent = spent + 20` để tính trên phiên bản dòng được cập nhật. Nếu yêu cầu là sửa một biểu mẫu dựa trên dữ liệu đã đọc, thêm điều kiện phiên bản như `WHERE team = 'ads' AND version = $1` và tăng `version` ngay trong cùng lệnh. Khi không có dòng trả về, kiểm tra bản ghi đã thay đổi hoặc không còn tồn tại.

### 2. REPEATABLE READ phát hiện xung đột ghi

**Bước 5 · Phiên A — đặt lại dữ liệu, đọc được 0**

```sql
UPDATE public.cc_budget SET spent = 0;
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT spent FROM public.cc_budget WHERE team = 'ads';
```

**Bước 6 · Phiên B — ghi 30 rồi commit tự động**

```sql
UPDATE public.cc_budget SET spent = spent + 30 WHERE team = 'ads';
```

**Bước 7 · Phiên A — đọc lại được 0, UPDATE gặp lỗi dự kiến**

```sql
SELECT spent FROM public.cc_budget WHERE team = 'ads';
UPDATE public.cc_budget SET spent = spent + 20 WHERE team = 'ads';
```

Kết quả lần đo là `40001 — could not serialize access due to concurrent update`. Dòng hiện tại đã được B thay đổi sau snapshot của A. A không thể dùng snapshot đó để cập nhật phiên bản mới.

**Bước 8 · Phiên A — hủy transaction lỗi rồi thực hiện lại phép cộng**

```sql
ROLLBACK;
BEGIN ISOLATION LEVEL REPEATABLE READ;
UPDATE public.cc_budget SET spent = spent + 20 WHERE team = 'ads' RETURNING spent;
COMMIT;
```

Kết quả là **50**. Với nghiệp vụ có kiểm tra hạn mức, bước retry còn phải đọc và quyết định lại. Ví dụ vừa rồi chỉ có một phép cộng vô điều kiện.

## Thực hành — Hai dòng khác nhau, một giới hạn chung

### 3. Tái hiện write skew

Mỗi bên chỉ được ghi nếu `sum(spent) + 60 <= 100`. Ở các bước dưới, chính người chạy bài đóng vai ứng dụng kiểm tra điều kiện này.

**Bước 9 · Phiên A — đặt lại, tổng bằng 0**

```sql
UPDATE public.cc_budget SET spent = 0;
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT sum(spent) FROM public.cc_budget;
```

**Bước 10 · Phiên B — tổng cũng bằng 0**

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT sum(spent) FROM public.cc_budget;
```

**Bước 11 · Phiên A — đã duyệt 60 cho quảng cáo**

```sql
UPDATE public.cc_budget SET spent = spent + 60 WHERE team = 'ads';
COMMIT;
```

**Bước 12 · Phiên B — dựa vào kết quả bước 10 để duyệt cho sự kiện**

```sql
UPDATE public.cc_budget SET spent = spent + 60 WHERE team = 'events';
COMMIT;
SELECT sum(spent) FROM public.cc_budget;
```

Tổng cuối là **120**. B đã đọc trước khi A commit và không sửa dòng `ads` nên không gặp xung đột ghi cùng dòng. Nếu chạy tuần tự, nhóm thứ hai phải thấy 60 và từ chối khoản chi tiếp theo. Hai kết quả commit này không thể cùng xuất hiện trong bất kỳ thứ tự tuần tự hợp lệ nào.

### 4. Lặp lại với SERIALIZABLE

**Bước 13 · Phiên A**

```sql
UPDATE public.cc_budget SET spent = 0;
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT sum(spent) FROM public.cc_budget;
```

**Bước 14 · Phiên B**

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT sum(spent) FROM public.cc_budget;
```

**Bước 15 · Phiên A — xem dấu vết đọc rồi duyệt khoản thứ nhất**

```sql
SELECT locktype, mode, granted FROM pg_locks
WHERE pid = pg_backend_pid() AND relation = 'public.cc_budget'::regclass
  AND mode = 'SIReadLock';
UPDATE public.cc_budget SET spent = spent + 60 WHERE team = 'ads';
COMMIT;
```

Lần chạy trên bảng hai dòng thấy `relation | SIReadLock | t`. PostgreSQL dùng Serializable Snapshot Isolation (SSI) để theo dõi phụ thuộc giữa phần đã đọc và dữ liệu phiên khác ghi. `SIReadLock` là dấu vết đọc phục vụ phát hiện xung đột. Nó không bắt B đứng chờ như `FOR UPDATE`. Phạm vi có thể là tuple, page hoặc relation tùy kế hoạch và cách gộp khóa.

**Bước 16 · Phiên B — thử duyệt khoản thứ hai**

```sql
UPDATE public.cc_budget SET spent = spent + 60 WHERE team = 'events';
```

Lần đo trả `40001` ngay tại `UPDATE` với thông tin `read/write dependencies among transactions`. A đã đọc dòng mà B định ghi, B đã đọc dòng A vừa ghi. Sau khi A commit, B không thể hoàn tất cả hai quyết định theo lịch trên.

!!! warning "Ứng dụng phải kiểm tra cả COMMIT"
    Với thứ tự khác, lỗi có thể xuất hiện ở lệnh ghi hoặc khi commit. Nếu bước 16 chưa báo lỗi, thử `COMMIT;` ở B và kiểm tra kết quả. Nếu transaction đã kết thúc do lỗi tại commit, bỏ qua dòng `ROLLBACK` đầu bước 17. Không phát hành xác nhận chi chỉ vì `UPDATE` trả thành công.

**Bước 17 · Phiên B — đánh giá lại từ đầu**

```sql
ROLLBACK;
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT sum(spent) AS used, sum(spent) + 60 <= 100 AS can_spend
FROM public.cc_budget;
COMMIT;
```

Kết quả `used = 60` và `can_spend = false`. Lần thử mới hoàn tất mà không ghi thêm khoản chi.

**Bước 18 · Phiên A**

```sql
DROP TABLE public.cc_budget;
```

## Chọn cách bảo vệ ngân sách trong ứng dụng

| Thiết kế | Khi phù hợp | Đánh đổi |
| --- | --- | --- |
| Một dòng ngân sách chung, trừ số dư bằng `UPDATE … WHERE remaining >= … RETURNING` | Có thể tập trung hạn mức theo kỳ | Mọi giao dịch cùng kỳ tranh chấp một dòng. Cần ghi sổ chi trong cùng transaction |
| Khóa dòng đại diện kỳ ngân sách rồi tính tổng ở câu tiếp theo dưới `READ COMMITTED` | Cần kiểm tra nhiều bảng theo cùng một quy ước | Mọi đường ghi phải khóa cùng dòng trước khi kiểm tra. Tránh lấy snapshot cũ rồi mới khóa |
| `SERIALIZABLE` cho các luồng tham gia quy tắc | Điều kiện trải trên tập dòng thay đổi, khó định trước dòng cần khóa | Theo dõi tỷ lệ `40001` và chi phí chạy lại. Không giả định một luồng serializable bảo vệ được mọi luồng ghi mức thấp hơn |

Báo cáo nhiều truy vấn cần một ảnh dữ liệu ổn định có thể dùng `REPEATABLE READ READ ONLY`. Khi cần một snapshot an toàn theo ngữ nghĩa serializable và có thể đợi ban đầu, cân nhắc `SERIALIZABLE READ ONLY DEFERRABLE`.

## Câu hỏi phỏng vấn

??? question "Tại sao 40001 xuất hiện cả ở REPEATABLE READ?"
    Mức này có thể từ chối cập nhật dòng đã thay đổi kể từ snapshot. `SERIALIZABLE` còn kiểm tra những phụ thuộc nguy hiểm giữa đọc và ghi dù các phiên ghi trên dòng khác nhau. Dùng SQLSTATE để phân loại, giữ thêm chi tiết lỗi để chẩn đoán.

??? question "Đọc lại tổng ở bước 12 ngay trước khi ghi có sửa được lỗi không?"
    Trong cùng transaction `REPEATABLE READ`, B vẫn thấy tổng 0. Ở `READ COMMITTED`, việc đọc lại có thể thấy thay đổi đã commit nhưng vẫn để hở khoảng thời gian trước khi ghi. Cần cơ chế bảo vệ chung cho kiểm tra và cập nhật.

??? question "Nếu tăng isolation lên SERIALIZABLE thì có thể bỏ kiểm tra hạn mức?"
    Không. Chạy hai lệnh cộng 60 vô điều kiện theo đúng thứ tự tuần tự vẫn cho 120. Ứng dụng phải diễn đạt quy tắc, xử lý quyết định từ chối và thử lại khi PostgreSQL báo xung đột.

## Liên quan

- [MVCC](../../../operations/high-level-database-concepts/co-che-mvcc.md) · [Ràng buộc và nhất quán dữ liệu](data-consistency.md) · [Retry sau deadlock](deadlocks.md)
- [PostgreSQL – Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · [Data Consistency Checks](https://www.postgresql.org/docs/current/applevel-consistency.html)
- [Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html) · [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
