# Pgpool-II

Pgpool-II có thể phân phối SELECT giữa các node. Khi người dùng vừa cập nhật hồ sơ nhưng vẫn thấy giá trị cũ, kiểm tra node đọc và độ trễ replay.

## Thực hành trên dòng lệnh

```bash
psql -h pool.lab -p 9999 -U app -d shop -c "SHOW POOL_NODES"
psql -h pool.lab -p 9999 -U app -d shop -c "SELECT inet_server_addr(), pg_is_in_recovery()"
```

## Đọc kết quả

So role, status, select_cnt và replication_delay trước và sau chuỗi đọc bằng các phiên mới. Một số hàm ảnh hưởng quyết định routing, hãy xác minh bằng log câu lệnh thực tế trên backend.

## Kiểm tra tính nhất quán sau khi ghi

Chuẩn bị bảng public.route_probe(id bigint PRIMARY KEY) trên primary lab và chờ standby nhận DDL. Dùng tài khoản có INSERT, SELECT. Trong cùng phiên qua Pgpool-II chạy từng câu ở autocommit với một ID mới.

```sql
INSERT INTO public.route_probe VALUES (91001) RETURNING id;
SELECT * FROM public.route_probe WHERE id=91001;
```

Lặp riêng SELECT ở phiên mới ngay sau khi ghi. Nếu thiếu hàng, đọc trực tiếp primary và từng standby. Đối chiếu log routing cùng thời gian và cấu hình disable_load_balance_on_write. Chính sách áp dụng trong transaction có thể không bao phủ request sau dùng kết nối khác.

Nếu nghiệp vụ yêu cầu đọc ngay sau ghi, trả dữ liệu bằng RETURNING hoặc đi đường ghi có kiểm soát. Sau thử nghiệm, xóa đúng mã thử ở primary và xác nhận thao tác xóa cũng đến replica.

!!! warning "Lưu ý khi áp dụng"

    Đường đọc cần thấy ngay dữ liệu vừa ghi nên đi primary hoặc có cơ chế chờ replay phù hợp. Health check kết nối thành công chưa xác nhận dữ liệu đủ mới.

## Liên quan

- [Connection Pooling](index.md)
- [Tài liệu dự án · Pgpool-II](https://www.pgpool.net/docs/latest/en/html/)
