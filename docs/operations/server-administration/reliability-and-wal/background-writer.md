# Background Writer

Background writer chủ động ghi dirty buffer để backend có thể tái sử dụng buffer sạch. Checkpointer có trách nhiệm riêng về mốc phục hồi nên hai tiến trình có thể cùng gây I/O.

## Thực hành SQL

```sql
SELECT buffers_clean, maxwritten_clean, buffers_alloc, stats_reset
FROM pg_stat_bgwriter;
SHOW bgwriter_delay;
SHOW bgwriter_lru_maxpages;
```

## Đọc kết quả

So delta trong cửa sổ tải cố định. maxwritten_clean tăng cho thấy có vòng ghi dừng vì đạt giới hạn. Trên PostgreSQL 16 trở lên đối chiếu pg_stat_io theo backend_type và context để biết client backend có đang ghi.

## Tách tiến trình ghi trên PostgreSQL 16

Chụp hai mẫu cách nhau một phút. Với mỗi cặp backend_type và context, lấy chênh lệch writes và evictions khi stats_reset không đổi.

```sql
SELECT backend_type, context, writes, evictions, stats_reset
FROM pg_stat_io
WHERE object='relation'
ORDER BY 1,2;
```

Giá trị NULL cho biết tổ hợp không áp dụng. Khi client backend phải ghi trong context normal đúng lúc p95 tăng, kiểm tra sức ép bộ đệm và I/O trước khi thay đổi tốc độ background writer.

!!! warning "Lưu ý khi áp dụng"

    Tăng giới hạn có thể ghi lại cùng trang nhiều lần. Đo cả tổng ghi, p95 truy vấn và độ trễ thiết bị. Từ PostgreSQL 17 xem thống kê checkpoint riêng ở pg_stat_checkpointer.

## Liên quan

- [Reliability and the Write-Ahead Log](index.md)
- [PostgreSQL Manual · Background Writer](https://www.postgresql.org/docs/current/runtime-config-resource.html)
