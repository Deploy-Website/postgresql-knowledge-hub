# INSERT

`INSERT` thêm một hoặc nhiều dòng vào bảng. Khi nhận sự kiện từ cổng thanh toán, hãy dùng định danh sự kiện do cổng gửi để nhận biết lần gửi lại.

## Chọn nguồn và cách xử lý trùng

- `INSERT INTO ... (các_cột) VALUES ...` phù hợp khi ứng dụng đã có giá trị. Liệt kê tên cột để tránh phụ thuộc thứ tự khai báo bảng.
- `INSERT INTO ... SELECT ...` lấy các dòng từ truy vấn, chẳng hạn từ bảng trung gian đã kiểm tra.
- Cột bị bỏ qua nhận giá trị mặc định hoặc `NULL` nếu chưa có mặc định. Truyền `NULL` tường minh không kích hoạt giá trị mặc định.

## Ví dụ nhận lại sự kiện thanh toán

Mã sự kiện chỉ duy nhất trong phạm vi từng cổng. Dùng khóa ghép để PostgreSQL kiểm tra trùng ngay lúc ghi.

```sql
BEGIN;
CREATE TEMP TABLE payment_events (
    provider text,
    event_id text,
    amount integer NOT NULL CHECK (amount > 0),
    deliveries integer NOT NULL DEFAULT 1,
    PRIMARY KEY (provider, event_id)
);

INSERT INTO payment_events (provider, event_id, amount)
VALUES ('bank', 'e1', 250), ('wallet', 'e1', 90)
RETURNING provider, event_id, deliveries;

INSERT INTO payment_events (provider, event_id, amount)
VALUES ('bank', 'e1', 250)
ON CONFLICT (provider, event_id) DO NOTHING
RETURNING event_id;
```

Lệnh đầu thêm hai dòng vì hai cổng khác nhau. Lệnh sau trả về 0 dòng. `DO NOTHING` bỏ qua bản ghi xung đột, kể cả khi số tiền gửi lại khác bản gốc. Cách này phù hợp nếu chỉ quan tâm sự kiện đầu tiên.

### Phương án ghi nhận số lần tiếp nhận

Nếu cần đếm, dùng nhánh `DO UPDATE` thay cho `DO NOTHING`. Trong ví dụ tiếp theo, `p` là dòng hiện có và `EXCLUDED` là dòng đề xuất chèn.

```sql
INSERT INTO payment_events AS p (provider, event_id, amount)
VALUES ('bank', 'e1', 250), ('wallet', 'e1', 999)
ON CONFLICT (provider, event_id) DO UPDATE
SET deliveries = p.deliveries + 1
WHERE p.amount = EXCLUDED.amount
RETURNING provider, event_id, amount, deliveries;

SELECT * FROM payment_events ORDER BY provider;
ROLLBACK;
```

Chỉ `bank` được trả về với `deliveries = 2`. Lần gửi bị bỏ qua ở bước trước không tăng bộ đếm. Dòng `wallet` vẫn có số tiền 90 và bộ đếm 1 vì điều kiện cập nhật sai. Ứng dụng cần đối chiếu các khóa không được trả về để phát hiện dữ liệu mâu thuẫn.

!!! warning "Giới hạn của UPSERT"
    Khóa xung đột phải khớp với một unique index phù hợp, chẳng hạn index của khóa chính ở trên. Một lệnh `ON CONFLICT DO UPDATE` không được sửa cùng dòng đích hai lần. Hãy gộp hoặc chọn bản ghi nguồn theo quy tắc nghiệp vụ trước khi nhập theo lô. Việc tăng bộ đếm mỗi lần nhận không đảm bảo tác vụ bên ngoài như trừ tiền chỉ chạy một lần.

## Liên quan

- [Identity Columns](../data-definition/identity-columns.md) · [RETURNING](returning.md)
- [PostgreSQL – INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
