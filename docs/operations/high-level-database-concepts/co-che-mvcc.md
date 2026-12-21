---
title: Cơ chế MVCC (Multi-Version Concurrency Control)
description: Đọc snapshot, xmin, xmax và ctid qua hai phiên PostgreSQL, nhận diện transaction giữ phiên bản cũ và tác động tới VACUUM.
icon: material/layers-triple
status: new
---

# MVCC trong PostgreSQL

Quầy thu ngân đang chốt báo cáo với giá trà 30.000 đồng. Quản lý đổi giá thành 35.000 đồng và commit thành công. Vì sao báo cáo vẫn thấy 30.000 đồng trong khi đơn mới đã đọc được giá mới? Hãy theo dõi **hai phiên bản của cùng một dòng** qua hai kết nối.

## Snapshot và phiên bản dòng

PostgreSQL dùng **Multi-Version Concurrency Control** để xác định phiên bản nào hiển thị với từng câu lệnh. Một snapshot mang thông tin về phạm vi transaction và các transaction đang chạy khi lấy snapshot. PostgreSQL dùng thông tin đó cùng trạng thái commit, thông tin trong tuple và thay đổi của chính transaction đang đọc. Hệ thống không sao chép toàn bảng cho mỗi lần đọc.

Trên bảng heap thông thường, `UPDATE` tạo phiên bản mới và đánh dấu phiên bản cũ đã được cập nhật. Một transaction đọc snapshot cũ vẫn có thể cần phiên bản trước. `SELECT` thường không phải đợi row lock của người sửa, nhưng hai thao tác ghi cùng dòng có thể phải chờ nhau. [Khóa bảng của DDL](../../guide/sql/concurrency-control/index.md) cũng có thể chặn đọc.

| Cột hệ thống | Cho biết gì? | Giới hạn khi chẩn đoán |
| --- | --- | --- |
| `xmin` | XID của transaction tạo ra phiên bản này | Không dùng làm thời điểm tạo hay mã phiên bản nghiệp vụ lâu dài |
| `xmax` | Có thể liên quan đến cập nhật, xóa hoặc khóa dòng, kể cả MultiXact | Giá trị khác 0 chưa đủ để kết luận dòng đã bị xóa hay hiện còn khóa |
| `ctid` | Vị trí vật lý `(block, offset)` của phiên bản trong bảng | Có thể thay đổi sau update hoặc ghi lại bảng. Dùng khóa chính để định danh món |

## Thực hành — Một mã hàng, hai mức giá

Mở A và B theo [hướng dẫn chung](../../guide/sql/concurrency-control/index.md), cùng database thử nghiệm, bật autocommit, gửi từng câu riêng. Số XID, PID và vị trí bên dưới là của một lần đo trên PostgreSQL 16.15. Đối chiếu quan hệ giữa các giá trị trên máy bạn.

### 1. Chụp báo cáo trước khi đổi giá

**Bước 1 · Phiên A — không đóng transaction sau SELECT**

```sql
CREATE TABLE public.cc_menu (
    sku text PRIMARY KEY,
    price integer NOT NULL CHECK (price > 0)
);
INSERT INTO public.cc_menu VALUES ('TEA', 30000);
BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

Câu `SELECT` đầu tiên thiết lập snapshot của báo cáo `REPEATABLE READ`. Hai câu tạo và nạp dữ liệu trước `BEGIN` đã được commit riêng.

**Bước 2 · Phiên B — sửa giá, giữ transaction mở**

```sql
BEGIN;
UPDATE public.cc_menu SET price = 35000 WHERE sku = 'TEA'
RETURNING sku, price, xmin, xmax, ctid;
```

`RETURNING` cho thấy B đã tạo phiên bản với giá 35.000. B thấy kết quả ghi của chính mình, dù phiên khác chưa được đọc giá mới.

**Bước 3 · Phiên A — đọc trong khi B còn đang sửa**

```sql
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

A trả 30.000 mà không phải chờ B. Giá vẫn như cũ nhưng `xmax` của phiên bản đó đã thay đổi.

### 2. Commit không thay snapshot đang dùng

**Bước 4 · Phiên B — công bố giá mới rồi đọc lại**

```sql
COMMIT;
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

**Bước 5 · Phiên A — đọc lại trong transaction báo cáo**

```sql
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

| Mốc đo | Giá | `xmin` | `xmax` | `ctid` |
| --- | ---: | ---: | ---: | --- |
| A trước cập nhật | 30.000 | 736 | 0 | `(0,1)` |
| B qua `RETURNING` | 35.000 | 737 | 0 | `(0,2)` |
| A trước khi B commit | 30.000 | 736 | 737 | `(0,1)` |
| B sau commit | 35.000 | 737 | 0 | `(0,2)` |
| A sau khi B commit | 30.000 | 736 | 737 | `(0,1)` |

Trong thí nghiệm này, XID 737 đánh dấu việc kết thúc phiên bản cũ và tạo phiên bản mới. B đã commit ở bước 4 nhưng thay đổi đó nằm ngoài snapshot của A. Chỉ kiểm tra tình trạng commit tại thời điểm hiện tại sẽ giải thích sai kết quả bước 5.

### 3. Tìm phiên đang giữ snapshot

**Bước 6 · Phiên B — quan sát khi A đứng yên**

```sql
SELECT pid, state, backend_xmin, clock_timestamp() - xact_start AS age
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid()
  AND state = 'idle in transaction'
  AND pid IN (SELECT pid FROM pg_locks
              WHERE relation = 'public.cc_menu'::regclass AND granted);
```

Ở lần đo, B thấy PID của A, trạng thái `idle in transaction` và `backend_xmin = 737`. Giá trị này mô tả mốc XID mà backend còn cần bảo vệ. Nó không chỉ đến một dòng cụ thể. `age` trong truy vấn là thời gian từ lúc bắt đầu transaction, không nhất thiết bằng thời gian giữ snapshot.

**Bước 7 · Phiên A — kết thúc báo cáo và đọc trong transaction mới**

```sql
COMMIT;
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

A thấy 35.000 và `ctid = (0,2)`. Nếu thay `REPEATABLE READ` bằng `READ COMMITTED` ngay từ đầu, A đã thấy giá mới ở bước 5 vì mỗi câu đọc thường lấy snapshot mới.

!!! note "Dữ liệu lịch sử của hóa đơn"
    Snapshot chỉ duy trì góc nhìn trong thời gian transaction. Để in lại hóa đơn tháng trước, lưu đơn giá đã chốt trên dòng hóa đơn hoặc dùng mô hình lịch sử giá có thời gian hiệu lực. Các phiên bản heap cũ có thể được dọn sau khi không còn cần thiết.

### 4. Kiểm chứng bẫy xmax khác 0

**Bước 8 · Phiên B — chỉ khóa dòng, không sửa giá**

```sql
BEGIN;
SELECT sku FROM public.cc_menu WHERE sku = 'TEA' FOR UPDATE;
```

**Bước 9 · Phiên A — dùng SELECT thường**

```sql
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
```

**Bước 10 · Phiên B — nhả khóa**

```sql
ROLLBACK;
```

**Bước 11 · Phiên A — đọc sau khi khóa đã nhả và dọn bảng**

```sql
SELECT sku, price, xmin, xmax, ctid FROM public.cc_menu;
DROP TABLE public.cc_menu;
```

Trong lần thử, cả bước 9 và 11 đều cho `price = 35000`, `xmin = 737`, `xmax = 738` và `ctid = (0,2)`. Thông tin khóa có thể còn trong tuple sau rollback. Muốn biết có phiên nào **đang chờ**, dùng `pg_stat_activity`, `pg_blocking_pids` và `pg_locks` như [bài Deadlocks](../../guide/sql/concurrency-control/deadlocks.md).

## Từ phiên bản dòng đến vận hành VACUUM

- **Tuổi snapshot.** Khi A còn cần giá cũ, `VACUUM` chưa thể loại bỏ phiên bản đó. `idle in transaction` là tín hiệu để điều tra. Một phiên `READ COMMITTED` đứng giữa hai câu lệnh có thể không giữ snapshot cũ, nhưng vẫn có thể giữ khóa hoặc XID. Kiểm tra thêm `backend_xmin`, `backend_xid` và `xact_start`.
- **Tái sử dụng không gian.** Khi không còn cần phiên bản cũ, PostgreSQL có thể dọn nó qua pruning và vacuum. `VACUUM` thường dành lại chỗ cho bảng dùng tiếp, đôi khi cắt được trang trống ở cuối tệp. Theo dõi xu hướng `n_dead_tup`, `last_autovacuum` và kích thước bảng trước khi cân nhắc `VACUUM FULL` vì lệnh này ghi lại bảng và cần `ACCESS EXCLUSIVE`.
- **HOT update.** Nếu trang còn chỗ và cập nhật không thay đổi cột được index cần duy trì, PostgreSQL có thể tạo phiên bản mới trên cùng trang mà không thêm mục B-tree. Từ PostgreSQL 16, index tổng hợp như BRIN được xử lý riêng trong điều kiện HOT. Đo `n_tup_hot_upd` so với `n_tup_upd` trước khi điều chỉnh `fillfactor`. [Thí nghiệm với INCLUDE](../../guide/performance/indexes/covering-indexes.md) so sánh hai lần cập nhật trên cùng 100 dòng.
- **Chống XID wraparound.** XID thông thường có 32 bit và được so sánh theo vòng. Vacuum đóng băng thông tin giao dịch đủ cũ để chúng tiếp tục được hiểu đúng khi XID quay vòng. Theo dõi `age(datfrozenxid)` và `age(relfrozenxid)` kể cả ở bảng ít thay đổi. Không tắt autovacuum để né một đợt I/O rồi bỏ qua lịch freeze.

!!! tip "Giảm thời gian giữ transaction"
    Đọc đủ dữ liệu rồi kết thúc transaction trước khi xuất tệp hoặc chờ HTTP. Với báo cáo cần snapshot xuyên suốt, dự trù thời gian chạy và theo dõi phiên bản cũ. Chọn `idle_in_transaction_session_timeout` theo role và hành vi của pool, vì hết hạn sẽ ngắt kết nối và hủy phần việc chưa commit.

## Câu hỏi phỏng vấn

??? question "Nếu xmin nhỏ hơn XID của tôi thì chắc chắn thấy dòng?"
    Không. Transaction tạo dòng có thể chưa commit lúc lấy snapshot hoặc đã rollback. Còn phải xét phiên bản có bị cập nhật, xóa hay không và thay đổi do chính transaction hiện tại tạo ra.

??? question "ctid vẫn ở block 0 sau UPDATE có chứng minh đó là HOT?"
    Chưa đủ. Cập nhật đã thay đổi cột B-tree cũng có thể đặt phiên bản mới trong cùng block. Kiểm tra thay đổi bộ đếm HOT với một tải đã cô lập.

??? question "B đã commit nhưng A thấy giá cũ. Có phải replica lag?"
    Cả hai phiên của bài cùng kết nối đến primary. Kiểm tra isolation level, thời điểm lấy snapshot và kết quả trong transaction mới trước khi điều tra replication.

## Liên quan

- [Transaction Isolation](../../guide/sql/concurrency-control/transaction-isolation.md) · [Page-Level Locking](../../guide/sql/concurrency-control/page-level-locking.md) · [Transactions](../../guide/sql/transactions.md)
- [PostgreSQL – Introduction to MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html) · [System Columns](https://www.postgresql.org/docs/current/ddl-system-columns.html) · [Heap-Only Tuples](https://www.postgresql.org/docs/current/storage-hot.html)
- [Routine Vacuuming và MultiXact](https://www.postgresql.org/docs/current/routine-vacuuming.html) · [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
