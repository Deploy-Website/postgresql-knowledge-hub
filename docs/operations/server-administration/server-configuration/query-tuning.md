# Query Tuning

Một API dùng prepared statement để tính số liệu theo tenant. Tenant lớn chiếm 99% bảng, phần còn lại mỗi tenant một dòng. Cùng SQL, cùng index, tại sao đổi tham số lại làm thay đổi kế hoạch phù hợp?

## Generic plan và custom plan

Custom plan dùng giá trị tham số ở lần thực thi để lập kế hoạch. Generic plan tiết kiệm công lập lại kế hoạch nhưng không biết giá trị cụ thể. Với `plan_cache_mode = auto` trên PostgreSQL 16, prepared statement có tham số thường dùng custom plan trong 5 lượt đầu rồi so chi phí ước tính trung bình với generic plan. Không có quy tắc bắt buộc lượt thứ 6 phải dùng generic.

## Lab — So cùng tham số ở hai chế độ

Chạy một lần trong psql mới. Bảng tạm loại bỏ ảnh hưởng của parallel scan. Cột `payload` buộc phép tổng hợp cần dữ liệu ngoài index. Chế độ ép plan chỉ phục vụ đối chứng trong transaction.

```sql
BEGIN;
CREATE TEMP TABLE ops_orders AS
SELECT i AS id, CASE WHEN i <= 99000 THEN 1 ELSE i END AS tenant,
       repeat('x', 80) AS payload
FROM generate_series(1, 100000) AS g(i);
CREATE INDEX ON ops_orders (tenant);
ANALYZE ops_orders;
PREPARE ops_lookup(int) AS
SELECT sum(length(payload)) FROM ops_orders WHERE tenant = $1;
SET LOCAL plan_cache_mode = force_generic_plan;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE ops_lookup(1);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE ops_lookup(99999);
SET LOCAL plan_cache_mode = force_custom_plan;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE ops_lookup(1);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) EXECUTE ops_lookup(99999);
DEALLOCATE ops_lookup;
ROLLBACK;
```

### Đọc node scan, bỏ qua một dòng của Aggregate

| Chế độ | Tenant | Scan | Ước lượng | Thực tế | Local hit + read |
| --- | ---: | --- | ---: | ---: | ---: |
| Generic | 1 | Index Scan | 333 | 99.000 | 1.609 |
| Generic | 99999 | Index Scan | 333 | 1 | 3 |
| Custom | 1 | Seq Scan | 99.010 | 99.000 | 1.600 |
| Custom | 99999 | Index Scan | 3 | 1 | 3 |

Trong lần đo 16.15, điều kiện generic hiện `tenant = $1`. Với tenant 1, scan thực tế trả số dòng gấp khoảng 297 lần ước lượng. Custom plan thấy giá trị phổ biến và quét bảng, loại 1.000 dòng. `ANALYZE` lấy mẫu nên con số và loại scan có thể đổi.

Chênh lệch 9 buffer ở tenant 1 chưa chứng minh lợi ích độ trễ đủ bù chi phí lập plan. Với truy vấn join, sai lệch từ scan có thể làm tăng số vòng lặp ở node cha. Đo trên SQL đầy đủ trước khi thay đổi ứng dụng.

## Chẩn đoán trong ứng dụng

Trong **chính backend** đang giữ prepared statement, trước khi `DEALLOCATE`, có thể xem bộ đếm sau. Ở một kết nối quản trị độc lập bạn sẽ không thấy statement của ứng dụng.

```sql
SELECT name, parameter_types, generic_plans, custom_plans
FROM pg_prepared_statements ORDER BY prepare_time;
```

1. Kiểm tra driver có dùng server-side prepare, ngưỡng prepare, kiểu tham số và pool mode. Ngưỡng của driver và quyết định của server là hai bước khác nhau.
2. Thu thập dải tham số phổ biến, hiếm và rỗng đã ẩn dữ liệu nhạy cảm. Kiểm tra `pg_stats`, độ mới thống kê và kiểu dữ liệu trước khi thử ép plan.
3. Lặp xen kẽ hai chế độ với cùng tham số, so tổng planning và execution, số buffer, kết quả và p95 theo tenant. Chạy thêm chuỗi truy vấn đại diện với `auto` để xác minh lỗi thực sự xảy ra.
4. Nếu custom có lợi rõ ràng, thử trong transaction của riêng tác vụ, kiểm tra CPU planning khi tăng concurrency. Bỏ `SET LOCAL` để quay lại chính sách mặc định.

!!! warning "Tham số planner có phạm vi rộng"
    `effective_cache_size` là ước lượng cache khả dụng cho planner, không cấp phát RAM. `random_page_cost` thay đổi so sánh chi phí của nhiều truy vấn. Không sửa toàn instance hoặc tắt `enable_seqscan` chỉ vì một tenant.

## Câu hỏi phỏng vấn

??? question "Copy SQL và thay $1 bằng literal trong psql có tái hiện được lỗi không?"
    Có thể bỏ mất generic plan, kiểu bind và trạng thái session. Dùng `PREPARE` với kiểu tương ứng, `EXPLAIN EXECUTE` rồi kiểm tra điều kiện hiển thị ở node scan.

??? question "Có index mà planner chọn Seq Scan cho tenant 1 là sai?"
    Truy vấn cần payload của 99% dòng. Quét bảng có thể tránh đọc thêm index. Đo lượng dữ liệu cần truy cập và chi phí toàn kế hoạch cho từng nhóm tham số.

## Liên quan

- [PREPARE](https://www.postgresql.org/docs/16/sql-prepare.html) · [Query Planning](https://www.postgresql.org/docs/current/runtime-config-query.html) · [pg_prepared_statements](https://www.postgresql.org/docs/current/view-pg-prepared-statements.html)
- [Statistics Used by the Planner](../../../guide/performance/performance-and-parallel-query/statistics-used-by-the-planner.md) · [Using EXPLAIN](../../../guide/performance/explain.md)
