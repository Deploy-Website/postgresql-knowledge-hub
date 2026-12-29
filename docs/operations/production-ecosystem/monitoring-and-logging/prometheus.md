# Prometheus

Prometheus lưu mẫu theo nhãn. Với counter transaction, tính tốc độ trên từng series trước khi cộng để xử lý reset khi tiến trình khởi động lại.

## Truy vấn PromQL

```promql
sum by (instance, datname) (rate(pg_stat_database_xact_commit{job="postgres"}[5m]))
```

## Đọc kết quả

Kiểm tra tên metric thực tế trên exporter. Với một series tăng 900 commit trong 300 giây đều đặn, tốc độ xấp xỉ 3 mỗi giây. So cùng khung thời gian với rollback và latency ứng dụng.

## Phát hiện mất target khỏi cấu hình

Nếu exporter đã bị loại khỏi service discovery, biểu thức up bằng 0 có thể không trả series nào. Với một target cố định cần theo dõi, dùng truy vấn dưới để nhận diện vắng mẫu trong năm phút.

```promql
absent_over_time(up{job="postgres",instance="db1.lab:9187"}[5m])
```

Trong điều kiện ổn định biểu thức trả vector rỗng. Khi toàn cửa sổ không có mẫu, kết quả là 1. Đặt cảnh báo khác cho `up{job="postgres"} == 0` để xử lý target còn tồn tại nhưng scrape thất bại. Thử cả hai trường hợp trên job lab riêng.

Nếu cần phát hiện từng instance biến mất, phải có danh sách target kỳ vọng. Chỉ lọc theo job sẽ bỏ sót việc mất một máy khi máy khác vẫn có mẫu. Tính thời gian phát hiện gồm cửa sổ truy vấn, chu kỳ đánh giá và khoảng for trong alert rule.

!!! warning "Lưu ý khi áp dụng"

    Không có mẫu có thể do target biến mất. Kiểm tra up và absent_over_time cho target mong đợi. Một request có thể tạo nhiều transaction nên TPS khác request rate.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · Prometheus](https://prometheus.io/docs/prometheus/latest/querying/functions/)
