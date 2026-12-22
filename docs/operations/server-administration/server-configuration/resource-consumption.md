# Resource Consumption

Báo cáo sắp xếp 100.000 dòng ghi file tạm. Bạn muốn biết tăng `work_mem` có loại bỏ spill không và bao nhiêu job có thể chạy cùng lúc trước khi đụng giới hạn bộ nhớ.

## Xác định vùng bộ nhớ

| Tham số | Phạm vi cần tính | Dấu hiệu liên quan |
| --- | --- | --- |
| `shared_buffers` | Dùng chung toàn instance, thay đổi cần restart | Phân bổ RAM giữa PostgreSQL, OS cache và tiến trình khác |
| `work_mem` | Ngân sách cơ sở cho từng phép toán như sort | `external merge`, temp blocks |
| `hash_mem_multiplier` | Nhân với `work_mem` cho phép toán hash | `Batches` lớn hơn 1 trong Hash Join |
| `maintenance_work_mem` | Tác vụ như tạo index, VACUUM | Nhiều lệnh bảo trì đồng thời |
| `autovacuum_work_mem` | Mỗi autovacuum worker, `-1` dùng `maintenance_work_mem` | Đỉnh bộ nhớ trùng đợt bảo trì |

`work_mem` không được cấp phát toàn bộ ngay khi kết nối. Một statement có thể có nhiều phép toán cùng tồn tại. Với parallel query, cần xem những phần nào chạy riêng ở mỗi worker, phần nào chia sẻ và leader có tham gia hay không.

## Thực hành — Giữ nguyên SQL, đổi ngân sách sort

Chạy trong một phiên lab mới. Bảng tạm giúp tách buffer chứa dữ liệu bảng khỏi temp I/O của sort. `EXPLAIN ANALYZE` thực thi truy vấn mà không truyền 100.000 dòng về giao diện.

```sql
BEGIN;
CREATE TEMP TABLE ops_sort AS
SELECT i, md5(i::text) AS code FROM generate_series(1, 100000) AS g(i);
ANALYZE ops_sort;
SET LOCAL work_mem = '1MB';
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT i, code FROM ops_sort ORDER BY code;
SET LOCAL work_mem = '32MB';
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)
SELECT i, code FROM ops_sort ORDER BY code;
ROLLBACK;
```

Kết quả một lần chạy PostgreSQL 16.15 trên Windows, block 8 KiB.

| `work_mem` | Sort Method | Dung lượng node báo | Temp read / written (block) |
| --- | --- | ---: | ---: |
| 1 MB | external merge | Disk 4.632 kB | 1.154 / 1.162 |
| 32 MB | quicksort | Memory 9.323 kB | 0 / 0 |

Hai kế hoạch đều quét 100.000 dòng, `local hit=896`. Ở lần đầu, `1.162 × 8 = 9.296 KiB` là lượng ghi tính theo block, khác kích thước vùng đĩa của sort vì có thể ghi qua nhiều lượt. Khi nằm trong RAM, biểu diễn tuple và cấu trúc sort cũng tốn chỗ. Đừng lấy `Disk` làm giá trị `work_mem` cần đặt.

## Từ một job tới tải đồng thời

Giả định 8 job, mỗi job có 2 sort và 1 hash cùng hoạt động, không có parallel worker. Với `work_mem = 32MB`, `hash_mem_multiplier = 2`, ngân sách mô hình là `8 × (2 × 32 + 1 × 64) = 1.024 MiB`. Đây là ước tính cho các toán tử giả định, chưa kể bộ nhớ backend, cache, bảo trì và phần cấp phát khác.

Xem số liệu database ở hai thời điểm bằng hai transaction riêng.

```sql
SELECT clock_timestamp(), datname, temp_files, temp_bytes, stats_reset
FROM pg_stat_database WHERE datname = current_database();
```

Nếu `stats_reset` không đổi, tính chênh lệch `temp_bytes` theo khoảng thời gian. Counter cộng các phiên trong database và cập nhật có độ trễ. Dùng plan hoặc log file tạm theo PID để quy về một job.

### Quyết định triển khai

- Nếu chỉ cần 20 dòng đầu, thử index hỗ trợ `ORDER BY ... LIMIT` và so chi phí ghi duy trì index.
- Nếu phải xuất toàn bộ, thử `SET LOCAL` cho job và giới hạn số job đồng thời. Tăng dần concurrency, theo dõi RAM của cgroup, temp I/O, p95 API. Nếu vi phạm ngưỡng dịch vụ, giảm concurrency hoặc trở về mức cũ.
- `temp_file_limit` có thể chặn một process ghi file tạm vượt mức và làm truy vấn lỗi. Giới hạn áp dụng theo process, không bao gồm bảng tạm tạo tường minh. Kiểm tra cách job xử lý lỗi trước.

## Câu hỏi phỏng vấn

??? question "Có thể nhân max_connections với work_mem để ra RAM tối đa không?"
    Không. Kết nối idle có thể chưa dùng sort. Một query có thể dùng nhiều sort, hash và worker. Lập ngân sách theo tải đồng thời và xác minh bằng đỉnh bộ nhớ đo được.

??? question "Không còn spill thì có nên nâng work_mem toàn cluster?"
    Kết quả chỉ chứng minh sort cụ thể đã nằm trong RAM. Thử tải hỗn hợp và giới hạn thay đổi ở job có lợi ích. Một sort vừa RAM vẫn có thể tiêu tốn CPU hoặc đọc quá nhiều dòng.

## Liên quan

- [Resource Consumption](https://www.postgresql.org/docs/16/runtime-config-resource.html) · [EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Giới hạn cgroup](../installation-and-server-setup/managing-kernel-resources.md) · [Visualizing Execution Plans](../../../guide/performance/performance-and-parallel-query/visualizing-execution-plans.md)
