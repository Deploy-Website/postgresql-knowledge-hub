# Standard Unix Tools

Khi latency tăng trên Linux, xác định tài nguyên bão hòa trước khi chỉnh PostgreSQL. Thu CPU, hàng đợi runnable và I/O trong cùng khoảng với cảnh báo.

## Thực hành trên dòng lệnh

```bash
vmstat 1 6
iostat -xz 1 6
ps -C postgres -o pid,etime,pcpu,rss,args
```

## Đọc kết quả

Chạy hai lệnh đầu ở hai terminal, iostat cần gói sysstat. Bỏ báo cáo trung bình từ lúc boot. So r với CPU khả dụng, await với mốc bình thường của thiết bị, sau đó nối PID với pg_stat_activity.

## Đối chiếu backend với thiết bị lưu trữ

Trước khi đo, tìm PID đang xử lý truy vấn và data_directory trong PostgreSQL. Ví dụ Linux dưới dùng PID 12345 và thư mục mặc định của gói Ubuntu, cần thay theo hệ thống. Chạy hai lệnh cuối đồng thời ở hai terminal.

```bash
findmnt -T /var/lib/postgresql/16/main
pidstat -dru -p 12345 1 10
iostat -y -xz 1 10
```

Nếu pidstat ghi nhận CPU cao nhưng thiết bị có await gần mức nền, kiểm tra plan và số vòng lặp. Nếu backend chờ IO trong pg_stat_activity, await tăng và hàng đợi thiết bị dài hơn bình thường, đối chiếu lịch checkpoint với backup đang chạy.

Với LVM, RAID hoặc ổ mạng, một thiết bị logic có thể nằm trên nhiều lớp. Không cộng các số liệu lặp giữa dm và đĩa vật lý. iostat không thấy mọi thao tác đọc từ cache hệ điều hành. Ghi cả tên thiết bị và khoảng lấy mẫu vào biên bản.

!!! warning "Lưu ý khi áp dụng"

    RSS từng backend có trang dùng chung nên cộng trực tiếp sẽ đếm lặp. %CPU của ps là trung bình theo vòng đời. Kiểm tra quota cgroup khi chạy trong container.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · Standard Unix Tools](https://www.postgresql.org/docs/current/monitoring-ps.html)
