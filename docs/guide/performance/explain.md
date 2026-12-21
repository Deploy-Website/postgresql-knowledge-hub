# Đọc EXPLAIN ANALYZE trong PostgreSQL

Màn hình điều phối lấy trạng thái mới nhất cho 100 vận đơn. Mỗi vận đơn chỉ cần một sự kiện. Plan hiển thị `Limit … actual rows=1`, nhưng bên dưới PostgreSQL phải kiểm tra **5 triệu lượt dòng**. Bài này hướng dẫn đọc từ node gốc xuống nguyên nhân và kiểm tra hiệu quả của một B-tree phù hợp.

## Chọn cách thu thập plan

| Tùy chọn | Dùng để làm gì? | Điều cần nhớ |
| --- | --- | --- |
| `EXPLAIN` | Xem đường đọc và chi phí ước lượng | Không thực thi phần truy vấn để trả dữ liệu |
| `ANALYZE` trong `EXPLAIN` | Đo số dòng, vòng lặp và thời gian thực | Thực thi cả thao tác ghi nếu có |
| `BUFFERS` | Xem lượt hit, read, dirtied, written và temp I/O | Bộ đếm của node cha bao gồm các node con |
| `TIMING OFF` | Bỏ chi phí đọc đồng hồ ở từng node | Vẫn có `Execution Time` khi bật tổng kết |
| `VERBOSE` và `SETTINGS` | Xem biểu thức đầu ra, chi tiết worker và tham số planner khác mặc định | Cần lưu thêm ngữ cảnh kết nối và kiểu tham số |
| `FORMAT JSON` | Lưu cây plan có cấu trúc để so sánh | Xem [bài trực quan hóa](performance-and-parallel-query/visualizing-execution-plans.md) |

!!! warning "Đo an toàn"
    Với câu lệnh chưa rõ chi phí, bắt đầu bằng `EXPLAIN`. `EXPLAIN ANALYZE` chạy thật cả `INSERT`, `UPDATE`, `DELETE` và `MERGE`. Ưu tiên bản sao thử nghiệm. `ROLLBACK` không thu hồi số sequence đã cấp, không hủy tác động bên ngoài và không xóa tải I/O hay thời gian giữ khóa đã phát sinh.

## Cách đọc một node

Ví dụ rút gọn từ thí nghiệm bên dưới trên PostgreSQL 16.15.

```text
Seq Scan on pt_events e  (cost=0.00..945.00 rows=50 width=15)
                         (actual rows=50 loops=100)
  Filter: (parcel_id = p.id)
  Rows Removed by Filter: 49950
  Buffers: local hit=32000
```

- `cost=0.00..945.00` gồm chi phí khởi động và tổng chi phí ước lượng nếu chạy node đến hết. Cost dùng đơn vị tương đối của planner. Khi cha chỉ cần vài dòng, planner còn cân nhắc chi phí để lấy phần kết quả đó.
- `rows=50 width=15` là ước lượng số dòng **đầu ra** mỗi lần chạy và độ rộng trung bình tính bằng byte của một dòng đầu ra. Không dùng `width` để suy ra chính xác RAM cần cho sort.
- `actual rows=50 loops=100` cho biết trung bình mỗi lần có 50 dòng khớp. Khoảng 5.000 dòng đã được đẩy lên node cha. Trên phiên bản thử, `Rows Removed by Filter` cũng là trung bình mỗi vòng, có thể được làm tròn.
- `local hit=32000` đã tính cả 100 vòng. Đây là số lượt tìm thấy block trong bộ đệm cục bộ. Đọc lặp cùng trang vẫn tốn CPU dù không cần lấy trang từ bên ngoài buffer.

Khi bật `TIMING ON`, `actual time=a..b` là thời gian trung bình mỗi vòng đến dòng đầu và đến lúc node kết thúc, tính bằng ms. Với node chạy lặp, nhân số thứ hai với `loops` để ước lượng thời gian tích lũy tại node. Không cộng dọc cây vì thời gian cha đã chứa thời gian con. Các worker chạy chồng nhau cũng khiến thời gian tích lũy khác thời gian đồng hồ.

## Thực hành — Sự kiện gần nhất của từng vận đơn

### 1. Tạo dữ liệu

Chạy trong một phiên thử nghiệm PostgreSQL 15 trở lên. Có 1.000 vận đơn trên 10 tuyến, mỗi vận đơn có 50 sự kiện. `SET LOCAL jit = off` giữ phép đo tập trung vào đường đọc và chỉ áp dụng trong transaction này.

```sql
BEGIN;
SET LOCAL jit = off;
CREATE TEMP TABLE pt_parcels AS
SELECT n AS id, 1 + (n - 1) % 10 AS route FROM generate_series(1, 1000) AS g(n);

CREATE TEMP TABLE pt_events AS
SELECT n AS id, 1 + (n - 1) % 1000 AS parcel_id,
       timestamp '2026-01-01' + n * interval '1 second' AS event_at,
       'S' || (n / 1000 % 4) AS code
FROM generate_series(1, 50000) AS g(n);
ANALYZE pt_parcels;
ANALYZE pt_events;
```

### 2. Dự đoán trước khi chạy

`LEFT JOIN LATERAL` cho phép truy vấn con dùng `p.id` của vận đơn hiện tại. Giữ `LEFT JOIN` để vận đơn chưa có sự kiện vẫn hiển thị. Với hai sự kiện cùng thời điểm, chọn mã lớn hơn.

```sql
EXPLAIN
SELECT p.id, last_event.code
FROM pt_parcels AS p
LEFT JOIN LATERAL (
    SELECT e.code FROM pt_events AS e
    WHERE e.parcel_id = p.id
    ORDER BY e.event_at DESC, e.id DESC LIMIT 1
) AS last_event ON true
WHERE p.route = 7;
```

Đọc cây từ trên xuống để hiểu nhu cầu của cha, rồi từ lá lên để biết dữ liệu được tạo ra bằng cách nào. Mũi tên dưới đây nối node cha với node con theo độ thụt dòng của plan.

```text
Nested Loop Left Join
  -> Seq Scan on pt_parcels                 rows=100
  -> Limit                                  rows=1
       -> Sort
            -> Seq Scan on pt_events       rows=50
```

Ở nhánh ngoài, 100 vận đơn cần tra cứu. Ở nhánh trong, muốn biết dòng nào mới nhất, `Sort` có thể phải xét đủ 50 sự kiện khớp trong mỗi vòng. Chưa có index dẫn thẳng đến các sự kiện của một vận đơn.

### 3. Kiểm tra lời dự đoán bằng số thực

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS, TIMING OFF)
SELECT p.id, last_event.code
FROM pt_parcels AS p
LEFT JOIN LATERAL (
    SELECT e.code FROM pt_events AS e
    WHERE e.parcel_id = p.id
    ORDER BY e.event_at DESC, e.id DESC LIMIT 1
) AS last_event ON true
WHERE p.route = 7;
```

| Node | Dòng trung bình × vòng | Công việc lần chạy thử |
| --- | ---: | --- |
| `Seq Scan on pt_parcels` | 100 × 1 | Xét 1.000 dòng, bỏ 900 dòng ngoài tuyến |
| `Seq Scan on pt_events` | 50 × 100 | Mỗi vòng bỏ 49.950 dòng và giữ 50 |
| `Sort` | 1 × 100 | `top-N heapsort` chỉ trả dòng tốt nhất mỗi vòng |
| `Limit` | 1 × 100 | Trả 100 sự kiện cho phép join |
| `Nested Loop Left Join` | 100 × 1 | Kết quả cuối có 100 dòng |

Phần quét sự kiện xét `(49.950 + 50) × 100 = 5.000.000` lượt dòng. Ước lượng 50 khớp với thực tế. Tăng statistics target không tạo được đường đọc đang thiếu. Vấn đề nằm ở việc phải lặp lại phép quét toàn bảng trong nhánh trong.

### 4. Cho phép dừng ngay sau sự kiện đầu tiên

B-tree nhóm theo `parcel_id` rồi sắp theo đúng hai cột của `ORDER BY`. Giữ nguyên SQL và chỉ thêm index.

```sql
CREATE INDEX pt_event_last ON pt_events (parcel_id, event_at DESC, id DESC);

EXPLAIN (ANALYZE, BUFFERS, SETTINGS, TIMING OFF)
SELECT p.id, last_event.code
FROM pt_parcels AS p
LEFT JOIN LATERAL (
    SELECT e.code FROM pt_events AS e
    WHERE e.parcel_id = p.id
    ORDER BY e.event_at DESC, e.id DESC LIMIT 1
) AS last_event ON true
WHERE p.route = 7;
```

```text
Nested Loop Left Join                    (actual rows=100 loops=1)
  -> Seq Scan on pt_parcels p            (actual rows=100 loops=1)
  -> Limit                               (actual rows=1 loops=100)
       -> Index Scan using pt_event_last (actual rows=1 loops=100)
            Index Cond: (parcel_id = p.id)
```

| Quan sát | Trước | Sau |
| --- | ---: | ---: |
| Vòng lặp của nhánh trong | 100 | 100 |
| Dòng từ node quét sự kiện mỗi vòng | 50 | 1 |
| Số lần chạy `Sort` | 100 | 0 |
| Buffer cục bộ của nhánh trong | 32.000 | 400 |
| Buffer cục bộ tại node gốc | 32.008 | 408 |
| `Execution Time` của một lượt | 284,412 ms | 0,814 ms |

Sau khi có index, node `Index Scan` vẫn ước lượng 50 dòng nếu đọc hết. Cha `Limit` yêu cầu đúng một dòng rồi dừng. Không nên kết luận planner ước lượng sai 50 lần trong trường hợp này. Số lần lặp vẫn là 100, mỗi lần đã bỏ được phần quét và sắp xếp dư.

### 5. Xác nhận số dòng rồi dọn bảng

```sql
SELECT count(*) AS parcels, count(last_event.code) AS with_event
FROM pt_parcels AS p
LEFT JOIN LATERAL (
    SELECT e.code FROM pt_events AS e
    WHERE e.parcel_id = p.id
    ORDER BY e.event_at DESC, e.id DESC LIMIT 1
) AS last_event ON true
WHERE p.route = 7;
ROLLBACK;
```

Kết quả có 100 vận đơn, cả 100 đều có sự kiện. Khi viết lại SQL thay vì chỉ đổi index, so thêm giá trị từng dòng và trường hợp thiếu sự kiện bằng [phép kiểm tra hai chiều](query-tuning.md).

## Từ plan đến quyết định vận hành

| Dấu hiệu | Việc nên kiểm tra trước |
| --- | --- |
| `Hash Join` có `Batches > 1` | Bên xây hash có vượt dự tính không, có temp I/O không, có thể lọc hoặc giảm độ rộng trước join không? |
| `Merge Join` có hai nhánh sort | Kiểm tra thứ tự cần cho join, index và bước sắp xếp tiếp theo có tận dụng lại được không |
| `Nested Loop` có nhánh trong chạy lặp | Nhân số dòng mỗi lần với `loops` và xem đường đọc bên trong. Tránh ép đổi thuật toán khi probe bằng index đã phù hợp |
| `never executed` hoặc `loops=0` | Kiểm tra nhánh cha có cần kết quả không. Đây không phải phép đo node trả 0 dòng sau khi chạy |
| `shared read` cao | PostgreSQL phải nạp block vào buffer. Cache của hệ điều hành vẫn có thể phục vụ. Đối chiếu I/O timing nếu đã bật `track_io_timing` |
| API chậm hơn `Execution Time` | Đo thêm thời gian chờ pool, lập kế hoạch, truyền dữ liệu, giải mã và dựng phản hồi |

Các thời gian trong bảng chỉ là một lượt của mỗi phương án trên bảng tạm. Khi đánh giá triển khai, chạy lặp, thử tuyến có số vận đơn khác nhau và đo chi phí ghi thêm index trên bảng thường.

## Câu hỏi phỏng vấn

??? question "Node nào có cost cao nhất thì sửa node đó trước?"
    Node gốc thường có tổng cost lớn vì bao gồm các nhánh dưới. Tìm nơi đầu tiên số dòng thực lệch so với ước lượng hoặc công việc bị nhân lên qua các vòng. Trong bài, thay đổi ở node lá giải quyết chi phí của cả nhánh.

??? question "Tại sao top-N heapsort chỉ trả 1 dòng mà vẫn phải đọc 50?"
    Khi đầu vào chưa sắp, bất kỳ dòng nào đến sau cũng có thể đứng đầu. Giới hạn số ứng viên giữ trong bộ nhớ không đồng nghĩa có thể dừng đọc đầu vào sớm.

??? question "ANALYZE bảng khác gì EXPLAIN ANALYZE?"
    `ANALYZE pt_events` thu thập thống kê phục vụ lập kế hoạch. `EXPLAIN ANALYZE SELECT …` thực thi câu truy vấn, so kế hoạch với số đo của chính lần chạy và không thay cho việc thu thập thống kê bảng.

## Liên quan

- [Thứ tự cột trong B-tree](indexes/multicolumn-indexes.md) · [Đánh giá index](indexes/examining-index-usage.md) · [Thống kê planner](performance-and-parallel-query/statistics-used-by-the-planner.md)
- [PostgreSQL – Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) · [Tài liệu EXPLAIN phiên bản 16](https://www.postgresql.org/docs/16/sql-explain.html)
