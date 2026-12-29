# postgres_exporter

postgres_exporter mở endpoint HTTP để Prometheus thu metric. Phân biệt ba đoạn kết nối gồm exporter tới database, Prometheus tới exporter và dashboard tới Prometheus.

## Thực hành trên dòng lệnh

```bash
curl -fsS http://127.0.0.1:9187/metrics > lab.metrics
grep '^pg_up' lab.metrics
```

## Đọc kết quả

Chạy trên máy exporter ở chế độ một nguồn. Nếu pg_up bằng 0 trong khi HTTP thành công, kiểm tra DSN, HBA và TLS từ chính môi trường của exporter. Nếu thiếu metric, kiểm tra collector và phiên bản.

!!! warning "Lưu ý khi áp dụng"

    Dùng role giám sát riêng, giới hạn truy cập endpoint. Không gắn SQL thô, mã khách hàng hay PID vào label vì số chuỗi thời gian sẽ tăng theo dữ liệu.

## Liên quan

- [Monitoring & Log](index.md)
- [Tài liệu dự án · postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
