# Giai đoạn 4 · HA, mở rộng và kiến trúc lõi

Giai đoạn này cần cụm lab tách biệt, hai máy PostgreSQL cùng major và tầng kết nối. Học từng lớp trước khi phối hợp Patroni, DCS và proxy.

## Thực hành SQL

```sql
SELECT inet_server_addr(), pg_is_in_recovery(), current_setting('transaction_read_only');
```

## Đọc kết quả

Chạy qua endpoint đọc và ghi. Trên standby đang replay kỳ vọng true và on. Ghi lại kết quả cả trước và sau khi kết nối lại.

## Kiểm tra khả năng phục hồi sau thay đổi

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Dựng cụm Primary – Standby và kết nối qua PgBouncer](dung-cum-primary-standby-va-ket-noi-qua-pgbouncer.md) | Chứng minh kết nối qua pool đi tới primary và một mã vừa commit xuất hiện trên standby |
| [Diễn tập failover với Patroni](dien-tap-failover-voi-patroni.md) | Chuyển vai trò có kế hoạch, ghi số giây client gián đoạn và đối chiếu danh sách giao dịch xác nhận |
| [Nâng cấp PostgreSQL bằng pg_upgrade](nang-cap-postgresql-bang-pg_upgrade.md) | Diễn tập nâng cấp trên bản sao riêng, đo cửa sổ dừng và thử phương án quay lại trước khi mở ghi |

!!! tip "Bài tập tự kiểm tra"

    Thử mất một node, đo số giao dịch đã xác nhận còn tìm thấy và thời gian client phục hồi. Diễn tập nâng cấp riêng để phân biệt lỗi failover với lỗi tương thích phiên bản.

## Liên quan

- [PostgreSQL Manual · Giai đoạn 4 · HA, mở rộng và kiến trúc lõi](https://www.postgresql.org/docs/current/high-availability.html)
