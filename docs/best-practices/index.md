# Best Practices

Nơi lưu trữ các quy trình PostgreSQL đã áp dụng và kiểm chứng trong dự án.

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

## Bài hiện có

- [Pagination với keyset](pagination.md)

## Lộ trình theo kết quả cần đạt
| Giai đoạn | Sản phẩm thực hành | Tiêu chí tự kiểm tra |
| --- | --- | --- |
| [SQL và cài đặt](learning-path/01-sql-and-setup/index.md) | Script dựng database lab | Tái tạo được cả ca ghi thành công và vi phạm constraint |
| [Tối ưu và đồng thời](learning-path/02-query-tuning-and-concurrency/index.md) | Hai plan và nhật ký hai phiên | Giải thích chênh lệch estimated rows và actual rows, nhận diện blocker |
| [Vận hành và backup](learning-path/03-operations-backup-and-security/index.md) | Biên bản restore | Đọc được đơn thử bằng role ứng dụng tại mốc yêu cầu |
| [HA và kiến trúc](learning-path/04-ha-scaling-and-internals/index.md) | Nhật ký đổi leader | Đo thời gian gián đoạn và đối chiếu ID giao dịch |

Khi so sánh hai phương án, giữ nguyên phiên bản, tập dữ liệu và mức đồng thời. Ghi cả lượt làm nóng và các lần chạy sau. Ví dụ nếu lần đầu đọc file từ đĩa còn lần sau chủ yếu đọc cache, chưa thể quy toàn bộ chênh lệch cho index mới.
