# Data Manipulation & Queries

Data Manipulation Language (DML) gồm các lệnh thao tác dữ liệu trong bảng. Khi viết một giao dịch bán hàng, cần xác định dòng nào được phép thay đổi, điều kiện nào phải còn đúng lúc ghi và ứng dụng sẽ nhận kết quả gì.

## Chọn công cụ theo bài toán

| Nhu cầu | Bài thực hành |
| --- | --- |
| Nhận cùng một sự kiện thanh toán hai lần | [INSERT và ON CONFLICT](insert.md) |
| Chỉ trừ kho nếu còn đủ hàng | [UPDATE](update.md) |
| Dọn giỏ hàng hết hạn theo lô | [DELETE](delete.md) |
| Lấy mã đơn vừa tạo để ghi dòng hàng | [RETURNING](returning.md) |
| Tìm đơn chưa thanh toán khi dữ liệu có NULL | [Subqueries](subqueries.md) |
| Lấy đơn mới nhất của từng khách, kể cả khách chưa mua | [Table Expressions và LATERAL](table-expressions-lateral.md) |
| Duyệt cây danh mục và phát hiện vòng lặp | [CTEs và Recursive CTEs](ctes-recursive-ctes.md) |
| Đối soát hai danh sách mã đơn có bản ghi trùng | [Set Operations](set-operations.md) |

## Cách thực hành

Các ví dụ dùng PostgreSQL 15 trở lên và bảng tạm trong database thử nghiệm. Cần quyền `TEMPORARY` trên database. Chạy lần lượt các khối SQL của từng bài trong cùng một phiên. Mỗi bài tự tạo dữ liệu và kết thúc bằng `ROLLBACK`. Nếu gặp lỗi giữa chừng, chạy `ROLLBACK` trước khi thử lại.

`SELECT` đọc dữ liệu. `INSERT` thêm dòng, `UPDATE` sửa dòng và `DELETE` xóa dòng. Khi cần chọn hành động theo kết quả ghép nguồn với đích, dùng `MERGE` (từ PostgreSQL 15).

## Ví dụ đồng bộ danh mục bằng MERGE

Nhà cung cấp gửi bảng giá gồm sản phẩm đã đổi giá, sản phẩm ngừng bán và sản phẩm mới. Đây là danh mục tạm để đồng bộ, chưa liên kết với hóa đơn.

```sql
BEGIN;
CREATE TEMP TABLE catalog (sku text PRIMARY KEY, price integer NOT NULL);
CREATE TEMP TABLE feed (
    sku text PRIMARY KEY, price integer NOT NULL, active boolean NOT NULL
);
INSERT INTO catalog VALUES ('A', 100), ('B', 80), ('D', 50);
INSERT INTO feed VALUES ('A', 110, true), ('B', 80, false), ('C', 60, true);

MERGE INTO catalog AS c
USING feed AS f ON c.sku = f.sku
WHEN MATCHED AND NOT f.active THEN DELETE
WHEN MATCHED AND c.price <> f.price THEN UPDATE SET price = f.price
WHEN NOT MATCHED AND f.active THEN INSERT (sku, price) VALUES (f.sku, f.price);

SELECT * FROM catalog ORDER BY sku;
ROLLBACK;
```

Kết quả gồm `A = 110`, `C = 60` và `D = 50`. B bị xóa vì đã ngừng bán. D vắng mặt trong nguồn nên được giữ nguyên. Với mỗi dòng ứng viên, PostgreSQL thực hiện nhánh `WHEN` đầu tiên thỏa điều kiện. Khóa chính của `feed` ngăn hai dòng nguồn cùng sửa một sản phẩm.

!!! warning "Khi các phiên cùng ghi"
    `MERGE` có thể gặp lỗi duy nhất nếu phiên khác vừa thêm cùng khóa. Khi yêu cầu là thêm hoặc cập nhật theo một khóa duy nhất ngay cả khi ghi đồng thời, xem [INSERT ... ON CONFLICT DO UPDATE](insert.md). Với giao dịch gồm nhiều lệnh, chỉ `COMMIT` khi đã kiểm tra kết quả của từng bước.

## Liên quan

- [Thiết kế ràng buộc](../data-definition/constraints.md)
- [PostgreSQL – Data Manipulation](https://www.postgresql.org/docs/current/dml.html) · [MERGE](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL DBA Roadmap](https://roadmap.sh/postgresql-dba)
