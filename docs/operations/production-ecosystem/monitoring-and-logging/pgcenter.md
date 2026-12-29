# pgcenter

pgCenter lấy mẫu thống kê trực tiếp khi sự cố đang xảy ra. Dùng để chọn PID cần điều tra khi số phiên active tăng trong giờ cao điểm.

## Thực hành trên dòng lệnh

```bash
pgcenter top -h db.lab -p 5432 -U monitor -d shop
```

## Đọc kết quả

Dùng trợ giúp trong giao diện để chuyển giữa activity và thống kê database theo bản cài. Ghi PID, thời gian, wait event qua ba chu kỳ. Nếu các phiên cùng chờ Lock, xác định blocker bằng pg_blocking_pids.

!!! warning "Lưu ý khi áp dụng"

    Phiên ngắn có thể kết thúc giữa hai mẫu. PID có thể được tái sử dụng, đối chiếu backend_start. Tránh thao tác hủy truy vấn từ giao diện trong bước quan sát.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · pgcenter](https://github.com/lesovsky/pgcenter)
