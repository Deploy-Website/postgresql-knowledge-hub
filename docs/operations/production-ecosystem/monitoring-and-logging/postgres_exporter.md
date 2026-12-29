# postgres_exporter

postgres_exporter mở endpoint HTTP để Prometheus thu metric. Phân biệt ba đoạn kết nối gồm exporter tới database, Prometheus tới exporter và dashboard tới Prometheus.

## Thực hành trên dòng lệnh

```bash
curl -fsS http://127.0.0.1:9187/metrics > lab.metrics
grep '^pg_up' lab.metrics
```

## Đọc kết quả

Chạy trên máy exporter ở chế độ một nguồn. Nếu pg_up bằng 0 trong khi HTTP thành công, kiểm tra DSN, HBA và TLS từ chính môi trường của exporter. Nếu thiếu metric, kiểm tra collector và phiên bản.

## Cấu hình thu thập từ Prometheus

Giả sử exporter một nguồn lắng nghe trong mạng giám sát, chỉ máy Prometheus được phép kết nối. Thêm một job vào danh sách scrape_configs hiện có. Dùng tên DNS phân giải được từ máy Prometheus.

```yaml
scrape_configs:
  - job_name: postgres
    scrape_interval: 15s
    scrape_timeout: 10s
    static_configs:
      - targets: ['db1.lab:9187']
```

Kiểm tra bằng `promtool check config prometheus.yml` rồi nạp lại theo cơ chế của dịch vụ. Trong Targets, xác nhận đúng địa chỉ, thời điểm scrape và lỗi gần nhất. Sau ít nhất hai lượt, truy vấn up và pg_up với job postgres.

HTTP thành công nhưng một collector thiếu quyền có thể chỉ làm mất một nhóm series. So danh sách metric với log collector. Không cấp superuser để xử lý lỗi thiếu quyền. Rà quyền đọc theo collector cần dùng và giới hạn mạng cho endpoint.

!!! warning "Lưu ý khi áp dụng"

    Dùng role giám sát riêng, giới hạn truy cập endpoint. Không gắn SQL thô, mã khách hàng hay PID vào label vì số chuỗi thời gian sẽ tăng theo dữ liệu.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
