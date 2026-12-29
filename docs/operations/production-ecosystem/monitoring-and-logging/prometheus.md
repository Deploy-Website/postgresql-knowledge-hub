# Prometheus

Prometheus lưu mẫu theo nhãn. Với counter transaction, tính tốc độ trên từng series trước khi cộng để xử lý reset khi tiến trình khởi động lại.

## Truy vấn PromQL

```promql
sum by (instance, datname) (rate(pg_stat_database_xact_commit{job="postgres"}[5m]))
```

## Đọc kết quả

Kiểm tra tên metric thực tế trên exporter. Với một series tăng 900 commit trong 300 giây đều đặn, tốc độ xấp xỉ 3 mỗi giây. So cùng khung thời gian với rollback và latency ứng dụng.

!!! warning "Lưu ý khi áp dụng"

    Không có mẫu có thể do target biến mất. Kiểm tra up và absent_over_time cho target mong đợi. Một request có thể tạo nhiều transaction nên TPS khác request rate.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · Prometheus](https://prometheus.io/docs/prometheus/latest/querying/functions/)
