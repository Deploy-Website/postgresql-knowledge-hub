# Grafana

Thiết kế dashboard trả lời câu hỏi instance nào mất khả năng thu thập dữ liệu. Tạo panel Time series với nguồn Prometheus và cửa sổ bao trùm sự cố.

## Truy vấn PromQL

```promql
min_over_time(up{job="postgres"}[5m])
```

## Đọc kết quả

Mỗi series giữ nhãn instance. Giá trị 0 cho biết có scrape thất bại trong năm phút. Đặt legend theo instance và thêm annotation lúc deploy để so với thời điểm lỗi.

!!! warning "Lưu ý khi áp dụng"

    No data khác 0. Kiểm tra khoảng thời gian, biến dashboard và service discovery. Thêm panel pg_up nếu exporter cung cấp để tách lỗi truy cập database khỏi lỗi scrape.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · Grafana](https://grafana.com/docs/grafana/latest/panels-visualizations/)
