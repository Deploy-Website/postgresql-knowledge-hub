# Table Partitioning

Partitioning chia dữ liệu của một bảng logic thành các bảng con theo khóa phân vùng. Với lịch sử bán hàng, cách chia theo tháng phù hợp khi báo cáo thường giới hạn theo ngày và quy trình lưu trữ cũng xử lý từng tháng.

## Chọn chiến lược

| Kiểu | Cách định tuyến | Ví dụ |
| --- | --- | --- |
| `RANGE` | Khoảng có cận dưới đóng, cận trên mở | Ngày bán trong tháng |
| `LIST` | Danh sách giá trị cụ thể | Nhóm thị trường theo mã quốc gia |
| `HASH` | Phần dư từ giá trị băm của khóa | Phân bố theo mã khách hàng |

Bảng cha phân vùng không lưu trực tiếp các dòng. Khi ghi qua bảng cha, PostgreSQL chọn partition đích. Khi đọc, **partition pruning** loại các partition có biên không thể thỏa điều kiện truy vấn.

## Ví dụ kiểm tra ranh giới tháng

```sql
BEGIN;
CREATE TABLE sales_log (
    sold_on date NOT NULL,
    order_id bigint NOT NULL,
    amount numeric(12,2) NOT NULL,
    PRIMARY KEY (sold_on, order_id)
) PARTITION BY RANGE (sold_on);

CREATE TABLE sales_jan PARTITION OF sales_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE sales_feb PARTITION OF sales_log
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

INSERT INTO sales_log VALUES
    ('2026-01-31', 1, 100), ('2026-02-01', 2, 200);

SELECT sold_on, tableoid::regclass AS stored_in
FROM sales_log ORDER BY sold_on;
```

Ngày 31/01 nằm trong `sales_jan`. Đúng ngày 01/02, dòng được lưu ở `sales_feb`. Ghi ngày 01/03 sẽ báo lỗi vì chưa có partition phù hợp hoặc partition `DEFAULT`.

### Kiểm tra kế hoạch đọc

```sql
SET LOCAL enable_partition_pruning = on;
EXPLAIN (COSTS OFF)
SELECT sum(amount) FROM sales_log
WHERE sold_on >= DATE '2026-02-01' AND sold_on < DATE '2026-03-01';
```

Tìm `sales_feb` trong kế hoạch. `sales_jan` đã bị loại. Kiểu scan có thể thay đổi theo thống kê và kích thước bảng. Pruning dựa trên biên phân vùng, còn index hỗ trợ tìm dòng bên trong partition được giữ lại.

### Tách dữ liệu tháng cũ

```sql
ALTER TABLE sales_log DETACH PARTITION sales_jan;
SELECT count(*) FROM sales_log;
SELECT count(*) FROM sales_jan;
ROLLBACK;
```

Mỗi truy vấn trả về 1. Sau `DETACH`, bảng tháng 1 vẫn tồn tại độc lập để đối soát hoặc sao lưu. Bảng cha không còn trả về dữ liệu tháng đó.

## Lưu ý vận hành

- Với khóa phân vùng là các cột thông thường, `PRIMARY KEY` hoặc `UNIQUE` trên bảng cha phải chứa tất cả các cột phân vùng. Khóa trong ví dụ cho phép cùng `order_id` xuất hiện ở hai ngày khác nhau. Nếu mã đơn phải duy nhất toàn hệ thống, có thể quản lý mã tại bảng đơn hàng riêng.
- Tạo trước partition cho kỳ kế tiếp và kiểm tra dữ liệu đến muộn sau khi tách kỳ cũ. Nếu có `DEFAULT`, cần xử lý các dòng khớp khoảng mới trước khi thêm partition.
- `DETACH PARTITION` thông thường lấy khóa `ACCESS EXCLUSIVE` trên bảng cha. Đánh giá `DETACH PARTITION ... CONCURRENTLY` nếu cần giảm mức khóa. Biến thể này không chạy trong transaction block hoặc khi bảng cha có partition `DEFAULT`.
- Nếu truy vấn chủ yếu lọc theo `order_id` mà thiếu ngày, PostgreSQL có thể phải xét mọi tháng. Đo bằng `EXPLAIN (ANALYZE, BUFFERS)` trên dữ liệu đại diện trước khi quyết định chia bảng.

## Liên quan

- [Constraints](constraints.md)
- [PostgreSQL – Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL – ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
