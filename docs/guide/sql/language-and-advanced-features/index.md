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

## Bài thực hành liên quan

- [Foreign Keys trong PostgreSQL](foreign-keys.md)
- [Views trong PostgreSQL](views.md)
- [Window Functions trong PostgreSQL](window-functions.md)

!!! tip "Bài tập tự kiểm tra"

    Tạo bảng khách hàng với khóa chính, tham chiếu bằng customer_id và đưa truy vấn vào view. Kiểm tra hai người trùng tên vẫn có tổng riêng.

## Liên quan

- [PostgreSQL Manual · The SQL Language & Advanced Features](https://www.postgresql.org/docs/current/tutorial-advanced.html)
