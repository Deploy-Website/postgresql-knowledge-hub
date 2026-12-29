# Planner Statistics

Planner dùng thống kê mẫu để ước lượng số hàng. Hai điều kiện tương quan có thể khiến ước lượng sai ngay cả sau ANALYZE.

## Thực hành SQL

```sql
CREATE TEMP TABLE sales AS SELECT n%100 AS city, n%10 AS zone
FROM generate_series(1,10000) n;
ANALYZE sales;
EXPLAIN SELECT *
FROM sales
WHERE city=12 AND zone=2;
CREATE STATISTICS pg_temp.sales_dep (dependencies) ON city,zone
FROM sales;
ANALYZE sales;
EXPLAIN (ANALYZE,BUFFERS) SELECT *
FROM sales
WHERE city=12 AND zone=2;
```

## Đọc kết quả

Trên PostgreSQL 16.15, lần đầu plan hiển thị `rows=10`. Sau khi tạo thống kê, plan hiển thị `rows=100` và `actual rows=100` ở Seq Scan.

Nếu giả định độc lập, 10000 × 1% × 10% cho 10 hàng. Thực tế mọi dòng city=12 đều có zone=2 nên có 100 hàng. So sánh rows ở nút scan với actual rows.

## Kiểm tra thống kê đã thu thập

Trong cùng phiên, xem mức phụ thuộc mà ANALYZE ghi nhận. Đọc cả danh sách cột để đối chiếu với số thứ tự thuộc tính bên trong dependencies.

```sql
SELECT attnames, kinds, dependencies
FROM pg_stats_ext
WHERE statistics_name='sales_dep';
```

Vì city xác định zone nên chiều từ city tới zone có hệ số 1. Chiều ngược lại không xác định duy nhất city. Thử bỏ thống kê trên bảng lab và so lại plan để tách ảnh hưởng của ANALYZE.

## Kiểm tra giới hạn của dependencies

Quay lại dữ liệu city và zone. Nếu city là 12, zone bắt buộc là 2. Hãy thử một cặp giá trị không thể đồng thời đúng để hiểu điều gì thống kê phụ thuộc không biểu diễn.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM sales WHERE city=12 AND zone=3;
```

Kết quả thật là 0. Dependencies mô tả mức độ phụ thuộc, nhưng không lưu đầy đủ ánh xạ giá trị để chứng minh cặp điều kiện này mâu thuẫn. Vì vậy ước lượng có thể vẫn lớn hơn 0.

Trong phiên lab, thử thêm thống kê MCV trên cặp cột, ANALYZE và so plan. Tập trung vào thay đổi của join hoặc đường truy cập trên truy vấn đại diện, thay vì chỉ tối ưu sai số ở bảng nhỏ.

!!! warning "Lưu ý khi áp dụng"

    Dependencies hữu ích cho các phép so sánh bằng với hằng tương thích. Đừng suy rộng sang mọi phép nối hoặc khoảng. CREATE STATISTICS cần ANALYZE để thu thập mẫu.

## Liên quan

- [Storage, Index Internals & Planner Statistics](index.md)
- [PostgreSQL Manual · Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
