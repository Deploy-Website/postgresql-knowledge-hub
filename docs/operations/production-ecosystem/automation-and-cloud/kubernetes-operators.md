# Kubernetes Operators

Operator theo dõi custom resource rồi điều chỉnh Pod, Service và volume để đưa trạng thái thực về cấu hình yêu cầu. Khi replica thiếu, lần theo chuỗi điều khiển từ trên xuống.

## Thực hành trên dòng lệnh

```bash
kubectl api-resources --namespaced=true
kubectl -n lab get pods,pvc,svc -o wide
kubectl -n lab get events --sort-by=.metadata.creationTimestamp
```

## Đọc kết quả

Xác định loại tài nguyên PostgreSQL đã cài. Dùng kubectl describe trên resource và Pod Pending. FailedScheduling gợi ý thiếu tài nguyên hoặc ràng buộc vùng, còn PVC Pending cần kiểm tra StorageClass và provisioner.

!!! warning "Lưu ý khi áp dụng"

    Thay đổi trực tiếp Pod có thể bị controller ghi đè. Xem chính sách giữ volume và khả năng restore trước khi thay đổi số instance.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Kubernetes Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
