# Zalando Postgres Operator

Zalando Postgres Operator quản lý tài nguyên postgresql của API acid.zalan.do. Khi tăng replica, theo dõi cả StatefulSet lẫn Patroni để xác nhận node đã nhận WAL.

## Thực hành trên dòng lệnh

```bash
kubectl -n lab get postgresql.acid.zalan.do acid-shop -o yaml
kubectl -n lab get statefulset acid-shop
kubectl -n lab get pods -l cluster-name=acid-shop -o wide
```

## Đọc kết quả

Đối chiếu numberOfInstances với READY. Với Pod Running nhưng chưa sẵn sàng, kiểm tra log container postgres và tình trạng đồng bộ trên primary. Xác nhận label thực tế nếu bộ lọc trả rỗng.

!!! warning "Lưu ý khi áp dụng"

    Chỉnh manifest do nhóm quản lý để tránh operator hoàn tác thay đổi. Tên secret và cấu hình backup phụ thuộc cài đặt operator, không sao chép nguyên manifest giữa hai môi trường.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Zalando Postgres Operator](https://opensource.zalando.com/postgres-operator/)
