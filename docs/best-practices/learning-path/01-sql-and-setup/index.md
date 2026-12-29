# Giai đoạn 1 · Nền tảng SQL và cài đặt

Mục tiêu đầu tiên là tự dựng database học tập, kết nối bằng đúng role và giải thích cách ràng buộc bảo vệ dữ liệu khi ghi.

## Thực hành SQL

```sql
CREATE TEMP TABLE items(id int PRIMARY KEY, qty int NOT NULL CHECK(qty>0));
INSERT INTO items VALUES(1,2)
RETURNING *;
```

## Đọc kết quả

Thử nhập lại id 1 và sau đó nhập id 2 với số lượng âm. Trong autocommit, hai lỗi độc lập và hàng hợp lệ ban đầu vẫn còn.

## Bài thực hành liên quan

- [Cài PostgreSQL trên Linux hoặc Docker](cai-postgresql-tren-linux-hoac-docker.md)
- [Thiết kế bảng và kiểm tra ràng buộc — Best Practices](thiet-ke-bang-va-kiem-tra-rang-buoc.md)
- [Thực hành lệnh psql](thuc-hanh-lenh-psql.md)
- [Truy vấn với CTE và Window Functions](truy-van-voi-cte-va-window-functions.md)

!!! tip "Bài tập tự kiểm tra"

    Hoàn thành khi có thể dựng lại từ script trên phiên mới, nhận diện unique_violation và check_violation rồi viết truy vấn báo cáo không làm mất hàng.

## Liên quan

- [PostgreSQL Manual · Giai đoạn 1 · Nền tảng SQL và cài đặt](https://www.postgresql.org/docs/current/tutorial.html)
