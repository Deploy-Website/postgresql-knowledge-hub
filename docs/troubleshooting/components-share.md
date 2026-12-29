# Viết bài xử lý sự cố bằng Material for MkDocs

Một bài xử lý sự cố cần giúp người trực phân biệt triệu chứng, bằng chứng và bước can thiệp. Dùng ví dụ truy vấn bị chặn để thực hành cách trình bày.

## Hiển thị lệnh theo môi trường

Dùng tab khi cùng một phép kiểm tra có hai cách chạy. Thụt nội dung mỗi tab bốn khoảng trắng và đặt một dòng trống trước khối mã.

=== "SQL trong phiên hiện tại"

    ```sql
    SELECT pid, pg_blocking_pids(pid) AS blockers
    FROM pg_stat_activity
    WHERE wait_event_type = 'Lock'
      AND datname = current_database();
    ```

=== "Shell với psql"

    ```bash
    psql -X -d appdb -c "SELECT pid, pg_blocking_pids(pid) AS blockers FROM pg_stat_activity WHERE wait_event_type='Lock' AND datname=current_database()"
    ```

## Gắn bằng chứng với hành động

| Quan sát | Bước tiếp theo |
| --- | --- |
| Không có dòng | Kiểm tra đúng database và lấy mẫu lại trong lúc lỗi xảy ra |
| Một PID trong blockers | Tra transaction của PID đó bằng pg_stat_activity |
| Cùng PID xuất hiện ở nhiều dòng | Tìm phiên gốc trước khi xử lý từng truy vấn chờ |

!!! warning "Trước khi ngắt phiên"

    Kiểm tra chủ sở hữu, thời điểm bắt đầu giao dịch và tác động rollback. PID có thể đã được cấp lại kể từ lần lấy mẫu.

??? example "Cú pháp tạo cảnh báo"

    ```markdown
    !!! warning "Trước khi ngắt phiên"

        Đối chiếu PID và backend_start với mẫu ban đầu.
    ```

## Kiểm tra trước khi đăng

Mở trang đã build, chuyển cả hai tab và thử sao chép lệnh. Không đưa mật khẩu, địa chỉ nội bộ hay dữ liệu khách hàng thật vào ví dụ.

## Liên quan

- [Truy vấn chờ lock](locking.md)
- [Material for MkDocs · Content tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/)
- [Material for MkDocs · Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)
