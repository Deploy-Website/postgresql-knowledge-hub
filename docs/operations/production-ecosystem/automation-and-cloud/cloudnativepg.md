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

## Kiểm tra đường ghi từ phía ứng dụng

Dùng Pod kiểm thử trong namespace lab có sẵn psql và biến kết nối qua Secret. Chọn tài khoản chỉ đọc khi kiểm tra định tuyến. Câu lệnh sử dụng Service DNS nên không cần ghi mật khẩu vào terminal.

```bash
kubectl -n lab get svc shop-rw shop-ro
kubectl -n lab exec deploy/db-probe -- psql -X -h shop-rw -d shop -c "SELECT inet_server_addr(), pg_is_in_recovery()"
kubectl -n lab exec deploy/db-probe -- psql -X -h shop-ro -d shop -c "SELECT inet_server_addr(), pg_is_in_recovery()"
```

Với cụm có replica sẵn sàng và Service mặc định, rw phải trả false, ro trả true. Nếu ro không có endpoint, so số replica với spec.instances. Nếu cả hai timeout, kiểm tra DNS và NetworkPolicy từ namespace thực tế của ứng dụng.

Sau switchover có kế hoạch, chạy lại bằng kết nối mới và kiểm tra log reconnect của pool. Giữ nguyên dữ liệu PVC khi điều tra. Pod mới ở trạng thái Running chưa đủ chứng minh backend đã nhận ghi.

!!! warning "Lưu ý khi áp dụng"

    Service cập nhật chỉ ảnh hưởng kết nối mới. Hãy kiểm tra pool loại kết nối cũ sau chuyển vai trò và ứng dụng xử lý giao dịch mất phản hồi commit.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · CloudNativePG](https://cloudnative-pg.io/documentation/current/)
