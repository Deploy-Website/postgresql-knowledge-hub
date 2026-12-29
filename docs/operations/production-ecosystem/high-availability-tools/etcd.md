# etcd

etcd dùng Raft để thống nhất thay đổi khóa. Khi Patroni ghi nhận timeout DCS, kiểm tra khả năng commit của quorum và tiến độ từng thành viên.

## Thực hành trên dòng lệnh

```bash
etcdctl endpoint status --cluster -w table
etcdctl endpoint health --cluster
```

## Đọc kết quả

Cấu hình ETCDCTL_ENDPOINTS và chứng thư TLS cho cụm trước khi chạy. So leader, term và khoảng cách giữa RAFT INDEX với RAFT APPLIED INDEX qua các mẫu. Kiểm tra latency fsync và RTT nếu khoảng cách tăng.

!!! warning "Lưu ý khi áp dụng"

    Năm voter cần ba phiếu. Mất hai máy đã dùng hết khả năng chịu lỗi, hoãn bảo trì tiếp theo. Kiểm tra địa chỉ advertise nếu endpoint cục bộ tốt nhưng --cluster lỗi.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · etcd](https://etcd.io/docs/v3.6/tasks/operator/how-to-check-cluster-status/)
