# pg_restore

Khôi phục archive vào database lab rỗng giúp phát hiện extension thiếu hoặc thứ tự phụ thuộc sai trước ngày chuyển hệ thống.

## Thực hành trên dòng lệnh

```bash
createdb -T template0 app_restore_lab
pg_restore --exit-on-error --no-owner --no-privileges -d app_restore_lab app.dump
psql -d app_restore_lab -c "ANALYZE"
```

## Đọc kết quả

Chạy từng dòng khi dòng trước thành công. Hai tùy chọn bỏ owner và ACL phù hợp lab dùng role riêng. Sau ANALYZE, đối chiếu tổng đơn theo ngày với báo cáo tại thời điểm dump và thử truy vấn bằng role được cấp quyền.

!!! warning "Lưu ý khi áp dụng"

    Restore có thể thực thi mã trong dump. Chỉ dùng nguồn tin cậy. Nếu lỗi giữa chừng, tạo database thử mới. Plain SQL dùng psql -X -v ON_ERROR_STOP=1 -f.

## Liên quan

- [Client & Server Applications](index.md)
- [pg_dump](pg_dump.md)
- [PostgreSQL Manual · pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
