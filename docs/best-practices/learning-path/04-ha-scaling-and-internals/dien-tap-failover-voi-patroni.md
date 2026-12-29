# Diễn tập failover với Patroni

Diễn tập đổi leader có kế hoạch trước khi mô phỏng mất máy. Chuẩn bị cụm Patroni lab tên shop, hai node pg1 và pg2, DCS đủ quorum, bản sao lưu đã thử restore và endpoint ghi tự cập nhật.

## Thực hành trên dòng lệnh

```bash
patronictl -c /etc/patroni.yml list shop
patronictl -c /etc/patroni.yml switchover shop --leader pg1 --candidate pg2
patronictl -c /etc/patroni.yml list shop
```

## Đọc kết quả

Chỉ xác nhận nếu pg1 là leader và pg2 đang streaming, đã bắt kịp mốc ghi thử. Ghi thời điểm giao dịch cuối thành công và lần ghi mới đầu tiên qua endpoint. Xác nhận pg1 trở về replica.

## Đo mất dữ liệu và thời gian gián đoạn

Tạo bảng trên primary lab trước khi đổi vai trò. Dùng một client ghi tuần tự qua endpoint, mỗi lần thay mã đơn và ghi lại kết quả COMMIT ở file ngoài database.

```sql
CREATE TABLE public.failover_probe(id bigint PRIMARY KEY, seen_at timestamptz DEFAULT clock_timestamp());
INSERT INTO public.failover_probe(id) VALUES (101) RETURNING *;
```

Sau chuyển đổi, truy vấn từng ID đã nhận xác nhận. Nếu client mất kết nối ngay khi commit, tra ID trước khi gửi lại. Khoảng trống trong dãy ID chưa đủ chứng minh mất dữ liệu. So danh sách đã xác nhận với dữ liệu trên primary mới. Ví dụ lần ghi cuối lúc 09:00:04 và lần thành công kế tiếp lúc 09:00:17 cho khoảng gián đoạn quan sát 13 giây, bao gồm thời gian retry của client.

!!! warning "Lưu ý khi áp dụng"

    Switchover chưa mô phỏng mất leader đột ngột. Trong lab riêng, cô lập nguồn điện máy leader bằng hạ tầng có fencing, giữ quorum DCS, quan sát bầu chọn tự động. Chặn máy cũ nhận ghi cho tới khi đã rejoin an toàn.

## Liên quan

- [Giai đoạn 4 · HA, mở rộng và kiến trúc lõi](index.md)
- [Dựng cụm Primary – Standby và kết nối qua PgBouncer](dung-cum-primary-standby-va-ket-noi-qua-pgbouncer.md)
- [Tài liệu dự án · Diễn tập failover với Patroni](https://patroni.readthedocs.io/en/latest/patronictl.html)
