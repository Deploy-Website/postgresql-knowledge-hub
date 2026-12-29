# Transaction ID Wraparound

XID thông thường có không gian 32 bit. VACUUM đóng băng phiên bản cũ để chúng vẫn được nhận diện đúng khi bộ đếm quay vòng. Cần theo dõi cả database ít truy cập.

## Thực hành SQL

```sql
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
SELECT oid::regclass, age(relfrozenxid) AS xid_age
FROM pg_class
WHERE relkind IN ('r','m','t')
ORDER BY xid_age DESC
LIMIT 10;
SHOW autovacuum_freeze_max_age;
```

## Đọc kết quả

Kết nối database có tuổi cao nhất rồi chạy lại câu thứ hai. Kiểm tra cả TOAST và catalog. So tốc độ tăng tuổi theo giờ với tiến độ vacuum để dự báo thời gian còn lại tới ngưỡng kích hoạt.

## Theo dõi vacuum trên bảng già nhất

Nếu tiến trình đang chạy, xác định quan hệ và số trang đã quét. Lọc theo database hiện tại để chuyển OID thành tên đúng.

```sql
SELECT pid, relid::regclass, phase, heap_blks_scanned, heap_blks_total
FROM pg_stat_progress_vacuum
WHERE datname=current_database();
```

So hai mẫu để phân biệt quét chậm với chuyển sang dọn index. Khi vacuum kết thúc, kiểm tra lại age(relfrozenxid) và các giao dịch giữ xmin. Tuổi database chỉ giảm khi quan hệ già nhất được xử lý.

## Kiểm tra các mốc xmin ngoài session thông thường

Một prepared transaction vẫn tồn tại sau khi phiên ban đầu ngắt kết nối. Replication slot cũng có thể giữ xmin. Kiểm tra cả hai khi tuổi XID tiếp tục tăng dù đã xử lý transaction của ứng dụng.

```sql
SELECT gid, prepared, owner, database, age(transaction) AS xid_age
FROM pg_prepared_xacts ORDER BY prepared;
SELECT slot_name, active, age(xmin), age(catalog_xmin)
FROM pg_replication_slots WHERE xmin IS NOT NULL OR catalog_xmin IS NOT NULL;
```

Với prepared transaction, tra hệ thống điều phối hai pha để biết quyết định commit hay rollback. Với slot, xác định consumer và thời điểm đồng bộ cuối. Việc chấm dứt session không giải quyết được prepared transaction đã ghi bền vững.

Không tự ý xóa slot hoặc quyết định rollback thay cho transaction coordinator. Đưa cả tuổi MultiXact vào giám sát bằng mxid_age(datminmxid) khi có tải khóa hàng lớn. Đánh giá hai bộ đếm độc lập.

!!! warning "Lưu ý khi áp dụng"

    Ngưỡng kích hoạt khác giới hạn từ chối ghi. Không hủy worker chống wraparound tùy tiện. Tìm transaction lâu, prepared transaction và xmin của slot trước khi lên kế hoạch VACUUM có giám sát.

## Liên quan

- [Routine Database Maintenance Tasks](index.md)
- [PostgreSQL Manual · Transaction ID Wraparound](https://www.postgresql.org/docs/current/routine-vacuuming.html)
