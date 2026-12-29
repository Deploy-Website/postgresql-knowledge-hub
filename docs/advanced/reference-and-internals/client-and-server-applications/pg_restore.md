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

## Khôi phục riêng bảng mất dữ liệu

Khi chỉ cần cứu orders, hãy restore toàn archive vào database cách ly trước để giữ kiểu tự định nghĩa, sequence và ràng buộc. Thay tên bảng bằng đối tượng trong mục lục. Kiểm tra thông tin nguồn và đích trong hai terminal khác màu hoặc có prompt hiển thị database.

```bash
pg_restore --list app.dump > restore.toc
grep -i orders restore.toc
psql -X -d app_restore_lab -c "SELECT count(*), min(id), max(id) FROM public.orders"
pg_dump -d app_restore_lab -Fc -t public.orders -f orders-only.dump
```

So các mã đơn ở ranh giới thời gian xảy ra sự cố. Nếu đích vẫn tiếp nhận đơn, nạp dữ liệu cần cứu vào vùng staging rồi đối chiếu theo khóa nghiệp vụ. Xác định rõ các mã đã có nhưng khác số tiền trước khi hợp nhất.

Lọc bằng -t không đảm bảo mọi phụ thuộc đi kèm. Đừng dùng --clean trên database phục vụ ứng dụng chỉ để phục hồi một bảng. Với sequence, so giá trị cấp tiếp theo với khóa đã khôi phục trước khi mở ghi.

!!! warning "Lưu ý khi áp dụng"

    Restore có thể thực thi mã trong dump. Chỉ dùng nguồn tin cậy. Nếu lỗi giữa chừng, tạo database thử mới. Plain SQL dùng psql -X -v ON_ERROR_STOP=1 -f.

## Liên quan

- [Client & Server Applications](index.md)
- [pg_dump](pg_dump.md)
- [PostgreSQL Manual · pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
