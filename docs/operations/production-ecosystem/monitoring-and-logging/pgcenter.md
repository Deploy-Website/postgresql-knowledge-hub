# pgcenter

pgCenter lấy mẫu thống kê trực tiếp khi sự cố đang xảy ra. Dùng để chọn PID cần điều tra khi số phiên active tăng trong giờ cao điểm.

## Thực hành trên dòng lệnh

```bash
pgcenter top -h db.lab -p 5432 -U monitor -d shop
```

## Đọc kết quả

Dùng trợ giúp trong giao diện để chuyển giữa activity và thống kê database theo bản cài. Ghi PID, thời gian, wait event qua ba chu kỳ. Nếu các phiên cùng chờ Lock, xác định blocker bằng pg_blocking_pids.

## Đối chiếu một PID với SQL

Trong psql lab, đặt application_name để dễ nhận diện và giữ truy vấn đủ lâu cho vài lượt lấy mẫu. Mở pgCenter bên cạnh, chọn đúng database và bộ lọc ứng dụng.

```sql
SET application_name='pgcenter_probe';
SELECT pg_backend_pid();
SELECT pg_sleep(10);
RESET application_name;
```

Trong khoảng 10 giây, ghi PID, state và wait event. Ở phiên quan sát, truy vấn `SELECT pid, state, wait_event_type, wait_event FROM pg_stat_activity WHERE application_name='pgcenter_probe';`. Kỳ vọng active đi kèm Timeout và PgSleep. Đây là ví dụ một session active gần như không dùng CPU.

Nếu chỉ thấy tên role và thiếu query, kiểm tra quyền xem thống kê. Nếu không thấy mẫu nào, đối chiếu chu kỳ refresh, database và bộ lọc. Không cần hủy phiên thử vì lệnh tự kết thúc.

!!! warning "Lưu ý khi áp dụng"

    Phiên ngắn có thể kết thúc giữa hai mẫu. PID có thể được tái sử dụng, đối chiếu backend_start. Tránh thao tác hủy truy vấn từ giao diện trong bước quan sát.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · pgcenter](https://github.com/lesovsky/pgcenter)
