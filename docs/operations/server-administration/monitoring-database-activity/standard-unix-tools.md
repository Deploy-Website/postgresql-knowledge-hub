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

!!! warning "Lưu ý khi áp dụng"

    RSS từng backend có trang dùng chung nên cộng trực tiếp sẽ đếm lặp. %CPU của ps là trung bình theo vòng đời. Kiểm tra quota cgroup khi chạy trong container.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · Standard Unix Tools](https://www.postgresql.org/docs/current/monitoring-ps.html)
