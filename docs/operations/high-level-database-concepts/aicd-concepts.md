# ACID trong PostgreSQL

Cửa hàng chỉ còn một chiếc bút. Hai khách cùng đặt mua, một yêu cầu bị gửi lại và máy chủ có thể dừng ngay sau khi xác nhận đơn. Bài này dùng bốn thuộc tính ACID để xác định PostgreSQL bảo đảm điều gì và ứng dụng cần kiểm tra điều gì trong từng tình huống.

## Tổng quan

[Transactions và MVCC](../../guide/sql/transactions.md) giải thích cách mở, xác nhận và hoàn tác giao dịch. Ở đây, mỗi thuộc tính ACID được gắn với một phép kiểm tra cụ thể.

| Thuộc tính | Câu hỏi cần trả lời | Cơ chế áp dụng trong bài |
| --- | --- | --- |
| **Atomicity** (tính nguyên tử) | Nếu đã tạo đơn nhưng không trừ được kho, đơn có còn không? | Ghi cả hai thay đổi trong một transaction và báo lỗi khi không giữ được hàng |
| **Consistency** (tính nhất quán) | Sau khi commit, số lượng và quan hệ giữa các bảng có hợp lệ không? | Khóa chính, khóa ngoại, `NOT NULL`, `CHECK` và quy tắc nghiệp vụ |
| **Isolation** (tính cô lập) | Hai khách có thể cùng mua chiếc cuối cùng không? | MVCC, khóa dòng và điều kiện ngay trong `UPDATE` |
| **Durability** (tính bền vững) | Sau khi trả lời thành công, máy chủ có thể phục hồi đơn sau sự cố không? | Write-Ahead Logging (WAL), cấu hình đồng bộ và hệ thống lưu trữ |

## Mô hình dữ liệu

Giả sử mỗi đơn chỉ mua một mã hàng. Kho ban đầu có ba chiếc bút, không có nhập thêm hoặc hủy đơn trong bài. Khi đó **tồn kho hiện tại cộng tổng số lượng đã bán phải bằng 3**. Đây là quy tắc dùng để đối chiếu kết quả sau mỗi thử nghiệm.

!!! note "Chuẩn bị hai phiên SQL"
    Dùng database thử nghiệm có quyền tạo schema và hỗ trợ PL/pgSQL. Mở hai kết nối A và B tới cùng database bằng cùng role, bật autocommit. Chạy các khối ở A trừ khi có chỉ dẫn khác. Nếu schema `acid_lab` đã tồn tại, dừng lại để tránh thay đổi dữ liệu có sẵn. Phần cuối bài có lệnh dọn riêng các đối tượng vừa tạo.

```sql
BEGIN;
CREATE SCHEMA acid_lab;

CREATE TABLE acid_lab.products (
    sku text PRIMARY KEY,
    stock integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE acid_lab.orders (
    request_id text PRIMARY KEY,
    sku text NOT NULL REFERENCES acid_lab.products (sku),
    qty integer NOT NULL CHECK (qty > 0)
);

INSERT INTO acid_lab.products (sku, stock) VALUES ('PEN', 3);
COMMIT;
```

`request_id` do ứng dụng tạo cho mỗi yêu cầu đặt hàng. Khi gửi lại cùng một yêu cầu, ứng dụng phải dùng lại mã này. Mỗi mã chỉ tạo được một đơn nhờ khóa chính.

## Atomicity — Hoàn tác khi một bước thất bại

Một câu `UPDATE` không tìm được dòng phù hợp vẫn là câu lệnh SQL hợp lệ. Nếu ứng dụng đã tạo đơn rồi cứ thế commit, đơn có thể tồn tại dù chưa trừ kho. Ta đóng gói hai bước trong một hàm để mọi nơi gọi hàm đều kiểm tra cùng một điều kiện.

```sql
CREATE FUNCTION acid_lab.place_order(
    p_request_id text, p_sku text, p_qty integer
) RETURNS integer
LANGUAGE plpgsql AS $$
DECLARE
    remaining integer;
BEGIN
    INSERT INTO acid_lab.orders (request_id, sku, qty)
    VALUES (p_request_id, p_sku, p_qty);

    UPDATE acid_lab.products
    SET stock = stock - p_qty
    WHERE sku = p_sku AND stock >= p_qty
    RETURNING stock INTO remaining;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Không đủ tồn kho cho %', p_sku;
    END IF;

    RETURN remaining;
END;
$$;
```

`FOUND` cho biết lệnh `UPDATE` ngay trước đó có cập nhật dòng nào hay không. Khóa chính `sku` bảo đảm cập nhật tối đa một dòng. Nếu không đủ hàng, `RAISE EXCEPTION` làm lời gọi hàm thất bại. Cặp `BEGIN ... END` trong PL/pgSQL chỉ giới hạn khối mã. Transaction do bên gọi quản lý.

### Thử đặt vượt tồn kho

Gửi riêng câu sau khi bật autocommit. Lỗi `P0001` do hàm chủ động phát ra là kết quả dự kiến. Nếu công cụ dừng khi gặp lỗi, chạy tiếp khối kiểm tra bên dưới.

```sql
SELECT acid_lab.place_order('req-01', 'PEN', 4);
```

```sql
SELECT stock FROM acid_lab.products WHERE sku = 'PEN';
SELECT count(*) FROM acid_lab.orders WHERE request_id = 'req-01';
```

Tồn kho vẫn là **3** và số đơn `req-01` là **0**. Dù `INSERT` chạy trước `UPDATE`, thay đổi của nó đã bị hoàn tác cùng lời gọi hàm.

### Thử đặt thành công

```sql
BEGIN;
SELECT acid_lab.place_order('req-02', 'PEN', 2) AS remaining;
COMMIT;
```

Hàm trả về `1`. Chỉ sau khi `COMMIT` thành công, ứng dụng mới nên xác nhận đơn với khách. Nếu bên gọi dùng `ROLLBACK` thay cho `COMMIT`, đơn và thay đổi tồn kho đều bị hủy.

!!! warning "Phạm vi hoàn tác"
    PostgreSQL không thể thu hồi email hay yêu cầu HTTP đã gửi đi. Nếu phải phát sự kiện khi tạo đơn, có thể ghi sự kiện vào bảng outbox trong cùng transaction rồi để tiến trình khác gửi sau commit. Xem [ví dụ transactional outbox](../../guide/sql/transactions.md#xac-nhan-thanh-toan-va-ghi-transactional-outbox).

## Consistency — Kiểm tra dữ liệu sau khi ghi

Các constraint bảo vệ những quy tắc đã khai báo, kể cả khi một ứng dụng khác ghi trực tiếp vào bảng.

| Tình huống | Cơ chế xử lý | SQLSTATE |
| --- | --- | --- |
| Gửi lại `req-02` | Khóa chính từ chối đơn trùng trước bước trừ kho | `23505` |
| Mua mã hàng không tồn tại | Khóa ngoại từ chối dòng đơn hàng | `23503` |
| Mua 0 chiếc | `CHECK (qty > 0)` từ chối số lượng | `23514` |
| Bỏ trống số lượng bằng `NULL` | `NOT NULL` từ chối giá trị thiếu | `23502` |

`CHECK (qty > 0)` đứng một mình vẫn cho phép `NULL` vì biểu thức có thể trả về giá trị không xác định. Cần thêm `NOT NULL` khi số lượng là bắt buộc.

### Kiểm tra quy tắc liên bảng

Thử mô phỏng một luồng ghi bỏ qua hàm. Chạy toàn bộ khối sau trong cùng phiên. `ROLLBACK` cuối khối giữ nguyên dữ liệu cho phần kế tiếp.

```sql
BEGIN;
INSERT INTO acid_lab.orders VALUES ('req-test', 'PEN', 1);

SELECT p.sku, p.stock, coalesce(sum(o.qty), 0) AS sold,
       p.stock + coalesce(sum(o.qty), 0) AS accounted
FROM acid_lab.products AS p
LEFT JOIN acid_lab.orders AS o ON o.sku = p.sku
GROUP BY p.sku, p.stock;
ROLLBACK;
```

Kết quả là `PEN | 1 | 3 | 4`. Mọi constraint đều thỏa, nhưng tổng đã thành 4 trong khi ban đầu chỉ có 3 chiếc. Nếu không có `ROLLBACK`, PostgreSQL vẫn có thể commit dữ liệu này.

Không dùng `CHECK` đọc bảng khác để duy trì tổng liên bảng. Trong ứng dụng, cần kiểm soát các đường ghi, phân quyền phù hợp và đối soát định kỳ. Hàm trên mặc định chạy với quyền người gọi, nên tự nó không ngăn được một role có quyền ghi trực tiếp vào bảng.

??? question "Gửi lại cùng request_id có tự động trả về kết quả cũ không?"
    Không. Hàm mẫu báo lỗi trùng khóa. Nếu client mất kết nối trong lúc commit, hãy tra cứu `request_id` trên primary. Khi tìm thấy đơn, đối chiếu cả `sku` và `qty` trước khi trả kết quả. Nếu cần thử lại, giữ nguyên mã yêu cầu. Muốn trả đúng số tồn tại thời điểm tạo đơn, phải lưu giá trị đó cùng đơn vì tồn kho hiện tại có thể đã thay đổi.

## Isolation — Hai khách cùng mua chiếc cuối cùng

Sau bước trên, kho còn 1 chiếc. Chạy đúng thứ tự trong hai phiên. Ở bước 4, chuyển sang A ngay khi B đang chờ.

| Bước | Phiên A | Phiên B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL READ COMMITTED;` | `BEGIN ISOLATION LEVEL READ COMMITTED;` |
| 2 | `SELECT acid_lab.place_order('req-A', 'PEN', 1);` trả về `0` | |
| 3 | | `SELECT stock FROM acid_lab.products WHERE sku = 'PEN';` trả về `1` |
| 4 | | `SELECT acid_lab.place_order('req-B', 'PEN', 1);` chờ A |
| 5 | `COMMIT;` | Lời gọi ở bước 4 báo lỗi `P0001` |
| 6 | | `ROLLBACK;` |

Ở bước 2, số **0 là lượng tồn còn lại** sau khi A đã trừ kho thành công. Ở bước 3, MVCC cho B đọc phiên bản đã commit. B vẫn thấy một chiếc vì A chưa commit.

Khi B định sửa cùng dòng sản phẩm, B phải chờ A. Sau khi A commit, PostgreSQL kiểm tra lại `stock >= p_qty` trên phiên bản mới. Điều kiện không còn đúng nên `UPDATE` của B cập nhật **0 dòng**. Hàm báo lỗi và đơn `req-B` bị hủy.

```sql
SELECT p.sku, p.stock, sum(o.qty) AS sold,
       array_agg(o.request_id ORDER BY o.request_id) AS requests
FROM acid_lab.products AS p
JOIN acid_lab.orders AS o ON o.sku = p.sku
GROUP BY p.sku, p.stock;
```

| sku | stock | sold | requests |
| --- | ---: | ---: | --- |
| PEN | 0 | 3 | `{req-02,req-A}` |

**Khi nào cần cơ chế khác?**

- Với một dòng tồn kho, `READ COMMITTED` đủ cho phép trừ có điều kiện ở trên. Đọc số lượng rồi tính ở ứng dụng và ghi đè bằng giá trị cũ có thể làm mất cập nhật.
- Nếu cần đọc một tập dòng xác định trước khi ghi, cân nhắc `SELECT ... FOR UPDATE` và khóa theo cùng thứ tự ở các luồng để giảm nguy cơ deadlock.
- Nếu quy tắc phụ thuộc vào nhiều dòng, chẳng hạn tổng hạn mức của các đơn đang mở, hai phiên có thể sửa hai dòng khác nhau và cùng vượt hạn mức. Cân nhắc khóa một dòng đại diện hoặc dùng `SERIALIZABLE` cho các luồng liên quan. Với lỗi `40001`, thử lại toàn bộ transaction, gồm cả bước đọc và ra quyết định.

!!! tip "Khóa tác vụ nền"
    `pg_try_advisory_xact_lock(1001)` trả về `false` ngay nếu không lấy được khóa. Ứng dụng phải kiểm tra kết quả và bỏ qua công việc khi nhận `false`. Khóa chỉ phối hợp các luồng dùng cùng khóa và được giải phóng khi transaction kết thúc. Nếu chạy riêng câu lấy khóa với autocommit, khóa đã được nhả trước câu lệnh tiếp theo.

## Durability — Điều gì được lưu khi COMMIT?

Với bảng thường có ghi WAL như trong bài, PostgreSQL có thể sửa trang dữ liệu trong bộ nhớ trước. Trước khi ghi trang đã sửa xuống tệp dữ liệu, hệ thống phải ghi bền vững các bản ghi WAL mô tả thay đổi đó.

1. Khi xử lý đơn, PostgreSQL tạo bản ghi WAL cho các thay đổi.
2. Với `fsync = on` và `synchronous_commit = on`, trước khi xác nhận commit của giao dịch ghi này, PostgreSQL đợi WAL đến bản ghi commit được ghi bền vững trên máy chủ cục bộ. Việc chờ standby còn phụ thuộc vào cấu hình replication.
3. Các trang bảng và index có thể được ghi xuống đĩa sau đó. Khi khởi động lại sau sự cố, PostgreSQL dùng thông tin checkpoint để xác định nơi bắt đầu phát lại WAL và khôi phục các thay đổi cần thiết.

### Đọc cấu hình đang có hiệu lực

Chạy truy vấn sau trên kết nối mà bạn muốn kiểm tra. Truy vấn chỉ đọc cấu hình, không thay đổi máy chủ.

```sql
SELECT name, setting, unit, source
FROM pg_settings
WHERE name IN ('fsync', 'synchronous_commit', 'wal_writer_delay',
               'synchronous_standby_names')
ORDER BY name;
```

| Cấu hình hoặc sự cố | Ý nghĩa khi đánh giá rủi ro |
| --- | --- |
| `fsync = on`, `synchronous_commit = on` | Bảo đảm ghi WAL cục bộ phụ thuộc vào việc hệ điều hành và thiết bị lưu trữ thực hiện đúng yêu cầu đồng bộ. |
| `fsync = on`, `synchronous_commit = off` | Có thể trả thành công trước khi WAL được ghi bền vững. Theo tài liệu PostgreSQL, độ trễ tối đa của ghi bất đồng bộ là `3 × wal_writer_delay`. Nếu tham số là 200 ms, giới hạn này là 600 ms. |
| `fsync = off` | Sự cố hệ điều hành hoặc mất điện có thể làm hỏng dữ liệu. Rủi ro vượt ra ngoài việc mất các commit gần nhất. |
| Chuyển sang standby bất đồng bộ | Một đơn đã bền vững trên primary vẫn có thể chưa đến standby tại thời điểm failover. |

!!! warning "Phân biệt phục hồi sau sự cố và khôi phục dữ liệu đã xóa"
    Nếu một người xóa nhầm đơn rồi commit, WAL cũng ghi nhận thao tác xóa đó. Khởi động lại máy chủ sẽ không lấy lại đơn. Muốn phục hồi về trước thời điểm xóa, cần chuẩn bị bản sao lưu và chuỗi WAL phù hợp cho [Point-in-Time Recovery](../../best-practices/learning-path/03-operations-backup-and-security/khoi-phuc-bang-da-xoa-bang-pitr.md).

## Dọn dữ liệu thực hành

Sau khi cả hai phiên đã kết thúc transaction, chạy ở A. Các lệnh chỉ xóa đối tượng đã tạo trong bài. Nếu còn đối tượng phụ thuộc ngoài dự kiến, PostgreSQL sẽ từ chối thay vì xóa dây chuyền.

```sql
BEGIN;
DROP FUNCTION acid_lab.place_order(text, text, integer);
DROP TABLE acid_lab.orders;
DROP TABLE acid_lab.products;
DROP SCHEMA acid_lab;
COMMIT;
```

## Liên quan

- [Foreign Keys](../../guide/sql/language-and-advanced-features/foreign-keys.md), [MVCC](co-che-mvcc.md) và [Write-Ahead Log](co-che-write-ahead-log-wal.md).
- PostgreSQL hướng dẫn [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html), [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) và [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html).
- Tham khảo [PL/pgSQL và FOUND](https://www.postgresql.org/docs/current/plpgsql-statements.html#PLPGSQL-STATEMENTS-DIAGNOSTICS), [nguyên lý WAL](https://www.postgresql.org/docs/current/wal-intro.html) và [cấu hình WAL](https://www.postgresql.org/docs/current/runtime-config-wal.html).
- [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
