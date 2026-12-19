# Data Definition (DDL)

Data Definition Language (DDL) là nhóm lệnh định nghĩa và thay đổi cấu trúc database. Khi thiết kế hệ thống bán hàng, hãy bắt đầu bằng câu hỏi **mỗi dòng biểu diễn điều gì**. Câu trả lời quyết định khóa, ràng buộc và cách phân quyền.

## Từ yêu cầu đến thiết kế

| Yêu cầu | Quyết định cần đưa ra | Bài thực hành |
| --- | --- | --- |
| Một đơn có thể chứa các sản phẩm khác nhau | Tách đơn hàng khỏi từng dòng hàng | [Normalization](normalization.md) |
| Lưu số lượng, giá và thời điểm đặt | Chọn kiểu dữ liệu và giá trị mặc định | [Tables](tables.md) |
| Cấp mã nội bộ khi ghi đơn | Chọn giữa `ALWAYS` và `BY DEFAULT` | [Identity Columns](identity-columns.md) |
| Chặn đơn trùng và dòng hàng không có đơn | Đặt khóa và quy tắc xóa | [Constraints](constraints.md) |
| Hai nhóm cùng dùng tên `orders` | Xác định schema và đường dẫn tra cứu | [Schemas](schemas.md) |
| Nhân viên chỉ được đọc một số cột | Cấp quyền cho role theo nhiệm vụ | [Privileges](privileges.md) |
| Mỗi cửa hàng chỉ thấy đơn của mình | Kiểm tra cả dòng cũ lẫn dòng mới | [Row Security Policies](row-security-policies.md) |
| Lưu trữ lịch sử theo tháng | Chọn khóa phân vùng và kiểm tra pruning | [Table Partitioning](table-partitioning.md) |

## Phân biệt các thao tác

- `CREATE TABLE` tạo bảng. `ALTER TABLE` thay đổi định nghĩa của bảng hiện có.
- `DELETE` xóa các dòng thỏa điều kiện. `TRUNCATE` làm rỗng toàn bảng và lấy khóa `ACCESS EXCLUSIVE`. Cả hai đều giữ định nghĩa bảng.
- `DROP TABLE` xóa cả bảng. Mặc định `RESTRICT` từ chối nếu còn đối tượng phụ thuộc như view. `CASCADE` có thể xóa cả view đó.
- `GRANT` và `REVOKE` quản lý quyền truy cập. Ràng buộc dữ liệu vẫn áp dụng khi người dùng có quyền ghi.

## Thử một thay đổi có thể hoàn tác

Các bài dùng SQL cho PostgreSQL 15 trở lên. Chạy từng bài độc lập trong database thử nghiệm trống, theo thứ tự các khối SQL trong cùng phiên. Dùng tài khoản có quyền tạo đối tượng. Hai bài về quyền và RLS cần thêm quyền quản lý role như ghi trong bài.

```sql
BEGIN;
CREATE TABLE ddl_probe (id integer PRIMARY KEY);
ALTER TABLE ddl_probe ADD COLUMN note text;
SELECT to_regclass('ddl_probe') IS NOT NULL AS exists_inside;
ROLLBACK;

SELECT to_regclass('ddl_probe') IS NULL AS gone_after;
```

Cả hai phép kiểm tra trả về `true`. Nếu một lệnh trong transaction gặp lỗi, chạy `ROLLBACK` trước khi thử lại.

!!! warning "Khi triển khai migration"
    Xác định thời gian chờ khóa, dữ liệu cần chuyển đổi và các ứng dụng còn dùng cấu trúc cũ. Transaction có thể giữ khóa đến khi kết thúc. Một số lệnh như `CREATE INDEX CONCURRENTLY` phải chạy ngoài transaction block.

## Liên quan

- [PostgreSQL – Data Definition](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL – Dependency Tracking](https://www.postgresql.org/docs/current/ddl-depend.html)
- [PostgreSQL DBA Roadmap](https://roadmap.sh/postgresql-dba)
