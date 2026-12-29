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

## Phân biệt lỗi điều phối với lỗi PostgreSQL

Khi instance thứ ba không xuất hiện, bắt đầu từ quyền của người vận hành và tài nguyên đang chờ. Dùng đúng context lab, thay shop-3 và data-shop-3 theo tên thực do operator tạo.

```bash
kubectl config current-context
kubectl auth can-i get pods -n lab
kubectl -n lab describe pod shop-3
kubectl -n lab describe pvc data-shop-3
kubectl -n lab logs shop-3 -c postgres --previous --tail=50
```

Nếu không có Pod, xem điều kiện của custom resource và log controller. Nếu Pod đã tạo nhưng PVC chưa bind, đối chiếu StorageClass với vùng được phép schedule. Chỉ dùng --previous khi container đã restart. Khi postgres khởi động rồi dừng, tìm lỗi đầu tiên và dung lượng volume.

Đo lại số endpoint sẵn sàng sau khi sửa nguyên nhân. Tránh xóa PVC để ép tạo lại Pod. Trước khi giảm replica, xác định node đồng bộ và nguy cơ chặn COMMIT nếu thiếu synchronous standby.

!!! warning "Lưu ý khi áp dụng"

    Thay đổi trực tiếp Pod có thể bị controller ghi đè. Xem chính sách giữ volume và khả năng restore trước khi thay đổi số instance.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Kubernetes Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
