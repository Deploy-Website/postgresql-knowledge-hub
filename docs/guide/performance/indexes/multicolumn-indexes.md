# Multicolumn Indexes và thứ tự cột trong B-tree

Màn hình xử lý đơn cần **5 đơn chờ mới nhất của một cửa hàng**. Truy vấn đã dùng index và không có bước `Sort`, nhưng vẫn phải kiểm tra 250 đơn để trả 5 dòng. Bài này chỉ ra vị trí đặt `status` để loại bỏ phần việc đó và kiểm tra xem index mới còn phục vụ được màn hình lịch sử hay không.

## Thứ tự cột quyết định phạm vi đọc

B-tree trên `(shop_id, status, placed_at, id)` sắp xếp theo từng khóa từ trái sang phải. Trong một cửa hàng, các đơn được gom theo trạng thái. Chỉ **trong từng trạng thái** chúng mới liên tiếp theo thời điểm và mã đơn.

| Điều kiện | Phần index có thể khoanh vùng | Thứ tự có sẵn khi đọc xuôi |
| --- | --- | --- |
| `shop_id = 7` | Nhóm cửa hàng 7 | `status, placed_at, id` |
| Thêm `status = 'pending'` | Nhóm chờ của cửa hàng 7 | `placed_at, id` |
| Thêm `placed_at >= …` vào hai điều kiện trên | Từ mốc thời gian đến cuối nhóm chờ | `placed_at, id` |
| Chỉ có `status = 'pending'` | Các nhóm chờ nằm rải ở từng cửa hàng | Không có thứ tự thời gian chung |

Với một lần quét B-tree liên tục, các điều kiện bằng trên dãy khóa đầu và điều kiện khoảng trên khóa tiếp theo xác định biên quét. Điều kiện trên khóa phía sau vẫn có thể được kiểm tra ngay trong index để tránh đến heap. Thấy tên cột trong `Index Cond` chưa đủ để kết luận nó thu hẹp được cả hai biên.

!!! note "Khi thiếu khóa đầu"
    Từ PostgreSQL 18, planner có thể dùng **skip scan**. Chẳng hạn, khi có ít giá trị `shop_id` phân biệt và điều kiện phía sau chọn được rất ít dòng, hệ thống có thể tìm lại điểm bắt đầu cho từng cửa hàng. Đây là quyết định theo chi phí. PostgreSQL 16 trong bài vẫn có thể quét toàn index, nhưng chưa có tối ưu này. Quy tắc về khóa đầu của B-tree cũng không áp dụng nguyên xi cho GIN hay BRIN.

## Thực hành với hai màn hình bán hàng

Chạy các khối SQL theo thứ tự trong cùng phiên thử nghiệm PostgreSQL 15 trở lên. Các số đo lấy từ PostgreSQL 16.15. Kết thúc bằng `ROLLBACK`, cũng dùng lệnh này nếu dừng giữa chừng.

### 1. Tạo các đơn trùng thời điểm

Mỗi cửa hàng có 5.000 đơn, cứ 50 đơn có một đơn chờ. Dữ liệu được nhập theo lô 100 đơn mỗi giờ cho từng cửa hàng. Vì thế mỗi giờ có hai đơn chờ cùng `placed_at`. Mã `id` duy nhất giúp xác định chính xác đơn nào đứng trước.

```sql
BEGIN;
CREATE TEMP TABLE mc_orders (
    id integer PRIMARY KEY,
    shop_id integer NOT NULL,
    status text NOT NULL,
    placed_at timestamptz NOT NULL,
    total integer NOT NULL
);

INSERT INTO mc_orders
SELECT n, 1 + (n - 1) % 40,
       CASE WHEN k % 50 = 0 THEN 'pending' ELSE 'paid' END,
       timestamptz '2026-01-01 00:00+00'
           + (k / 100) * interval '1 hour',
       10000 + n % 9000
FROM generate_series(1, 200000) AS g(n)
CROSS JOIN LATERAL (SELECT (n - 1) / 40 AS k) AS s;

ANALYZE mc_orders;
```

### 2. Dùng index của màn hình lịch sử

Index hiện có phục vụ lịch sử theo cửa hàng. Thử dùng lại cho danh sách đơn chờ.

```sql
CREATE INDEX mc_time ON mc_orders (shop_id, placed_at, id);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, placed_at, total FROM mc_orders
WHERE shop_id = 7 AND status = 'pending'
ORDER BY placed_at DESC, id DESC LIMIT 5;
```

Đọc phần quan trọng của plan từ lần chạy thử.

```text
Index Scan Backward using mc_time on mc_orders
  Index Cond: (shop_id = 7)
  Filter: (status = 'pending'::text)
  Rows Removed by Filter: 245
```

PostgreSQL đến cuối nhóm cửa hàng 7 rồi đọc ngược. Mỗi lần lấy một đơn từ heap, executor mới biết đơn có đang chờ hay không. `LIMIT 5` dừng sau 5 lần khớp, tính cả 245 dòng bị loại là 250 dòng đã xét. Nếu không có đơn chờ, phép quét phải đi hết nhóm.

### 3. Đặt trạng thái trước thời điểm

Thay index trong phòng thử nghiệm để cô lập tác động của thứ tự khóa. Giữ nguyên câu truy vấn.

```sql
DROP INDEX pg_temp.mc_time;
CREATE INDEX mc_queue ON mc_orders (shop_id, status, placed_at, id);

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, placed_at, total FROM mc_orders
WHERE shop_id = 7 AND status = 'pending'
ORDER BY placed_at DESC, id DESC LIMIT 5;
```

| Quan sát tại lần đo | `mc_time` | `mc_queue` |
| --- | ---: | ---: |
| Điều kiện trong `Index Cond` | `shop_id` | `shop_id` và `status` |
| Số dòng bị loại bởi `Filter` | 245 | 0 |
| Số dòng trả về | 5 | 5 |
| Lượt truy cập buffer cục bộ tại `Limit` | 78 | 8 |

Cả hai plan đều là `Index Scan Backward`. Khác biệt nằm ở **điểm bắt đầu**. Với `mc_queue`, executor đi thẳng đến cuối nhóm `(7, 'pending')`. Số buffer là tổng `local hit` và `local read` tại node trên cùng, không phải số trang phân biệt hay số lần đọc đĩa.

Nếu đặt `status` cuối `(shop_id, placed_at, id, status)`, PostgreSQL có thể kiểm tra trạng thái trong index nhưng các đơn chờ vẫn xen kẽ với đơn đã trả tiền. Đây là lý do cần đo cả buffer, kể cả khi `Filter` biến mất.

### 4. Sang trang tiếp theo mà không đếm lại từ đầu

Chạy lại câu `SELECT` ở bước 3, bỏ dòng `EXPLAIN`. Năm mã đầu là `198007`, `196007`, `194007`, `192007` và `190007`. Ứng dụng gửi cặp giá trị của dòng cuối làm con trỏ cho trang sau. Trong dữ liệu thử, cặp này là `(2026-01-02 23:00 UTC, 190007)`.

```sql
SELECT id, placed_at, total FROM mc_orders
WHERE shop_id = 7 AND status = 'pending'
  AND (placed_at, id) < (timestamptz '2026-01-02 23:00+00', 190007)
ORDER BY placed_at DESC, id DESC LIMIT 5;
```

Dòng đầu trang sau là `188007`, **cùng giờ** với `190007`. Nếu chỉ dùng `placed_at < mốc`, dòng này bị bỏ sót. So sánh cặp theo thứ tự từ trái sang phải phù hợp vì cả hai khóa đều `DESC` và `NOT NULL`. Cách phân trang này gọi là *keyset pagination*.

!!! warning "Khi dữ liệu thay đổi giữa hai trang"
    Con trỏ giải quyết việc trùng thời điểm. Nếu trạng thái hoặc khóa sắp xếp thay đổi giữa hai lần đọc, tập kết quả vẫn có thể thay đổi. Với báo cáo phải nhất quán theo một thời điểm, cần thiết kế snapshot phù hợp. Không giữ transaction mở suốt thời gian người dùng duyệt trang.

### 5. Kiểm tra lại lịch sử mọi trạng thái

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT id, placed_at, total FROM mc_orders
WHERE shop_id = 7
ORDER BY placed_at DESC, id DESC LIMIT 5;

ROLLBACK;
```

Lần đo dùng `Bitmap Index Scan` trên `mc_queue`, lấy 5.000 dòng qua `Bitmap Heap Scan` rồi `Sort` kiểu `top-N heapsort` để trả 5 dòng. Mỗi nhóm trạng thái có thứ tự riêng. Đọc ngược toàn bộ nhóm cửa hàng vẫn không trộn được chúng theo thời gian.

## Chọn bộ index cho ứng dụng

- **Chỉ tra lịch sử** theo cửa hàng hoặc theo khoảng thời gian trong cửa hàng, thử `mc_time` trước.
- **Lọc nhiều trạng thái khác nhau**, mỗi lần một trạng thái, thử `mc_queue`. Nếu chỉ cần một trạng thái cố định, so sánh với [partial index](partial-indexes.md) trên `(shop_id, placed_at, id) WHERE status = 'pending'`.
- **Cả hai màn hình có yêu cầu độ trễ riêng**, đo p95 cho từng truy vấn, cả cửa hàng không có đơn chờ và cửa hàng tồn đọng. Trước khi giữ cả hai index, đo thêm dung lượng và chi phí chuyển trạng thái trên bảng thường.
- **Các bộ lọc thường được dùng độc lập**, thử index đơn. Planner có thể kết hợp chúng bằng `BitmapAnd` hoặc `BitmapOr`. Bitmap dẫn đến đọc theo vị trí heap và mất thứ tự khóa. Kiểm tra lại `Sort` nếu có `ORDER BY`.

## Câu hỏi phỏng vấn

??? question "Cột có nhiều giá trị phân biệt nhất có luôn phải đứng đầu?"
    Với `shop_id = 7 AND status = 'pending'`, cả hai thứ tự của cặp khóa đều xác định đúng nhóm. Xem truy vấn nào thường bỏ một điều kiện và cần thứ tự nào sau nhóm đó. Đặt `id` duy nhất lên đầu sẽ làm mất khả năng khoanh nhóm theo cửa hàng trong một lần quét liên tục.

??? question "Đổi thứ tự hai điều kiện AND trong SQL có thay đổi thứ tự khóa cần tạo?"
    Không. Planner phân tích các điều kiện có thể dùng. Thứ tự cột trong định nghĩa B-tree quyết định cách các khóa được sắp xếp.

??? question "Nếu yêu cầu đổi thành thời gian giảm dần và id tăng dần thì sao?"
    Quét ngược đảo chiều cả hai khóa. Khi hai khóa đầu đã cố định, thử `(shop_id, status, placed_at DESC, id ASC)`. Nếu phân trang, dùng thời điểm nhỏ hơn hoặc cùng thời điểm với `id` lớn hơn. Với cột cho phép `NULL`, xác định thêm vị trí `NULLS FIRST` hoặc `NULLS LAST` và cách xử lý con trỏ.

## Liên quan

- [Index Types](../indexes.md) · [Covering Indexes](covering-indexes.md) · [Kiểm tra cách sử dụng index](examining-index-usage.md)
- [PostgreSQL – Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) · [Skip scan trong PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html)
- [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html) · [Combining Multiple Indexes](https://www.postgresql.org/docs/current/indexes-bitmap-scans.html) · [Row Constructor Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)
