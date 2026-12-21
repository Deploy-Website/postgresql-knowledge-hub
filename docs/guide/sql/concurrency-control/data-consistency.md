# Data Consistency khi nhiều giao dịch cùng ghi

Một phòng thu chỉ nhận một lịch trong mỗi khoảng thời gian. Hai nhân viên cùng kiểm tra và đều thấy phòng trống. Nếu cả hai đặt được lịch, transaction của từng người có thể vẫn hợp lệ về mặt cú pháp nhưng dữ liệu đã vi phạm quy tắc nghiệp vụ.

Bài này tái hiện hai tình huống dễ bỏ sót khi kiểm thử tuần tự. **Không có dòng để khóa** khi đặt lịch và **không nhận được dòng kết quả** khi hai request dùng chung mã thanh toán.

## Chọn nơi thực thi quy tắc

| Quy tắc cần giữ sau commit | Cơ chế nên xem xét | Điều kiện áp dụng |
| --- | --- | --- |
| Số tiền bắt buộc dương | `NOT NULL` và `CHECK (amount > 0)` | Kiểm tra trên chính dòng đang ghi |
| Một mã yêu cầu cho mỗi đối tác | `PRIMARY KEY` hoặc `UNIQUE` trên cặp khóa | Xác định rõ phạm vi khóa và cách xử lý request bị lặp |
| Mã khách hàng phải tồn tại | `FOREIGN KEY` | Chọn hành vi khi khóa cha bị sửa hoặc xóa |
| Không có hai khoảng giờ giao nhau | `EXCLUDE USING gist` với toán tử `&&` | Định nghĩa tài nguyên và biên thời gian |
| Tổng chi của nhiều dòng không vượt hạn mức | Một dòng hạn mức chung hoặc `SERIALIZABLE` kèm retry | Mọi đường ghi phải tuân theo cùng cơ chế |

Tránh dùng `CHECK` gọi hàm đọc dòng khác để kiểm tra tổng hoặc phát hiện trùng lịch. PostgreSQL không tự chạy lại `CHECK` trên các dòng cũ khi dữ liệu ở nơi khác đổi. Nếu quy tắc diễn đạt được bằng ràng buộc, database sẽ kiểm tra cả khi lệnh ghi đi từ ứng dụng, tác vụ nhập liệu hoặc công cụ quản trị.

## Thực hành 1 — Khóa kết quả rỗng

Mở hai kết nối A và B theo [hướng dẫn chung](index.md) trên database thử nghiệm. Bật autocommit, chạy từng bước riêng. Kết quả đã kiểm chứng với PostgreSQL 16.15. Ví dụ chỉ có **một phòng thu**, mỗi mã yêu cầu tương ứng một lịch.

Kiểu `tstzrange` biểu diễn khoảng thời gian có múi giờ. Ký hiệu `[09:00, 10:00)` nhận đầu 09:00 và loại cuối 10:00. Toán tử `&&` kiểm tra giao nhau, `*` lấy phần giao. Các đầu vào dưới đây đều có offset `+07`. Kết quả hiển thị tùy `TimeZone` của kết nối.

**Bước 1 · Phiên A — kiểm tra lịch 09:00–10:00**

```sql
CREATE TABLE public.cc_studio (
    request_id text PRIMARY KEY,
    slot tstzrange NOT NULL CHECK (NOT isempty(slot))
);
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT request_id FROM public.cc_studio
WHERE slot && '[2026-03-01 09:00+07,2026-03-01 10:00+07)' FOR UPDATE;
```

**Bước 2 · Phiên B — kiểm tra lịch 09:30–10:30**

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT request_id FROM public.cc_studio
WHERE slot && '[2026-03-01 09:30+07,2026-03-01 10:30+07)' FOR UPDATE;
```

Mỗi bên nhận **0 dòng**. `FOR UPDATE` chỉ khóa được những dòng truy vấn tìm thấy. Không có khóa dòng nào bảo vệ khoảng trống 09:30–10:00 trong hai transaction này.

**Bước 3 · Phiên A — đặt lịch thứ nhất**

```sql
INSERT INTO public.cc_studio
VALUES ('r1', '[2026-03-01 09:00+07,2026-03-01 10:00+07)');
COMMIT;
```

**Bước 4 · Phiên B — dùng kết quả đã đọc, đặt lịch thứ hai rồi đối chiếu**

```sql
INSERT INTO public.cc_studio
VALUES ('r2', '[2026-03-01 09:30+07,2026-03-01 10:30+07)');
COMMIT;
SELECT a.request_id, b.request_id, a.slot * b.slot AS overlap
FROM public.cc_studio AS a JOIN public.cc_studio AS b
  ON a.request_id < b.request_id AND a.slot && b.slot;
```

Hai giao dịch cùng commit. Phép tự join trả cặp `r1`, `r2` với phần giao từ 09:30 đến 10:00, tức **30 phút trùng lịch**. Điều kiện `a.request_id < b.request_id` tránh so sánh một dòng với chính nó và đếm cặp hai lần.

## Thực hành 2 — Đưa quy tắc không chồng lấn vào database

`EXCLUDE USING gist (slot WITH &&)` cấm hai dòng có khoảng giờ giao nhau. PostgreSQL kiểm tra khi ghi, kể cả khi có một giao dịch chưa quyết định commit hay rollback.

!!! warning "Chỉ đặt lại bảng mẫu vừa tạo"
    Bước 5 xóa cả hai lịch sai để chạy lại từ đầu. Trên bảng thật, dùng phép kiểm tra ở bước 4 để xử lý từng xung đột trước khi thêm ràng buộc. Đánh giá thời gian khóa và xây index trên bản sao. Không dùng `TRUNCATE` để xử lý lịch trùng của khách hàng.

**Bước 5 · Phiên A — cài ràng buộc, thêm r1 và chưa commit**

```sql
TRUNCATE public.cc_studio;
ALTER TABLE public.cc_studio ADD CONSTRAINT studio_no_overlap
    EXCLUDE USING gist (slot WITH &&);
BEGIN;
INSERT INTO public.cc_studio
VALUES ('r1', '[2026-03-01 09:00+07,2026-03-01 10:00+07)');
```

**Bước 6 · Phiên B — chờ kết quả ghi của A, chuyển về A**

```sql
BEGIN;
INSERT INTO public.cc_studio
VALUES ('r2', '[2026-03-01 09:30+07,2026-03-01 10:30+07)');
```

**Bước 7 · Phiên A — giữ lịch r1**

```sql
COMMIT;
```

B nhận `23P01 — exclusion_violation` cho `studio_no_overlap`. Nếu A rollback thay cho commit và không có xung đột khác, B có thể ghi thành công. Tiếp tục theo nhánh A đã commit.

**Bước 8 · Phiên B — phục hồi và đặt lịch bắt đầu đúng lúc r1 kết thúc**

```sql
ROLLBACK;
INSERT INTO public.cc_studio
VALUES ('r3', '[2026-03-01 10:00+07,2026-03-01 11:00+07)');
SELECT count(*) FROM public.cc_studio;
```

Kết quả là **2 lịch**, `r1` và `r3`. Giờ 10:00 chỉ thuộc lịch thứ hai. Retry nguyên khoảng `r2` sau khi A đã commit vẫn xung đột. Ứng dụng nên trả thông báo giờ đã được đặt và đề nghị chọn khung khác.

### Điều chỉnh mô hình khi triển khai

- Với nhiều phòng, thêm `room_id NOT NULL` và dùng `EXCLUDE USING gist (room_id WITH =, slot WITH &&)` với operator class phù hợp. Với `room_id` kiểu integer, thường dùng extension `btree_gist`. Chỉ cấm khi **cùng phòng và giao giờ**. Bài một phòng chạy được không cần extension.
- Nếu lưu cả lịch đã hủy, có thể dùng predicate `WHERE (cancelled_at IS NULL)` trên exclusion constraint. Khi khôi phục một lịch đã hủy, phải xử lý xung đột với lịch được đặt sau đó.
- `NOT isempty(slot)` loại khoảng rỗng nhưng vẫn cho phép biên không giới hạn và các kiểu đóng/mở khác. Nếu API yêu cầu hai mốc hữu hạn dạng `[)`, chuẩn hóa lúc tạo range và ràng buộc thêm ở database. Có thể lưu `starts_at` và `ends_at` bắt buộc, kiểm tra `starts_at < ends_at` rồi tạo range theo một quy ước.

## Thực hành 3 — Request trùng và bẫy ON CONFLICT DO NOTHING

Một đối tác gửi lại yêu cầu vì chưa nhận phản hồi. Cặp `(merchant_id, request_id)` định danh yêu cầu. Ở đây bảng lưu khoản tiền đã ghi nhận nội bộ, chưa thực hiện gọi cổng thanh toán.

**Bước 9 · Phiên A — ghi khoản tiền, chưa commit**

```sql
CREATE TABLE public.cc_payments (
    merchant_id integer NOT NULL,
    request_id text NOT NULL,
    amount integer NOT NULL CHECK (amount > 0),
    PRIMARY KEY (merchant_id, request_id)
);
BEGIN;
INSERT INTO public.cc_payments VALUES (7, 'req-42', 120000);
```

B thử cách thường gặp để tiết kiệm một lượt mạng. Nếu chèn được thì trả dòng mới từ CTE, còn nếu trùng thì đọc dòng đã tồn tại trong cùng câu SQL.

**Bước 10 · Phiên B — câu lệnh chờ khóa duy nhất, chuyển về A**

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
WITH inserted AS (
    INSERT INTO public.cc_payments VALUES (7, 'req-42', 120000)
    ON CONFLICT (merchant_id, request_id) DO NOTHING
    RETURNING amount
)
SELECT amount FROM inserted
UNION ALL
SELECT amount FROM public.cc_payments
WHERE merchant_id = 7 AND request_id = 'req-42';
```

**Bước 11 · Phiên A — commit sau khi B đã bắt đầu câu lệnh**

```sql
COMMIT;
```

**B nhận 0 dòng, không có lỗi.** Câu lệnh ở B lấy snapshot trước khi A commit. Kiểm tra duy nhất phải xét cả giao dịch đang ghi cùng khóa, nên sau khi chờ, `DO NOTHING` bỏ qua lần chèn. Nhánh `RETURNING` rỗng. Nhánh đọc bảng vẫn dùng snapshot cũ của cùng câu lệnh và chưa thấy dòng A vừa commit.

**Bước 12 · Phiên B — đọc bằng câu lệnh mới**

```sql
SELECT amount, amount = 120000 AS same_request FROM public.cc_payments
WHERE merchant_id = 7 AND request_id = 'req-42';
COMMIT;
```

Kết quả là `120000` và `true`. Trong `READ COMMITTED`, câu mới lấy snapshot mới. Nếu A đã commit trước bước 10, nhánh đọc trong CTE đã thấy dòng cũ và bạn sẽ không tái hiện được tình huống. Trong `REPEATABLE READ`, đừng dựa vào cách đọc lại này vì có thể gặp `40001`.

**Bước 13 · Phiên A — dọn hai bảng thử nghiệm**

```sql
DROP TABLE public.cc_payments, public.cc_studio;
```

## Thiết kế idempotency cho hệ thống thật

1. **Xác định danh tính yêu cầu.** Khóa phải duy nhất trong đúng phạm vi đối tác hoặc tenant. Gắn khóa với nội dung đã chuẩn hóa, gồm số tiền, loại tiền và đích nhận. Cùng khóa nhưng khác nội dung phải được báo xung đột.
2. **Ghi nhận quyết định trong một transaction.** Dùng `INSERT … ON CONFLICT … DO NOTHING RETURNING` để biết bên nào vừa tạo bản ghi. Chỉ bên thắng mới thực hiện thay đổi nội bộ, lưu kết quả và ghi outbox nếu cần. Không commit một dấu giữ chỗ rồi mặc định nghiệp vụ đã xong.
3. **Xử lý bên thua.** Nếu không có dòng trả về, đọc lại trong câu mới ở `READ COMMITTED`. Đối chiếu nội dung và trạng thái trước khi trả kết quả đã lưu. Nếu bản ghi có thể bị xóa hoặc hết hạn giữa hai câu, cần chính sách lưu giữ và giới hạn retry. Một kết quả rỗng không phải bằng chứng được phép thu tiền lần nữa.
4. **Phân biệt database và dịch vụ ngoài.** Khi mất kết nối lúc commit, tra cứu trên primary bằng cùng mã. Nếu chuyển tiếp ra cổng thanh toán, dùng cơ chế idempotency của cổng và đối soát kết quả. Rollback trong PostgreSQL không thu hồi một lệnh thanh toán đã gửi.

## Câu hỏi phỏng vấn

??? question "UNIQUE trên thời điểm bắt đầu và kết thúc có ngăn đặt trùng phòng?"
    Không. Hai lịch 09:00–10:00 và 09:30–10:30 có cặp giá trị khác nhau. `UNIQUE` kiểm tra trùng khóa, còn yêu cầu ở đây là cấm hai khoảng có phần giao.

??? question "Chưa thể thêm exclusion constraint thì có thể khóa gì?"
    Nếu có bảng phòng, dưới `READ COMMITTED` mọi luồng đặt lịch có thể khóa cùng dòng phòng bằng `FOR UPDATE` trước. Sau khi lấy được khóa, dùng câu lệnh mới để kiểm tra giao giờ rồi ghi và commit. Cần thống nhất cả luồng sửa, chuyển phòng và nhập hàng loạt. Chiến lược này tuần tự hóa cả những lịch khác giờ của cùng phòng.

??? question "Đổi DO NOTHING thành DO UPDATE gán lại chính giá trị cũ để luôn có RETURNING được không?"
    Lệnh có thể lấy được dòng trả về nhưng đi qua đường cập nhật, có thể lấy khóa, tạo phiên bản dòng, kích hoạt trigger và tăng WAL. Kiểm tra cả quyền cập nhật và tác dụng nghiệp vụ. Nếu chỉ muốn đọc kết quả cũ, đánh giá chi phí một lượt đọc riêng trước.

## Liên quan

- [Transaction Isolation](transaction-isolation.md) · [Explicit Locking](explicit-locking.md) · [Constraints](../data-definition/constraints.md) · [INSERT](../data-manipulation-and-queries/insert.md)
- [PostgreSQL – Data Consistency Checks](https://www.postgresql.org/docs/current/applevel-consistency.html) · [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · [Range Types](https://www.postgresql.org/docs/current/rangetypes.html#RANGETYPES-CONSTRAINT)
- [Read Committed](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED) · [INSERT và ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html) · [btree_gist](https://www.postgresql.org/docs/current/btree-gist.html)
