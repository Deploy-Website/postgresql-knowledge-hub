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

!!! warning "Lưu ý khi áp dụng"

    -S chỉ đo SELECT theo khóa. Nếu TPS đứng yên khi latency tăng, xem cả CPU client, I/O server và hàng đợi pool trước khi tăng connection.

## Liên quan

- [Client & Server Applications](index.md)
- [PostgreSQL Manual · pgbench](https://www.postgresql.org/docs/current/pgbench.html)
