# USE, RED & Golden Signals

RED đo tốc độ yêu cầu, lỗi và thời lượng. USE xét mức sử dụng, bão hòa và lỗi của tài nguyên. Bốn tín hiệu vàng bổ sung góc nhìn saturation vào latency, traffic và errors.

## Thực hành SQL

```sql
SELECT clock_timestamp(), datname, xact_commit, xact_rollback, numbackends, deadlocks, stats_reset
FROM pg_stat_database
WHERE datname=current_database();
```

## Đọc kết quả

Chụp hai lần cách nhau 60 giây trong autocommit. Nếu commit tăng 540 và rollback tăng 60, tốc độ là 10 transaction mỗi giây, tỷ lệ rollback 10%. Ghép với p95 HTTP, hàng đợi pool và CPU để xác định điểm nghẽn.

## Tính tỷ lệ lỗi từ số đếm đúng tầng

Giả sử endpoint tạo đơn có hai instance trong cùng một phút. Instance A nhận 990 yêu cầu và 9 lỗi, B nhận 10 yêu cầu và 1 lỗi. Tính tỷ lệ chung trên tổng số yêu cầu thay vì lấy trung bình hai tỷ lệ.

```sql
WITH api(instance, requests, errors) AS (
    VALUES ('A',990,9), ('B',10,1)
)
SELECT sum(requests) AS traffic,
       round(100.0*sum(errors)/NULLIF(sum(requests),0),2) AS error_pct
FROM api;
```

Kết quả 1000 yêu cầu, lỗi 1%. Khi p95 tăng nhưng tỷ lệ lỗi chưa đổi, kiểm tra số request đang chờ kết nối, transaction giữ khóa và mức bão hòa CPU. Nếu hàng đợi tăng trong lúc CPU thấp, cần xác minh giới hạn pool và lock trước khi mở rộng máy.

Dùng histogram cùng định nghĩa bucket để tổng hợp latency giữa instance. Tách nhóm thành công và thất bại vì một lỗi trả về ngay có thể làm latency chung trông tốt hơn. So theo endpoint và phiên bản triển khai.

!!! warning "Lưu ý khi áp dụng"

    Rollback chủ động có thể hợp lệ. Loại khoảng đo có stats_reset thay đổi. Không suy ra p95 từ trung bình hoặc cộng các percentile giữa instance.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · USE, RED & Golden Signals](https://www.postgresql.org/docs/current/monitoring-stats.html)
