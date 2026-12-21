# Populating a Database with COPY

Đối tác gửi tệp doanh số 60.000 dòng. Cuối đợt nhập, bộ phận đối soát cần tra tổng tiền của từng điểm bán. Nếu cùng một tệp được gửi lại, hệ thống phải tránh ghi nhận doanh số hai lần và phát hiện trường hợp cùng mã giao dịch nhưng khác số tiền.

Bài này thực hành ba công đoạn độc lập. Nạp CSV vào bảng trung gian, đo truy vấn đối soát trước và sau khi tối ưu, rồi chuyển dữ liệu vào sổ có khóa duy nhất.

## Chọn cách chuyển dữ liệu

| Cách làm | Ai mở tệp? | Tình huống áp dụng |
| --- | --- | --- |
| `COPY … FROM '/đường/dẫn'` | Tiến trình PostgreSQL trên server | Tệp ở máy chủ, có quyền SQL và quyền hệ điều hành tương ứng |
| `COPY … FROM STDIN` | Client truyền dữ liệu qua kết nối | Ứng dụng dùng driver hỗ trợ giao thức COPY |
| `\copy … FROM 'tệp.csv'` | psql mở tệp trên máy chạy psql | Nhập từ laptop hoặc máy chạy batch, không cần cấp quyền đọc tệp trên server |
| `INSERT … SELECT` | PostgreSQL đọc bảng nguồn | Dữ liệu đã có trong database, cần biến đổi hoặc dùng `ON CONFLICT` |

So với gửi từng `INSERT` rồi commit từng dòng, COPY chuyển một luồng dữ liệu trong một lệnh và giảm số lượt giao tiếp. Nó vẫn phải chuyển kiểu, kiểm tra ràng buộc, chạy trigger áp dụng và duy trì các index hiện có. Cần đo cả công đoạn sau nhập trước khi chọn cách triển khai.

## Thực hành với psql

!!! warning "Dùng thư mục thử nghiệm trống"
    Khởi động psql 16 trong thư mục mới có quyền ghi, kết nối database thử nghiệm. Lệnh đầu **ghi tệp tại máy client**. Không chạy nếu đã có tệp `pt_sales_60k.csv` cần giữ. Hai dòng bắt đầu bằng `\copy` là meta-command của psql, mỗi lệnh nằm trên đúng một dòng và không thêm dấu chấm phẩy. Các khối khác là SQL, chạy cùng phiên.

### 1. Sinh CSV có thể tái lập

Mỗi điểm bán có 60 giao dịch. Tệp gồm ba cột theo thứ tự `sale_id`, `merchant_id` và `amount`. Nếu muốn đo thời gian từng lệnh từ phía client, nhập `\timing on` trong psql trước khi bắt đầu.

```psql
\copy (SELECT n AS sale_id, 1 + (n - 1) % 1000 AS merchant_id, 10000 + n % 5000 AS amount FROM generate_series(1, 60000) AS g(n)) TO 'pt_sales_60k.csv' WITH (FORMAT csv, HEADER true)
```

psql báo `COPY 60000`. Dòng tiêu đề không nằm trong 60.000 dòng dữ liệu.

### 2. Nhập vào staging

Dùng bảng tạm vì file chỉ phục vụ phiên thử nghiệm. Tách khâu nhận tệp khỏi sổ chính để có thể kiểm tra tổng, khóa trùng và điều kiện nghiệp vụ trước khi ghi.

```sql
BEGIN;
CREATE TEMP TABLE pt_import (
    sale_id integer NOT NULL,
    merchant_id integer NOT NULL,
    amount integer NOT NULL CHECK (amount > 0)
);
```

Trong **psql**, chạy riêng lệnh sau.

```psql
\copy pt_import (sale_id, merchant_id, amount) FROM 'pt_sales_60k.csv' WITH (FORMAT csv, HEADER MATCH)
```

`HEADER MATCH` kiểm tra số lượng, tên và thứ tự cột ở dòng đầu. `HEADER true` khi nhập chỉ bỏ qua dòng đầu, không tự ánh xạ cột theo tên. Với CSV mặc định, trường rỗng không có dấu nháy biểu thị `NULL`, còn `""` biểu thị chuỗi rỗng. Chuỗi rỗng cũng có thể gây lỗi khi chuyển sang integer.

!!! note "Nếu nhập lỗi"
    Ở PostgreSQL 16, `COPY FROM` dừng khi gặp lỗi, chẳng hạn sai kiểu hoặc vi phạm `CHECK`. Trong transaction của bài, chạy `ROLLBACK` rồi bắt đầu lại từ bước tạo bảng sau khi sửa tệp. Nếu cần giữ dòng lỗi để đối chiếu, thiết kế staging dạng text kèm mã lô, phân loại và xác thực trước khi ép kiểu. Dòng CSV sai cấu trúc vẫn có thể làm COPY dừng.

### 3. Đo báo cáo ngay sau khi nạp

`EXPLAIN` không lập execution plan cho chính lệnh `COPY FROM`. Đo thời gian nạp bằng client, theo dõi tiến độ bằng `pg_stat_progress_copy` khi cần. Ba plan dưới đây đều đo **cùng truy vấn sau nhập**.

```sql
SELECT count(*) AS rows_loaded, count(DISTINCT sale_id) AS unique_ids,
       sum(amount) AS total FROM pt_import;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(amount) FROM pt_import WHERE merchant_id = 42;
```

Kết quả cần có 60.000 dòng, 60.000 mã phân biệt và tổng 749.970.000. Nếu không khớp, dừng và rollback để kiểm tra nguồn. Ba số này hỗ trợ đối soát nhưng chưa chứng minh từng giao dịch đều đúng.

Lần đo PostgreSQL 16.15 cho `Seq Scan`, ước lượng 359 dòng, thực tế 60 dòng. Bảng vừa tạo chưa có thống kê về phân bố `merchant_id`.

### 4. Cập nhật thống kê trước khi cân nhắc index

```sql
ANALYZE pt_import;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(amount) FROM pt_import WHERE merchant_id = 42;
```

Ước lượng giảm còn 60, nhưng vẫn phải quét cả bảng vì chưa có đường tìm kiếm theo điểm bán. Bảng tạm cần phân tích thủ công. Với bảng thường, autoanalyze có thể chưa chạy vào thời điểm báo cáo đầu tiên bắt đầu.

### 5. Tạo index cho tra cứu lặp lại

```sql
CREATE INDEX pt_import_merchant ON pt_import (merchant_id);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT sum(amount) FROM pt_import WHERE merchant_id = 42;

SELECT sum(amount) FROM pt_import WHERE merchant_id = 42;
```

| Trạng thái | Kế hoạch từ dưới lên | Ước lượng / thực tế tại scan | Buffer cục bộ ở gốc |
| --- | --- | ---: | ---: |
| Vừa COPY | `Seq Scan → Aggregate` | 359 / 60 | 352 |
| Đã ANALYZE | `Seq Scan → Aggregate` | 60 / 60 | 352 |
| Thêm B-tree | `Bitmap Index Scan → Bitmap Heap Scan → Aggregate` | 60 / 60 | 62 |

Tổng tại điểm bán 42 là **722.520**. Plan cuối tra vị trí bằng index rồi đến 60 trang heap lấy `amount`. Hai lượt truy cập còn lại thuộc nhánh index. Trước đó mỗi lần quét loại 59.940 dòng.

Nếu chỉ cần tổng của tất cả 1.000 điểm bán một lần, thử một `GROUP BY merchant_id` đọc toàn bộ staging. Chi phí xây index có thể vượt phần tiết kiệm từ một phép tra cứu duy nhất. Đo cả thời gian tạo index, truy vấn và dọn bảng.

### 6. Kiểm tra nạp lại cùng một lô

Trong mô hình này, `sale_id` là mã giao dịch duy nhất toàn hệ thống. Lệnh nhập thứ hai cố ý dùng lại dữ liệu của lần đầu. Câu cuối tìm dòng thiếu hoặc có cùng mã nhưng nội dung lệch.

```sql
CREATE TEMP TABLE pt_ledger (
    sale_id integer PRIMARY KEY,
    merchant_id integer NOT NULL,
    amount integer NOT NULL CHECK (amount > 0)
);

INSERT INTO pt_ledger (sale_id, merchant_id, amount)
SELECT sale_id, merchant_id, amount FROM pt_import
ON CONFLICT (sale_id) DO NOTHING;

INSERT INTO pt_ledger (sale_id, merchant_id, amount)
SELECT sale_id, merchant_id, amount FROM pt_import
ON CONFLICT (sale_id) DO NOTHING;

SELECT count(*) AS discrepancies
FROM pt_import AS i LEFT JOIN pt_ledger AS l USING (sale_id)
WHERE l.sale_id IS NULL
   OR (i.merchant_id, i.amount) IS DISTINCT FROM (l.merchant_id, l.amount);

ROLLBACK;
```

Lần đầu psql báo `INSERT 0 60000`, lần sau `INSERT 0 0`, số sai lệch bằng 0. `DO NOTHING` tự bỏ qua khóa đã có, kể cả khi tiền khác. Vì vậy trong ứng dụng cần kiểm tra sai lệch trước khi chấp nhận lô. Nếu mã chỉ duy nhất trong phạm vi đối tác, đưa mã đối tác vào cả khóa, đích `ON CONFLICT` và điều kiện đối chiếu.

`ROLLBACK` dọn bảng và index trong database. Tệp CSV vẫn ở thư mục làm việc của psql. Xóa tệp mẫu khi không còn cần.

## Lập kế hoạch cho đợt nạp thật

- **Bảng mới chưa phục vụ người dùng.** Có thể nạp trước rồi tạo index thứ cấp và chạy `ANALYZE`. Đo riêng thời gian tạo index, dung lượng tạm và thời gian kiểm tra ràng buộc. `maintenance_work_mem` liên quan đến công việc bảo trì như xây index, khác với `work_mem` của từng sort trong truy vấn.
- **Bảng đang phục vụ ghi.** Giữ cơ chế bảo đảm duy nhất và toàn vẹn tham chiếu. Dùng staging, mã lô và điểm tiếp tục nếu cần chia transaction. Nếu người đọc chỉ được thấy lô hoàn chỉnh, thiết kế bước công bố sau khi kiểm tra đủ các phần.
- **Tải ghi và khôi phục.** Theo dõi dung lượng WAL, checkpoint, replication lag và chỗ trống. Không suy ra tốc độ ghi của bảng thường từ bảng tạm. Tránh thay đổi khả năng phục hồi hay vô hiệu hóa trigger chỉ để rút ngắn một đợt nhập.
- **Tiến độ.** Trong kết nối khác, xem `pg_stat_progress_copy` với `pid`, `command`, `type`, `bytes_processed` và `tuples_processed`. Với dữ liệu truyền qua kết nối, `bytes_total` có thể bằng 0 vì server chưa biết kích thước nguồn. Khi đó không tính phần trăm bằng phép chia này.

## Câu hỏi phỏng vấn

??? question "Vì sao psql đọc được CSV nhưng COPY FROM lại báo không tìm thấy tệp?"
    Với đường dẫn tệp trong SQL, server mở tệp trong môi trường của nó. Trong container hoặc dịch vụ quản lý, đường dẫn trên máy client có thể không tồn tại ở server. Dùng `\copy` hoặc truyền qua `COPY FROM STDIN` nếu nguồn nằm phía client.

??? question "Có nên tạo index trước mọi lần COPY để truy vấn được ngay?"
    So tổng chi phí duy trì index trong lúc nạp với xây một lần sau nạp, tính cả khóa và thời gian sẵn sàng. Với bảng mới chỉ dùng cho một phép tổng hợp toàn bộ, có thể không cần index phụ. Với bảng đang hoạt động, phải giữ các bảo đảm nghiệp vụ.

??? question "COPY thành công có nghĩa là tệp đúng nghiệp vụ?"
    Chỉ biết các bản ghi qua được chuyển kiểu và kiểm tra đã cấu hình. Cần đối chiếu số dòng, tổng tiền, khóa trùng, dữ liệu thiếu, phạm vi đối tác và trạng thái lô. Dòng bị bỏ qua khi hợp nhất phải có lý do kiểm chứng được.

## Liên quan

- [Thống kê planner](statistics-used-by-the-planner.md) · [INSERT và ON CONFLICT](../../sql/data-manipulation-and-queries/insert.md) · [Nhất quán dữ liệu](../../sql/concurrency-control/data-consistency.md)
- [PostgreSQL – Populating a Database](https://www.postgresql.org/docs/current/populate.html) · [COPY trên PostgreSQL 16](https://www.postgresql.org/docs/16/sql-copy.html)
- [psql và lệnh copy](https://www.postgresql.org/docs/current/app-psql.html) · [COPY Progress Reporting](https://www.postgresql.org/docs/current/progress-reporting.html#COPY-PROGRESS-REPORTING)
