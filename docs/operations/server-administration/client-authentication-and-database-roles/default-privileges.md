# Default Privileges

Báo cáo đọc được bảng tháng 2, nhưng bị từ chối ở tháng 1 và tháng 3. Lab dưới đây tái hiện hai nguyên nhân khác nhau trong một schema và kiểm tra bản sửa bằng bảng tháng 4.

## Quyền mặc định thuộc về ai?

Khi tạo đối tượng, PostgreSQL xét default privileges của **role đang thực thi lệnh tạo** trong database đó. Chỉ là thành viên của role có default ACL chưa đủ. Nếu công cụ migration đăng nhập bằng `ops_deploy`, hãy xác định nó có `SET ROLE` sang owner trước khi chạy DDL hay không.

| Mục đích | Cơ chế | Phạm vi |
| --- | --- | --- |
| Cho phép tra tên trong schema | `GRANT USAGE ON SCHEMA` | Schema hiện có |
| Cho đọc bảng đã tồn tại | `GRANT SELECT ON ...` | Đúng đối tượng được chọn |
| Cho đọc bảng tạo về sau | `ALTER DEFAULT PRIVILEGES ... ON TABLES` | Database, role tạo và schema đã chọn |
| Cho phép gọi `nextval` của sequence dùng bởi `serial` | Quyền `USAGE` hoặc `UPDATE` trên sequence | Xét riêng với quyền trên bảng |

## Lab — Cùng schema, khác thời điểm và người tạo

Dùng phiên quản trị cluster riêng, PostgreSQL 16, chưa có các tên dưới đây. Chạy liên tục ba bước trong cùng phiên. Nếu dừng giữa chừng, `ROLLBACK` để dọn role và schema.

### 1. Tạo ba bảng theo lịch migration

```sql
BEGIN;
CREATE ROLE ops_builder NOLOGIN;
CREATE ROLE ops_report NOLOGIN;
CREATE SCHEMA ops_bi AUTHORIZATION ops_builder;
GRANT USAGE ON SCHEMA ops_bi TO ops_report;
SET LOCAL ROLE ops_builder;
CREATE TABLE ops_bi.jan (id int);
ALTER DEFAULT PRIVILEGES IN SCHEMA ops_bi
  GRANT SELECT ON TABLES TO ops_report;
CREATE TABLE ops_bi.feb (id int);
RESET ROLE;
CREATE TABLE ops_bi.mar (id int);
```

Lệnh `ALTER DEFAULT PRIVILEGES` không có `FOR ROLE` nên tác động lên `current_user` lúc đó là `ops_builder`. Sau `RESET ROLE`, bảng tháng 3 thuộc về tài khoản quản trị lab.

### 2. Kiểm tra điều báo cáo thực sự được phép làm

```sql
SELECT c.relname, pg_get_userbyid(c.relowner) AS owner,
       has_table_privilege('ops_report', c.oid, 'SELECT') AS can_read
FROM pg_class c
WHERE c.relnamespace = 'ops_bi'::regnamespace AND c.relkind = 'r'
ORDER BY c.relname;
```

| Bảng | Owner trong lab | SELECT | Giải thích |
| --- | --- | --- | --- |
| `jan` | `ops_builder` | false | Có trước khi đặt default privileges |
| `feb` | `ops_builder` | true | Tạo sau khi đặt quyền, đúng role |
| `mar` | `ops_admin` | false | Tạo sau khi đặt quyền, sai role |

Trong psql, `\ddp` hiển thị chính sách mặc định, `\dp ops_bi.*` hiển thị ACL của đối tượng hiện tại. Muốn xác định role tạo ban đầu sau khi đã đổi owner, cần log migration hoặc audit. Owner hiện tại không lưu toàn bộ lịch sử.

### 3. Sửa bảng cũ và kiểm tra đường tạo bảng tiếp theo

```sql
GRANT SELECT ON ops_bi.jan, ops_bi.mar TO ops_report;
ALTER TABLE ops_bi.mar OWNER TO ops_builder;
SET LOCAL ROLE ops_builder;
CREATE TABLE ops_bi.apr (id int);
RESET ROLE;
SET LOCAL ROLE ops_report;
SELECT count(*) FROM ops_bi.jan CROSS JOIN ops_bi.feb
                    CROSS JOIN ops_bi.mar CROSS JOIN ops_bi.apr;
RESET ROLE;
ROLLBACK;
```

Kết quả `count = 0` vì các bảng đều trống. Truy vấn chạy được chứng minh role đọc được cả bốn bảng. `apr` nhận quyền theo policy mà không cần `GRANT` riêng. Phép `CROSS JOIN` chỉ dành cho bốn bảng trống trong lab. Với dữ liệu thật, dùng `has_table_privilege` hoặc `SELECT ... LIMIT 0` trên từng bảng.

## Triển khai khi có CI/CD

- Trước migration, kiểm tra `session_user` và `current_user` ngay trong transaction tạo bảng. Chỉ để role có nhiệm vụ triển khai được chuyển sang owner.
- Nếu quản trị viên đủ quyền cấu hình thay owner, dùng `ALTER DEFAULT PRIVILEGES FOR ROLE ops_builder IN SCHEMA ops_bi GRANT SELECT ON TABLES TO ops_report` trong đúng database. Chạy sau khi các role và schema tồn tại.
- Kiểm kê dữ liệu nhạy cảm trước khi cấp quyền hàng loạt. Nếu schema trộn bảng công khai với bảng riêng, cân nhắc schema báo cáo hoặc view có danh sách cột xác định.
- Khi quay lui, `ALTER DEFAULT PRIVILEGES ... REVOKE` ảnh hưởng đối tượng tương lai. Thu hồi riêng trên bảng đã được cấp và kiểm tra quyền còn nhận qua `PUBLIC` hay membership.

!!! warning "Quyền theo schema có tính cộng thêm"
    Default privilege theo schema bổ sung cho mặc định toàn database của role tạo. Một `REVOKE` chỉ trong schema không triệt tiêu quyền đã có từ mặc định toàn cục. Trường hợp thường gặp là quyền `EXECUTE` của `PUBLIC` trên function.

## Câu hỏi phỏng vấn

??? question "ALTER TABLE OWNER TO có tự áp lại default ACL của owner mới?"
    Không. Mặc định áp lúc tạo đối tượng. Kiểm tra quyền hiệu lực và cấp bổ sung có chọn lọc. Trong lab, bảng tháng 3 được cấp SELECT tường minh.

??? question "Đã GRANT SELECT ON ALL TABLES IN SCHEMA, vì sao migration sau vẫn lỗi?"
    Lệnh đó tác động các bảng hiện có. Cần cấu hình default privileges cho đúng role tạo và thêm phép thử đọc bảng mới trong pipeline.

## Liên quan

- [ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/16/sql-alterdefaultprivileges.html) · [GRANT](https://www.postgresql.org/docs/current/sql-grant.html) · [pg_default_acl](https://www.postgresql.org/docs/current/catalog-pg-default-acl.html)
- [Owner, login và membership](../../security.md)
