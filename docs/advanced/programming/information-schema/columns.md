# Columns

Kiểm tra hợp đồng dữ liệu trước khi sinh DTO. Một cột có thể dùng domain hoặc mảng nên tên kiểu hiển thị chưa đủ để chọn kiểu phía ứng dụng.

## Thực hành SQL

```sql
SELECT ordinal_position, column_name, data_type, udt_name, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema='information_schema' AND table_name='tables'
ORDER BY ordinal_position;
```

## Đọc kết quả

Dòng đầu mô tả table_catalog. Đổi hai điều kiện thành schema và tên bảng đích. So sánh theo tên cột, sau đó so kiểu và khả năng nhận NULL. Với numeric, kiểm tra thêm numeric_precision và numeric_scale.

## Phát hiện thay đổi làm hỏng INSERT

Giả sử phiên bản cũ của ứng dụng chỉ gửi id và amount. Trên bản sao schema mới, tìm các cột bắt buộc có thể khiến câu INSERT cũ lỗi. Thay public.orders bằng bảng đang kiểm tra.

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema='public' AND table_name='orders' AND is_nullable='NO' AND column_default IS NULL AND is_identity='NO' AND is_generated='NEVER' AND column_name NOT IN ('id','amount');
```

Nếu thấy currency, cần kế hoạch điền giá trị cho client cũ hoặc triển khai ứng dụng trước khi bắt buộc cột. Kiểm tra thêm trigger BEFORE INSERT vì metadata cột chưa mô tả logic trigger.

## So sánh schema trước và sau migration

Một migration thêm cột có thể chạy thành công nhưng phá luồng ghi từ phiên bản ứng dụng cũ. Tạo bảng tạm dưới để thử ba trường hợp thường bị nhầm lẫn khi sinh câu INSERT.

```sql
CREATE TEMP TABLE api_order(
    id bigint GENERATED ALWAYS AS IDENTITY,
    amount numeric(12,2) NOT NULL,
    currency text NOT NULL DEFAULT 'VND'
);
SELECT column_name, numeric_precision, numeric_scale,
       is_nullable, is_identity, column_default
FROM information_schema.columns
WHERE table_schema=pg_my_temp_schema()::regnamespace::text
  AND table_name='api_order' ORDER BY ordinal_position;
```

amount phải do client cung cấp. currency nhận VND khi bị bỏ qua hoặc truyền DEFAULT, nhưng truyền NULL tường minh sẽ vi phạm NOT NULL. id được sinh tự động dù column_default có thể trống.

Chạy `INSERT INTO api_order(amount) VALUES(120) RETURNING *;` rồi đối chiếu với metadata. Với ứng dụng dùng ORM, kiểm tra câu SQL được sinh ra có bỏ hẳn cột dùng default hay vẫn gửi NULL.

!!! warning "Lưu ý khi áp dụng"

    ordinal_position có thể khuyết sau DROP COLUMN. Không dùng vị trí làm định danh lâu dài. Với identity hãy đọc is_identity thay vì suy luận từ default.

## Liên quan

- [The Information Schema](index.md)
- [PostgreSQL Manual · Columns](https://www.postgresql.org/docs/current/infoschema-columns.html)
