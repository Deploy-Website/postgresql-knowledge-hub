# The SQL Language & Advanced Features

Kết hợp khóa ngoại, view và window function để báo cáo doanh thu mà vẫn giữ chi tiết hóa đơn.

## Thực hành SQL

```sql
WITH orders(customer,amount) AS (VALUES ('An',30),('An',20),('Chi',10)) SELECT customer, amount, sum(amount) OVER(PARTITION BY customer) AS total
FROM orders
ORDER BY customer,amount;
```

## Đọc kết quả

Ba hàng vẫn xuất hiện. Hai dòng của An đều có total bằng 50. GROUP BY theo khách sẽ chỉ còn hai dòng.

## Từ mô hình đơn hàng tới báo cáo

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Foreign Keys trong PostgreSQL](foreign-keys.md) | Chặn dòng hàng tham chiếu đơn không tồn tại và chọn hành vi khi xóa đơn cha |
| [Views trong PostgreSQL](views.md) | Đóng gói phép nối thành view, xác nhận một đơn có ba dòng hàng không bị tính tiền ba lần |
| [Window Functions trong PostgreSQL](window-functions.md) | Tính lũy kế theo khách với thứ tự gồm ngày và mã đơn để tránh kết quả không xác định khi trùng ngày |

!!! tip "Bài tập tự kiểm tra"

    Tạo bảng khách hàng với khóa chính, tham chiếu bằng customer_id và đưa truy vấn vào view. Kiểm tra hai người trùng tên vẫn có tổng riêng.

## Liên quan

- [PostgreSQL Manual · The SQL Language & Advanced Features](https://www.postgresql.org/docs/current/tutorial-advanced.html)
