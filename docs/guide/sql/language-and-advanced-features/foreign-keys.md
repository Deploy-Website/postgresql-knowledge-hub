# Foreign Keys trong PostgreSQL

Một đơn hàng phải thuộc về một khách hàng có thật. Khi xóa đơn nháp, cửa hàng muốn xóa luôn các dòng chi tiết, nhưng khi xóa khách đã mua hàng, cửa hàng cần giữ lịch sử đơn. Bài này hướng dẫn dùng khóa ngoại để thực thi các quy tắc đó và kiểm tra điều gì xảy ra khi dữ liệu không hợp lệ.

## Tổng quan

**Foreign key (khóa ngoại)** là ràng buộc đảm bảo giá trị ở bảng tham chiếu (bảng con) khớp với một khóa ở bảng được tham chiếu (bảng cha), trừ trường hợp được phép bỏ trống. PostgreSQL kiểm tra cả khi ghi dữ liệu ở bảng con và khi xóa hoặc đổi khóa ở bảng cha.

| Quan hệ | Bảng con và cột tham chiếu | Bảng cha và khóa đích | Khi xóa dòng cha |
| --- | --- | --- | --- |
| Khách hàng có thể có nhiều đơn | `orders.customer_id` | `customers.id` | Chặn nếu còn đơn |
| Đơn hàng có thể có nhiều dòng chi tiết | `order_items.order_id` | `orders.id` | Xóa các dòng chi tiết của đơn |

`orders` vừa là bảng con của `customers`, vừa là bảng cha của `order_items`. Vai trò phụ thuộc vào từng quan hệ.

- **Khóa đích** thường là `PRIMARY KEY` hoặc `UNIQUE` không hoãn kiểm tra được (`NOT DEFERRABLE`). PostgreSQL cũng chấp nhận các cột của unique index phù hợp bao phủ toàn bộ bảng.
- **Khóa ngoại** không bắt buộc duy nhất. Hai đơn có thể cùng tham chiếu khách số 1. Thêm `UNIQUE` ở phía con nếu mỗi khách chỉ được có tối đa một dòng tương ứng.
- **`NOT NULL`** bắt buộc có giá trị. Với khóa ngoại một cột cho phép `NULL`, một đơn có thể không gắn với khách nào.
- **`JOIN`** ghép dữ liệu khi truy vấn. Bạn vẫn phải viết điều kiện nối. Khóa ngoại bảo vệ quan hệ ngay cả khi dữ liệu đến từ nhiều ứng dụng.

## Mô hình dữ liệu

Chạy tuần tự các khối SQL trong cùng một phiên mới trên database thử nghiệm có quyền tạo bảng tạm. Bài dùng mã cố định để dễ đối chiếu. `ROLLBACK` cuối bài hoàn tác cả việc tạo bảng. Nếu gặp lỗi ngoài dự kiến, chạy `ROLLBACK;` rồi bắt đầu lại.

```sql
BEGIN;

CREATE TEMP TABLE customers (
    id integer PRIMARY KEY,
    name text NOT NULL
);

CREATE TEMP TABLE orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL,
    status text NOT NULL CHECK (status IN ('DRAFT', 'PAID')),
    CONSTRAINT orders_customer_fk
        FOREIGN KEY (customer_id) REFERENCES customers (id)
        ON DELETE RESTRICT
);

CREATE TEMP TABLE order_items (
    order_id integer NOT NULL,
    line_no integer NOT NULL,
    product text NOT NULL,
    quantity integer NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, line_no),
    CONSTRAINT items_order_fk
        FOREIGN KEY (order_id) REFERENCES orders (id)
        ON DELETE CASCADE
);

INSERT INTO customers (id, name) VALUES (1, 'An'), (2, 'Bình');
INSERT INTO orders (id, customer_id, status)
VALUES (101, 1, 'PAID'), (102, 1, 'DRAFT');

INSERT INTO order_items (order_id, line_no, product, quantity)
VALUES (101, 1, 'Bút', 2),
       (102, 1, 'Vở', 3),
       (102, 2, 'Thước', 1);
```

Mỗi bảng con khai báo `FOREIGN KEY` ở phía chứa giá trị tham chiếu. Đặt tên bằng `CONSTRAINT` giúp nhận biết quan hệ gây lỗi trong log. Khóa chính `(order_id, line_no)` cho phép hai đơn cùng có dòng số 1, nhưng một đơn không thể có hai dòng cùng số.

## Kiểm tra quy tắc khi thêm và xóa

### Vì sao PostgreSQL từ chối thao tác?

Cả hai thao tác dưới đây đều vi phạm `orders_customer_fk`. Khi thêm đơn với mã khách không tồn tại, PostgreSQL trả về SQLSTATE `23503` (`foreign_key_violation`). Khi xóa khách bị `RESTRICT` chặn, [từ PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html) mã lỗi là `23001` (`restrict_violation`). Các phiên bản trước dùng `23503` cho cả hai trường hợp.

| Thao tác | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Tạo đơn 103 cho khách 99 | Khách 99 chưa tồn tại | Kiểm tra mã khách hoặc nhập khách trước khi nhập đơn |
| Xóa khách 1 | Đơn 101 và 102 vẫn tham chiếu khách 1 | Giữ khách hoặc chuyển sang trạng thái ngừng hoạt động nếu cần bảo toàn lịch sử |

Khối `DO` sau bắt riêng lỗi khóa ngoại để bạn có thể chạy tiếp trong cùng transaction. Mỗi khối con có `EXCEPTION` hoàn tác thao tác bị lỗi và phát một thông báo `NOTICE`.

```sql
DO $$
BEGIN
    BEGIN
        INSERT INTO orders (id, customer_id, status)
        VALUES (103, 99, 'DRAFT');
    EXCEPTION WHEN foreign_key_violation THEN
        RAISE NOTICE 'Không thể tạo đơn 103 (%).', SQLSTATE;
    END;

    BEGIN
        DELETE FROM customers WHERE id = 1;
    EXCEPTION WHEN restrict_violation OR foreign_key_violation THEN
        RAISE NOTICE 'Không thể xóa khách 1 (%).', SQLSTATE;
    END;
END;
$$;

SELECT id, customer_id, status FROM orders ORDER BY id;
```

Kết quả vẫn có hai đơn 101 và 102 của An. Trong ứng dụng, hãy xử lý theo SQLSTATE và tên constraint do driver cung cấp. Nếu thực thi trực tiếp một câu lệnh bị lỗi trong transaction, cần `ROLLBACK` hoặc quay lại `SAVEPOINT` đã tạo trước đó để tiếp tục.

### Xóa đơn nháp và kiểm tra CASCADE

`ON DELETE CASCADE` truyền thao tác xóa từ cha xuống con. Xóa một dòng chi tiết không làm mất đơn hàng.

```sql
DELETE FROM orders
WHERE id = 102 AND status = 'DRAFT'
RETURNING id;

SELECT order_id, line_no, product, quantity
FROM order_items
ORDER BY order_id, line_no;
```

`RETURNING` chỉ trả về mã đơn 102. Cả hai dòng chi tiết của đơn đó đã bị xóa. Bảng `order_items` chỉ còn `101 | 1 | Bút | 2`.

!!! warning "CASCADE không kiểm tra trạng thái đơn"
    Điều kiện `status = 'DRAFT'` nằm trong câu `DELETE`. Nếu một role có quyền xóa trực tiếp đơn 101, khóa ngoại cũng sẽ xóa chi tiết đơn đã thanh toán. Để bảo vệ lịch sử, hãy giới hạn quyền xóa và kiểm soát thao tác qua luồng nghiệp vụ được phép.

## Chọn ON DELETE và ON UPDATE

`ON DELETE` áp dụng khi xóa dòng cha. `ON UPDATE` áp dụng khi thay đổi giá trị khóa được tham chiếu, chẳng hạn đổi mã khách. Hai hành động được cấu hình độc lập và mặc định đều là `NO ACTION`.

| Hành động | Điều xảy ra ở bảng con | Khi nào phù hợp |
| --- | --- | --- |
| `NO ACTION` | Báo lỗi nếu vẫn còn tham chiếu không hợp lệ tại thời điểm kiểm tra | Có thể cần sửa quan hệ trong cùng transaction |
| `RESTRICT` | Chặn thao tác trên khóa cha đang được tham chiếu, không cho hoãn hành động này | Giữ lịch sử đơn khi xóa khách |
| `CASCADE` | Xóa dòng con theo cha hoặc cập nhật khóa ngoại theo khóa mới | Chi tiết chỉ có ý nghĩa khi đơn còn tồn tại |
| `SET NULL` | Đặt khóa ngoại về `NULL` | Giữ phiếu hỗ trợ khi nhân viên phụ trách bị xóa |
| `SET DEFAULT` | Gán giá trị mặc định cho khóa ngoại | Chuyển phiếu sang nhóm mặc định đã tồn tại |

`SET NULL` sẽ thất bại nếu cột phải có giá trị. Với `SET DEFAULT`, giá trị mặc định khác `NULL` vẫn phải khớp với khóa cha. PostgreSQL không tự tạo dòng cha mặc định.

### Hoãn kiểm tra đến cuối transaction

Khi nhập dữ liệu theo lô, bản ghi thanh toán có thể đến trước đơn. Với `DEFERRABLE INITIALLY DEFERRED`, PostgreSQL cho phép trạng thái tạm thời này trong transaction. Ràng buộc phải được thỏa mãn khi kiểm tra.

```sql
CREATE TEMP TABLE payments (
    id integer PRIMARY KEY,
    order_id integer NOT NULL,
    CONSTRAINT payments_order_fk
        FOREIGN KEY (order_id) REFERENCES orders (id)
        ON DELETE NO ACTION
        DEFERRABLE INITIALLY DEFERRED
);

INSERT INTO payments (id, order_id) VALUES (501, 104);
INSERT INTO orders (id, customer_id, status) VALUES (104, 2, 'PAID');

SET CONSTRAINTS payments_order_fk IMMEDIATE;

SELECT p.id AS payment_id, o.id AS order_id, o.customer_id
FROM payments AS p
JOIN orders AS o ON o.id = p.order_id;
```

Kết quả là `501 | 104 | 2`. `SET CONSTRAINTS ... IMMEDIATE` kiểm tra ngay các thay đổi đang chờ và chuyển constraint sang kiểm tra tức thời cho phần còn lại của transaction, trừ khi đổi lại. Nếu thiếu đơn 104, lệnh này sẽ báo lỗi. Nếu bỏ lệnh này, PostgreSQL kiểm tra khi `COMMIT`.

??? question "NO ACTION có luôn chờ đến COMMIT không?"
    Không. Mặc định khóa ngoại là `NOT DEFERRABLE` và được kiểm tra ở cuối câu lệnh. Với `DEFERRABLE INITIALLY IMMEDIATE`, bạn có thể chủ động dùng `SET CONSTRAINTS ... DEFERRED` trong transaction. Đối với thao tác xóa cha, `RESTRICT` vẫn chặn ngay cả khi constraint được khai báo `DEFERRABLE`.

## Khóa ngoại nhiều cột trong hệ thống nhiều cửa hàng

Giả sử mỗi cửa hàng cấp mã khách riêng. Khách số 7 của cửa hàng 1 và khách số 7 của cửa hàng 2 là hai người khác nhau. Để tránh gán đơn sang sai cửa hàng, phải kiểm tra **cả cặp mã**.

```sql
CREATE TEMP TABLE store_customers (
    store_id integer,
    customer_id integer,
    name text NOT NULL,
    PRIMARY KEY (store_id, customer_id)
);

CREATE TEMP TABLE store_orders (
    id integer PRIMARY KEY,
    store_id integer NOT NULL,
    customer_id integer NOT NULL,
    FOREIGN KEY (store_id, customer_id)
        REFERENCES store_customers (store_id, customer_id)
);

INSERT INTO store_customers VALUES (1, 7, 'An'), (2, 7, 'Bình');
INSERT INTO store_orders VALUES (201, 2, 7);

SELECT o.id, c.name
FROM store_orders AS o
JOIN store_customers AS c
  ON c.store_id = o.store_id AND c.customer_id = o.customer_id;
```

Đơn 201 thuộc về Bình. Nếu chỉ nối theo `customer_id`, cùng đơn sẽ khớp cả An và Bình dù dữ liệu đã thỏa khóa ngoại.

- `MATCH SIMPLE` là mặc định. Nếu bất kỳ cột tham chiếu nào là `NULL`, PostgreSQL bỏ qua kiểm tra khớp cho dòng đó.
- `MATCH FULL` chỉ cho phép bỏ qua khi **tất cả** cột tham chiếu đều là `NULL`. Cặp `(2, NULL)` sẽ bị từ chối.
- Trong ví dụ, cả hai cột đều `NOT NULL` vì đơn bắt buộc thuộc về một khách xác định.

## Lưu ý vận hành

### Kiểm tra index ở phía bảng con

PostgreSQL không tự tạo index trên `orders.customer_id` khi khai báo khóa ngoại. Khi xóa khách hoặc đổi mã khách, PostgreSQL cần tìm các đơn đang tham chiếu mã cũ. Nếu bảng đơn hàng lớn và mỗi khách chỉ có một phần nhỏ tổng số đơn, hãy cân nhắc index sau.

```sql
CREATE INDEX orders_customer_id_idx ON orders (customer_id);
```

Ở `order_items`, B-tree của khóa chính `(order_id, line_no)` đã có `order_id` ở vị trí đầu nên có thể phục vụ truy vấn theo mã đơn. Kiểm tra index sẵn có và kế hoạch thực thi trước khi tạo thêm index trùng chức năng.

### Thêm khóa ngoại khi bảng đã có dữ liệu

Bảng nhập khẩu có một đơn trỏ tới khách 99 không tồn tại. Tách việc áp dụng ràng buộc cho dữ liệu mới khỏi việc xác minh dữ liệu cũ bằng `NOT VALID`.

```sql
CREATE TEMP TABLE imported_orders (
    id integer PRIMARY KEY,
    customer_id integer NOT NULL
);

INSERT INTO imported_orders VALUES (301, 1), (302, 99);

ALTER TABLE imported_orders
    ADD CONSTRAINT imported_customer_fk
    FOREIGN KEY (customer_id) REFERENCES customers (id)
    NOT VALID;

SELECT i.id, i.customer_id
FROM imported_orders AS i
WHERE NOT EXISTS (
    SELECT 1 FROM customers AS c WHERE c.id = i.customer_id
);
```

Truy vấn trả về `302 | 99`. `NOT VALID` bỏ qua bước quét dữ liệu cũ tại thời điểm thêm constraint. Đơn mới trỏ tới khách 99 hoặc thao tác đổi khóa ngoại sang mã không tồn tại vẫn bị từ chối.

Giả sử đã đối chiếu nguồn nhập và xác nhận đơn 302 thuộc khách 2. Sửa đúng dòng đã kiểm tra, sau đó xác minh toàn bộ bảng.

```sql
UPDATE imported_orders
SET customer_id = 2
WHERE id = 302 AND customer_id = 99;

ALTER TABLE imported_orders
    VALIDATE CONSTRAINT imported_customer_fk;

SELECT conname, convalidated
FROM pg_constraint
WHERE conrelid = 'imported_orders'::regclass
  AND conname = 'imported_customer_fk';
```

`convalidated = true` xác nhận PostgreSQL đã kiểm tra thành công dữ liệu hiện có. Nếu chưa xác định được khách đúng, hãy đối chiếu lại nguồn thay vì tự gán khách để vượt qua bước kiểm tra.

!!! warning "Tách transaction khi triển khai trên bảng đang phục vụ ứng dụng"
    Bài tập dùng một transaction để dễ hoàn tác. Trên bảng thường, `ADD FOREIGN KEY` lấy khóa `SHARE ROW EXCLUSIVE` trên cả hai bảng, có thể chặn ghi ngay cả khi dùng `NOT VALID`. Hãy commit bước thêm constraint trước khi xử lý dữ liệu cũ, rồi chạy `VALIDATE CONSTRAINT` trong transaction riêng. Bước xác minh dùng khóa `SHARE UPDATE EXCLUSIVE` ở bảng con và `ROW SHARE` ở bảng cha, cho phép thao tác ghi thông thường tiếp tục nhưng vẫn cần đọc dữ liệu để kiểm tra.

Kết thúc bài thực hành và dọn các bảng tạm vừa tạo.

```sql
ROLLBACK;
```

## Liên quan

- [CRUD và JOIN](../queries.md) · [Views](views.md) · [Transactions](../transactions.md)
- PostgreSQL hướng dẫn [Foreign Keys](https://www.postgresql.org/docs/current/tutorial-fk.html) và [các hành động tham chiếu](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK).
- Tra cứu [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html), [SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html) và [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html).
- [Lộ trình PostgreSQL DBA](https://roadmap.sh/postgresql-dba)
