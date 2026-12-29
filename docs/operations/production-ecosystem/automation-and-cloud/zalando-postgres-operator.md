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

## Lần theo một lần scale chưa hoàn tất

Giả sử manifest yêu cầu ba instance nhưng StatefulSet chỉ có hai replica ready. Lấy điều kiện rollout, sự kiện và trạng thái storage trước khi can thiệp.

```bash
kubectl -n lab describe postgresql.acid.zalan.do acid-shop
kubectl -n lab describe statefulset acid-shop
kubectl -n lab get pvc -o wide
kubectl -n lab describe pod acid-shop-2
```

Nếu desired của StatefulSet vẫn là 2, xem log operator và lỗi kiểm tra manifest. Nếu desired đã là 3 nhưng Pod Pending, kiểm tra anti-affinity, quota, vùng đĩa và yêu cầu CPU. Nếu Pod đã khởi động, theo dõi quá trình clone trong log Spilo và số kết nối streaming ở nguồn.

Khi đạt ba Pod ready, xác nhận có hai đường replication phù hợp topology và Service ghi chỉ trỏ đúng primary. Không tự promote qua pg_ctl khi Patroni trong Spilo còn điều phối.

!!! warning "Lưu ý khi áp dụng"

    Chỉnh manifest do nhóm quản lý để tránh operator hoàn tác thay đổi. Tên secret và cấu hình backup phụ thuộc cài đặt operator, không sao chép nguyên manifest giữa hai môi trường.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Zalando Postgres Operator](https://opensource.zalando.com/postgres-operator/)
