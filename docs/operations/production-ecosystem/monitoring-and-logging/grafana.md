# Grafana

Thiết kế dashboard trả lời câu hỏi instance nào mất khả năng thu thập dữ liệu. Tạo panel Time series với nguồn Prometheus và cửa sổ bao trùm sự cố.

## Truy vấn PromQL

```promql
min_over_time(up{job="postgres"}[5m])
```

## Đọc kết quả

Mỗi series giữ nhãn instance. Giá trị 0 cho biết có scrape thất bại trong năm phút. Đặt legend theo instance và thêm annotation lúc deploy để so với thời điểm lỗi.

## Thiết kế dashboard để trực ca

Tạo biến instance từ nhãn của metric up và thêm ba panel dùng cùng khoảng thời gian, timezone và bộ lọc. Dùng truy vấn bên dưới cho panel tình trạng database khi exporter có pg_up. Biến được cấu hình chọn một instance.

```promql
pg_up{job="postgres",instance="$instance"}
```

Panel đầu hiển thị up, panel thứ hai là pg_up, panel cuối dùng tốc độ commit từ bài Prometheus. Nếu up bằng 1 nhưng pg_up bằng 0, ưu tiên kiểm tra xác thực database. Nếu hai giá trị đều 1 nhưng commit giảm, mở biểu đồ lỗi và latency ở ứng dụng.

Đặt đơn vị cho tốc độ là transaction mỗi giây. Giữ khoảng trống khi thiếu mẫu và hiển thị No data riêng. Kiểm tra bộ lọc bằng cách chọn một instance khác. Nếu biểu đồ không đổi, mở Query inspector và xem selector sau khi thay biến.

!!! warning "Lưu ý khi áp dụng"

    No data khác 0. Kiểm tra khoảng thời gian, biến dashboard và service discovery. Thêm panel pg_up nếu exporter cung cấp để tách lỗi truy cập database khỏi lỗi scrape.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · Grafana](https://grafana.com/docs/grafana/latest/panels-visualizations/)
