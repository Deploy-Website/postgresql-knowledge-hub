# Visualizing Execution Plans — Đọc cây thực thi và so sánh plan JSON

Dashboard giám sát hiển thị lần đo gần nhất của 1.200 thiết bị. Mỗi thiết bị có 100 bản ghi. Hãy so sánh ba cách PostgreSQL xử lý cùng một truy vấn, từ đọc và sắp 120.000 dòng trên đĩa đến dùng B-tree đã có thứ tự.

Bạn có thể đọc ngay ba plan thực thu từ PostgreSQL 16.15 hoặc chạy lại bài trong một phiên thử nghiệm.

- [Plan A — Sort dùng tệp tạm](../../../assets/plans/signals-disk.json)
- [Plan B — Sort trong bộ nhớ](../../../assets/plans/signals-memory.json)
- [Plan C — Index Scan theo thứ tự](../../../assets/plans/signals-index.json)

## Đọc sơ đồ từ dữ liệu đầu vào đến kết quả

Mũi tên dưới đây chỉ chiều **dòng dữ liệu đi lên node cha**. Trong JSON, node cha lại nằm ngoài và chứa mảng `Plans` của các node con. Trong plan dạng text, node cha thường nằm ở dòng phía trên, thụt vào ít hơn.

```mermaid
flowchart TB
    subgraph A["A · 1 MB"]
        A1["Seq Scan"] -->|120.000| A2["Sort · Disk"]
        A2 -->|120.000| A3["Unique"]
        A3 --> A4["1.200 dòng"]
    end
    subgraph B["B · 32 MB"]
        B1["Seq Scan"] -->|120.000| B2["Sort · Memory"]
        B2 -->|120.000| B3["Unique"]
        B3 --> B4["1.200 dòng"]
    end
    subgraph C["C · 1 MB và B-tree"]
        C1["Index Scan"] -->|120.000| C2["Unique"]
        C2 -->|1.200| C3["Result"]
        C3 --> C4["1.200 dòng"]
    end
```

A và B có cùng hình dạng cây. Sự khác biệt nằm trong thuộc tính của `Sort`. C bỏ được node đó, nhưng `Index Scan` bên dưới vẫn chuyển đủ 120.000 dòng cho `Unique`. Nếu chỉ nhìn số node hoặc tên node gốc, bạn sẽ bỏ sót hai điểm này.

## Thực hành — Lấy mẫu mới nhất cho từng thiết bị

### 1. Tạo chuỗi đo

Dùng cùng kết nối trong suốt bài. `DISTINCT ON (device_id)` giữ dòng đầu của từng thiết bị theo `ORDER BY`. Thời gian giảm dần đưa mẫu mới nhất lên trước, mã `id` giảm dần phân xử khi trùng thời điểm. Dữ liệu được nạp theo từng nhóm thiết bị nên truy cập heap theo `device_id` có tính cục bộ.

```sql
BEGIN;
CREATE TEMP TABLE pt_signals AS
SELECT n AS id, (n - 1) / 100 AS device_id,
       timestamp '2026-01-01' + (n % 100) * interval '1 second' AS recorded_at,
       10 + n % 90 AS reading
FROM generate_series(1, 120000) AS g(n);
ANALYZE pt_signals;
SET LOCAL work_mem = '1MB';
```

### 2. Plan A — Xác định node ghi tệp tạm

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF, FORMAT JSON)
SELECT DISTINCT ON (device_id) device_id, recorded_at, id, reading
FROM pt_signals
ORDER BY device_id, recorded_at DESC, id DESC;
```

Trong [JSON của plan A](../../../assets/plans/signals-disk.json), mở phần tử đầu tiên của mảng, theo `Plan → Plans[0]` đến `Sort`. Các trường dưới đây được trích từ node đó.

```json
{
  "Node Type": "Sort",
  "Actual Rows": 120000,
  "Actual Loops": 1,
  "Sort Method": "external merge",
  "Sort Space Used": 4016,
  "Sort Space Type": "Disk",
  "Temp Read Blocks": 1001,
  "Temp Written Blocks": 1009
}
```

Đi sâu thêm một cấp đến `Seq Scan`, hai trường temp bằng 0. Đi ngược lên `Unique` lại thấy 1.001 và 1.009. Như vậy phần temp I/O phát sinh ở sort và được tổng hợp vào cha. Không cộng 1.009 của hai node thành 2.018 block ghi.

`Sort Space Used` ở đây là 4.016 kB dung lượng đĩa cho sort. Số block đọc và ghi mô tả lưu lượng trong quá trình thực hiện, có thể gồm nhiều lượt trộn. Không dùng dung lượng tệp làm giá trị chính xác cần cấp cho `work_mem`.

### 3. Plan B — Đổi bộ nhớ, giữ nguyên SQL

```sql
SET LOCAL work_mem = '32MB';
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF, FORMAT JSON)
SELECT DISTINCT ON (device_id) device_id, recorded_at, id, reading
FROM pt_signals
ORDER BY device_id, recorded_at DESC, id DESC;
```

Trong [plan B](../../../assets/plans/signals-memory.json), `Sort Method` đổi thành `quicksort`, `Sort Space Type` thành `Memory` và dung lượng là 8.698 kB. Sort trong RAM có chi phí cấu trúc dữ liệu riêng. Mức 32 MB chỉ là giá trị thử để tránh spill trong lần đo, chưa xác định mức tối thiểu.

### 4. Plan C — Đổi đường đọc, trả bộ nhớ về mức đầu

```sql
SET LOCAL work_mem = '1MB';
CREATE INDEX pt_signal_order ON pt_signals (device_id, recorded_at DESC, id DESC);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF, FORMAT JSON)
SELECT DISTINCT ON (device_id) device_id, recorded_at, id, reading
FROM pt_signals
ORDER BY device_id, recorded_at DESC, id DESC;
```

Ở [plan C](../../../assets/plans/signals-index.json), đi theo `Plan → Plans[0] → Plans[0]`. Node lá là `Index Scan` trên `pt_signal_order`. B-tree đã sắp theo cả ba khóa, vì thế `Unique` nhận các bản ghi cùng thiết bị liên tiếp mà không cần `Sort`. Node `Result` ở gốc trả 1.200 dòng. Cột `reading` vẫn phải được lấy từ heap.

Chạy lệnh sau khi đã thu đủ plan và kết thúc các thao tác xem bằng công cụ.

```sql
ROLLBACK;
```

## Bảng đối chiếu ba plan

| Chỉ số | A · Sort trên đĩa | B · Sort trong RAM | C · B-tree |
| --- | ---: | ---: | ---: |
| `work_mem` | 1 MB | 32 MB | 1 MB |
| Số dòng node lá trả | 120.000 | 120.000 | 120.000 |
| Số dòng kết quả | 1.200 | 1.200 | 1.200 |
| `Local Hit Blocks + Local Read Blocks` tại gốc | 768 | 768 | 2.857 |
| `Temp Read Blocks / Temp Written Blocks` | 1.001 / 1.009 | 0 / 0 | 0 / 0 |
| `Execution Time` trong tệp JSON | 65,300 ms | 46,278 ms | 16,459 ms |

**C chạy trong thời gian thấp nhất ở lượt này nhưng truy cập buffer cục bộ nhiều nhất.** Truy cập theo index đã đổi chi phí sắp xếp lấy chi phí đi qua index và heap. Nếu dữ liệu được ghi xen kẽ theo thời gian thay vì từng thiết bị, cần đo lại tính cục bộ. Nếu chỉ có một báo cáo mỗi đêm, so chi phí giữ index trên mọi lần ghi với tăng bộ nhớ cục bộ cho riêng tác vụ.

!!! warning "Không nhân work_mem cho toàn server từ một plan"
    Nhiều sort và hash có thể hoạt động cùng lúc trong một truy vấn và trong nhiều worker. Hash còn chịu ảnh hưởng của `hash_mem_multiplier`. Ước lượng theo số thao tác đồng thời trước khi thay cấu hình toàn hệ thống. `SET LOCAL` trong bài tự hết hiệu lực khi rollback.

## Xem và lưu plan của chính bạn

=== "pgAdmin Query Tool"

    1. Tạo dữ liệu trong cùng tab Query Tool. Nếu đổi kết nối, bảng tạm và cấu hình transaction sẽ không còn ở đó.
    2. Bôi đen **riêng câu SELECT** ở phương án cần xem. Chọn **Explain** để xem dự kiến hoặc **Explain Analyze** để chạy thật. Dùng menu tùy chọn để bật Buffers. Tắt Verbose nếu muốn xem dạng Graphical.
    3. Mở **Graphical**, chọn node `Sort`, so số dòng và thuộc tính bộ nhớ. Đối chiếu lại JSON khi sơ đồ không hiện đủ trường. Nếu dán cả câu `EXPLAIN … FORMAT JSON` thì chạy như SQL thông thường.

=== "psql"

    Trong cùng phiên đã tạo bảng, đặt `\pset format unaligned` và `\pset tuples_only on` để bỏ khung và tiêu đề. Gửi `\o plan-a.json` ở một dòng riêng, chạy đúng một câu `EXPLAIN … FORMAT JSON`, rồi gửi `\o` để trả đầu ra về màn hình.

    Dùng tên tệp mới để tránh ghi đè. Tắt `\timing` nếu đang bật. Khôi phục định dạng mặc định bằng `\pset format aligned` và `\pset tuples_only off`. Kiểm tra tệp chỉ chứa một mảng JSON, không lẫn câu lệnh thiết lập hoặc thông báo khác.

Trước khi chia sẻ plan thật, kiểm tra tên bảng, tên index, giá trị trong `Filter`, `Index Cond` và SQL đi kèm. Dùng dữ liệu mô phỏng hoặc công cụ nội bộ nếu thông tin nhạy cảm. Các tệp đi kèm bài chỉ dùng dữ liệu sinh từ `generate_series`.

## Câu hỏi phỏng vấn

??? question "Node có màu nổi bật nhất trong công cụ trực quan có phải nguyên nhân chính?"
    Phụ thuộc vào cách công cụ tô màu theo cost, thời gian, số dòng hoặc tỷ lệ ước lượng sai. Xem thang đo và kiểm tra cả node con. Trong plan A, số block tạm tại gốc được kế thừa từ sort phía dưới.

??? question "Không còn Sort thì truy vấn đã tối ưu đến mức tốt nhất?"
    Plan C vẫn chuyển 120.000 dòng để lấy 1.200 mẫu. Nếu đã có danh mục thiết bị, có thể thử `LATERAL … ORDER BY … LIMIT 1` cho mỗi thiết bị. So số lần tìm index, độ phân tán trang và quy tắc giữ thiết bị chưa có mẫu trước khi đổi.

??? question "Có thể lấy thời gian riêng của từng node từ ba tệp này không?"
    Không. `TIMING OFF` giữ số dòng, vòng lặp, buffer và thời gian tổng. Muốn phân tích thời gian từng node, đo lại với timing bật và tính đến chi phí đo, đặc biệt ở các node chạy lặp.

## Liên quan

- [Using EXPLAIN](../explain.md) · [Thứ tự khóa B-tree](../indexes/multicolumn-indexes.md) · [Parallel Query](how-parallel-query-works.md)
- [PostgreSQL – EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) · [DISTINCT ON](https://www.postgresql.org/docs/current/sql-select.html#SQL-DISTINCT) · [work_mem](https://www.postgresql.org/docs/current/runtime-config-resource.html#GUC-WORK-MEM)
- [pgAdmin Query Tool](https://www.pgadmin.org/docs/pgadmin4/latest/query_tool.html) · [psql](https://www.postgresql.org/docs/current/app-psql.html)
