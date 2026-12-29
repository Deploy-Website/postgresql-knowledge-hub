# CloudNativePG

CloudNativePG điều khiển tài nguyên Cluster. Ứng dụng ghi qua Service có hậu tố -rw để tránh gắn địa chỉ Pod vào cấu hình.

## Thực hành trên dòng lệnh

```bash
kubectl -n lab get clusters.postgresql.cnpg.io shop -o yaml
kubectl -n lab get pods -l cnpg.io/cluster=shop
kubectl -n lab get endpointslices -l kubernetes.io/service-name=shop-rw -o yaml
```

## Đọc kết quả

So sánh spec.instances với số instance sẵn sàng trong status. Đối chiếu currentPrimary với targetRef của endpoint ready. Nếu Pod mới chưa ready, đọc Events và trạng thái PVC trước khi đổi cấu hình.

!!! warning "Lưu ý khi áp dụng"

    Service cập nhật chỉ ảnh hưởng kết nối mới. Hãy kiểm tra pool loại kết nối cũ sau chuyển vai trò và ứng dụng xử lý giao dịch mất phản hồi commit.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · CloudNativePG](https://cloudnative-pg.io/documentation/current/)
