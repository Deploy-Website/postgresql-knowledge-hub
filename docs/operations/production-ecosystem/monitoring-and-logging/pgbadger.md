# pgBadger

pgBadger tổng hợp log PostgreSQL thành báo cáo. Để tìm truy vấn chiếm thời gian, lấy log cùng một cửa sổ tải và ghi lại ngưỡng log_min_duration_statement.

## Thực hành trên dòng lệnh

```bash
pgbadger -f stderr -o lab-report.html postgresql-lab.log
```

## Đọc kết quả

Ví dụ dùng log stderr có prefix tương thích. Kiểm tra số dòng được parse rồi so xếp hạng theo tổng thời gian và trung bình. Truy vấn 40 ms chạy 10000 lần tiêu tốn 400 giây cộng dồn.

!!! warning "Lưu ý khi áp dụng"

    Nếu ngưỡng ghi là 100 ms, truy vấn 40 ms sẽ vắng mặt. Đối chiếu pg_stat_statements. Báo cáo có thể chứa câu SQL và thông tin khách hàng, giới hạn nơi lưu.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · pgBadger](https://github.com/darold/pgbadger)
