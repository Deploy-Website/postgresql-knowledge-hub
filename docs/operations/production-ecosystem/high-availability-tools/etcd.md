# etcd

etcd dùng Raft để thống nhất thay đổi khóa. Khi Patroni ghi nhận timeout DCS, kiểm tra khả năng commit của quorum và tiến độ từng thành viên.

## Thực hành trên dòng lệnh

```bash
etcdctl endpoint status --cluster -w table
etcdctl endpoint health --cluster
```

## Đọc kết quả

Cấu hình ETCDCTL_ENDPOINTS và chứng thư TLS cho cụm trước khi chạy. So leader, term và khoảng cách giữa RAFT INDEX với RAFT APPLIED INDEX qua các mẫu. Kiểm tra latency fsync và RTT nếu khoảng cách tăng.

## Xác định thành viên bị chậm

Khi endpoint health trả kết quả không đồng nhất, dùng đúng bộ chứng thư của client và chụp bảng trạng thái ở hai thời điểm. Chạy trong shell đã khai báo ETCDCTL_ENDPOINTS.

```bash
etcdctl member list -w table
etcdctl endpoint status --cluster -w table
sleep 10
etcdctl endpoint status --cluster -w table
```

Ghép member ID với URL để tránh so nhầm node. Nếu term ổn định nhưng chỉ một member có applied index tụt dần, đối chiếu I/O và mạng của member ấy. Nếu term đổi liên tiếp trên cả cụm, xem thời điểm bầu leader và độ trễ mạng giữa các voter.

Learner chưa tham gia bỏ phiếu. Khi tính quorum chỉ đếm voter. Trong cụm ba voter đã mất một, không restart đồng thời hai máy còn lại. Sau khi sửa, cần thấy health thành công và khoảng cách applied giảm qua nhiều mẫu.

!!! warning "Lưu ý khi áp dụng"

    Năm voter cần ba phiếu. Mất hai máy đã dùng hết khả năng chịu lỗi, hoãn bảo trì tiếp theo. Kiểm tra địa chỉ advertise nếu endpoint cục bộ tốt nhưng --cluster lỗi.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · etcd](https://etcd.io/docs/v3.6/tasks/operator/how-to-check-cluster-status/)
