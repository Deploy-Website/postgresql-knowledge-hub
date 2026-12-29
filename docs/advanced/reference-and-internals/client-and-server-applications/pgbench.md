# pgbench

Đo tác động của concurrency bằng workload đọc cố định. Dùng database chuyên dụng vì bước khởi tạo có thể thay thế bảng pgbench trùng tên.

## Thực hành trên dòng lệnh

```bash
createdb bench_lab
pgbench -i -s 10 bench_lab
pgbench -S -c 4 -j 2 -T 60 -P 10 bench_lab
pgbench -S -c 16 -j 2 -T 60 -P 10 bench_lab
```

## Đọc kết quả

Scale 10 tạo một triệu tài khoản. Giữ hai worker và tăng client từ 4 lên 16. Ghi TPS, latency trung bình và lỗi từng lần. Chạy làm nóng rồi lặp mỗi mức ba lần, so trung vị cùng mức CPU.

## Thử tải có cạnh tranh khi ghi

Workload mặc định tạo giao dịch cập nhật tài khoản, teller, branch và ghi lịch sử. Tách lượt này khỏi bài đọc để số liệu không bị trộn. Chỉ chạy trên bench_lab và kiểm tra dung lượng WAL còn trống.

```bash
pgbench -c 4 -j 2 -T 60 -P 10 -r bench_lab
pgbench -c 16 -j 2 -T 60 -P 10 -r bench_lab
```

Với scale 10 chỉ có 10 hàng branch. Khi 16 client cùng ghi, các giao dịch có thể đợi cùng một hàng. Dùng -r để đọc độ trễ trung bình theo câu lệnh và đối chiếu wait_event_type trên server. Nếu chủ yếu chờ Lock, thử lại với scale lớn hơn trên database lab khác.

Khởi tạo lại cùng trạng thái trước mỗi nhóm nếu cần so sánh công bằng. Ghi cả phiên bản client, kích thước dữ liệu và vị trí máy tạo tải. Độ trễ trung bình không cho biết p99, muốn tính percentile cần thu mẫu từng giao dịch.

!!! warning "Lưu ý khi áp dụng"

    -S chỉ đo SELECT theo khóa. Nếu TPS đứng yên khi latency tăng, xem cả CPU client, I/O server và hàng đợi pool trước khi tăng connection.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pgbench](https://www.postgresql.org/docs/current/pgbench.html)
