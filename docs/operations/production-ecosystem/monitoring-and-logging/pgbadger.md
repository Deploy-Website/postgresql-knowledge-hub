# pgBadger

pgBadger tổng hợp log PostgreSQL thành báo cáo. Để tìm truy vấn chiếm thời gian, lấy log cùng một cửa sổ tải và ghi lại ngưỡng log_min_duration_statement.

## Thực hành trên dòng lệnh

```bash
pgbadger -f stderr -o lab-report.html postgresql-lab.log
```

## Đọc kết quả

Ví dụ dùng log stderr có prefix tương thích. Kiểm tra số dòng được parse rồi so xếp hạng theo tổng thời gian và trung bình. Truy vấn 40 ms chạy 10000 lần tiêu tốn 400 giây cộng dồn.

## Khoanh vùng một đợt tăng latency

Giả sử sự cố từ 09 giờ đến 09 giờ 15. Lấy log đủ cả khoảng trước và sau, xác nhận múi giờ và định dạng prefix. Chạy báo cáo cục bộ với khoảng thời gian bao phủ sự cố.

```bash
pgbadger -f stderr -b "2026-01-15 08:55:00" -e "2026-01-15 09:20:00" -o incident.html postgresql-lab.log
```

So số lần gọi, tổng thời gian và thời lượng cực đại của cùng mẫu truy vấn với khoảng bình thường. Nếu chỉ có vài truy vấn chậm nhưng log ghi lock wait trong đúng thời điểm, điều tra transaction chặn trước khi kết luận thiếu index.

Khi báo cáo trống, kiểm tra năm, timezone và dòng duration thực tế. Log dạng CSV cần parser tương ứng. Nếu file đã rotate giữa cửa sổ, đưa đủ file vào cùng lượt phân tích nhưng tránh nạp trùng các bản đã nén.

!!! warning "Lưu ý khi áp dụng"

    Nếu ngưỡng ghi là 100 ms, truy vấn 40 ms sẽ vắng mặt. Đối chiếu pg_stat_statements. Báo cáo có thể chứa câu SQL và thông tin khách hàng, giới hạn nơi lưu.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · pgBadger](https://github.com/darold/pgbadger)
