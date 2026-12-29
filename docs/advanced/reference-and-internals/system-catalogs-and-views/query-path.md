# Query Path

Parser nhận diện cấu trúc SQL, bước phân tích giải quyết kiểu và tên, rewriter mở rộng view, planner chọn kế hoạch và executor chạy các nút.

## Thực hành SQL

```sql
CREATE TEMP VIEW active_numbers AS SELECT n
FROM generate_series(1,100) n
WHERE n%2=0;
EXPLAIN (ANALYZE,VERBOSE,BUFFERS) SELECT count(*)
FROM active_numbers
WHERE n>90;
```

## Đọc kết quả

Đọc từ Function Scan lên Aggregate. Hai bộ lọc giữ lại 5 hàng. Aggregate trả 1 hàng chứa số đếm. Xem Filter để hiểu vì sao tên view có thể biến mất khỏi plan.

## So sánh số hàng đầu vào và đầu ra

Giữ nguyên view và bỏ hàm tổng hợp để quan sát chính các hàng đi qua bộ lọc.

```sql
SELECT n
FROM active_numbers
WHERE n>90
ORDER BY n;
```

Kết quả là 92, 94, 96, 98 và 100. Nếu thấy Rows Removed by Filter bằng 95 ở Function Scan, số đó phản ánh cả điều kiện của view lẫn điều kiện bên ngoài. Với loops lớn hơn 1 cần đọc số trung bình mỗi vòng.

!!! warning "Lưu ý khi áp dụng"

    EXPLAIN ANALYZE thực thi truy vấn. Với lệnh ghi hãy dùng EXPLAIN thường khi chỉ muốn xem dự đoán. ROLLBACK không hoàn tác mọi tác dụng ngoài transaction.

## Liên quan

- [Internals Overview, System Catalogs & Views](index.md)
- [PostgreSQL Manual · Query Path](https://www.postgresql.org/docs/current/query-path.html)
