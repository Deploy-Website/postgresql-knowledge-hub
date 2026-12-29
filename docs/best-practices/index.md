# Best Practices

Các hướng dẫn chọn kiến trúc, thử nghiệm và vận hành PostgreSQL. Mỗi bài nêu điều kiện áp dụng và cách kiểm tra kết quả trước khi đưa vào production.

## Bài theo tình huống

- [Chọn và vận hành database cho ứng dụng web trên AWS](chon-database-cho-ung-dung-web-tren-aws.md) hướng dẫn chọn giữa RDS, Aurora và DynamoDB cho website bán hàng, triển khai RDS PostgreSQL Multi-AZ, đặt cảnh báo và diễn tập khôi phục đơn hàng.
- [Pagination với keyset](pagination.md) minh họa cách đọc trang tiếp theo khi các bản ghi có cùng thời điểm tạo.
- [Xử lý bẫy idle in transaction](issues/xu-ly-bay-idle-in-transaction.md) giúp tìm phiên giữ transaction mở và sửa cách sử dụng kết nối trong ứng dụng.

## Mẫu ghi chép tình huống

```text
Vấn đề:
Bối cảnh / Phiên bản:
Cách tái hiện:
Dữ liệu đo ban đầu:
Giải pháp:
Kết quả đo lại:
Rủi ro / Giới hạn:
Nguồn tham khảo:
```

## Lộ trình theo kết quả cần đạt
| Giai đoạn | Sản phẩm thực hành | Tiêu chí tự kiểm tra |
| --- | --- | --- |
| [SQL và cài đặt](learning-path/01-sql-and-setup/index.md) | Script dựng database lab | Tái tạo được cả ca ghi thành công và vi phạm constraint |
| [Tối ưu và đồng thời](learning-path/02-query-tuning-and-concurrency/index.md) | Hai plan và nhật ký hai phiên | Giải thích chênh lệch estimated rows và actual rows, nhận diện blocker |
| [Vận hành và backup](learning-path/03-operations-backup-and-security/index.md) | Biên bản restore | Đọc được đơn thử bằng role ứng dụng tại mốc yêu cầu |
| [HA và kiến trúc](learning-path/04-ha-scaling-and-internals/index.md) | Nhật ký đổi leader | Đo thời gian gián đoạn và đối chiếu ID giao dịch |

Khi so sánh hai phương án, giữ nguyên phiên bản, tập dữ liệu và mức đồng thời. Ghi cả lượt làm nóng và các lần chạy sau. Ví dụ nếu lần đầu đọc file từ đĩa còn lần sau chủ yếu đọc cache, chưa thể quy toàn bộ chênh lệch cho index mới.
