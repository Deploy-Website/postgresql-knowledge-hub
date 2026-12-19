# Date/Time Types

Ngày giao dự kiến, giờ mở cửa và thời điểm thanh toán có ý nghĩa khác nhau. Trước khi chọn kiểu, hãy xác định dữ liệu có cần chỉ đến cùng một thời điểm cho mọi người dùng hay không.

## Chọn kiểu thời gian

| Kiểu | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `date` | Ngày theo lịch | Ngày giao dự kiến |
| `time` | Giờ trong ngày, không kèm ngày hay múi giờ | Giờ mở cửa tại địa phương |
| `timestamp` | Ngày giờ không kèm múi giờ | Lịch hẹn theo giờ địa phương, lưu riêng vùng giờ |
| `timestamptz` | Thời điểm tuyệt đối, hiển thị theo `TimeZone` của phiên | Lúc thanh toán thành công |
| `interval` | Khoảng thời gian gồm tháng, ngày và phần thời gian | Thời hạn 30 phút |

`timestamp` là cách viết ngắn của `timestamp without time zone`. `timestamptz` là `timestamp with time zone`. PostgreSQL quy đổi giá trị thứ hai về UTC và không giữ lại tên vùng hoặc độ lệch gốc. Nếu cần tái hiện múi giờ cửa hàng, lưu thêm tên như `Asia/Ho_Chi_Minh`.

## Ví dụ hai chiều của AT TIME ZONE

```sql
BEGIN;
SET LOCAL TIME ZONE 'UTC';
SET LOCAL DateStyle = 'ISO, YMD';

SELECT TIMESTAMP '2026-04-01 00:30:00'
           AT TIME ZONE 'Asia/Ho_Chi_Minh' AS instant,
       TIMESTAMPTZ '2026-03-31 17:30:00+00'
           AT TIME ZONE 'Asia/Ho_Chi_Minh' AS local_clock;
```

- Với đầu vào `timestamp`, PostgreSQL hiểu 00:30 theo giờ Việt Nam và trả thời điểm `2026-03-31 17:30:00+00` trong phiên UTC.
- Với đầu vào `timestamptz`, PostgreSQL hiển thị thời điểm đó theo giờ Việt Nam dưới dạng `timestamp` là `2026-04-01 00:30:00`.

!!! warning "Khi nhận dữ liệu từ API"
    Literal `TIMESTAMP '2026-04-01 00:30:00+07'` bỏ qua phần `+07`. Dùng `TIMESTAMPTZ` nếu cần đọc độ lệch. Khi chuỗi đầu vào không có múi giờ, chuyển sang `timestamptz` sẽ dựa vào `TimeZone` hiện hành của phiên.

## Báo cáo theo ngày tại Việt Nam

Cửa hàng cần các giao dịch trong ngày 01/04 theo giờ Việt Nam. Chuyển hai mốc nửa đêm địa phương thành thời điểm rồi lọc theo khoảng đóng bên trái và mở bên phải.

```sql
CREATE TEMP TABLE payments (id integer PRIMARY KEY, paid_at timestamptz NOT NULL);
INSERT INTO payments VALUES
    (1, '2026-03-31 16:59:59+00'),
    (2, '2026-03-31 17:00:00+00'),
    (3, '2026-04-01 16:59:59.999999+00'),
    (4, '2026-04-01 17:00:00+00');

SELECT id, paid_at AT TIME ZONE 'Asia/Ho_Chi_Minh' AS local_time
FROM payments
WHERE paid_at >= (TIMESTAMP '2026-04-01' AT TIME ZONE 'Asia/Ho_Chi_Minh')
  AND paid_at <  (TIMESTAMP '2026-04-02' AT TIME ZONE 'Asia/Ho_Chi_Minh')
ORDER BY id;
```

Chỉ giao dịch 2 và 3 thuộc ngày báo cáo. Dùng `BETWEEN` với hai mốc nửa đêm sẽ lấy cả giao dịch 4. Ép `paid_at::date` trong phiên UTC lại phân ngày theo UTC. So sánh trực tiếp trên `paid_at` cũng cho phép planner cân nhắc B-tree index trên cột này.

## Một ngày có luôn bằng 24 giờ?

```sql
SET LOCAL TIME ZONE 'America/New_York';
WITH t AS (SELECT TIMESTAMPTZ '2026-03-07 12:00:00-05' AS start_at)
SELECT start_at + interval '1 day' AS next_local_day,
       start_at + interval '24 hours' AS elapsed_24h
FROM t;
ROLLBACK;
```

Tại New York, ngày 08/03/2026 chuyển sang giờ mùa hè. Kết quả lần lượt là 12:00 và 13:00 ngày 08/03 với độ lệch −04. Dùng ngày lịch cho lịch hẹn cùng giờ địa phương, dùng số giờ cho thời lượng thực trôi qua.

## Liên quan

- [Table Partitioning](../data-definition/table-partitioning.md)
- [PostgreSQL – Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html) · [Date/Time Functions](https://www.postgresql.org/docs/current/functions-datetime.html)
