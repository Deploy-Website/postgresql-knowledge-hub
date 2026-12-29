# Restore Testing

Restore test trả lời hai câu hỏi độc lập. Dữ liệu khôi phục tới đâu và sau bao lâu ứng dụng có thể xử lý giao dịch trở lại. Chuẩn bị mốc nghiệp vụ đã commit bên ngoài cluster để đối chiếu.

## Thực hành SQL

```sql
SELECT current_database(), pg_is_in_recovery(), pg_last_wal_replay_lsn();
SELECT conrelid::regclass, conname
FROM pg_constraint
WHERE NOT convalidated;
```

## Đọc kết quả

Khôi phục vào mạng lab, kiểm tra mốc cuối và đối chiếu constraint chưa validate với nguồn. Sau khi xác nhận đúng đích, thử đăng nhập bằng role ứng dụng và thực hiện luồng tạo rồi hủy đơn thử. Tính RTO thực đo từ lúc bắt đầu xử lý đến khi luồng thành công.

## Kiểm tra khả năng ghi sau khi mở dịch vụ lab

Ở database phục hồi đã ra khỏi recovery, dùng role ứng dụng và một đơn thử riêng. Tùy chỉnh cột theo schema thực. Ví dụ dùng lab_orders của bài [Publication](../replication-and-high-availability/publication.md).

```sql
BEGIN;
INSERT INTO public.lab_orders(id,amount) VALUES(9000001,120)
RETURNING *;
SELECT amount
FROM public.lab_orders
WHERE id=9000001;
ROLLBACK;
```

Chọn khóa chưa tồn tại và kiểm tra trigger không phát sự kiện ra ngoài trước khi chạy. Thao tác thử giúp phát hiện thiếu quyền ghi. Để kiểm tra độ bền sau commit cần ca riêng có dữ liệu được phép giữ.

## Chấm kết quả bằng RPO và RTO

Trước buổi diễn tập, lưu danh sách mã giao dịch đã xác nhận cùng thời điểm ở hệ thống độc lập. Câu sau minh họa cách đối chiếu khi đã trích được danh sách mã trong bản phục hồi. Đổi hai CTE thành bảng staging thực tế trong buổi diễn tập.

```sql
WITH acknowledged(id) AS (VALUES (101),(102),(103)),
     restored(id) AS (VALUES (101),(103))
SELECT id FROM acknowledged EXCEPT SELECT id FROM restored;
```

Kết quả thiếu 102 dù MAX(id) vẫn là 103. Không dùng mã lớn nhất để kết luận không mất dữ liệu. Với sự cố lúc 10 giờ và mốc liên tục khôi phục được tới 09 giờ 56, cửa sổ mất dữ liệu là 4 phút. Nếu có lỗ hổng trước mốc này, phải đối soát lại.

Nếu mục tiêu RTO 30 phút và thực tế mất 8 phút cấp máy, 12 phút tải, 7 phút replay, 6 phút kiểm tra thì tổng là 33 phút. Ghi rõ phần vượt 3 phút, người xử lý và ngày diễn tập lại. Không bỏ bước xác minh để đạt chỉ tiêu.

!!! warning "Lưu ý khi áp dụng"

    Constraint NOT VALID có thể tồn tại sẵn. Kết quả rỗng không chứng minh dữ liệu đúng. Kiểm tra thêm sequence, extension, quyền và job nền đã được cách ly.

## Liên quan

- [Backup and Restore](index.md)
- [PostgreSQL Manual · Restore Testing](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
