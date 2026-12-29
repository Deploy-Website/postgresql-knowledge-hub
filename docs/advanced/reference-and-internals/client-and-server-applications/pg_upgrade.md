# pg_upgrade

Khi nâng major version, pg_upgrade dựng lại metadata và tái sử dụng định dạng file tương thích. Bước đầu là diễn tập trên bản sao có đủ binary và extension của hai phiên bản.

## Thực hành trên dòng lệnh

```bash
/opt/pg17/bin/pg_upgrade --check -b /opt/pg16/bin -B /opt/pg17/bin -d /lab/old -D /lab/new
```

## Đọc kết quả

Ví dụ nâng 16 lên 17. Khởi tạo cluster mới với thông số tương thích, dừng cả hai cluster lab và chạy từ thư mục ghi được bằng chủ dịch vụ. Đọc báo cáo thư viện thiếu, sửa rồi chạy lại đến khi kiểm tra đạt.

!!! warning "Lưu ý khi áp dụng"

    --check chưa chuyển dữ liệu. Đo thời gian chạy thật trên bản sao và thực hiện hướng dẫn cập nhật statistics sau nâng cấp. Với link mode, khởi động cụm mới có thể khiến cụm cũ không còn dùng an toàn.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
