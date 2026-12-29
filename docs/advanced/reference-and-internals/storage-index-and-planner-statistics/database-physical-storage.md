# Database Physical Storage

Một bảng gồm heap, có thể kèm TOAST lưu giá trị lớn và các index độc lập. Tách từng phần khi điều tra dung lượng tăng sau khi thêm cột JSON.

## Thực hành SQL

```sql
SELECT pg_relation_filepath('pg_class'), pg_relation_size('pg_class') AS heap, pg_table_size('pg_class') AS with_aux, pg_indexes_size('pg_class') AS indexes, pg_total_relation_size('pg_class') AS total;
```

## Đọc kết quả

total gồm with_aux và indexes. Hiệu giữa with_aux và heap gồm các fork phụ và TOAST nếu có. Thay pg_class bằng tên đầy đủ của bảng đích và chụp hai mẫu quanh lần nạp dữ liệu.

## Đo ảnh hưởng của cột lớn

Nạp 100 hàng, mỗi hàng ghép 300 giá trị băm thành chuỗi. Dữ liệu này giúp quan sát TOAST rõ hơn một chuỗi lặp cùng ký tự rất dễ nén.

```sql
CREATE TEMP TABLE payloads AS SELECT i, string_agg(md5(j::text),'') AS body
FROM generate_series(1,100) i CROSS
JOIN generate_series(1,300) j
GROUP BY i;
SELECT pg_relation_size('payloads'), pg_total_relation_size('payloads');
```

Nếu tổng lớn hơn heap, kiểm tra thêm reltoastrelid trong pg_class. Khi API chỉ hiển thị danh sách, thử chọn riêng i để tránh truyền cả body qua mạng.

## Đo kích thước từng thành phần

Sau khi tạo payloads, tìm đúng quan hệ TOAST qua catalog thay vì tự đoán tên file. Câu sau gồm cả kích thước index phục vụ truy cập dữ liệu TOAST.

```sql
SELECT c.oid::regclass AS heap, c.reltoastrelid::regclass AS toast,
       pg_relation_size(c.oid) AS heap_bytes,
       pg_total_relation_size(c.reltoastrelid) AS toast_bytes
FROM pg_class c WHERE c.oid='payloads'::regclass;
```

Ghi hai số đo trước và sau khi UPDATE body trong bảng thử. Tăng dung lượng sau UPDATE có thể do phiên bản cũ của giá trị lớn chưa được dọn. So lại sau VACUUM và thêm một đợt ghi tương đương để quan sát tái sử dụng trang.

TOAST có thể nén trước khi đưa dữ liệu ra ngoài heap. Độ dài chuỗi trả về cho client không phản ánh trực tiếp số byte trên đĩa. Không cộng toast_bytes vào pg_total_relation_size của bảng mẹ lần thứ hai.

!!! warning "Lưu ý khi áp dụng"

    Đường dẫn có thể đổi sau thao tác ghi lại bảng. Không can thiệp trực tiếp file. Với bảng phân vùng, cộng dung lượng từng leaf từ pg_partition_tree.

## Liên quan

- [Storage, Index Internals & Planner Statistics](index.md)
- [PostgreSQL Manual · Database Physical Storage](https://www.postgresql.org/docs/current/storage-file-layout.html)
