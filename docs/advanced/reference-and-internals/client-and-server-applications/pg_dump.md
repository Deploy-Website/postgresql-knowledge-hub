# pg_dump

Cần sao chép một database để thử migration. Custom format giữ mục lục để chọn đối tượng lúc restore. Dùng client tương thích với major version nguồn và tài khoản đọc được toàn bộ dữ liệu cần xuất.

## Thực hành trên dòng lệnh

```bash
pg_dump -d appdb -Fc -f app.dump --verbose
pg_restore -l app.dump
```

## Đọc kết quả

Chỉ đọc mục lục khi lệnh dump trả mã 0. Tìm TABLE DATA, SEQUENCE SET và CONSTRAINT của bảng cần thử. Muốn dump song song, chuyển sang -Fd -j 2 với thư mục đích mới.

## Chọn định dạng cho cửa sổ di chuyển

Nếu nhiều bảng có kích thước tương đương, thử directory format để đánh giá dump song song. Dùng thư mục đích chưa tồn tại, tài khoản có quyền đọc và chạy trước trên bản sao có tải đại diện.

```bash
pg_dump -d appdb -Fd -j 2 -f ./app-dir --verbose
pg_restore --list ./app-dir > app.toc
head -n 25 app.toc
```

Hai worker dùng thêm một kết nối điều phối. Ghi thời gian, mức đọc đĩa, CPU và độ trễ truy vấn ứng dụng ở lượt một và hai worker. Nếu một bảng chiếm phần lớn dữ liệu, thêm worker có thể không rút ngắn thời gian của bảng đó.

Đối chiếu số liệu theo cùng snapshot hoặc tạm dừng ghi ở lab. Một phép đếm sau khi dump xong có thể gồm hàng mới ngoài snapshot. Thử restore theo bài kế tiếp trước khi coi archive là dùng được.

!!! warning "Lưu ý khi áp dụng"

    Một dump không chứa role toàn cụm. Lập kế hoạch riêng cho globals và extension đích. Tránh DDL cùng lúc vì dump giữ AccessShareLock và có thể chờ khóa.

## Liên quan

- [Client & Server Applications](index.md)
- [pg_restore](pg_restore.md)
- [PostgreSQL Manual · pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
