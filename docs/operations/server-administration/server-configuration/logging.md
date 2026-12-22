# Logging

API báo mất 2 giây để hoàn tất một yêu cầu, nhưng không có slow query tương ứng. Hãy tạo một dấu vết có kiểm soát, lần theo PID từ phiên tới log và xác định phần thời gian PostgreSQL thực sự quan sát được.

## Xác định nơi nhận log

```sql
SELECT name, current_setting(name) AS value, context, source
FROM pg_settings
WHERE name IN ('log_destination', 'logging_collector', 'log_directory',
               'log_line_prefix', 'log_min_duration_statement',
               'log_min_duration_sample', 'log_statement_sample_rate',
               'log_statement', 'log_lock_waits', 'deadlock_timeout');
SELECT pg_current_logfile();
```

`pg_current_logfile()` có thể trả `NULL` nếu collector tắt hoặc không có đích file phù hợp. Với `pg_ctl -l` của lab, stderr được chuyển vào `server.log`. Với systemd, container hoặc dịch vụ managed, xác định journal, stdout/stderr hay dịch vụ log tập trung của đúng instance.

## Lab — Tìm câu lệnh chạy quá 50 ms

Dùng superuser lab. Đổi ngưỡng cho transaction hiện tại để tránh ghi thêm SQL của ứng dụng khác. Ghi lại PID trước khi rời phiên.

```sql
BEGIN;
SET LOCAL application_name = 'ops-log-probe';
SET LOCAL log_min_duration_statement = '50ms';
SELECT pg_backend_pid(), pg_sleep(0.12) /* ops_log_120ms */;
ROLLBACK;
```

Tìm marker trong terminal đã khởi động cluster. Nếu đã đổi sang collector, tra đúng file theo truy vấn đầu.

=== "Bash"

    ```bash
    grep -F 'ops_log_120ms' "$LAB/server.log" | tail -n 3
    ```

=== "PowerShell"

    ```powershell
    Select-String -LiteralPath "$LAB\server.log" -SimpleMatch 'ops_log_120ms' | Select-Object -Last 3
    ```

Một lần chạy trên PostgreSQL 16.15 ghi được dòng sau, đã lược timestamp.

```text
[17468] LOG:  duration: 133.643 ms  statement: SELECT pg_backend_pid(), pg_sleep(0.12) /* ops_log_120ms */;
```

`pg_sleep` yêu cầu chờ 120 ms, scheduler có thể cho chạy lại muộn hơn. Thời lượng log bao gồm thời gian chờ. Rollback khôi phục tham số và không xóa dòng đã ghi.

## Thiết kế log điều tra với chi phí có giới hạn

Ví dụ dưới đây là kịch bản đánh giá trên staging cho dịch vụ cần thu đủ câu từ 1 giây và chỉ lấy mẫu nhóm từ 200 ms đến dưới 1 giây. Xác minh quyền truy cập và dữ liệu ghi ra trước khi triển khai.

```ini
log_line_prefix = '%m [%p] %c %u@%d %a '
log_min_duration_statement = '1s'
log_min_duration_sample = '200ms'
log_statement_sample_rate = 0.05
log_lock_waits = on
```

- `%p` là PID, `%c` nhận diện phiên, `%a` là application name. Gắn tên dịch vụ ổn định, không đưa token hay email vào tên. CSV và JSON có trường cấu trúc riêng.
- Ngưỡng 1 giây được ghi đủ theo `log_min_duration_statement`. Trong nhóm chỉ thuộc diện lấy mẫu, 10.000 câu đủ điều kiện cho kỳ vọng khoảng 500 câu được chọn. Số thật dao động và còn tùy các cơ chế log khác.
- `log_lock_waits` ghi chờ khóa vượt `deadlock_timeout`. Đây không phải ngưỡng hủy truy vấn. Với extended query protocol, các bước Parse, Bind và Execute có thể được ghi thời lượng riêng.

### Nếu request 2 giây nhưng SQL chỉ 80 ms

Ghép mốc thời gian của trace với phiên, kiểm tra queue ở pool, số round trip và thời gian nhận kết quả. Ví dụ 20 câu nối tiếp, mỗi câu 80 ms đã mất 1,6 giây, không câu nào vượt 200 ms. Nếu nghi lock, lấy ảnh chụp [phiên đang chờ](connections.md) khi sự cố còn diễn ra.

!!! danger "Log có thể chứa dữ liệu khách hàng"
    Literal trong SQL, bind parameter và câu lệnh lỗi có thể làm lộ dữ liệu. Kiểm tra `log_parameter_max_length`, `log_parameter_max_length_on_error` và `log_min_error_statement`. Giới hạn bind không che literal có sẵn trong SQL. Đo byte log mỗi phút, hàng đợi chuyển log và dung lượng trống. Đặt thời hạn thu thập, chính sách giữ file và phương án trả lại cấu hình ban đầu.

## Câu hỏi phỏng vấn

??? question "Đặt log_min_duration_statement bằng 0 để tìm lỗi trong giờ cao điểm có rủi ro gì?"
    Ghi mọi statement hoàn tất có thể làm đầy đĩa, tăng chi phí xử lý và thu dữ liệu nhạy cảm. Ưu tiên giới hạn phiên, ngưỡng hoặc lấy mẫu có thời hạn và xác minh đầu ra.

??? question "Log có duration cao có chứng minh thiếu CPU?"
    Ví dụ sleep tạo duration cao khi backend chờ. Đối chiếu wait event, blocker, CPU theo PID và I/O trong cùng khoảng thời gian.

## Liên quan

- [PostgreSQL – Error Reporting and Logging](https://www.postgresql.org/docs/16/runtime-config-logging.html) · [Log file maintenance](https://www.postgresql.org/docs/current/logfile-maintenance.html)
- [Kiểm tra cấu hình hiệu lực](setting-parameters.md) · [Chẩn đoán kết nối](connections.md)
