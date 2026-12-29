# Consul

Consul có thể lưu thông tin điều phối Patroni. Tách danh sách thành viên gossip khỏi nhóm server bỏ phiếu Raft khi điều tra lỗi gia hạn leader lock.

## Thực hành trên dòng lệnh

```bash
consul members
consul operator raft list-peers
```

## Đọc kết quả

Chạy với ACL đọc phù hợp. Xác định server leader và đếm voter. Với ba voter cần ít nhất hai liên lạc được để ghi. Nếu members báo alive nhưng không có leader, kiểm tra đường truyền giữa server và log bầu chọn.

!!! warning "Lưu ý khi áp dụng"

    Leader Consul và primary PostgreSQL có vai trò khác nhau. Không xóa khóa Patroni thủ công khi chưa biết node cũ còn ghi hay không.

## Liên quan

- [High Availability (HA)](index.md)
- [Tài liệu dự án · Consul](https://developer.hashicorp.com/consul/commands/operator/raft/list-peers)
