# pg_dump

Cần sao chép một database để thử migration. Custom format giữ mục lục để chọn đối tượng lúc restore. Dùng client tương thích với major version nguồn và tài khoản đọc được toàn bộ dữ liệu cần xuất.

## Thực hành trên dòng lệnh

```bash
pg_dump -d appdb -Fc -f app.dump --verbose
pg_restore -l app.dump
```

## Đọc kết quả

Chỉ đọc mục lục khi lệnh dump trả mã 0. Tìm TABLE DATA, SEQUENCE SET và CONSTRAINT của bảng cần thử. Muốn dump song song, chuyển sang -Fd -j 2 với thư mục đích mới.

!!! warning "Lưu ý khi áp dụng"

    Một dump không chứa role toàn cụm. Lập kế hoạch riêng cho globals và extension đích. Tránh DDL cùng lúc vì dump giữ AccessShareLock và có thể chờ khóa.

## Liên quan

- [Client & Server Applications](index.md)
- [pg_restore](pg_restore.md)
- [PostgreSQL Manual · pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
