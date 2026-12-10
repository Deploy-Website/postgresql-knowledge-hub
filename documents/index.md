# Mục lục học và vận hành PostgreSQL

Khung nội dung cho **PostgreSQL Handbook**, dành cho người xây dựng ứng dụng hoặc trực tiếp vận hành cơ sở dữ liệu dự án. Bắt đầu từ cơ chế lưu trữ, giao dịch và truy vấn, sau đó thực hành phục hồi dữ liệu, chẩn đoán sự cố và triển khai thay đổi. Các chủ đề được chọn từ [PostgreSQL DBA Roadmap](https://roadmap.sh/postgresql-dba) và sắp xếp theo thứ tự áp dụng vào dự án. Các liên kết dưới từng mục dẫn tới bài viết đã có trong handbook.

**Lộ trình gợi ý**

- **Mục 1–3 · Kiến thức nền** — Dựng môi trường thử nghiệm, thiết kế schema và giải thích hành vi của giao dịch.
- **Mục 4–7 · Trước khi đưa vào production** — Phân quyền, diễn tập khôi phục, thiết lập cảnh báo và theo dõi bảo trì tự động.
- **Mục 8–14 · Vận hành và mở rộng** — Tối ưu theo số đo, triển khai thay đổi và chuẩn bị runbook. Đọc mục 14 ngay khi xây dựng hệ thống cảnh báo. Học mục 11 sớm nếu dự án có yêu cầu cao về tính sẵn sàng.

## Kiến thức nền

### 1. Dựng môi trường và đọc cấu hình

- Phân biệt instance, database, schema và role. Xác định phiên bản, nơi lưu cấu hình, dữ liệu và log. Kết nối và kiểm tra trạng thái bằng `psql`.
- Dùng Docker cho bài thực hành. Nắm cách quản lý tiến trình qua `systemd` hoặc `pg_ctl` khi tự vận hành, và phạm vi quyền quản trị khi dùng dịch vụ managed.
- Đọc `postgresql.conf`, `pg_settings` và cấu hình theo database hoặc role. Kiểm tra giá trị đang có hiệu lực và phân biệt thay đổi cần reload hoặc restart.
- [PostgreSQL với Docker](../docs/guide/getting-started/docker.md) · [Kết nối bằng psql](../docs/guide/getting-started/psql.md).

### 2. Thiết kế schema và SQL thực dụng

- Chọn kiểu dữ liệu theo miền nghiệp vụ. Nắm `NULL`, `timestamptz`, số tiền, `jsonb`, khóa chính, khóa ngoại, `UNIQUE` và `CHECK`. Chuẩn hóa dựa trên quan hệ và ràng buộc của dữ liệu.
- Dùng DDL và DML, join, nhóm dữ liệu, CTE và `ON CONFLICT`. Đánh giá khi nào cần index cho cột khóa ngoại và cách các ràng buộc ảnh hưởng đến ghi đồng thời.
- Nhập dữ liệu bằng `COPY` hoặc `\copy`. Chia lô để giới hạn kích thước giao dịch khi cập nhật hàng loạt. So sánh phân trang `OFFSET` và keyset theo truy vấn thực tế.
- [Truy vấn dữ liệu](../docs/guide/sql/queries.md) · [Pagination](../docs/best-practices/pagination.md).

### 3. Hiểu giao dịch, MVCC, khóa và WAL

- ACID, `COMMIT` và `ROLLBACK`. Theo dõi cách snapshot và phiên bản bản ghi ảnh hưởng đến những gì hai phiên kết nối nhìn thấy ở từng mức cô lập.
- Khóa hàng, khóa bảng, thời gian chờ khóa và deadlock. Nhận diện tác động của giao dịch kéo dài và trạng thái `idle in transaction`. Thiết kế retry cho lỗi giao dịch phù hợp ở tầng ứng dụng.
- Tìm hiểu đường đi của một lệnh ghi qua WAL, buffer, checkpoint và crash recovery. Liên hệ WAL với khả năng khôi phục và sao chép dữ liệu.
- [Transaction và MVCC](../docs/guide/sql/transactions.md) · [Cơ chế MVCC](../docs/operations/high-level-database-concepts/co-che-mvcc.md) · [Cơ chế WAL](../docs/operations/high-level-database-concepts/co-che-write-ahead-log-wal.md).

## Trước khi đưa vào production

### 4. Xác thực, phân quyền và bảo vệ dữ liệu

- Tách role ứng dụng, migration, quản trị và giám sát. Kiểm tra quyền ở database, schema và object qua `GRANT`, `REVOKE`, ownership và default privileges.
- Đọc thứ tự luật `pg_hba.conf`, thiết lập SCRAM và TLS, quản lý secret và xoay vòng thông tin đăng nhập. Kiểm tra kết nối bằng chính role ứng dụng.
- Kiểm soát quyền đọc dữ liệu nhạy cảm. Học row-level security nếu phân tách dữ liệu theo tenant và ẩn danh dữ liệu production trước khi dùng cho môi trường thử nghiệm.
- [Roles và Security](../docs/operations/security.md).

### 5. Sao lưu, khôi phục và PITR

- Xác định **RPO** (lượng dữ liệu có thể chấp nhận mất, tính theo thời gian) và **RTO** (thời gian mục tiêu để khôi phục dịch vụ). Dùng hai mục tiêu này để chọn cách sao lưu và tần suất diễn tập.
- Thực hành sao lưu logic bằng `pg_dump` và `pg_restore`. Xác định cách khôi phục các đối tượng toàn cụm như role. Nắm backup vật lý bằng `pg_basebackup` và cách lưu trữ WAL để khôi phục về một thời điểm (PITR).
- Đặt chính sách lưu giữ và giám sát backup, WAL archive. Khôi phục vào môi trường riêng, kiểm tra dữ liệu bằng truy vấn nghiệp vụ và đối chiếu mức mất dữ liệu và thời gian phục hồi với RPO/RTO.
- [Backup và Restore](../docs/operations/backup-restore.md).

### 6. Giám sát, log và cảnh báo

- Dùng `pg_stat_activity`, wait events, `pg_locks` và `pg_stat_statements` để tìm phiên đang chờ và truy vấn tiêu tốn tài nguyên. Đọc log truy vấn chậm và log chờ khóa, đồng thời kiểm soát dữ liệu nhạy cảm trong log.
- Ghi baseline cho độ trễ p95 của ứng dụng, thông lượng, lỗi, số kết nối, CPU, RAM và I/O. Đối chiếu cùng cửa sổ thời gian với lock waits, dung lượng ổ đĩa, tốc độ sinh WAL và replication lag nếu có replica.
- Thiết lập cảnh báo theo mục tiêu dịch vụ và xu hướng tăng trưởng. Ưu tiên dung lượng sắp cạn, backup quá hạn, lưu trữ WAL lỗi, kết nối gần đầy và replica tụt xa. Gắn cảnh báo với người phụ trách và runbook.
- [Theo dõi truy vấn](../docs/operations/monitoring.md).

### 7. VACUUM, autovacuum và bảo trì định kỳ

- Liên hệ MVCC với dead tuples, bloat và nguy cơ transaction ID wraparound. Theo dõi tuổi transaction ID, thống kê bảng và tiến trình vacuum. Xác định giao dịch hoặc replication slot nào giữ lại dữ liệu cũ.
- Phân biệt mục đích và tác động khóa của `VACUUM`, `ANALYZE`, `VACUUM FULL` và `REINDEX`. Hiểu khi nào cần cập nhật thống kê và khi nào cần lên lịch can thiệp vì dung lượng.
- Đọc thông số autovacuum theo bảng và điều chỉnh dựa trên tốc độ ghi, tiến độ vacuum, I/O và độ trễ ứng dụng.
- [VACUUM và ANALYZE](../docs/operations/vacuum.md) · [Xử lý idle in transaction](../docs/best-practices/issues/xu-ly-bay-idle-in-transaction.md).

## Vận hành và mở rộng theo nhu cầu dự án

### 8. Đọc execution plan và tối ưu truy vấn

- Chọn truy vấn theo tổng thời gian và tần suất từ `pg_stat_statements` hoặc theo độ trễ của luồng nghiệp vụ. Chạy `EXPLAIN (ANALYZE, BUFFERS)` trong môi trường thử nghiệm vì lệnh này thực thi truy vấn và có thể làm thay đổi dữ liệu.
- Đọc scan, join, sort, số dòng ước tính và thực tế, số vòng lặp, buffer và ghi ra tệp tạm. Kiểm tra thống kê khi planner ước tính sai đáng kể.
- Ưu tiên B-tree, thứ tự cột trong index nhiều cột, partial index và expression index. Học GIN và BRIN theo đặc điểm truy vấn và dữ liệu. Đo lại độ trễ, I/O, dung lượng và chi phí ghi sau thay đổi.
- [EXPLAIN ANALYZE](../docs/guide/performance/explain.md) · [Indexing](../docs/guide/performance/indexes.md) · [Quy trình tối ưu truy vấn](../docs/guide/performance/query-tuning.md).

### 9. Kết nối, pooling và tài nguyên

- Lập ngân sách kết nối theo số tiến trình hoặc bản sao của ứng dụng, chừa chỗ cho tác vụ vận hành. Phân biệt thời gian chờ ở pool, thời gian kết nối và thời gian thực thi SQL.
- Chọn chế độ session hoặc transaction pooling trong PgBouncer. Kiểm tra tính tương thích của session state và prepared statements với driver, phiên bản và cấu hình thực tế.
- Đặt `statement_timeout`, `lock_timeout` và `idle_in_transaction_session_timeout` theo tác vụ. Đo CPU, I/O và bộ nhớ ở mức tải thực tế trước khi đổi `max_connections`, `work_mem`, `shared_buffers` hoặc thiết lập checkpoint.
- [Chẩn đoán lỗi kết nối](../docs/troubleshooting/connections.md).

### 10. Migration schema và xử lý dữ liệu lớn

- Dự đoán lock, khả năng rewrite bảng và lượng WAL phát sinh của DDL. Thử trên staging có dữ liệu đại diện. Xác định điều kiện dừng và phương án rollback hoặc sửa tiến.
- Triển khai theo mô hình expand–contract khi cần tương thích với hai phiên bản ứng dụng. Chia lô backfill có thể tiếp tục khi gián đoạn. Tìm hiểu `CREATE INDEX CONCURRENTLY` và `NOT VALID` kết hợp `VALIDATE CONSTRAINT` cho loại ràng buộc được hỗ trợ.
- Dùng partitioning khi hỗ trợ rõ ràng cho truy vấn hoặc vòng đời dữ liệu. Kiểm tra partition pruning, kế hoạch lưu giữ và cách tách partition cũ. Đo chi phí bảo trì khi nhập, sửa hoặc xóa nhiều dữ liệu.

### 11. Replication và tính sẵn sàng cao

- Phân biệt physical streaming replication với logical replication theo mục đích sử dụng. Hiểu độ trễ đọc trên replica và đánh đổi về độ trễ ghi, tính sẵn sàng và nguy cơ mất dữ liệu khi chọn chế độ đồng bộ hoặc bất đồng bộ.
- Giám sát gửi, nhận và replay WAL, độ trễ và WAL bị giữ lại bởi replication slots. Lập quy trình switchover, failover, cô lập primary cũ và đưa nó trở lại cụm.
- Diễn tập mất primary. Kiểm tra ứng dụng kết nối lại, đọc và ghi đúng máy chủ, rồi đo thời gian gián đoạn. Tìm hiểu Patroni hoặc cơ chế HA của dịch vụ managed khi dự án có yêu cầu tương ứng.

### 12. Nâng cấp và chuyển môi trường

- Lập lịch cập nhật minor. Với nâng cấp major, đối chiếu extension, driver và công cụ backup, sau đó chọn `pg_upgrade`, dump/restore hoặc logical replication theo cấu hình và thời gian dừng cho phép.
- Chạy thử toàn bộ quy trình trên bản sao. Đo thời gian, kiểm tra tính đúng đắn của dữ liệu, hành vi ứng dụng và hiệu năng truy vấn trước khi chuyển lưu lượng.
- Đặt mốc quyết định quay lại, làm rõ cách xử lý các lần ghi sau cutover và theo dõi chỉ số sau nâng cấp.

### 13. Dung lượng và tự động hóa vận hành

- Dự báo tăng trưởng table, index, WAL, backup và tệp tạm. Tính chỗ trống cần cho các đợt backfill, tạo index và bảo trì. Lập kế hoạch lưu giữ dữ liệu dựa trên tốc độ tăng thực tế.
- Dùng `pgbench` hoặc tải đại diện cho ứng dụng để ghi baseline và kiểm tra tác động của thay đổi. Phân biệt tải giao dịch ngắn với truy vấn phân tích dài khi chia tài nguyên.
- Tự động hóa kiểm tra backup, cảnh báo, lưu cấu hình và các tác vụ định kỳ. Kiểm tra kết quả tác vụ, ghi log và định rõ cách chạy lại khi lỗi. Đi sâu vào operator Kubernetes, công cụ điều phối cụm hoặc sharding khi bài toán dự án yêu cầu.

### 14. Runbook xử lý sự cố

- **Kết nối lỗi hoặc pool đầy** — Kiểm tra đường kết nối, xác thực, số phiên và thời gian chờ pool. Khoanh vùng tiến trình hoặc tác vụ chiếm kết nối.
- **Truy vấn chậm hoặc bị khóa** — Dò chuỗi phiên chặn, tuổi giao dịch và wait events. Đối chiếu truy vấn, execution plan và I/O với baseline trước khi can thiệp.
- **Ổ đĩa sắp đầy hoặc replica bị trễ** — Phân biệt tăng trưởng dữ liệu, tệp tạm, lỗi WAL archive và replication slot giữ WAL. Kiểm tra lại tốc độ tăng dung lượng và độ trễ sau khi xử lý.
- **Mất primary hoặc ghi nhầm dữ liệu** — Xác định khi nào chuyển sang standby và khi nào phục hồi bằng PITR. Xác nhận ứng dụng hoạt động và kiểm tra dữ liệu sau phục hồi.
- [Truy vấn bị khóa](../docs/troubleshooting/locking.md) · [Lỗi kết nối](../docs/troubleshooting/connections.md).

## Bài thực hành tổng hợp

Dùng một database đơn hàng trên môi trường thử nghiệm cho cả bốn bài. Lưu kết quả đo và các bước xử lý để dùng lại khi viết bài cho handbook.

| Bài thực hành | Kết quả cần ghi lại |
| --- | --- |
| Khôi phục sau thao tác xóa nhầm | Khôi phục về trước thời điểm xóa, xác nhận số đơn hàng và tổng tiền, đo mức mất dữ liệu và thời gian phục hồi. |
| Điều tra giao dịch giữ khóa | Tìm phiên chặn và phiên bị chặn, xác định câu lệnh gây chờ, đối chiếu thời gian chờ trước và sau khi xử lý. |
| Tối ưu truy vấn danh sách đơn hàng | Lưu execution plan và độ trễ trước và sau thay đổi, xác nhận kết quả truy vấn tương đương và ghi nhận chi phí của index nếu có. |
| Triển khai thay đổi schema khi có tải | Ghi thời gian giữ khóa, độ trễ ứng dụng và tiến độ backfill, kiểm tra tương thích với ứng dụng cũ và diễn tập phương án quay lại. |

## Tài liệu tham chiếu

- Xem các nhánh kiến thức và công cụ để đào sâu theo từng chủ đề trong [sơ đồ PostgreSQL DBA Roadmap](https://roadmap.sh/pdfs/roadmaps/postgresql-dba.pdf).
- Tra cứu cấu hình, bảo trì, backup và giám sát tại [PostgreSQL Server Administration](https://www.postgresql.org/docs/current/admin.html).
- Đọc về cơ chế truy cập đồng thời và tối ưu SQL tại [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html) và [Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html).

Khi tra cứu cú pháp hoặc thông số, chọn đúng phiên bản PostgreSQL đang chạy trong dự án.
