# Data Types

Kiểu dữ liệu quyết định giá trị nào có thể lưu, cách PostgreSQL so sánh chúng và phép toán nào hợp lệ. Khi thiết kế cột, hãy bắt đầu từ ý nghĩa nghiệp vụ và các truy vấn cần chạy.

## Chọn kiểu theo câu hỏi

| Câu hỏi | Lựa chọn ban đầu | Bài thực hành |
| --- | --- | --- |
| Có cần tính chính xác đến đơn vị tiền nhỏ nhất? | `numeric(p,s)` hoặc số nguyên kèm quy ước đơn vị | [Numeric Types](numeric-types.md) |
| Mã khách có thể bắt đầu bằng số 0? | `text` và ràng buộc định dạng | [Character Types](character-types.md) |
| Cần lưu ngày giao hay thời điểm thanh toán? | `date` hoặc `timestamptz` | [Date/Time Types](datetime-types.md) |
| Nhiều hệ thống phải tự cấp mã trước khi đồng bộ? | `uuid` | [UUID](uuid.md) |
| Thuộc tính sản phẩm thay đổi theo ngành hàng? | `jsonb` kết hợp cột quan hệ | [JSON và JSONB](json-jsonb.md) |
| Một sản phẩm có danh sách nhãn cùng kiểu? | `text[]` hoặc bảng liên kết | [Arrays](arrays.md) |
| Chưa biết khách có đồng ý nhận tin hay không? | `boolean` cho phép NULL nếu cần ba trạng thái | [NULL Values](null-values.md) |

## Ví dụ kiểm tra kiểu trước khi nhập dữ liệu

Các bài dùng SQL cho PostgreSQL 15 trở lên. Chạy từng bài trong một phiên riêng trên database thử nghiệm dùng UTF-8, có quyền tạo bảng tạm. Các bài tạo bảng đều kết thúc bằng `ROLLBACK`. Nếu gặp lỗi trong transaction, chạy `ROLLBACK` trước khi thử lại.

Một file CSV chứa mã hàng `0012`, số lượng `3` và đơn giá `19.90`. Cả ba trường đều đọc được như số, nhưng chỉ hai trường cuối dùng để tính toán.

```sql
WITH raw(sku, qty, price) AS (
    VALUES ('0012', '3', '19.90')
)
SELECT sku, sku::integer AS converted_code,
       qty::integer * price::numeric(10,2) AS total,
       pg_typeof(qty::integer * price::numeric(10,2)) AS result_type
FROM raw;
```

Kết quả giữ `sku` là `0012`, còn `converted_code` thành `12`. Thành tiền là `59.70` với kiểu `numeric`. PostgreSQL hiểu `x::integer` tương đương `CAST(x AS integer)`. Ép kiểu trong truy vấn chỉ chuyển giá trị của biểu thức đó.

## Kiểu dữ liệu và quy tắc nghiệp vụ

`integer` vẫn nhận số âm. `text` vẫn nhận chuỗi rỗng. Sau khi chọn kiểu, dùng `NOT NULL` cho trường bắt buộc, `CHECK` cho miền giá trị và `UNIQUE` cho mã cần duy nhất. Khi nhập file, giữ dữ liệu thô để truy lại các giá trị bị từ chối hoặc làm tròn.

!!! tip "Hợp đồng với ứng dụng"
    Ghi rõ đơn vị tiền, múi giờ và ý nghĩa của NULL trong tài liệu API. Truyền tham số đúng kiểu, đặc biệt khi lọc theo cột có index. Nếu ép kiểu chính cột trong điều kiện, hãy kiểm tra bằng `EXPLAIN` xem PostgreSQL còn dùng được index hiện có hay không.

## Liên quan

- [Constraints](../data-definition/constraints.md) · [INSERT](../data-manipulation-and-queries/insert.md)
- [PostgreSQL – Data Types](https://www.postgresql.org/docs/current/datatype.html) · [PostgreSQL DBA Roadmap](https://roadmap.sh/postgresql-dba)
