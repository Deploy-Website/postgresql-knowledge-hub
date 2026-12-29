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

!!! warning "Lưu ý khi áp dụng"

    Rollback chủ động có thể hợp lệ. Loại khoảng đo có stats_reset thay đổi. Không suy ra p95 từ trung bình hoặc cộng các percentile giữa instance.

## Liên quan

- [Monitoring Database Activity](index.md)
- [PostgreSQL Manual · USE, RED & Golden Signals](https://www.postgresql.org/docs/current/monitoring-stats.html)
