# Performance Tips & Parallel Query

Màn hình bán hàng chỉ cần biết cửa hàng **có hóa đơn quá hạn hay không**. API lại đếm toàn bộ hóa đơn quá hạn rồi so với 0. Chỉ đổi cách hỏi có thể giảm số dòng cần xét từ 100.000 xuống 7. Nhưng nếu cửa hàng không có nợ, truy vấn mới có thể vẫn phải đọc hết bảng.

Bài này hướng dẫn đo hai trường hợp đó rồi chọn bước tối ưu tiếp theo dựa trên execution plan.

## Chọn bài theo dấu hiệu quan sát được

| Dấu hiệu | Bài thực hành | Câu hỏi cần trả lời |
| --- | --- | --- |
| Một nhánh chỉ trả một dòng nhưng chạy 100 lần | [Using EXPLAIN](../explain.md) | Mỗi lần phải đọc và sắp xếp bao nhiêu dòng? |
| Planner ước lượng 25.000 dòng, thực tế có 100 | [Statistics Used by the Planner](statistics-used-by-the-planner.md) | Hai điều kiện lọc có thực sự độc lập? |
| Vừa nhập CSV, mỗi lần tra một điểm bán lại quét cả bảng | [Populating a Database with COPY](populating-a-database-with-copy.md) | Cần thống kê, index hay cả hai? |
| Báo cáo quét 1,2 triệu vé chỉ trả 16 nhóm | [How Parallel Query Works](how-parallel-query-works.md) | Có thể tổng hợp trước khi trả dữ liệu cho leader không? |
| `Sort Method: external merge` và có temp I/O | [Visualizing Execution Plans](visualizing-execution-plans.md) | Tăng bộ nhớ cho một truy vấn hay dùng thứ tự của index? |
| Danh sách 20 đơn nhưng phép join sinh 240.000 dòng | [Quy trình tối ưu truy vấn](../query-tuning.md) | Đưa `LIMIT` lên trước join có giữ nguyên kết quả không? |

## Quy ước thực hành

- Chạy từng bài trong **một kết nối riêng** tới database thử nghiệm, theo thứ tự từ trên xuống. Kết quả đo bằng PostgreSQL 16.15. Các bài dùng `BEGIN` và `ROLLBACK` để dọn đối tượng. Nếu dừng giữa chừng, rollback trước khi chạy lại.
- Phần lớn bài dùng bảng tạm. Bài parallel query cần bảng thường để worker có thể quét. Bài COPY dùng psql và tạo một tệp CSV ở máy client, tệp này tồn tại sau rollback.
- `EXPLAIN` xem kế hoạch dự kiến. `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)` **chạy câu lệnh**, ghi nhận số dòng và buffer, bỏ đo thời gian từng node nhưng vẫn đo tổng thời gian thực thi. Xem [cách đọc plan](../explain.md) trước khi áp dụng lên dữ liệu thật.
- Các bảng so sánh dùng tổng `hit + read` ở node gốc của phần thực thi, tách khỏi `Planning`. `local` là buffer của bảng tạm, `shared` là buffer dùng chung. `temp read/written` là hoạt động với tệp tạm của toán tử như sort hoặc hash. Không cộng lại các node con.

## Thực hành — Đếm hay chỉ kiểm tra tồn tại?

### 1. Tạo 100.000 hóa đơn

Cửa hàng 1 đến 100 có 1.000 hóa đơn mỗi nơi. Cứ 7 hóa đơn có một hóa đơn quá hạn. Cửa hàng 101 mới mở, chưa có hóa đơn. Chưa tạo index để quan sát tác động riêng của câu SQL.

```sql
BEGIN;
CREATE TEMP TABLE pt_invoices AS
SELECT n AS id, 1 + (n - 1) % 100 AS shop_id,
       CASE WHEN n % 7 = 0 THEN 'overdue' ELSE 'paid' END AS state
FROM generate_series(1, 100000) AS g(n);
ANALYZE pt_invoices;
```

### 2. Giữ nguyên câu hỏi nghiệp vụ, đổi cách tính

Câu ban đầu đếm số hóa đơn rồi chuyển thành boolean.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT count(*) > 0 AS has_debt
FROM pt_invoices WHERE shop_id = 7 AND state = 'overdue';
```

Kế hoạch có dạng `Seq Scan → Aggregate`. Scan đưa lên 143 dòng, loại 99.857 dòng. `Aggregate` trả một giá trị `true`.

Chuyển sang `EXISTS` để executor có thể dừng khi gặp bằng chứng đầu tiên.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT EXISTS (
    SELECT 1 FROM pt_invoices WHERE shop_id = 7 AND state = 'overdue'
) AS has_debt;
```

Plan vẫn ghi `Seq Scan`, lần này nằm trong `InitPlan` của `Result`. Với thứ tự nạp ở lần thử, sáu dòng đầu bị loại và dòng thứ bảy khớp. Tổng lượt truy cập buffer cục bộ giảm từ 576 xuống 1. Không có cam kết rằng một phép quét luôn gặp kết quả ở vị trí này.

### 3. Kiểm tra trường hợp không có kết quả

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT EXISTS (
    SELECT 1 FROM pt_invoices WHERE shop_id = 101 AND state = 'overdue'
) AS has_debt;
```

Để kết luận `false`, executor loại đủ 100.000 dòng. Nếu API thường gặp cửa hàng không có nợ, chỉ đo trường hợp đầu sẽ bỏ sót nguyên nhân gây độ trễ.

### 4. Tạo đường tìm kiếm cho tập hóa đơn cần quan tâm

Giữ nguyên câu hỏi cho cửa hàng 101. [Partial index](../indexes/partial-indexes.md) chỉ chứa hóa đơn quá hạn. Sau khi đọc plan, so kết quả của hai cách viết trên cả hai cửa hàng.

```sql
CREATE INDEX pt_overdue_shop ON pt_invoices (shop_id)
WHERE state = 'overdue';

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT EXISTS (
    SELECT 1 FROM pt_invoices WHERE shop_id = 101 AND state = 'overdue'
) AS has_debt;

SELECT k.shop_id,
       (SELECT count(*) > 0 FROM pt_invoices AS i
        WHERE i.shop_id = k.shop_id AND i.state = 'overdue') AS by_count,
       EXISTS (SELECT 1 FROM pt_invoices AS i
               WHERE i.shop_id = k.shop_id AND i.state = 'overdue') AS by_exists
FROM (VALUES (7), (101)) AS k(shop_id);
ROLLBACK;
```

| Cửa hàng | Cách kiểm tra | Node đọc | Dòng scan trả / bị lọc | Buffer cục bộ |
| --- | --- | --- | ---: | ---: |
| 7 | `count(*) > 0` | `Seq Scan` | 143 / 99.857 | 576 |
| 7 | `EXISTS` | `Seq Scan` | 1 / 6 | 1 |
| 101 | `EXISTS` | `Seq Scan` | 0 / 100.000 | 576 |
| 101 | `EXISTS` và partial index | `Index Only Scan` | 0 / 0 | 2 |

Hai cột kết quả đều là `true` cho 7 và `false` cho 101. Ở lần cuối, `Index Cond: (shop_id = 101)` xác định phạm vi cần tìm. Không có mục khớp nên `Heap Fetches: 0`. Kết luận này không cho biết các trang chứa hóa đơn khác có all-visible hay không.

## Cách ra quyết định trên hệ thống thật

1. **Chọn mục tiêu.** Với API, ghi p95, p99 và tần suất theo nhóm tham số. Với báo cáo, ghi thời gian hoàn thành, lượng dữ liệu đọc và mức ảnh hưởng lên truy vấn đồng thời.
2. **Lưu mốc so sánh.** Giữ SQL, kiểu tham số, role, phiên bản, cấu hình liên quan và phân bố dữ liệu. Thử cả trường hợp phổ biến, hiếm và rỗng. Phân biệt chờ khóa, chờ kết nối, thời gian server thực thi và thời gian truyền kết quả.
3. **Mỗi lần đổi một yếu tố.** Trong bài, đổi SQL ở cửa hàng 7 rồi đo ảnh hưởng của index ở cửa hàng 101. Không so hai dòng khác cửa hàng để quy kết tác dụng của index.
4. **Xác minh trước khi triển khai.** Kiểm tra kết quả, chạy lặp xen kẽ, đo tải đọc và ghi. Nếu hóa đơn đổi trạng thái liên tục, tính cả chi phí duy trì partial index. Đặt ngưỡng quay lui theo yêu cầu dịch vụ.

!!! tip "Nếu kế hoạch của bạn khác"
    Kiểm tra thống kê, lượng dữ liệu, phiên bản, index sẵn có và cấu hình phiên. Đừng tắt `enable_seqscan` trên server chỉ để tái hiện hình dạng plan trong bài. Câu hỏi cần trả lời là phần việc nào được bỏ qua và kết quả còn đúng hay không.

## Câu hỏi phỏng vấn

??? question "Thấy Seq Scan sau tối ưu có phải thất bại?"
    Không. Trong truy vấn của cửa hàng 7, cùng một loại scan nhưng `EXISTS` cho phép dừng sau dòng khớp đầu tiên. Đọc số dòng, bộ lọc, buffer và node cha trước khi kết luận.

??? question "Khi nào không thể thay COUNT bằng EXISTS?"
    Khi giao diện cần số lượng chính xác, ngưỡng lớn hơn một hoặc phân nhóm theo số hóa đơn. Cũng cần phân biệt `count(cột)` bỏ qua `NULL`, còn `EXISTS` kiểm tra sự tồn tại của dòng thỏa điều kiện.

??? question "Có nên thử thêm worker trước khi sửa SQL?"
    Hãy xác định có cần xét toàn bộ dữ liệu hay không. Phép kiểm tra tồn tại có thể chỉ cần vài mục index. Báo cáo cộng doanh thu trên hầu hết bảng là ứng viên phù hợp hơn để đo lợi ích và chi phí parallel query.

## Liên quan

- [Tổng quan Indexes](../indexes/overview.md) · [Chẩn đoán chờ khóa](../../sql/concurrency-control/index.md)
- [PostgreSQL – Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html) · [EXISTS](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS) · [Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
- [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
