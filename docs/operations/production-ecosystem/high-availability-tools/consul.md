# Consul

Consul có thể lưu thông tin điều phối Patroni. Tách danh sách thành viên gossip khỏi nhóm server bỏ phiếu Raft khi điều tra lỗi gia hạn leader lock.

## Thực hành trên dòng lệnh

```bash
consul members
consul operator raft list-peers
```

## Đọc kết quả

Chạy với ACL đọc phù hợp. Xác định server leader và đếm voter. Với ba voter cần ít nhất hai liên lạc được để ghi. Nếu members báo alive nhưng không có leader, kiểm tra đường truyền giữa server và log bầu chọn.

## Phân biệt lỗi ACL và mất quorum

Từ node chạy Patroni, dùng token đọc do bộ phận vận hành cung cấp qua cơ chế bí mật sẵn có. So kết quả với góc nhìn từ một Consul server trong cùng datacenter.

```bash
consul info
consul members -detailed
consul operator raft list-peers
```

Nếu gặp Permission denied, kiểm tra ACL và token mà service thực dùng. Nếu client chỉ thấy một phần thành viên, đối chiếu datacenter, địa chỉ advertise và kết nối gossip. Khi truy vấn Raft không trả leader, kiểm tra log từng server theo cùng mốc UTC.

Để diễn tập, ghi lại thời điểm leader thay đổi trong Consul và thời điểm Patroni gia hạn lock thành công trở lại. Một lần đổi leader Raft chưa đủ kết luận PostgreSQL đã failover. Kiểm tra topology Patroni độc lập.

!!! warning "Lưu ý khi áp dụng"

    Leader Consul và primary PostgreSQL có vai trò khác nhau. Không xóa khóa Patroni thủ công khi chưa biết node cũ còn ghi hay không.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Consul](https://developer.hashicorp.com/consul/commands/operator/raft/list-peers)
