# Roles, Attributes & Membership

Tách người sở hữu bảng, tài khoản triển khai và tài khoản đọc dữ liệu. Mục tiêu là để API đọc được đơn hàng nhưng không thể tự sửa bảng hoặc chuyển sang role sở hữu.

## Thiết kế quyền cho dịch vụ

Role tồn tại ở cấp cluster. Quyền schema và bảng nằm trong từng database. `LOGIN` cho phép dùng role làm danh tính kết nối, vẫn cần qua HBA, xác thực và `CONNECT`. Role `NOLOGIN` phù hợp để gom quyền hoặc sở hữu đối tượng.

| Role lab | Đăng nhập | Nhiệm vụ |
| --- | --- | --- |
| `ops_owner` | Không | Sở hữu schema và bảng |
| `ops_deploy` | Có | Phải `SET ROLE ops_owner` khi chạy DDL |
| `ops_reader` | Không | Có `USAGE` schema và `SELECT` bảng đã chọn |
| `ops_api` | Có | Kế thừa quyền đọc, không có đường chuyển sang owner |

Từ PostgreSQL 16, mỗi lần cấp membership có thể quy định `INHERIT` để tự dùng quyền thông thường của nhóm, `SET` để chuyển role và `ADMIN` để quản lý membership đó. Kiểm tra cả đường gián tiếp qua các nhóm khác. Quyền sở hữu cho phép sửa hoặc xóa đối tượng nên phải giới hạn người có thể nhận vai trò owner.

## Lab — Kiểm tra cả quyền có và quyền không có

Dùng superuser của [lab PostgreSQL 16](server-administration/installation-and-server-setup/index.md) mới. Các role `LOGIN` chỉ tồn tại bên trong transaction, không đặt mật khẩu. Nếu tên đã tồn tại, dừng và dùng lab khác. Bài dùng `SET LOCAL ROLE` để kiểm tra quyền SQL, không kiểm tra bước xác thực mạng.

### 1. Khởi tạo owner, nhóm quyền và tài khoản

```sql
BEGIN;
CREATE ROLE ops_owner NOLOGIN;
CREATE ROLE ops_reader NOLOGIN;
CREATE ROLE ops_api LOGIN;
CREATE ROLE ops_deploy LOGIN;
GRANT ops_reader TO ops_api WITH INHERIT TRUE, SET FALSE;
GRANT ops_owner TO ops_deploy WITH INHERIT FALSE, SET TRUE;
CREATE SCHEMA ops_sales AUTHORIZATION ops_owner;
SET LOCAL ROLE ops_owner;
CREATE TABLE ops_sales.orders (id int PRIMARY KEY, amount int);
INSERT INTO ops_sales.orders VALUES (1, 150);
GRANT USAGE ON SCHEMA ops_sales TO ops_reader;
GRANT SELECT ON ops_sales.orders TO ops_reader;
RESET ROLE;
```

Lệnh tạo bảng chạy sau khi chuyển sang `ops_owner`, nhờ vậy owner sẽ ổn định khi thay tài khoản CI. Tên bảng có schema tường minh để tránh phụ thuộc `search_path`.

### 2. Đối chiếu quyền hiệu lực

```sql
SELECT pg_has_role('ops_deploy', 'ops_owner', 'USAGE') AS inherited,
       pg_has_role('ops_deploy', 'ops_owner', 'SET') AS can_switch,
       pg_has_role('ops_api', 'ops_owner', 'SET') AS api_can_switch;
SET LOCAL ROLE ops_api;
SELECT session_user, current_user, sum(amount) FROM ops_sales.orders;
SELECT has_schema_privilege('ops_sales', 'CREATE') AS can_create,
       has_table_privilege('ops_sales.orders', 'SELECT') AS can_read,
       has_table_privilege('ops_sales.orders', 'UPDATE') AS can_update;
RESET ROLE;
ROLLBACK;
```

Kết quả đo trên 16.15 với cấu hình ban đầu của lab.

| Kiểm tra | Kết quả | Ý nghĩa |
| --- | --- | --- |
| `inherited / can_switch` của deploy | `false / true` | Phải chuyển vai trò để dùng quyền owner |
| `api_can_switch` | `false` | API không có đường `SET ROLE` sang owner |
| `session_user / current_user / sum` | `ops_admin / ops_api / 150` | Login quản trị đang thực thi với quyền API |
| `can_create / can_read / can_update` | `false / true / false` | Đọc được, không tạo đối tượng trong schema và không có UPDATE mức bảng |

`SET ROLE` từ superuser không chứng minh login ứng dụng có quyền chuyển sang mọi role. Vì vậy truy vấn `pg_has_role` chỉ rõ tên role cần kiểm tra. Quyền mức cột, RLS và function `SECURITY DEFINER` có thể ảnh hưởng khả năng thao tác thực tế. Kiểm tra các đường đó nếu hệ thống có sử dụng.

## Điều tra một quyền ngoài dự kiến

Chạy bằng tài khoản kiểm toán được phép, thay tên role theo hệ thống. Sau rollback lab, không còn dòng nào mang tên role vừa tạo.

```sql
SELECT member_role.rolname AS member_name, granted.rolname AS granted_role,
       m.inherit_option, m.set_option, m.admin_option
FROM pg_auth_members m
JOIN pg_roles member_role ON member_role.oid = m.member
JOIN pg_roles granted ON granted.oid = m.roleid
WHERE member_role.rolname IN ('ops_api', 'ops_deploy', 'ops_reader');

SELECT rolname, rolcanlogin, rolsuper, rolcreatedb, rolcreaterole,
       rolreplication, rolbypassrls
FROM pg_roles WHERE rolname IN ('ops_api', 'ops_deploy');
```

Đây là các cạnh trực tiếp. Nếu thu hồi từ một nhóm mà quyền còn, lần theo nhóm lồng nhau, `PUBLIC`, grant trực tiếp và ownership. `REVOKE` bỏ nguồn cấp được nêu, không phủ quyết các nguồn còn lại. `CONNECT` và `TEMPORARY` trên database thường được cấp cho `PUBLIC` ban đầu. Kiểm kê đối tượng phụ thuộc trước khi thay đổi mặc định này.

!!! warning "Tách login khi bàn giao hoặc thu hồi truy cập"
    Chuyển ứng dụng sang login mới cùng nhóm quyền, kiểm tra một kết nối mới và quan sát lỗi. `ALTER ROLE ... NOLOGIN` chặn đăng nhập mới nhưng không cắt session hiện có. Kiểm tra cả pool và job nền. Kiểm kê ownership ở từng database trước khi xóa role cũ.

## Câu hỏi phỏng vấn

??? question "GRANT ALL ON DATABASE có cấp SELECT trên các bảng của database?"
    Không. Quyền database như `CONNECT`, `CREATE`, `TEMPORARY` khác quyền schema, table và sequence. Cấp đúng `USAGE` schema và `SELECT` trên bảng hoặc view cần đọc.

??? question "Vì sao không để login của API sở hữu bảng rồi REVOKE quyền DDL?"
    Quyền thay đổi định nghĩa và xóa đối tượng gắn với ownership. Tách owner riêng, giới hạn quyền chuyển role và chỉ cấp các thao tác nghiệp vụ cho API.

??? question "Đặt SET FALSE nhưng INHERIT TRUE cho nhóm owner có tạo ranh giới an toàn?"
    Không nên trao quyền owner qua kế thừa cho tài khoản không tin cậy. Thành viên có thể tác động đối tượng do nhóm sở hữu. Lab chỉ dùng cách kế thừa này với nhóm đọc không sở hữu đối tượng.

## Liên quan

- [PostgreSQL – Role membership](https://www.postgresql.org/docs/16/role-membership.html) · [GRANT](https://www.postgresql.org/docs/16/sql-grant.html) · [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
- [Default Privileges](server-administration/client-authentication-and-database-roles/default-privileges.md) · [Kiểm tra login SCRAM](server-administration/client-authentication-and-database-roles/authentication-methods.md)
