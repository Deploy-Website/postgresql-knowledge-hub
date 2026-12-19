# Tables

Một bảng mô tả tập hợp các dòng có cùng cấu trúc. Với bảng đơn hàng, mỗi dòng đại diện cho một đơn, dù đơn đó có bao nhiêu sản phẩm.

## Chọn kiểu dữ liệu

| Cột | Kiểu | Lý do |
| --- | --- | --- |
| Mã đơn bên ngoài | `text` | Giữ số 0 đầu mã và tiền tố |
| Tổng tiền | `numeric(12,2)` | Tối đa 10 chữ số phần nguyên và 2 chữ số thập phân sau khi làm tròn |
| Thời điểm nhận đơn | `timestamptz` | Lưu một thời điểm, hiển thị theo `TimeZone` của phiên |
| Ghi chú | `text` cho phép `NULL` | Phân biệt chưa cung cấp với chuỗi rỗng |

`timestamptz` không lưu tên múi giờ gốc. Nếu cần biết cửa hàng đặt đơn theo múi giờ nào, hãy lưu thêm tên vùng như `Asia/Ho_Chi_Minh`.

## Ví dụ thêm trạng thái đơn hàng

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';
CREATE TABLE orders (
    code text PRIMARY KEY,
    total numeric(12,2) NOT NULL CHECK (total >= 0),
    received_at timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP,
    note text
);

INSERT INTO orders (code, total) VALUES ('001', 19.995);
ALTER TABLE orders ADD COLUMN status text;
ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'pending';
INSERT INTO orders (code, total) VALUES ('002', 30);

SELECT code, total, status FROM orders ORDER BY code;
```

| code | total | status |
| --- | ---: | --- |
| 001 | 20.00 | `NULL` |
| 002 | 30.00 | pending |

`SET DEFAULT` chỉ ảnh hưởng đến lần ghi tiếp theo khi bỏ qua cột hoặc dùng từ khóa `DEFAULT`. Truyền `NULL` tường minh vẫn ghi `NULL` nếu cột cho phép. Khác với thao tác trên, `ADD COLUMN status text DEFAULT 'pending'` cho cả dòng cũ giá trị mặc định ngay khi thêm cột.

### Hoàn thiện migration

Giả sử bộ phận vận hành đã xác nhận tất cả đơn cũ đều đang chờ xử lý. Cập nhật các dòng này trước khi bắt buộc có trạng thái.

```sql
UPDATE orders SET status = 'pending' WHERE status IS NULL;
ALTER TABLE orders ALTER COLUMN status SET NOT NULL;
SELECT status, count(*) FROM orders GROUP BY status;
ROLLBACK;
```

Kết quả có một nhóm `pending` với 2 đơn.

!!! warning "Trên bảng đang phục vụ ứng dụng"
    Ví dụ gộp các bước để dễ hoàn tác. Trên bảng lớn, hãy tách bước thay đổi cấu trúc, cập nhật dữ liệu theo lô và xác nhận ràng buộc. Kiểm tra mọi phiên bản ứng dụng đang ghi dữ liệu. `SET NOT NULL` có thể phải quét bảng. `lock_timeout` giới hạn thời gian chờ mỗi lần lấy khóa, không giới hạn thời gian quét.

## Liên quan

- [Constraints](constraints.md) · [Identity Columns](identity-columns.md)
- [PostgreSQL – Table Basics](https://www.postgresql.org/docs/current/ddl-basics.html)
- [PostgreSQL – ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
