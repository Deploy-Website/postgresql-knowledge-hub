# Troubleshooting

Các playbook dưới đây ưu tiên **thu thập chứng cứ trước**, không thao tác phá hủy session hoặc dữ liệu khi chưa xác định nguyên nhân.

- [Không thể kết nối PostgreSQL](connections.md)
- [Query bị block / lock](locking.md)

## Thu hẹp phạm vi trong lần kiểm tra đầu

| Triệu chứng | Kiểm tra | Quyết định tiếp theo |
| --- | --- | --- |
| Connection refused | Host, cổng và trạng thái listener | Thử từ cùng môi trường mạng với ứng dụng |
| Đã đăng nhập nhưng request treo | PID, wait_event_type và transaction | Tra blocker nếu đang chờ Lock |
| SELECT trả dữ liệu cũ | Địa chỉ backend và trạng thái recovery | So replay với mốc ghi trên [primary](../operations/server-administration/replication-and-high-availability/streaming-replication.md) |
| Dung lượng giảm liên tục | Dung lượng từng volume, WAL, index và log | Xem [bảo trì định kỳ](../operations/server-administration/routine-database-maintenance/index.md) |

Ghi thời điểm kèm múi giờ, phiên bản ứng dụng, database, mã lỗi SQLSTATE nếu có và thao tác cuối thành công. Sau xử lý, thử lại từ cùng client và đối chiếu tỷ lệ lỗi trong khoảng tải tương đương. Xóa tham số nhạy cảm trước khi chia sẻ log.

## Ví dụ bàn giao một ca trực

Ghi nhận sự cố theo thứ tự thời gian để người tiếp nhận tái tạo được phép đo.

| Mốc minh họa | Bằng chứng | Quyết định |
| --- | --- | --- |
| 09 giờ 12 | API tạo đơn timeout, kiểm tra đăng nhập thành công từ máy ứng dụng | Chuyển sang kiểm tra transaction thay vì đổi HBA |
| 09 giờ 13 | 12 phiên chờ Lock, cùng một blocker idle in transaction | Xác nhận chủ phiên và transaction với nhóm ứng dụng |
| 09 giờ 15 | Ứng dụng rollback transaction dở, không còn blocker | Gửi đơn thử có mã chống trùng rồi đối chiếu dữ liệu |

Ghi riêng biện pháp giảm tác động và việc ngăn tái diễn. Trong ví dụ này, cần tìm nhánh xử lý lỗi đã trả connection về pool khi transaction còn mở.
