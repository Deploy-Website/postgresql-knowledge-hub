# UUID

UUID là định danh 128 bit. Kiểu `uuid` lưu giá trị 16 byte và kiểm tra cú pháp khi nhập. PostgreSQL xuất dạng chuẩn gồm 32 chữ số hệ thập lục phân chia thành các nhóm 8–4–4–4–12.

## Chọn cách cấp mã

| Phương án | Khi phù hợp | Điểm cần cân nhắc |
| --- | --- | --- |
| `bigint GENERATED ALWAYS AS IDENTITY` | Database trung tâm cấp mã | Giá trị 8 byte, cần phối hợp nếu gộp nhiều nguồn tự cấp số |
| UUID v4 | Thiết bị hoặc dịch vụ có thể tạo mã độc lập | Mã ngẫu nhiên, không thể suy ra thứ tự tạo |
| UUID v7 | Muốn mã có thành phần thời gian để sắp xếp | Có thể lộ thời gian tạo gần đúng, không bảo đảm thứ tự commit |

`gen_random_uuid()` là hàm tích hợp tạo UUID v4 trên các phiên bản dùng trong bài. Từ PostgreSQL 18 có thêm `uuidv4()` và `uuidv7()`. Các phiên bản trước vẫn lưu được mã v7 hợp lệ do ứng dụng tạo vì kiểu `uuid` có thể chứa UUID thuộc các phiên bản khác nhau.

## Ví dụ đồng bộ đơn từ thiết bị

Một máy bán hàng có thể gửi lại cùng yêu cầu khi mất kết nối. Mã nội bộ do server sinh và mã yêu cầu do thiết bị gửi là hai giá trị có nhiệm vụ khác nhau.

```sql
BEGIN;
CREATE TEMP TABLE orders (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id uuid NOT NULL UNIQUE,
    total integer NOT NULL CHECK (total > 0)
);

INSERT INTO orders (request_id, total)
VALUES ('A0EEBC99-9C0B-4EF8-BB6D-6BB9BD380A11', 250)
RETURNING id, request_id, pg_typeof(id);

INSERT INTO orders (request_id, total)
VALUES ('a0eebc999c0b4ef8bb6d6bb9bd380a11', 250)
ON CONFLICT (request_id) DO NOTHING
RETURNING id;

SELECT count(*) AS saved FROM orders;
ROLLBACK;
```

Lệnh đầu trả mã `id` ngẫu nhiên và `request_id` chuẩn hóa thành `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`. Lệnh thứ hai viết cùng giá trị bằng chữ thường và bỏ dấu gạch ngang nên trùng khóa. Lệnh trả về 0 dòng và bảng chỉ có 1 đơn.

## Lưu ý vận hành

- Thiết bị phải dùng lại `request_id` khi thử lại. Nếu tạo UUID mới mỗi lần gửi, ràng buộc duy nhất không nhận ra cùng yêu cầu.
- `DO NOTHING` không kiểm tra nội dung đơn cũ. Nếu cần trả kết quả cũ, tra lại theo `request_id` trong phạm vi khách hàng được phép truy cập và đối chiếu dữ liệu trước khi phản hồi.
- Khi chỉ cần một mã xuyên suốt, có thể dùng luôn UUID do ứng dụng cấp làm khóa chính. Với hai cột như ví dụ, PostgreSQL duy trì hai unique index.
- Dùng cột thời gian riêng cho nghiệp vụ như `paid_at`. Mã UUID không thay thế kiểm tra quyền đọc đơn.

## Liên quan

- [Identity Columns](../data-definition/identity-columns.md) · [INSERT và ON CONFLICT](../data-manipulation-and-queries/insert.md)
- [PostgreSQL – UUID Type](https://www.postgresql.org/docs/current/datatype-uuid.html) · [Hàm UUID trên PostgreSQL 15](https://www.postgresql.org/docs/15/functions-uuid.html) · [Hàm UUID trên PostgreSQL 18](https://www.postgresql.org/docs/18/functions-uuid.html)
