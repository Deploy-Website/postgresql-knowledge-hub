# Server Configuration

Sau một lần tăng số replica của API, khách báo timeout. CPU database chỉ 30%. Trước khi đổi tham số, xác định thời gian mất ở pool, trên mạng, trong hàng chờ khóa hay khi thực thi SQL.

## Chọn điểm bắt đầu theo dấu hiệu

| Bằng chứng | Giả thuyết cần kiểm tra | Bài thực hành |
| --- | --- | --- |
| Đã sửa file, phiên ứng dụng vẫn dùng giá trị cũ | Ghi đè theo role, session hoặc chưa restart | [Setting Parameters](setting-parameters.md) |
| Pool báo hết kết nối, SQL chạy riêng vẫn ổn | Giao dịch giữ kết nối hoặc hàng chờ khóa | [Connections](connections.md) |
| Báo cáo xuất hiện temp I/O | Sort, hash vượt ngân sách từng phép toán | [Resource Consumption](resource-consumption.md) |
| Import cùng dữ liệu mỗi giờ làm tăng WAL | Ghi lại dòng không thay đổi | [Write-Ahead Log Configuration](write-ahead-log-configuration.md) |
| Chỉ một tenant có p99 cao sau vài lần gọi | Kế hoạch dùng chung không phù hợp phân bố | [Query Tuning](query-tuning.md) |
| Không tìm thấy SQL tương ứng request chậm | Sai node, sai ngưỡng hoặc thời gian mất trước SQL | [Logging](logging.md) |

## Lấy mốc trước khi thay đổi

Dùng [cluster lab](../installation-and-server-setup/index.md) hoặc phiên chỉ đọc được phép quan sát. Chạy trên đúng node và lấy mẫu riêng cho role ứng dụng. `setting` có thể là số lượng block, hãy giữ cả `unit` khi xuất dữ liệu.

```sql
SELECT clock_timestamp() AS sampled_at, current_database(), current_user,
       inet_server_addr(), inet_server_port(), pg_postmaster_start_time(),
       pg_is_in_recovery();

SELECT name, current_setting(name) AS displayed, setting, unit,
       context, source, reset_val, pending_restart
FROM pg_settings
WHERE name IN ('max_connections', 'work_mem', 'shared_buffers',
               'max_wal_size', 'plan_cache_mode', 'log_min_duration_statement')
ORDER BY name;
```

Trong lab 16.15, `shared_buffers` hiển thị `128MB`, còn giá trị thô `16384` có đơn vị `8kB`. Dùng `current_setting` để đọc trực quan, dùng `pg_size_bytes(current_setting('shared_buffers'))` khi cần số byte.

## Một mẫu kế hoạch thay đổi

Giả sử báo cáo đối soát chạy cùng API bán hàng. Mục tiêu giả định là báo cáo xong trong 90 giây, p95 của API dưới 250 ms. Đây là tiêu chí minh họa của dịch vụ.

1. **Đo trước.** Ghi số dòng, số job đồng thời, p95 API, số byte tạm, đỉnh RAM và thời gian báo cáo trong cùng cửa sổ tải.
2. **Thử hẹp.** Thử `SET LOCAL work_mem = '32MB'` trong transaction của một job trên lab. Đối chiếu sort với lần chạy `1MB`. Thử cả lúc có tải API.
3. **Đặt điều kiện dừng.** Nếu p95 vượt 250 ms trong hai cửa sổ 5 phút liên tiếp hoặc xuất hiện OOM, ngừng mở thêm job và trả cấu hình cũ. Có thể phải hủy job đang chạy theo quy trình.
4. **Xác nhận.** So sánh kết quả nghiệp vụ và các chỉ số với cùng tải, kiểm tra cả phiên mới. Lưu giá trị cũ, nguồn cấu hình, người chịu trách nhiệm và thời điểm đánh giá lại.

!!! tip "Khi dùng dịch vụ managed"
    Đối chiếu parameter group, phạm vi cluster hay instance và trạng thái chờ reboot của nhà cung cấp. Nếu cấu hình do Git hoặc operator quản lý, hoàn nguyên tại nguồn đó để lần đồng bộ sau không ghi đè.

## Câu hỏi phỏng vấn

??? question "Hai database cùng cluster có thể dùng work_mem khác nhau không?"
    Có. Mặc định có thể đặt theo database, role hoặc cặp role và database. Client cũng có thể đổi ngay khi mở phiên. Đo từ chính kết nối cần điều tra.

??? question "Vì sao báo cáo xong sớm hơn nhưng vẫn phải quay lui?"
    Mục tiêu gồm cả độ trễ của API và giới hạn tài nguyên. Tối ưu một job có thể làm các job đồng thời tranh RAM, CPU hoặc I/O và vi phạm cam kết dịch vụ.

## Liên quan

- [PostgreSQL – Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html) · [pg_settings](https://www.postgresql.org/docs/current/view-pg-settings.html)
- [Quy trình tối ưu truy vấn](../../../guide/performance/query-tuning.md)
