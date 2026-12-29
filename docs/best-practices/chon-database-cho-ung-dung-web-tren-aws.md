---
description: Chọn RDS PostgreSQL, Aurora hay DynamoDB cho ứng dụng web trên AWS. Thực hành triển khai Multi-AZ, giám sát, xử lý sự cố và khôi phục đơn hàng.
---

# Chọn và vận hành database cho ứng dụng web trên AWS

Khách bấm **Đặt hàng**, thanh toán thành công, nhưng trang web báo hết thời gian chờ. Khách bấm lần nữa. Làm sao biết đã có đơn, tránh trừ kho hai lần và tìm lại giao dịch nếu đúng lúc đó database chuyển máy chủ?

Bài này đi từ yêu cầu của một website bán hàng đến quyết định chọn database, triển khai, đặt cảnh báo và diễn tập phục hồi. Phần thực hành dùng **Amazon RDS for PostgreSQL, kiểu Multi-AZ DB instance**. Các mục so sánh chỉ rõ khi nào nên đổi sang Aurora, DynamoDB hoặc phương án khác.

| Tôi cần làm gì? | Bắt đầu từ đâu? |
| --- | --- |
| Chọn kiến trúc và ước tính chi phí | [So sánh dịch vụ](#chon-dich-vu) và [tính công suất](#kien-truc) |
| Chuẩn bị đưa API lên production | [Triển khai](#trien-khai), [chống đơn trùng](#thu-gui-lai) và [checklist nghiệm thu](#checklist) |
| Nhận bàn giao vận hành | [Thiết lập giám sát](#giam-sat), [kế hoạch backup](#backup) và [diễn tập chuyển vùng](#su-co) |

!!! tip "Nếu đang xử lý sự cố"

    Mở [bảng chẩn đoán](#chan-doan) khi API chậm hoặc hết kết nối, [quy trình PITR](#pitr) khi ghi sai dữ liệu, [kịch bản failover](#su-co) khi mất máy chủ hoặc mất cả Region. Nếu đang thiết kế hệ thống, bắt đầu từ các thao tác cần giữ nhất quán.

??? note "Các thuật ngữ AWS dùng trong bài"

    - **Region** là vùng địa lý của AWS. Một **Availability Zone (AZ)** là một miền hạ tầng tách biệt trong Region. Đặt hệ thống ở hai AZ nhằm giảm ảnh hưởng khi một AZ mất khả năng phục vụ.
    - **High availability (HA)** là khả năng duy trì dịch vụ khi có lỗi. **Disaster recovery (DR)** là kế hoạch phục hồi sau sự cố vượt khả năng xử lý tại chỗ, chẳng hạn mất cả Region.
    - **DB instance** là đơn vị máy chủ database được quản lý. **Endpoint** là địa chỉ kết nối do dịch vụ cung cấp. **Failover** là việc chuyển vai trò phục vụ sang máy dự phòng.
    - **VPC** là mạng riêng trên AWS. **Security group** kiểm soát lưu lượng tới và đi từ tài nguyên. **IAM** quyết định danh tính nào được phép thực hiện thao tác AWS nào. **KMS** quản lý khóa mã hóa.
    - **Connection pool** giữ sẵn các kết nối để ứng dụng mượn và trả lại. **Worker** là tiến trình xử lý tác vụ nền như gửi thông báo hoặc đồng bộ dữ liệu.

## 1. Viết yêu cầu trước khi chọn dịch vụ {#yeu-cau}

### Từ màn hình web đến điều kiện đúng của dữ liệu

Hãy cùng người phụ trách nghiệp vụ đi qua từng màn hình. Ghi lại khóa dùng để tìm dữ liệu, những thay đổi phải thành công cùng nhau và thời gian người dùng có thể chấp nhận nhìn thấy dữ liệu cũ.

| Thao tác | Điều kiện phải giữ | Cách phục vụ trong ví dụ |
| --- | --- | --- |
| Xem sản phẩm | Mô tả có thể cũ 60 giây, giá cuối cùng phải đúng lúc chốt đơn | Cho phép cache mô tả. Kiểm tra lại giá và tồn kho trên writer khi đặt hàng |
| Đặt hàng | Một yêu cầu chỉ tạo một đơn. Hai khách cùng mua món cuối chỉ một người giữ được hàng | Dùng khóa duy nhất theo khách và yêu cầu, cập nhật kho có điều kiện trong cùng transaction |
| Mở trang xác nhận | Khách vừa đặt xong phải thấy ngay đơn của mình | Đọc từ writer, lọc cả chủ sở hữu và mã đơn |
| Nhận thông báo thanh toán | Cổng thanh toán có thể gửi lại cùng sự kiện | Kiểm tra chữ ký, lưu mã sự kiện duy nhất theo nhà cung cấp, đối chiếu số tiền và trạng thái trước khi ghi |
| Xem báo cáo doanh thu | Chấp nhận trễ 15 phút, cần biết dữ liệu cập nhật đến đâu | Tách tác vụ tổng hợp, hiển thị mốc dữ liệu cuối và đối soát với sổ thanh toán |

**Writer** là đầu nhận lệnh ghi. **Reader** là máy phục vụ đọc có thể chưa nhận hoặc áp dụng xong thay đổi mới nhất. Quyết định chấp nhận dữ liệu cũ thuộc về từng chức năng. Tỷ lệ 90% request đọc chưa đủ để kết luận có thể đẩy 90% lưu lượng sang reader.

### Đặt mục tiêu đo được

Ví dụ giả định có 500 HTTP request/giây lúc cao điểm, trong đó 40 lượt đặt hàng/giây. Hiện có 80 GiB dữ liệu gồm bảng và index, tăng 5 GiB/tháng. Đội dự kiến chịu được đợt tăng gấp đôi trong 10 phút. Thu thập thêm phân bố theo khách hàng và sản phẩm. Hai trăm người mua cùng một mã hàng tạo kiểu tranh chấp khác với hai trăm người mua hai trăm mã hàng.

- **SLO (Service Level Objective)** là mục tiêu chất lượng dịch vụ. Ví dụ trong tháng, 99,9% yêu cầu đặt hàng hợp lệ nhận đúng kết quả. Theo dõi riêng độ trễ p95 của API tạo đơn dưới 400 ms, chưa tính thời gian khách xác thực thanh toán. p95 bằng 400 ms nghĩa là 95% mẫu hoàn tất trong 400 ms hoặc sớm hơn.
- **RPO (Recovery Point Objective)** là khoảng dữ liệu có thể mất tính theo thời gian. Nếu hệ thống dừng lúc 10:00 UTC và chỉ phục hồi được tới 09:52, khoảng mất tiềm tàng là 8 phút. Cần đối soát ID giao dịch để biết số đơn thực sự thiếu.
- **RTO (Recovery Time Objective)** là thời gian tối đa cho phép từ lúc luồng nghiệp vụ bị gián đoạn đến khi luồng đó hoạt động đúng trở lại. Cộng cả thời gian phát hiện, quyết định, đổi cấu hình, kiểm tra và mở lại dịch vụ. Trạng thái `available` của RDS chỉ là một mốc trong quá trình này.

| Sự cố | Mục tiêu minh họa | Phép thử quyết định có thể đưa vào production |
| --- | --- | --- |
| Mất một Availability Zone (AZ) trong Region | Giữ đủ đơn đã xác nhận, phục vụ lại trong 5 phút | Cho chuyển vai trò trên staging dưới tải, tra lại mọi ID đã xác nhận và đo thời điểm API hồi phục |
| Một lệnh sửa nhầm trạng thái | Giữ cả đơn hợp lệ tạo sau lệnh sai, sửa xong trong 2 giờ kể từ khi phát sinh lỗi | Phục hồi bản riêng, lấy đúng các dòng cần sửa rồi đối chiếu thay đổi mới hơn |
| Mất cả AWS Region | RPO 15 phút, RTO 4 giờ | Đo tuổi điểm phục hồi ở Region đích và thời gian dựng lại **toàn bộ** ứng dụng tại đó |

Các số trên là yêu cầu giả định để đánh giá thiết kế. Nếu lần diễn tập mất 5 giờ thì phương án phục hồi từ backup chưa đạt RTO 4 giờ. Đội cần rút ngắn khâu chậm nhất, chuẩn bị sẵn hạ tầng hoặc chọn cơ chế dự phòng khác. Xem [AWS Well-Architected về RPO và RTO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html).

## 2. Chọn loại database theo cách ứng dụng truy cập dữ liệu {#chon-dich-vu}

| Nhu cầu chính | Lựa chọn đáng thử | Điều cần chứng minh trước khi chọn |
| --- | --- | --- |
| Đơn hàng, tồn kho, hóa đơn có quan hệ, cần khóa ngoại, SQL và transaction | RDS for PostgreSQL. Nếu ứng dụng đã phụ thuộc MySQL, đánh giá RDS for MySQL trước khi đổi engine | Phiên bản, extension, chi phí HA và độ trễ commit đáp ứng yêu cầu |
| Vẫn cần SQL PostgreSQL, cần nhiều máy đọc, điều chỉnh compute theo tải hoặc dự phòng liên Region bằng Aurora Global Database | Aurora PostgreSQL-Compatible | Chạy lại migration, truy vấn và extension trên Aurora. Đo tải writer khi mất reader và chi phí I/O |
| Tra cứu theo khóa đã biết, ví dụ giỏ hàng theo khách, trạng thái phiên hoặc thông tin thiết bị | Amazon DynamoDB | Viết được partition key, sort key và truy vấn cho từng màn hình. Thử tải lệch về một khóa, tính chi phí ghi thêm index |
| Cần ghi SQL chủ động tại nhiều Region | Đánh giá riêng Amazon Aurora DSQL | Kiểm tra phạm vi tương thích PostgreSQL, giới hạn transaction, xung đột ghi và Region hỗ trợ. Phân biệt với Aurora PostgreSQL có một writer trong mô hình Global Database thông thường |
| Cần quyền hệ điều hành, module hoặc bản dựng bắt buộc mà dịch vụ quản lý không hỗ trợ | PostgreSQL tự quản lý trên EC2 | Có người trực chịu trách nhiệm vá lỗi, sao lưu WAL, kiểm thử restore, bầu primary, cô lập primary cũ và theo dõi ổ đĩa |

Dùng [hướng dẫn chọn database của AWS](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/databases-on-aws-how-to-choose.html) để rà lại các mô hình dữ liệu. Với yêu cầu ghi đa vùng, xem [kiến trúc Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html) và [mức tương thích với PostgreSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with.html).

### Khi nào nên tách một phần dữ liệu khỏi PostgreSQL?

**Giỏ hàng trên DynamoDB.** Nếu thao tác chủ yếu là xem giỏ và đổi số lượng từng sản phẩm, có thể dùng `PK = CART#<customer_id>`, `SK = SKU#<sku>`. Dùng `Query` theo PK để đọc giỏ, cập nhật một item kèm điều kiện phiên bản để tránh hai tab ghi đè nhau.

Nếu phải đọc ngay thay đổi, dùng strongly consistent read trên bảng khi phù hợp. Global secondary index (GSI) chỉ hỗ trợ eventual consistency. DynamoDB có transaction cho nhiều item, nhưng ứng dụng vẫn phải thiết kế khóa theo các truy vấn cần phục vụ. [Tính nhất quán khi đọc](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) và [transaction DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) mô tả các giới hạn.

Khi triển khai, so sánh chế độ on-demand với provisioned theo biểu đồ tải, giới hạn quyền IAM theo bảng và thao tác, bật tính năng khôi phục tại một thời điểm (point-in-time recovery, PITR) nếu cần giữ giỏ. Theo dõi `ReadThrottleEvents`, `WriteThrottleEvents`, `SuccessfulRequestLatency` cùng độ trễ phía SDK. Nếu chỉ một khách lớn bị chậm, tìm khóa nóng trước khi tăng công suất cả bảng.

Khi phục hồi, DynamoDB PITR tạo bảng mới. Đối chiếu index, quyền, TTL và luồng sự kiện trước khi chuyển ứng dụng. Xem [chẩn đoán khóa nóng](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-key-range-limit-exceeded-mitigation.html), [metric DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/metrics-dimensions.html) và [cách PITR hoạt động](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html).

**Đọc danh mục lặp lại.** Chỉ thêm ElastiCache sau khi đo được truy vấn nào lặp lại và tỷ lệ trúng cache cần đạt. Đặt TTL theo mức dữ liệu cũ cho phép, xóa hoặc đổi phiên bản khóa sau commit, giới hạn số request đồng thời nạp lại cùng khóa. Thử tắt cache khi đang có tải. Nếu database quá tải, cần giới hạn lưu lượng hoặc phục vụ bản mô tả cũ trong giới hạn đã thống nhất.

**Tìm kiếm và báo cáo.** Có thể xây index tìm kiếm trên OpenSearch hoặc tách báo cáo quét lịch sử sang kho phân tích như Redshift. Giữ nguồn dữ liệu gốc, đo độ trễ đồng bộ và thử dựng lại dữ liệu dẫn xuất. Khi đơn đã commit nhưng thao tác ghi sang hệ thống thứ hai thất bại, một hàng đợi sự kiện bền vững giúp xử lý tiếp. [Ví dụ outbox](#thu-gui-lai) minh họa cách ghi yêu cầu phát sự kiện cùng transaction tạo đơn.

### Hai ví dụ có quyết định khác nhau

- **Website nội dung dùng CMS phụ thuộc MySQL** có 95% lượt đọc bài công khai. Thử RDS for MySQL với cache HTTP ở CloudFront, đo tỷ lệ trúng cache, độ trễ khi biên tập viên xuất bản và tải DB khi cache hết hạn. Kiểm tra plugin trước khi cân nhắc đổi engine. Chọn Multi-AZ nếu thời gian khôi phục Single-AZ vượt mức gián đoạn cho phép.
- **Cổng tra cứu trạng thái vận đơn** chủ yếu đọc theo mã vận đơn và hiển thị lịch sử đã sắp xếp. Thử DynamoDB với partition key là mã vận đơn, sort key gồm thời gian và ID sự kiện. Nếu phát sinh yêu cầu tìm theo khách, tháng và trạng thái, thiết kế thêm đường truy cập rồi so chi phí index với truy vấn quan hệ. Kiểm tra phân quyền trước khi trả kết quả theo mã.

### Quyết định cho website mẫu

Bắt đầu với **một RDS PostgreSQL Multi-AZ DB instance**, lưu đơn, kho và giỏ trong cùng database. Cách này cho phép kiểm tra ràng buộc và cập nhật nguyên tử bằng SQL, đồng thời có máy dự phòng ở AZ khác. Chưa có số đo buộc phải vận hành thêm một kho dữ liệu. Đặt lịch xem lại quyết định nếu báo cáo chiếm tài nguyên của checkout, một writer không đạt SLO khi thử tải hoặc phục hồi chéo Region vượt RTO.

## 3. Chọn kiến trúc chịu lỗi và tính chi phí {#kien-truc}

### Phân biệt các kiểu triển khai PostgreSQL

Dự phòng trong một Region giúp xử lý lỗi ở cấp máy hoặc AZ. Khôi phục khi cả Region không phục vụ được cần một kế hoạch riêng.

| Kiểu triển khai | Ghi và dự phòng | Đường đọc và điểm cần lưu ý |
| --- | --- | --- |
| RDS Single-AZ | Một DB instance, thiếu standby tự động tiếp quản ở AZ khác | Phù hợp khi chấp nhận thời gian thay máy hoặc restore, ví dụ môi trường phát triển |
| [RDS Multi-AZ DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) | Một primary, một standby đồng bộ ở AZ khác. RDS tự chuyển vai trò khi cần | Standby không nhận truy vấn của ứng dụng. Đo chi phí latency khi commit đồng bộ |
| [RDS Multi-AZ DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html) | Một writer và hai reader ở ba AZ. Sao chép bán đồng bộ cần ít nhất một reader xác nhận thay đổi để commit | Hai reader phục vụ đọc và có thể tiếp quản. Xác nhận nhận thay đổi chưa đảm bảo mọi reader đã áp dụng xong |
| [RDS read replica](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html) | Bản sao bất đồng bộ tạo thêm từ nguồn phù hợp. Khi promote, replica trở thành DB độc lập | Endpoint riêng cho truy vấn chịu được trễ. Đội vận hành phải chủ động promote và đổi đường kết nối khi dùng cho DR |
| [Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html) | Các instance dùng chung cluster volume có dữ liệu nhân bản qua nhiều AZ. Đặt ít nhất một Aurora Replica ở AZ khác để có máy sẵn sàng tiếp quản | Dùng cluster endpoint cho ghi. Reader endpoint phân phối **kết nối** giữa các replica. Khi không có replica, nó trỏ về writer |

Với Aurora, chọn thứ tự ưu tiên promote và bảo đảm máy được chọn đủ năng lực chịu tải ghi. Nếu các kết nối trong pool tồn tại lâu, số truy vấn trên các reader có thể lệch nhau. Theo dõi từng instance và dùng role chỉ đọc ngay cả khi kết nối qua [reader endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html).

Nếu tải thay đổi theo chiến dịch, so sánh Aurora provisioned với [Aurora Serverless](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html). Đặt dải công suất theo Aurora Capacity Unit (ACU), chạy thử bước nhảy từ tải nền lên tải đỉnh và theo dõi độ trễ trong lúc tăng công suất. Với phiên bản hỗ trợ [tự tạm dừng ở 0 ACU](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html), đo độ trễ lần gọi đầu sau khi nghỉ trước khi bật cho API có SLO chặt.

### Sơ đồ cho website mẫu

```mermaid
flowchart TB
    U["Trình duyệt"] -->|"HTTPS"| LB["Application Load Balancer"]
    LB --> A["API · AZ A"]
    LB --> B["API · AZ B"]
    A -->|"TLS"| E["DNS của RDS"]
    B -->|"TLS"| E
    W["Worker xử lý outbox"] -->|"TLS"| E
    E --> P["Primary · AZ A"]
    P -->|"Sao chép đồng bộ"| S["Standby · AZ B"]
    P -.-> M["CloudWatch và RDS Events"]
    M --> N["Cảnh báo cho người trực"]
```

Sơ đồ thể hiện trạng thái bình thường. Sau failover, tên DNS của DB instance vẫn giữ nguyên, địa chỉ IP bên dưới có thể thay đổi. Tên DNS ở đây là điểm kết nối logic của ứng dụng, không có thêm một proxy trong đường truyền. Ứng dụng phải bỏ kết nối hỏng, phân giải lại tên và mở kết nối mới. Với JVM, AWS khuyến nghị đặt thời gian lưu kết quả DNS thành công tối đa 60 giây. Kiểm tra cả DNS cache của hệ điều hành và pool trong [diễn tập failover](#su-co). Xem [cơ chế failover của RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html).

### Số kết nối tối đa cho phép

Tính riêng cho từng endpoint. Mỗi tiến trình có thể sở hữu pool riêng. Cần tính cả thời gian hai phiên bản ứng dụng cùng chạy khi rolling deploy.

```text
Kết nối tối đa từ ứng dụng
= số tiến trình API đồng thời cao nhất × kích thước pool mỗi tiến trình
+ số tiến trình worker đồng thời cao nhất × kích thước pool mỗi worker
+ kết nối từ cron, migration và công cụ khác
```

Giả sử sau khi trừ phần hệ thống dành riêng, quản trị và khoảng an toàn, đội cho phép các dịch vụ dùng tối đa **160 kết nối**. Đó là ngân sách đã chọn để thử tải, cần kiểm tra bằng `SHOW max_connections`, giới hạn role, mức dùng RAM và độ trễ khi tăng đồng thời.

- Lúc ổn định có 8 tiến trình API. Khi deploy có thể lên 12. Với pool 10, thêm 4 worker có pool 5 và 10 kết nối cho tác vụ khác, tổng là `12 × 10 + 4 × 5 + 10 = 150`.
- Nếu tăng pool API lên 15, tổng thành `210`. Khi tất cả tiến trình mở đủ kết nối, hệ thống vượt ngân sách 50 kết nối.
- Nếu trung bình 40 lượt đặt hàng/giây, mỗi lượt giữ một kết nối trong 50 ms thì riêng luồng này dùng trung bình `40 × 0,05 = 2` kết nối. Nếu giữ transaction mở trong 2 giây để đợi cổng thanh toán, con số thành `80`. Đây là ước lượng trung bình khi tải ổn định, chưa tính các API khác và các đợt dồn tải.

Đặt giới hạn thời gian đợi lấy kết nối và thời gian truy vấn theo hạn chót của request. Ví dụ với hạn chót 2 giây, dành tối đa 200 ms chờ pool, 1.200 ms cho toàn bộ công việc database và 600 ms cho phần còn lại. `statement_timeout` giới hạn từng câu lệnh. Ứng dụng vẫn cần quản lý tổng thời gian qua nhiều câu lệnh và các lượt thử lại.

Khi có Lambda hoặc tiến trình tăng giảm đột ngột, thử RDS Proxy để tái sử dụng kết nối database. So sánh số kết nối phía client và phía DB, `DatabaseConnectionsBorrowLatency` và `DatabaseConnectionsCurrentlySessionPinned`. Nếu một phiên phụ thuộc trạng thái riêng như bảng tạm, proxy có thể phải giữ nguyên kết nối cho phiên đó. Xem [cơ chế pinning](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-pinning.html) và [metric RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.monitoring.html).

### Dự trù chi phí và chọn cấu hình bằng phép thử

Sau 12 tháng, nếu tốc độ tăng giữ nguyên thì dữ liệu và index sẽ chiếm `80 + 12 × 5 = 140 GiB`. Với dung lượng khởi đầu 200 GiB, còn 60 GiB cho biến động, WAL, file tạm và thao tác như tạo lại index. Nếu một lần bảo trì cần thêm 80 GiB thì kế hoạch này thiếu dung lượng. Đo trên bản sao trước khi chốt.

Lập dự toán theo cùng Region và cùng mức chịu lỗi trên [AWS Pricing Calculator](https://calculator.aws/). Ghi ngày lấy giá, loại máy, thời gian chạy và giả định tăng trưởng để tháng sau có thể tính lại.

| Khoản tính | Dữ liệu cần điền vào dự toán |
| --- | --- |
| [RDS PostgreSQL](https://aws.amazon.com/rds/postgresql/pricing/) | Đơn giá theo đúng kiểu Single-AZ, Multi-AZ instance hoặc cluster, số giờ chạy, storage, IOPS và throughput mua thêm. Tránh cộng standby hai lần nếu giá đã gồm Multi-AZ |
| [Aurora](https://aws.amazon.com/rds/aurora/pricing/) | Giờ chạy writer và reader hoặc ACU-giờ, storage, I/O theo cấu hình Standard hay I/O-Optimized, hạ tầng ở Region thứ hai nếu có |
| [DynamoDB](https://aws.amazon.com/dynamodb/pricing/) | Số lần và kích thước đọc/ghi theo chế độ, tính nhất quán, index, lưu trữ, replica và PITR |
| Chi phí đi kèm | Proxy, log và thời hạn giữ log, giám sát, backup vượt phần đi kèm, truyền dữ liệu, tài nguyên DR, thời gian chạy môi trường restore và công trực vận hành |

Chạy cùng một tập dữ liệu đã ẩn thông tin cá nhân trên từng cấu hình. Làm nóng 10 phút, giữ tải mục tiêu 30 phút, tăng gấp đôi 10 phút rồi trở về mức cũ. Mô phỏng cả sản phẩm bán chạy, cache trống và một đợt deploy. Ghi p95, p99, tỷ lệ lỗi, thời gian chờ pool, DB Load, số đơn đúng và chi phí dự kiến mỗi tháng. Loại phương án vi phạm điều kiện dữ liệu, SLO hoặc RPO/RTO trước khi so chi phí trên mỗi 1.000 đơn thành công.

## 4. Triển khai RDS PostgreSQL Multi-AZ {#trien-khai}

!!! info "Phạm vi kiểm thử"

    Các ví dụ SQL đã được chạy trên PostgreSQL 16.15 cục bộ, gồm thử hai phiên đặt hàng và phục hồi bằng WAL. Cú pháp Bash và tham số AWS CLI v2 được kiểm tra ngoại tuyến. Cần diễn tập trên tài khoản staging để kiểm chứng quyền IAM, giới hạn dịch vụ theo Region, TLS của RDS, chi phí, failover và thời gian phục hồi thực tế.

### Bước 1. Chuẩn bị mạng, danh tính và mã hóa

1. Chọn Region theo nơi người dùng truy cập, yêu cầu lưu trú dữ liệu và tính khả dụng của engine, loại máy, backup chéo vùng. Tách tài khoản thử nghiệm và production. Quản lý subnet, security group (SG), KMS key và database bằng hạ tầng dưới dạng mã để dựng lại được ở môi trường khác.
2. Tạo DB subnet group gồm các subnet riêng ở ít nhất hai AZ, còn địa chỉ IP để thay máy và bảo trì. Đặt `PubliclyAccessible=false`. Chạy API ở ít nhất hai AZ, tránh để cả hai bản API phụ thuộc một máy trung gian duy nhất.
3. SG của DB chỉ nhận TCP 5432 từ SG của API, worker và máy quản trị được phép. Nếu dùng RDS Proxy, cho ứng dụng tới SG của proxy và chỉ cho SG proxy tới DB trên đường này. Kiểm tra cả chiều đi, DNS, route và network ACL. Với máy quản trị, dùng đường mạng riêng có kiểm soát, chẳng hạn phiên qua Systems Manager.
4. Bật mã hóa storage bằng KMS. Xác minh quyền của người tạo, dịch vụ và vai trò khôi phục, kể cả ở Region đích. Tách quyền quản trị khóa khỏi quyền xóa backup. Giám sát việc vô hiệu hóa hoặc lên lịch xóa khóa. Một snapshot mã hóa sẽ vô dụng nếu bên phục hồi không thể giải mã.
5. Tách tài khoản quản trị, role sở hữu schema, role chạy migration, role ứng dụng và role quan sát. Chỉ cấp cho workload quyền đọc secret của chính nó, hoặc cấu hình IAM DB authentication nếu đội đã kiểm thử vòng đời token. Với subnet riêng, kiểm tra đường tới Secrets Manager qua VPC endpoint hoặc đường ra phù hợp.

Đối chiếu [cấu hình VPC cho RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html), [mã hóa dữ liệu](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html) và [quyền của rds_superuser](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Roles.rds_superuser.html). Trên RDS, đội vận hành làm việc qua API, parameter group và SQL trong phạm vi được cấp. Không có quyền SSH vào máy DB để chỉnh `pg_hba.conf`.

### Bước 2. Kiểm tra phiên bản và loại máy trong Region thực tế

Các khối `bash` sử dụng **Bash và AWS CLI v2** trong cùng phiên, với danh tính từ SSO hoặc IAM role đã được cấp quyền. Chạy phần tra cứu trước. Region và loại máy dưới đây chỉ dùng làm ví dụ. Đối chiếu mã tài khoản trả về với tài khoản thử nghiệm đã phê duyệt.

```bash
export AWS_REGION=ap-southeast-1
export AWS_PAGER=""
DB_ID=shop-stg-pg
DB_CLASS=db.m6g.large

aws sts get-caller-identity --query '[Account,Arn]' --output table
aws rds describe-db-engine-versions --engine postgres \
  --query 'DBEngineVersions[].[EngineVersion,DBParameterGroupFamily,Status]' \
  --output table
```

Nhập đúng phiên bản đầy đủ vừa chọn. Kiểm tra có dòng `gp3` với `MultiAZCapable`, `SupportsStorageEncryption` và `SupportsStorageAutoscaling` đều là `true`. Kiểm tra thêm dải dung lượng và hỗ trợ Database Insights của loại máy đó. Nếu kết quả rỗng, đổi phiên bản hoặc loại máy và chạy lại.

```bash
read -r -p "EngineVersion: " PG_VERSION
aws rds describe-orderable-db-instance-options \
  --engine postgres --engine-version "$PG_VERSION" \
  --db-instance-class "$DB_CLASS" \
  --query "OrderableDBInstanceOptions[?StorageType=='gp3'].[StorageType,MultiAZCapable,SupportsStorageEncryption,SupportsStorageAutoscaling,MinStorageSize,MaxStorageSize]" \
  --output table
```

Tạo trước DB parameter group riêng cùng `DBParameterGroupFamily`. Đặt `rds.force_ssl=1` để yêu cầu TLS. Kiểm tra danh sách [extension hỗ trợ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.FeatureSupport.Extensions.html) và `shared_preload_libraries` nếu dùng `pg_stat_statements`. Giữ các thư viện hiện có khi chỉnh danh sách. Sau thay đổi, kiểm tra [trạng thái pending-reboot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Modifying.html) và lên lịch khởi động lại nếu cần.

### Bước 3. Tạo DB instance thử nghiệm

!!! warning "Lệnh tạo tài nguyên có phí"

    Khối dưới minh họa cấu hình cho staging với hạ tầng mạng đã chuẩn bị. Điền ID thật sau khi kiểm tra tài khoản. Không chạy trực tiếp nếu database đã do Terraform hoặc CloudFormation quản lý. Hãy chuyển các thuộc tính sang cấu hình của công cụ đó và xem trước thay đổi.

```bash
read -r -p "AWS account ID đã phê duyệt cho staging: " EXPECTED_ACCOUNT
read -r -p "DB subnet group riêng: " SUBNET_GROUP
read -r -p "Security group ID của DB: " DB_SG
read -r -p "DB parameter group: " PARAM_GROUP
read -r -p "ARN của KMS key cho storage: " KEY_ARN

create_shop_staging() {
  local account
  account=$(aws sts get-caller-identity --query Account --output text) || return 1
  [[ -n "$EXPECTED_ACCOUNT" && "$account" == "$EXPECTED_ACCOUNT" ]] || return 1
  [[ "$DB_ID" == shop-stg-pg && "$AWS_REGION" == ap-southeast-1 ]] || return 1
  aws rds create-db-instance \
    --db-instance-identifier "$DB_ID" --db-name shop \
    --engine postgres --engine-version "$PG_VERSION" \
    --db-instance-class "$DB_CLASS" --multi-az \
    --storage-type gp3 --allocated-storage 200 --max-allocated-storage 500 \
    --storage-encrypted --kms-key-id "$KEY_ARN" \
    --db-subnet-group-name "$SUBNET_GROUP" --vpc-security-group-ids "$DB_SG" \
    --db-parameter-group-name "$PARAM_GROUP" --no-publicly-accessible \
    --master-username shopadmin --manage-master-user-password \
    --backup-retention-period 14 --preferred-backup-window 18:00-18:30 \
    --preferred-maintenance-window sun:20:00-sun:21:00 \
    --database-insights-mode standard \
    --enable-performance-insights --performance-insights-retention-period 7 \
    --enable-cloudwatch-logs-exports postgresql \
    --copy-tags-to-snapshot --deletion-protection \
    --tags Key=Environment,Value=staging Key=Service,Value=shop \
    --query 'DBInstance.[DBInstanceIdentifier,DBInstanceStatus]'
}
create_shop_staging
```

Các cửa sổ backup và bảo trì dùng **UTC**, tách giờ và cần phù hợp tải thực tế. Tại Việt Nam, 18:00 UTC là 01:00 hôm sau. `--max-allocated-storage` là trần tăng storage, không giới hạn tổng hóa đơn. Bật bảo vệ xóa vẫn cần giới hạn quyền sửa cấu hình và bảo vệ backup riêng.

!!! important "Quyết định về mật khẩu ảnh hưởng đến kiến trúc dự phòng"

    Mẫu trên để RDS quản lý mật khẩu **master** trong Secrets Manager. Theo [giới hạn tích hợp Secrets Manager của RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html), với PostgreSQL, cấu hình này hạn chế việc tạo read replica từ nguồn và không tương thích với RDS Blue/Green Deployments. Nếu cần các tính năng đó, thiết kế quy trình quản lý và xoay mật khẩu riêng trước khi chọn cấu hình. Secret của ứng dụng vẫn phải độc lập với secret quản trị.

Xem cú pháp [create-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html) và [Standard mode của Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DatabaseInsights.TurningOnStandard.html). Các cờ `performance-insights` trong CLI phục vụ thu thập dữ liệu chi tiết để phân tích trong CloudWatch Database Insights.

### Bước 4. Xác minh cấu hình và kết nối dưới quyền ứng dụng

Sau khi API tạo DB chấp nhận yêu cầu, chạy lại lệnh đọc dưới đây cho đến khi DB sẵn sàng. Nếu chờ quá thời gian dự tính, xem RDS Events trước khi thử tạo lại.

```bash
aws rds describe-db-instances --db-instance-identifier "$DB_ID" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Host:Endpoint.Address,AZ:AvailabilityZone,Standby:SecondaryAvailabilityZone,HA:MultiAZ,Public:PubliclyAccessible,Encrypted:StorageEncrypted,SG:VpcSecurityGroups,Param:DBParameterGroups,Days:BackupRetentionPeriod,Latest:LatestRestorableTime}' \
  --output json
```

Xác nhận `Status=available`, `HA=true`, hai AZ khác nhau, `Public=false`, `Encrypted=true`, đúng SG, parameter group đã áp dụng và `Days=14`. DB mới có thể chưa có `LatestRestorableTime`. Chờ đến khi có điểm khôi phục và thực hiện [bài thử PITR](#pitr) trước khi coi backup đã sẵn sàng.

Dùng quy trình quản trị riêng để tạo role đăng nhập `shop_app` và cấp quyền cho các bảng cần thiết sau migration. Ví dụ API tạo đơn cần `USAGE` trên schema, `SELECT` và `INSERT` trên đơn, quyền cập nhật cột tồn kho, quyền ghi outbox và quyền dùng sequence nếu kiểu cột yêu cầu. Worker nhận role khác. Kiểm thử cả trường hợp bị từ chối DDL và truy cập schema ngoài phạm vi. Kiểm tra quyền qua nhóm và `PUBLIC`.

Từ máy có đường mạng như ứng dụng, dùng tên DNS thật của RDS và CA bundle phù hợp từ [AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html). Ví dụ dưới dành cho role dùng mật khẩu qua kênh cấp phát an toàn. `psql` có thể hỏi mật khẩu tương tác. Tránh đưa mật khẩu vào đối số, lịch sử shell hoặc log CI.

```bash
export PGHOST="$(aws rds describe-db-instances --db-instance-identifier "$DB_ID" \
  --query 'DBInstances[0].Endpoint.Address' --output text)"
export PGPORT=5432 PGDATABASE=shop PGUSER=shop_app PGCONNECT_TIMEOUT=5
export PGSSLMODE=verify-full PGSSLROOTCERT=/etc/shop/rds-bundle.pem
export PGAPPNAME=shop-smoke
[[ "$PGHOST" == *.rds.amazonaws.com && -r "$PGSSLROOTCERT" ]] && psql -X -v ON_ERROR_STOP=1
```

Trong phiên SQL này, kiểm tra bằng chính kết nối đang mở.

```sql
SELECT current_database(), current_user, pg_is_in_recovery() AS is_standby,
       current_setting('transaction_read_only') AS read_only,
       ssl, version AS tls_version, cipher
FROM pg_stat_ssl
WHERE pid = pg_backend_pid();

SHOW max_connections;
SHOW statement_timeout;
SHOW lock_timeout;
SHOW idle_in_transaction_session_timeout;
```

Kỳ vọng `shop`, `shop_app`, `is_standby=false`, `read_only=off` và `ssl=true` trên primary. Kết quả này chưa chứng minh role có quyền ghi vào bảng cụ thể. Chạy thêm luồng ghi đơn thử với dữ liệu tách biệt.

Ở staging, thử CA sai và xác minh client từ chối kết nối. Thiết lập `verify-full` kiểm tra cả chuỗi chứng chỉ và hostname, trong khi `pg_stat_ssl` chỉ cho biết trạng thái mã hóa phía server. Xem [TLS trên RDS PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html) và [libpq SSL](https://www.postgresql.org/docs/current/libpq-ssl.html).

### Bước 5. Đưa thay đổi schema và ứng dụng lên production

- Chạy migration bằng một job riêng. Thêm cột mới cho phép giá trị rỗng, triển khai mã đọc được cả dữ liệu cũ và mới, cập nhật bù theo lô có điểm tiếp tục, kiểm tra rồi mới siết ràng buộc. Chỉ xóa cột cũ khi hết thời gian có thể quay về bản ứng dụng trước.
- Đặt `lock_timeout` cho phiên migration theo thời gian chấp nhận được. Với index lớn trên bảng đang ghi, đánh giá [CREATE INDEX CONCURRENTLY](https://www.postgresql.org/docs/current/sql-createindex.html), chạy ngoài transaction block và kiểm tra index không hợp lệ nếu lệnh thất bại. Đo dung lượng trống và WAL phát sinh trước khi chạy.
- Chuyển một phần lưu lượng sang phiên bản mới, theo dõi p95, lỗi tạo đơn, chờ pool và khóa. Ví dụ ngừng tăng lưu lượng khi lỗi vượt ngưỡng ở [mục giám sát](#giam-sat). Nếu schema còn tương thích, chuyển về phiên bản cũ. Nếu dữ liệu đã sai, cô lập đường ghi và áp dụng quy trình phục hồi.
- Ghi lịch cập nhật minor, kiểm thử major trên bản sao đã restore và lên lịch thay CA trước hạn. Kiểm tra ứng dụng có thể mở kết nối **mới** sau khi đổi secret hoặc chứng chỉ. Kết nối cũ còn sống có thể che lỗi cấu hình.

## 5. Thực hành gửi lại yêu cầu đặt hàng an toàn {#thu-gui-lai}

Sau khi gửi `COMMIT`, nếu socket đứt trước khi client nhận kết quả, có hai khả năng. Database đã commit hoặc transaction chưa thành công. Cả hai đều có thể hiện thành một lỗi mạng ở client. Nếu mỗi lần thử lại sinh mã yêu cầu mới, khách có thể nhận hai đơn.

Thiết kế API theo nguyên tắc **idempotency**. Client tạo một khóa cho một ý định mua hàng, lưu khóa cho tới khi có kết quả rõ ràng và gửi lại **cùng khóa, cùng nội dung**. Server lấy mã khách từ phiên đã xác thực. Khóa duy nhất trong DB ngăn tạo hai đơn cho cùng khách và cùng yêu cầu. Dùng cùng khóa với nội dung khác phải bị từ chối.

### Ví dụ SQL trên PostgreSQL 16

Mở một phiên `psql` riêng trong database lab với quyền tạo bảng tạm và function. Chạy các khối dưới trên cùng kết nối, trực tiếp tới PostgreSQL. Ví dụ dùng một sản phẩm mỗi đơn và giữ các thay đổi trong phiên lab. Mỗi lần gọi hàm là một transaction riêng khi bật autocommit mặc định. Khi đóng kết nối, các đối tượng tạm sẽ biến mất.

```sql
CREATE TEMP TABLE shop_stock (
    sku text PRIMARY KEY,
    available integer NOT NULL CHECK (available >= 0)
);

CREATE TEMP TABLE shop_orders (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id bigint NOT NULL,
    request_key text NOT NULL,
    sku text NOT NULL REFERENCES shop_stock(sku),
    qty integer NOT NULL CHECK (qty > 0),
    UNIQUE (customer_id, request_key)
);

CREATE TEMP TABLE shop_outbox (
    order_id bigint PRIMARY KEY REFERENCES shop_orders(id),
    event_type text NOT NULL
);

INSERT INTO shop_stock VALUES ('BOOK', 3);
```

Hàm dưới thử tạo đơn trước. Nếu gặp khóa đã tồn tại, hàm kiểm tra nội dung và trả ID cũ. Chỉ nhánh tạo mới được trừ kho. Điều kiện `available >= p_qty` được kiểm tra trong chính câu `UPDATE` để hai người mua đồng thời không cùng dựa vào một kết quả đọc kho cũ.

```sql
CREATE FUNCTION pg_temp.place_order(
    p_customer bigint, p_key text, p_sku text, p_qty integer
) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE
    v_order shop_orders%ROWTYPE;
BEGIN
    INSERT INTO shop_orders(customer_id, request_key, sku, qty)
    VALUES (p_customer, p_key, p_sku, p_qty)
    ON CONFLICT (customer_id, request_key) DO NOTHING
    RETURNING * INTO v_order;

    IF NOT FOUND THEN
        SELECT * INTO STRICT v_order
        FROM shop_orders
        WHERE customer_id = p_customer AND request_key = p_key;

        IF v_order.sku IS DISTINCT FROM p_sku
           OR v_order.qty IS DISTINCT FROM p_qty THEN
            RAISE EXCEPTION 'request_key reused with different data';
        END IF;
        RETURN v_order.id;
    END IF;

    UPDATE shop_stock
    SET available = available - p_qty
    WHERE sku = p_sku AND available >= p_qty;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'insufficient stock';
    END IF;

    INSERT INTO shop_outbox VALUES (v_order.id, 'order_created');
    RETURN v_order.id;
END;
$$;
```

Giả sử client làm mất phản hồi lần đầu và gửi lại nguyên yêu cầu.

```sql
SELECT pg_temp.place_order(42, 'cart-901', 'BOOK', 2) AS first_id;
SELECT pg_temp.place_order(42, 'cart-901', 'BOOK', 2) AS retry_id;

SELECT (SELECT count(*) FROM shop_orders) AS orders,
       (SELECT available FROM shop_stock WHERE sku = 'BOOK') AS remaining,
       (SELECT count(*) FROM shop_outbox) AS events;
```

Hai ID phải giống nhau. Kết quả cuối là **1 đơn, 1 sản phẩm còn lại, 1 sự kiện**. Thử riêng từng ca lỗi sau trong chế độ autocommit rồi chạy lại câu đếm. Mỗi ca phải báo lỗi và giữ nguyên cả ba giá trị.

| Lệnh thử | Điều cần quan sát |
| --- | --- |
| `SELECT pg_temp.place_order(42, 'cart-901', 'BOOK', 1)` | Cùng khóa nhưng số lượng khác, từ chối thay đổi ý nghĩa của yêu cầu cũ |
| `SELECT pg_temp.place_order(43, 'cart-902', 'BOOK', 2)` | Chỉ còn 1 sản phẩm. Lỗi thiếu kho làm rollback cả đơn vừa thêm |

Khi thử đồng thời trên PostgreSQL 16.15 với bảng dùng chung trong database lab, hai phiên gửi cùng khóa đều nhận ID 1. Hai khách khác nhau sau đó cùng mua sản phẩm cuối. Một giao dịch thành công, giao dịch kia báo thiếu hàng. Kết quả tính cả đơn đầu là 2 đơn, tồn kho 0 và 2 sự kiện. Phép thử kiểm tra tính đúng của transaction, chưa đo thông lượng trên AWS.

### Từ bài lab đến API thật

- Dùng bảng bền vững và dữ liệu bất biến để nhận diện toàn bộ yêu cầu, gồm giỏ, đơn vị tiền, phiên bản báo giá và các tùy chọn ảnh hưởng kết quả. Giữ khóa ít nhất trong suốt thời hạn có thể nhận lại request. Lưu kết quả nếu API cam kết trả nguyên phản hồi cũ. Bài lab chỉ lưu ID của lần thành công, chưa lưu phản hồi lỗi.
- Với `READ COMMITTED`, sau `ON CONFLICT DO NOTHING`, câu `SELECT` riêng có thể thấy bản ghi mà transaction khác vừa commit. Không xóa bản ghi nhận diện khi request còn có thể đến lại. Thử hai phiên trên bảng dùng chung ở staging vì bảng tạm trong bài chỉ có hiệu lực trong một phiên. Xem [transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) và [INSERT](https://www.postgresql.org/docs/current/sql-insert.html).
- Với giỏ nhiều mặt hàng, giữ kho theo một thứ tự SKU thống nhất để giảm deadlock. Khi gặp `40001` hoặc một deadlock `40P01` có thể thử lại, rollback rồi chạy lại **toàn bộ transaction** từ đầu. Giới hạn số lần, tăng khoảng chờ kèm độ lệch ngẫu nhiên và dừng khi hết thời gian của request. Không thử lại tự động với lỗi thiếu kho hoặc sai nội dung. Xem [hướng dẫn xử lý serialization failure](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html).
- Với kết quả commit chưa rõ, dùng kết nối mới tới writer, tra theo khách và khóa, hoặc gọi lại thao tác có cùng khóa. Khi chưa xác minh được, hiển thị trạng thái đang kiểm tra và cho phép tra cứu. Tránh để trình duyệt, API và worker cùng thử lại độc lập đến mức khuếch đại tải.
- Một worker đọc outbox sau commit và gửi sự kiện có ID ổn định. Nếu đã gửi nhưng chết trước khi đánh dấu hoàn tất, worker có thể phát lại. Bên nhận cần khử trùng lặp. Dùng khóa riêng ổn định khi gọi cổng thanh toán, kiểm tra trạng thái giao dịch bên ngoài trước khi thu lại tiền. Định nghĩa cả luồng nhả hàng nếu thanh toán hết hạn. Xem [Transactional outbox của AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html).

## 6. Giám sát production và đặt cảnh báo {#giam-sat}

### Dashboard đi từ trải nghiệm khách hàng vào database

Dùng cùng múi giờ UTC, đánh dấu thời điểm deploy, thay đổi parameter group và sự kiện RDS. Lưu mức bình thường theo giờ cao điểm, cuối tuần và các đợt khuyến mãi. Đặt `application_name` theo dịch vụ và phiên bản, đưa mã tương quan vào trace của ứng dụng. Tránh ghi mật khẩu, token, dữ liệu thẻ hoặc toàn bộ payload vào log.

| Lớp | Tín hiệu cần ghép trên cùng trục thời gian | Câu hỏi cần trả lời |
| --- | --- | --- |
| Nghiệp vụ và HTTP | Số lần tạo đơn, tỷ lệ thành công, p50/p95/p99, 5xx, timeout, thanh toán thành công chưa có đơn, tuổi sự kiện outbox chưa xử lý lâu nhất | Khách đang chậm, nhận lỗi hay bị sai dữ liệu? Tách hết hàng hợp lệ khỏi lỗi kỹ thuật |
| Ứng dụng | Số tiến trình, kết nối đang mượn/rảnh, thời gian chờ pool, số request đợi, số lượt thử lại và độ trễ cổng thanh toán | Thời gian nằm trước hay sau lúc lấy được kết nối? |
| RDS và hệ điều hành | `CPUUtilization`, `FreeableMemory`, `SwapUsage`, `DatabaseConnections`, `ReadLatency`, `WriteLatency`, `ReadIOPS`, `WriteIOPS`, `DiskQueueDepth` | CPU, bộ nhớ, I/O hay giới hạn kết nối đang cản trở? So sánh với mức nền dưới cùng lưu lượng |
| PostgreSQL | DB Load theo CPU và nhóm wait, SQL chiếm thời gian, transaction lâu, khóa, file tạm, bảng có dead tuples, lần autovacuum gần nhất | Truy vấn nào gây tải, truy vấn nào là nạn nhân chờ tài nguyên? |
| Dung lượng và dự phòng | `FreeStorageSpace`, `TransactionLogsDiskUsage`, tốc độ giảm dung lượng, độ trễ replica, tuổi điểm khôi phục, trạng thái backup/copy | Còn bao lâu để xử lý và bản sao nào đáp ứng RPO? |

Trong [CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DatabaseInsights.html), chọn khoảng thời gian có sự cố. DB Load biểu thị trung bình số phiên đang hoạt động, gồm cả chạy trên CPU và đang chờ. Tách theo wait rồi theo SQL, host và user. Nếu phần chờ khóa tăng, bổ sung CPU có thể vẫn để nguyên hàng chờ. Khi cần xem tiến trình OS, cấu hình [Enhanced Monitoring](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Monitoring.OS.html) với IAM role và chu kỳ thu thập phù hợp.

Lệnh tạo DB ở trên đã yêu cầu xuất [log PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Concepts.PostgreSQL.html) sang CloudWatch Logs. Kiểm tra log group `/aws/rds/instance/shop-stg-pg/postgresql`, đặt thời hạn lưu và giới hạn quyền đọc. Cân nhắc `log_lock_waits` và đặt ngưỡng `log_min_duration_statement` từ ngân sách truy vấn. Thử trước vì log SQL có thể chứa dữ liệu nhạy cảm và làm tăng chi phí.

!!! warning "Kiểm tra đúng metric, đơn vị và phạm vi"

    - [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html) dùng byte cho `FreeStorageSpace` và giây cho `ReadLatency`, `WriteLatency`, `ReplicaLag`. `DatabaseConnections` đếm kết nối mạng của client, có thể khác số dòng trong `pg_stat_activity`.
    - `ReplicaLag` áp dụng cho read replica hoặc reader tương ứng, không dùng để đo standby ẩn của Multi-AZ DB instance. Khi nguồn [RDS PostgreSQL không phát sinh giao dịch](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html), read replica có thể báo trễ tới 5 phút. Đối chiếu một mã kiểm tra vừa commit trước khi kết luận.
    - [Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.AuroraMonitoring.Metrics.html) dùng mili giây cho `AuroraReplicaLag` trên từng replica trong Region. Phân biệt `FreeLocalStorage` của instance với `VolumeBytesUsed` của cluster. Đo độ trễ sao chép liên Region riêng.

### Đặt ngưỡng theo hậu quả và thời gian còn lại

Các ngưỡng sau là điểm xuất phát **cho website mẫu**. Sau một chu kỳ tải điển hình, điều chỉnh theo SLO và kết quả diễn tập. Một cảnh báo gọi người trực cần có dịch vụ, môi trường, Region, DB ID, liên kết dashboard, người chịu trách nhiệm và bước đầu tiên.

| Điều kiện minh họa | Phản ứng |
| --- | --- |
| Tỷ lệ lỗi kỹ thuật đặt hàng vượt 1% trong 3 trên 5 phút, mỗi phút có ít nhất 100 yêu cầu | Gọi người trực ứng dụng. Kiểm tra deploy, pool và DB Load. Với lưu lượng thấp, dùng thêm giao dịch kiểm tra định kỳ không thu tiền thật |
| p95 vượt 400 ms trong 5 phút hoặc p95 chờ pool vượt 200 ms | Phân tích trace để tách thời gian chờ kết nối, SQL và dịch vụ ngoài. Xử lý khẩn nếu kèm timeout |
| Tổng số kết nối dịch vụ đo tại pool vượt 128 trong ngân sách 160 trong 5 phút | Kiểm tra số tiến trình, deploy chồng lấn, session rò rỉ và transaction giữ lâu |
| Dung lượng trống dưới 40 GiB hoặc dự báo đầy trong 6 giờ | Báo cho đội database. Tính tốc độ giảm và thời gian thực tế cần để tăng storage hoặc ngừng tác vụ ghi |
| Tuổi điểm restore mới nhất tại Region dự phòng vượt 10 phút, mục tiêu RPO 15 phút | Cảnh báo sớm, kiểm tra lỗi copy và quyền KMS. Khi vượt 15 phút, báo rõ mức vi phạm cho người phụ trách DR |

Ví dụ còn 40 GiB, đang mất 8 GiB/giờ, thời gian dự kiến tới khi đầy là `40 / 8 = 5 giờ` nếu tốc độ giữ nguyên. Nếu vừa bắt đầu nhập dữ liệu hàng loạt, đo lại theo cửa sổ ngắn hơn. Khi đã tăng ổ từ 200 lên 500 GiB, xem lại cả ngưỡng tuyệt đối và tỷ lệ trống.

### Tạo một CloudWatch alarm mẫu

Dùng SNS topic đã kết nối tới kênh trực thử nghiệm trong cùng Region. Lệnh [put-metric-alarm](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/put-metric-alarm.html) tạo hoặc cập nhật alarm cùng tên. Xác minh đúng tài khoản, DB ID và topic trước khi chạy. Phép tính `40 × 1024³ = 42949672960` đổi GiB thành byte.

```bash
read -r -p "ARN của SNS topic thử nghiệm: " SNS_ARN
aws cloudwatch put-metric-alarm \
  --alarm-name "$DB_ID-low-free-storage" \
  --alarm-description "Shop staging - kiểm tra WAL, tốc độ ghi và trần storage" \
  --namespace AWS/RDS --metric-name FreeStorageSpace \
  --dimensions "Name=DBInstanceIdentifier,Value=$DB_ID" \
  --statistic Minimum --period 60 --evaluation-periods 5 \
  --datapoints-to-alarm 3 --threshold 42949672960 \
  --comparison-operator LessThanThreshold --treat-missing-data missing \
  --alarm-actions "$SNS_ARN" --ok-actions "$SNS_ARN"
```

Với dữ liệu đầy đủ, 3 trong 5 điểm một phút dưới ngưỡng sẽ kích hoạt alarm. Thiếu dữ liệu kéo dài có thể đưa alarm về `INSUFFICIENT_DATA`. Theo dõi riêng tình trạng mất metric. Trên staging, tạo alarm tạm tên khác với ngưỡng cao hơn số byte trống hiện tại để thử đường gửi tin, sau đó điều chỉnh để thấy trạng thái `OK` rồi gỡ alarm thử. Không làm đầy ổ để thử cảnh báo.

Đăng ký [RDS Events](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Events.overview.html) cho failover, maintenance, failure và backup. Tạo tác vụ định kỳ đọc thời điểm restore mới nhất từ API ở từng Region, tính chênh lệch với thời gian UTC hiện tại rồi gửi thành custom metric. Nếu truy vấn API lỗi hoặc không tìm thấy backup, báo mất khả năng kiểm chứng riêng, không gán tuổi backup bằng 0.

## 7. Chẩn đoán khi hệ thống đang chậm {#chan-doan}

Ghi thời điểm UTC bắt đầu, API bị ảnh hưởng, bản deploy, số giao dịch thất bại và biểu đồ trước sự cố. Dùng role giám sát được cấp quyền phù hợp. Một số trường thống kê bị ẩn khi xem phiên của role khác. Tránh xuất toàn văn SQL, tham số và thông tin khách vào kênh xử lý sự cố.

### Ba truy vấn dùng khi trực

**1. Tách phiên đang chạy, chờ và giữ transaction.** Chạy các truy vấn chẩn đoán ở chế độ autocommit để lần lấy mẫu tiếp theo không giữ snapshot thống kê cũ.

```sql
SELECT application_name, state, wait_event_type, wait_event,
       count(*) AS sessions,
       max(clock_timestamp() - xact_start) AS oldest_xact
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND pid <> pg_backend_pid()
GROUP BY application_name, state, wait_event_type, wait_event
ORDER BY sessions DESC;
```

`idle` thường là kết nối chờ lệnh mới. `idle in transaction` nghĩa là transaction vẫn mở và có thể giữ khóa hoặc ảnh hưởng VACUUM. `active` kèm `wait_event_type='Lock'` cho biết câu lệnh đang chờ khóa. Xem [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html).

**2. Tìm phiên chặn trực tiếp.** Dùng lúc có tranh chấp khóa, tránh quét liên tục với tần suất cao.

```sql
SELECT w.pid AS waiting_pid, w.application_name AS waiting_app,
       clock_timestamp() - w.query_start AS query_age,
       blocker.pid AS blocking_pid, b.application_name AS blocking_app,
       b.state AS blocking_state, b.xact_start AS blocking_since
FROM pg_stat_activity AS w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS blocker(pid)
LEFT JOIN pg_stat_activity AS b ON b.pid = blocker.pid
WHERE w.datname = current_database()
  AND w.wait_event_type = 'Lock'
ORDER BY w.query_start;
```

`query_age` tính từ lúc câu lệnh bắt đầu, còn `blocking_since` ở đây là thời điểm transaction chặn bắt đầu. Cả hai đều không phải thời gian giữ đúng khóa đó. Nếu phiên chặn cũng đang đợi, đi tiếp theo chuỗi PID để tìm đầu mối. Kiểm tra lại PID, `backend_start` và chủ sở hữu ngay trước khi can thiệp. Xem [pg_blocking_pids](https://www.postgresql.org/docs/current/functions-info.html).

**3. Xếp hạng truy vấn theo tổng thời gian.** Cần nạp và tạo extension [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) trong database đang xem, với schema chứa view nằm trong `search_path` của phiên quan sát.

```sql
SELECT userid, queryid, calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       shared_blks_read, temp_blks_written
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
  AND toplevel
ORDER BY total_exec_time DESC
LIMIT 10;
```

Bảng xếp hạng này tích lũy từ lúc thống kê được ghi nhận. Để xem riêng đợt chậm, lấy hai mẫu cách nhau 5 phút của **toàn bộ nhóm cần so sánh** trước khi áp dụng `LIMIT`. Ghép theo `dbid`, `userid`, `queryid` và `toplevel`, tính `Δtotal_exec_time / Δcalls` khi số lần tăng dương. Loại mẫu bị reset hoặc bị thay thế. Giá trị trung bình này không thay thế p95 của API. Tra câu lệnh theo ID trong môi trường được kiểm soát rồi kiểm tra execution plan trên dữ liệu tương đương.

### Bảng xử lý ban đầu

| Dấu hiệu | Việc làm theo thứ tự | Khi nào có thể gỡ biện pháp tạm |
| --- | --- | --- |
| API timeout ngay sau khi tăng số container, CPU DB còn thấp | So thời gian chờ pool với số kết nối và số tiến trình. Tạm hoãn tăng thêm worker, giảm batch, tìm đường code quên trả kết nối. Giữ đường quản trị còn hoạt động | Pool hết hàng đợi kéo dài, thử lại một đợt rolling deploy không vượt ngân sách |
| Checkout kẹt sau khi chạy migration | Tìm blocker bằng SQL số 2. Ngừng job tiếp tục xin khóa, phối hợp với chủ transaction để commit hoặc rollback. Hủy câu đang chạy không tự đóng một transaction đang idle | Chuỗi chặn biến mất, giao dịch ghi thử thành công, migration được thử lại với thời gian chờ khóa có giới hạn |
| CPU hoặc độ trễ I/O tăng sau bản phát hành | Tách CPU và wait trong DB Load. So số lần gọi với thời gian mỗi lần, tìm truy vấn lặp theo từng dòng, plan đổi, sort tràn ra đĩa hoặc batch mới. Giảm lưu lượng bản mới hoặc tạm dừng báo cáo | Cùng mức lưu lượng, p95 và số lần truy vấn trên mỗi request trở lại mức trước thay đổi |
| Đơn đã tạo nhưng trang xác nhận báo không thấy | Tra khóa trên writer, kiểm tra reader lag và khóa cache theo khách. Chuyển riêng luồng xác nhận sang writer, giới hạn tải dồn về writer | Đọc được ID vừa commit và không còn khiếu nại về đơn mất hoặc trùng |
| Tất cả kết nối mới lỗi sau xoay secret hoặc CA | Tách lỗi DNS, timeout TCP, lỗi xác thực TLS và lỗi mật khẩu. Thử từ cùng subnet và role, kiểm tra CA bundle, hostname, phiên bản secret và cơ chế nạp lại của pool | Mở được kết nối mới bằng đúng role trên mọi AZ, vẫn xác minh TLS |
| Thanh toán đã ghi nhận nhưng đơn chờ xử lý | Đối chiếu mã giao dịch, lượng outbox tồn đọng và lịch sử webhook. Kiểm tra tại cổng thanh toán trước khi cho worker thử lại với cùng khóa | Mọi khoản đã thu có đơn hoặc hồ sơ xử lý riêng, không phát sinh lần thu trùng |

### Khi ổ gần đầy và WAL tăng

Tạm dừng import, tạo lại index hoặc batch có thể hoãn. So `FreeStorageSpace` với `TransactionLogsDiskUsage`. Nếu WAL tăng và có dùng CDC hoặc logical replication, kiểm tra replication slot trên writer.

```sql
SELECT slot_name, slot_type, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
           AS distance_from_restart
FROM pg_replication_slots
WHERE restart_lsn IS NOT NULL
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

Khoảng cách LSN cho thấy vị trí cũ mà slot có thể còn cần. Các slot có thể cần cùng đoạn WAL nên không cộng các con số để suy ra dung lượng thực trên ổ. Xác minh consumer nào ngừng đọc, khôi phục consumer và theo dõi khoảng cách giảm. Xóa slot có thể buộc hệ thống nhận phải đồng bộ lại từ đầu. Xem [pg_replication_slots](https://www.postgresql.org/docs/current/view-pg-replication-slots.html).

Nếu WAL không tăng tương ứng, xem tăng trưởng bảng, index, log và file tạm. Kiểm tra storage đang tối ưu, trần autoscaling và khả năng tăng dung lượng thủ công. [RDS storage autoscaling](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html) chỉ bắt đầu tăng khi đáp ứng đủ điều kiện. Trong đó, dung lượng trống phải còn tối đa 10% trong ít nhất 5 phút và lần tối ưu storage trước đã hoàn tất. Đợt import có thể dùng hết phần trống trước khi thay đổi có hiệu lực.

Không chờ đến khi đầy, không xóa WAL thủ công và tránh chạy `VACUUM FULL` khi thiếu chỗ cho bản viết lại.

## 8. Backup và dự phòng theo từng loại rủi ro {#backup}

Một lệnh `UPDATE` sai vẫn là giao dịch hợp lệ đối với PostgreSQL. Standby có thể nhận thay đổi đó trước khi đội vận hành kịp phát hiện. Cần cả khả năng chuyển máy khi phần cứng lỗi và khả năng quay về dữ liệu ở một thời điểm trước đó.

### Cơ chế nào giải quyết việc gì?

| Cơ chế | Dùng trong trường hợp nào | Giới hạn phải tính |
| --- | --- | --- |
| Automated backups và point-in-time recovery (PITR) | Dựng bản riêng tại một thời điểm trong cửa sổ giữ backup, ví dụ trước khi job sửa nhầm chạy | Thời điểm mới nhất có thể phục hồi thường chậm hơn hiện tại. Phải đo thời gian khôi phục |
| Snapshot thủ công | Lấy mốc trước migration hoặc giữ một phiên bản lâu hơn thời hạn tự động | Chỉ chứa trạng thái tại mốc chụp. Chờ snapshot khả dụng trước khi thực hiện bước rủi ro và quản lý vòng đời để kiểm soát phí |
| AWS Backup theo lịch | Tập trung chính sách, sao chép theo tài khoản hoặc Region được hỗ trợ, kiểm soát quyền xóa | Kiểm tra loại recovery point thực tế, quyền vault, KMS và khả năng restore ở đích |
| [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) và pg_restore | Cần bản logic của một database hoặc một số object, chuyển dữ liệu có chọn lọc giữa môi trường | Bổ sung role, quyền, extension và dependency cần thiết. Bản dump một bảng có thể thiếu object liên quan và không cung cấp PITR |
| Standby, read replica hoặc cụm dự phòng liên Region | Rút ngắn thời gian chuyển sang máy hoặc vùng khác | Lỗi logic có thể lan sang bản sao. Sao chép bất đồng bộ có thể thiếu giao dịch mới nhất khi nguồn mất |

### Khác biệt giữa các dịch vụ

- **RDS DB instance** cho phép giữ automated backup từ 0 đến 35 ngày, với 0 là tắt nếu cấu hình cho phép. Đổi từ 0 sang số ngày dương hoặc ngược lại gây gián đoạn, cần lên lịch bảo trì. RDS chuyển transaction log lên S3 theo chu kỳ 5 phút. Luôn đọc `LatestRestorableTime` để biết thực tế. Chu kỳ này không bảo đảm mất dữ liệu tối đa 5 phút trong mọi sự cố. Xem [thời hạn giữ backup](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html) và [RDS PITR](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html).
- **RDS Multi-AZ DB cluster** dùng cửa sổ 1–35 ngày. Xem `EarliestRestorableTime` và `LatestRestorableTime` bằng `describe-db-clusters` rồi dùng [quy trình khôi phục DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.MultiAZDBCluster.html).
- **Aurora** có [backup tự động liên tục, tăng dần](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html), giữ 1–35 ngày. Khi [PITR bằng AWS CLI](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html), cần tạo writer cho cluster mới sau lệnh `restore-db-cluster-to-point-in-time`. Kiểm tra thêm replica, cluster parameter group và instance parameter group.
- **DynamoDB** cho phép cấu hình cửa sổ [PITR 1–35 ngày](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html) khi bật tính năng này. Nếu giỏ ở DynamoDB và đơn ở PostgreSQL, khôi phục hai kho về cùng giờ UTC vẫn cần đối chiếu theo ID vì không có một transaction chung bao phủ cả hai.

### Chính sách mẫu cho website

1. **Trong Region chính**, bật automated backup 14 ngày. Lấy snapshot trước migration có rủi ro. Đặt người chịu trách nhiệm xác nhận snapshot khả dụng và ngày hết hạn cần dọn. Nếu lỗi có thể bị phát hiện sau một tháng, cửa sổ 14 ngày là chưa đủ.
2. **Đề phòng mất quyền kiểm soát tài khoản chính**, cân nhắc AWS Backup sao chép snapshot hằng ngày sang vault do tài khoản khác quản lý, giữ 35 ngày, thêm bản cuối tháng theo yêu cầu lưu trữ. Thử quyền khôi phục từ tài khoản đích. Đánh giá [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html) trong môi trường thử trước khi áp dụng chế độ compliance có ràng buộc không thể đảo ngược sau thời gian cho phép.
3. **Đề phòng mất Region**, kiểm tra cặp Region và phiên bản có hỗ trợ [RDS cross-Region automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html). Với Multi-AZ DB instance phù hợp, cơ chế này chuyển cả snapshot và transaction log. AWS không hỗ trợ tính năng này cho Multi-AZ DB cluster. Theo dõi điểm phục hồi thực tế tại đích.
4. **Kiểm thử**, mỗi tháng chọn một backup bằng quy trình xác định trước, phục hồi trong mạng cô lập và chạy kiểm tra nghiệp vụ. Mỗi quý diễn tập mất Region, kể cả quyền đăng nhập khi tài khoản hoặc vùng chính gặp sự cố. Lặp lại sau thay đổi lớn về dữ liệu, KMS, phiên bản hoặc mạng. Có thể dùng [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html) cho tài nguyên được hỗ trợ và bổ sung bước kiểm tra của ứng dụng.

!!! danger "Đừng suy ra RPO từ nhãn backup thành công"

    Khi [AWS Backup sao chép continuous backup sang tài khoản hoặc Region khác](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html), bản sao là snapshot và không mang theo cửa sổ PITR của nguồn. Nếu chỉ sao chép một lần mỗi ngày lúc 00:00 và sự cố xảy ra lúc 23:55, khoảng dữ liệu có thể thiếu đã gần 24 giờ, chưa kể lần copy thất bại. Với RPO 15 phút, cần thêm một đường khôi phục đáp ứng mục tiêu và đo tại đích.

### Bật sao chép và đọc điểm phục hồi tại Region đích

Với DB instance đủ điều kiện, mở **Automated backups** ở Region nguồn, chọn đúng DB và dùng **Actions → Manage cross-Region replication** để bật sao chép. Chọn Region đích, thời hạn giữ riêng và KMS key ở đích cho dữ liệu mã hóa. Kiểm tra quyền với khóa ở cả hai Region. Thao tác này có chi phí lưu trữ và truyền dữ liệu. Xem [hướng dẫn bật sao chép](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/AutomatedBackups.Replicating.Enable.html).

Ở Region đích, mở **Automated backups → Replicated backups**, lấy ARN của bản backup tại đích. Lệnh đọc sau dùng ARN đó, không dùng ARN của DB nguồn.

```bash
read -r -p "Region dự phòng: " DR_REGION
read -r -p "ARN của automated backup tại Region dự phòng: " DR_BACKUP_ARN
aws rds describe-db-instance-automated-backups \
  --region "$DR_REGION" --db-instance-automated-backups-arn "$DR_BACKUP_ARN" \
  --query 'DBInstanceAutomatedBackups[].{Source:DBInstanceArn,Backup:DBInstanceAutomatedBackupsArn,Status:Status,Latest:RestoreWindow.LatestTime}' \
  --output json
```

Đối chiếu `Source`, Region trong `Backup` và giá trị `Latest`. Ví dụ lúc 10:00 UTC, nguồn phục hồi được tới 09:57 nhưng đích chỉ tới 09:38. Nếu mất nguồn, khoảng dữ liệu có nguy cơ mất là **22 phút**. Chênh lệch 19 phút giữa hai bản chỉ phản ánh khoảng cách giữa các điểm phục hồi. Xem [cách truy vấn bản sao](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/AutomatedBackups.Replicating.Describe.html).

Khi [khôi phục từ backup đã sao chép](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/AutomatedBackups.PiTR.html), thực hiện tại Region đích, dùng `--source-db-instance-automated-backups-arn`, chọn subnet, SG và parameter group tồn tại ở đích. Quy trình bên dưới dùng DB nguồn trong cùng Region nên tham số chọn nguồn khác.

## 9. Thực hành PITR khi dữ liệu bị sửa nhầm {#pitr}

### Tạo hai mốc để kiểm tra trên staging

Trong database staging mới, dùng role migration có quyền tạo schema. Bật autocommit trong `psql` và chạy từng câu riêng, không bọc cả đoạn trong một transaction. Đoạn này **ghi dữ liệu bền vững** để backup có thể khôi phục. Mỗi lần diễn tập dùng schema riêng hoặc một DB lab mới.

```sql
CREATE SCHEMA restore_drill;
CREATE TABLE restore_drill.marker (
    label text PRIMARY KEY,
    written_at timestamptz NOT NULL DEFAULT clock_timestamp()
);

INSERT INTO restore_drill.marker(label) VALUES ('before');
SELECT pg_sleep(2);
SELECT to_char(clock_timestamp() AT TIME ZONE 'UTC',
               'YYYY-MM-DD"T"HH24:MI:SS"Z"') AS restore_time;
SELECT pg_sleep(2);
INSERT INTO restore_drill.marker(label) VALUES ('after');
```

Ghi giá trị `restore_time` ở ngoài DB. Hai khoảng đợi tạo khoảng cách với giây được chọn. Khi chạy thử, chờ đến khi điểm phục hồi mới nhất bao phủ cả giao dịch `after`. Nếu ứng dụng thực báo lỗi, dùng audit log, lịch sử deploy và ID giao dịch để tìm thời điểm ngay trước **commit sai đầu tiên**. Giờ phát hiện sự cố có thể muộn hơn thời điểm đó.

### Kiểm tra cửa sổ và tạo bản phục hồi riêng

Khối dưới dành cho **DB instance staging trong cùng Region** ở [bước triển khai](#trien-khai). Đối chiếu DB ID, `DbiResourceId`, trạng thái và [RestoreWindow](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instance-automated-backups.html). Chỉ tiếp tục nếu mốc UTC nằm trong khoảng `EarliestTime` đến `LatestTime` của đúng nguồn.

```bash
aws rds describe-db-instance-automated-backups \
  --db-instance-identifier "$DB_ID" \
  --query 'DBInstanceAutomatedBackups[].{Source:DBInstanceIdentifier,Resource:DbiResourceId,State:Status,Window:RestoreWindow}' \
  --output json
```

Chuẩn bị subnet và SG cách ly trước khi restore. Chỉ cho phép máy kiểm tra kết nối. Chặn đường ra tới dịch vụ thanh toán, email và hệ thống downstream. Rà soát job theo lịch, subscription và thiết lập extension tự chạy ngay khi DB khởi động. Dùng parameter group phục hồi đã kiểm tra, vô hiệu hóa tác vụ có tác dụng phụ. Bảo vệ bản sao như dữ liệu gốc.

!!! warning "PITR tạo một DB instance mới và phát sinh chi phí"

    Lệnh sau dùng Single-AZ để kiểm chứng dữ liệu trong lab. Khi đo RTO để thay thế production, phải diễn tập với cấu hình HA, loại máy, dung lượng và mạng tương đương đích thật. Tên DB instance đích phải mới và khác nguồn.

```bash
read -r -p "Mốc UTC đã kiểm tra, dạng YYYY-MM-DDTHH:MM:SSZ: " RESTORE_TIME
read -r -p "Tên mới bắt đầu bằng shop-stg-pitr-: " TARGET_ID
read -r -p "DB subnet group cách ly: " RESTORE_GROUP
read -r -p "Security group ID cách ly: " RESTORE_SG
read -r -p "Parameter group dành cho restore: " RESTORE_PARAM

restore_shop_staging() {
  local account
  account=$(aws sts get-caller-identity --query Account --output text) || return 1
  [[ -n "$EXPECTED_ACCOUNT" && "$account" == "$EXPECTED_ACCOUNT" ]] || return 1
  [[ "$AWS_REGION" == ap-southeast-1 && "$DB_ID" == shop-stg-pg ]] || return 1
  [[ "$TARGET_ID" == shop-stg-pitr-?* && "$RESTORE_SG" != "$DB_SG" ]] || return 1
  aws rds restore-db-instance-to-point-in-time \
    --source-db-instance-identifier "$DB_ID" \
    --target-db-instance-identifier "$TARGET_ID" --restore-time "$RESTORE_TIME" \
    --db-instance-class "$DB_CLASS" --no-multi-az --no-publicly-accessible \
    --db-subnet-group-name "$RESTORE_GROUP" --vpc-security-group-ids "$RESTORE_SG" \
    --db-parameter-group-name "$RESTORE_PARAM" \
    --tags Key=Environment,Value=restore-drill Key=Service,Value=shop \
    --query 'DBInstance.[DBInstanceIdentifier,DBInstanceStatus]'
}
restore_shop_staging
```

Kiểm tra trạng thái và endpoint đích theo [AWS CLI PITR](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-to-point-in-time.html). Nếu tên đích đã tồn tại, xác minh lần chạy trước thay vì xóa hoặc tạo tiếp một bản khác.

```bash
aws rds describe-db-instances --db-instance-identifier "$TARGET_ID" \
  --query 'DBInstances[0].{ID:DBInstanceIdentifier,Host:Endpoint.Address,Status:DBInstanceStatus,Public:PubliclyAccessible,SG:VpcSecurityGroups,Params:DBParameterGroups,Key:KmsKeyId}' \
  --output json
```

Mở **phiên mới** từ máy kiểm tra, chỉ định rõ hostname đích bằng `psql -h`, database `shop` và role có quyền đọc marker. Xác minh lại chứng chỉ và thông tin đăng nhập. Biến `PGHOST` trong phiên shell cũ đang trỏ về **nguồn**. Dùng `\conninfo` trong `psql` để so tên máy với endpoint vừa nhận.

```sql
SELECT label, written_at AT TIME ZONE 'UTC' AS written_utc
FROM restore_drill.marker
ORDER BY written_at;
```

Nguồn phải có cả `before` và `after`. Đích chỉ có `before`. Nếu có cả hai hoặc không có dòng nào, dừng quy trình và xác minh nguồn, hostname, múi giờ, autocommit và mốc phục hồi. Kiểm tra thêm đăng nhập bằng role ứng dụng, extension, index, constraint và truy vấn quan trọng. Chạy luồng tạo/hủy đơn thử trong môi trường chặn mọi giao dịch thanh toán thật, rồi đo lại p95 sau khi đọc dữ liệu.

### Chọn cách đưa dữ liệu đúng trở lại

Giả sử 09:12 UTC một job cập nhật nhầm trạng thái 200 đơn. Đến 09:35 mới phát hiện và từ 09:12 đã có 60 đơn hợp lệ khác. Nếu chuyển cả website sang bản 09:11, 60 đơn này sẽ vắng mặt dù bản phục hồi hoàn toàn đúng tại thời điểm đã chọn.

1. Tắt đường ghi sai. Giữ log, ID batch, phiên bản ứng dụng và bản chụp trạng thái hiện tại. Khoanh vùng đơn bị tác động bằng audit, mã giao dịch và lịch sử cập nhật. Tránh coi mọi chênh lệch từ 09:11 là dữ liệu hỏng.
2. Nếu chỉ một nhóm đơn bị sai, xuất cột cần thiết theo khóa từ bản đã phục hồi vào vùng trung gian hạn chế quyền. Đối chiếu với trạng thái hiện tại, phiên bản dòng và dữ liệu cổng thanh toán. Chia thành nhóm có thể sửa tự động, nhóm đã thay đổi hợp lệ sau lỗi và nhóm cần đối soát thủ công.
3. Thử script trên bản sao mới của trạng thái hiện tại. Khi sửa thật, giới hạn theo ID và điều kiện phiên bản dòng vẫn đúng như khi kiểm tra, dùng transaction theo lô và lưu kết quả `RETURNING`. Nếu số dòng không khớp dự kiến, rollback lô và điều tra. Kiểm tra trigger, outbox và lịch sử hoàn tiền để tránh gửi lại tác vụ đã thực hiện.
4. Nếu sai trên diện rộng và phải đổi hẳn DB, ngừng ghi từ API, worker và cron. Chốt danh sách giao dịch sau mốc phục hồi, khôi phục các thay đổi hợp lệ từ nhật ký độc lập hoặc nguồn có thẩm quyền và đối soát. Nếu thiếu bằng chứng, công bố phần dữ liệu chưa xác định trước khi quyết định mở ghi. Thực hiện các bước chuyển đích ở [quy trình DR](#su-co).
5. Ghi số đơn đúng, còn thiếu, bị trùng, số tiền chênh lệch và thời gian phục hồi. Sau khi nghiệm thu, gỡ tài nguyên lab đúng ID theo quy trình của đội, bao gồm DB tạm, snapshot không cần giữ, log và alarm thử. Kiểm tra lại chi phí và chính sách lưu bằng chứng.

## 10. Diễn tập mất máy chủ và mất Region {#su-co}

### Mất primary trong một Region

Diễn tập trên **staging** với backup đã kiểm tra và thông báo rõ khung giờ. Một lần chuyển vai trò có chủ đích có thể làm rớt kết nối và gián đoạn ghi.

1. Dùng bộ tạo tải gửi một đơn thử mỗi giây. Lưu ở nơi độc lập với DB đang thử các thông tin gồm thời điểm UTC, mã yêu cầu, ID trả về, số lần thử, trạng thái đã xác nhận hay chưa rõ kết quả. Không gọi cổng thanh toán thật.
2. Với RDS Multi-AZ DB instance, xác nhận đúng tài nguyên và dùng [Reboot with failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RebootInstance.html) trên RDS Console. Ghi thời điểm bắt đầu, lỗi đầu tiên, thông báo RDS, thời điểm kết nối mới ghi được và lúc dịch vụ ổn định.
3. Quan sát pool bỏ socket cũ, client tra DNS lại, kết nối qua đúng hostname và giới hạn số lần thử. Nếu RDS đã sẵn sàng nhưng API vẫn lỗi, thử kết nối mới từ một tiến trình khác trong cùng mạng. So sánh DNS cache, secret, chứng chỉ và trạng thái pool trước khi khởi động lại toàn bộ ứng dụng.
4. Đối chiếu **từng** mã đã xác nhận và tra các mã chưa rõ kết quả trên writer. Kiểm tra số lượng trừ kho, số sự kiện và số lần thanh toán theo từng đơn. Tổng số dòng bằng nhau chưa loại trừ trường hợp vừa mất một đơn, vừa tạo trùng một đơn khác.
5. Ví dụ quy ước hồi phục là bắt đầu một chuỗi 60 giao dịch thành công liên tiếp và p95 trở về SLO. Đo từ lúc bắt đầu gián đoạn, ghi riêng thời gian xác nhận ổn định. So với mục tiêu 5 phút. Thử lại sau khi đổi driver, DNS cache, proxy hoặc cấu hình pool.

Phép thử này chủ yếu kiểm tra chuyển DB và kết nối lại. Muốn kết luận chịu được mất AZ, cần kiểm tra thêm việc chuyển lưu lượng khỏi API của AZ đó, công suất phần ứng dụng còn lại và các phụ thuộc mạng.

### Mất cả Region

Chọn mức chuẩn bị theo số liệu diễn tập và chi phí duy trì. Xem [AWS Well-Architected về disaster recovery](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html).

| Phương án | Chuẩn bị trước | Rủi ro cần thử |
| --- | --- | --- |
| Backup và restore | Bản phục hồi ở Region đích, quyền KMS, cấu hình mạng và ứng dụng dựng được từ mã | Thời gian lấy dữ liệu, phục hồi và làm nóng. Khi [restore từ snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html), RDS có thể còn nạp dữ liệu nền sau khi báo `available` |
| RDS read replica chéo Region | Replica được hỗ trợ, đủ hoặc có thể tăng công suất, theo dõi lag và phương án đổi endpoint | Có thể thiếu giao dịch do sao chép bất đồng bộ. Sau [promote](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html), replica đã thành DB độc lập. Kiểm tra điều kiện quản lý mật khẩu ở bước tạo nguồn |
| Aurora Global Database | Cluster phụ ở Region đích, compute, ứng dụng, quyền, tham số và đường chuyển lưu lượng đã kiểm thử | Khi chuyển có kế hoạch, dùng switchover để đồng bộ. Failover ngoài kế hoạch có thể mất dữ liệu do trễ sao chép. Xem [quy trình Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html) |

**Trình tự chuyển vùng khi xảy ra sự cố**

1. Người chỉ huy sự cố xác nhận phạm vi, thời điểm bắt đầu và mức ảnh hưởng. Đối chiếu tuổi backup hoặc lag tại đích, ước lượng số đơn chưa chắc chắn. Ghi rõ ai được phép quyết định chuyển vùng nếu có nguy cơ mất dữ liệu vượt RPO.
2. **Cô lập đường ghi cũ**. Chặn lưu lượng ghi, dừng worker, cron và consumer ở vùng cũ bằng cơ chế đã diễn tập. Chuyển DNS không làm các kết nối đang mở biến mất. Nếu chưa chứng minh được chỉ một bên có quyền ghi, duy trì chế độ bảo trì hoặc chỉ đọc cho luồng cần nhất quán.
3. Restore hoặc promote đúng phương án. Xác nhận writer mới, mạng riêng, TLS, secret, parameter group, HA tại đích, backup và giám sát. Kiểm tra hàng đợi, tệp trên S3, đường nhận webhook, quyền giải mã và hạn mức compute. Phục hồi đường đi của một đơn từ đầu đến cuối.
4. So khớp các ID đã xác nhận với DB mới và sổ giao dịch ngoài DB. Chạy giao dịch kiểm tra. Mở ghi cho một phần lưu lượng, theo dõi lỗi, p95, tồn kho và độ trễ hàng đợi rồi tăng dần. Mở lại worker có kiểm soát để tránh gửi email hoặc thu tiền lặp.
5. Sau lần ghi đầu ở Region mới, dữ liệu hai bên có thể đã khác nhau. Khi vùng cũ hoạt động lại, giữ nó cách ly, đồng bộ từ nguồn hiện hành, xây lại dự phòng và kiểm tra chênh lệch. Chỉ chuyển ngược trong cửa sổ đã phê duyệt sau khi diễn tập lại. Cập nhật địa chỉ kết nối, alarm và lịch backup ở cả hai bên.

### Biên bản nghiệm thu có thể dùng ngay

Ví dụ giả định gián đoạn lúc 10:00, điểm khôi phục bảo đảm tới 09:52, RDS khả dụng lúc 11:05, API hoạt động đúng lúc 11:27. Khoảng dữ liệu có nguy cơ mất là **8 phút**, thời gian gián đoạn dịch vụ là **87 phút**. Hai con số nằm trong mục tiêu mất Region của ví dụ. Vẫn cần liệt kê từng đơn thiếu và quyết định cách xử lý, nhất là đơn đã thu tiền.

| Nội dung cần ghi | Bằng chứng phải lưu |
| --- | --- |
| Bối cảnh | Loại sự cố, phiên bản ứng dụng và engine, Region, kích thước dữ liệu, loại máy, mức tải, người quyết định |
| Dữ liệu | Mốc phục hồi UTC ở nguồn và đích, ID cuối liên tục đối chiếu được, danh sách giao dịch thiếu, trùng, chưa rõ và chênh lệch tiền |
| Thời gian | Bắt đầu gián đoạn, phát hiện, quyết định chuyển, DB sẵn sàng, API ghi đúng, ổn định dưới tải và kết thúc đối soát |
| Kết luận | So với RPO, RTO và SLO, bước chậm nhất, việc cần sửa, người phụ trách và ngày thử lại |

## 11. Checklist trước khi mở dịch vụ {#checklist}

- [ ] Đã xác định nguồn dữ liệu có thẩm quyền, các thao tác cần transaction và những màn hình được phép đọc dữ liệu cũ.
- [ ] Đã thử tải đỉnh, tải lệch về một sản phẩm, cache rỗng và rolling deploy. Có dự toán hàng tháng cho cả dự phòng và giám sát.
- [ ] DB nằm trong subnet riêng, SG giới hạn nguồn, xác minh TLS, đã thử đổi secret và mở kết nối mới. Role ứng dụng không có quyền quản trị ngoài yêu cầu.
- [ ] Đã thử gửi trùng yêu cầu, mất kết nối sau commit, hết kho, webhook trùng và tình huống worker chết giữa lúc xử lý sự kiện.
- [ ] Đã kiểm tra alarm tới được người trực và thông báo hồi phục, có phương án khi mất metric hoặc mất cả Region.
- [ ] Đã restore thành công trong mạng cách ly, kiểm tra quyền KMS ở đích, đối chiếu mốc dữ liệu, ID đơn và đo thời gian sử dụng lại từ phía API.
- [ ] Có người quyết định chuyển vùng, cơ chế cô lập writer cũ và kế hoạch đồng bộ trước khi chuyển ngược.

## Liên quan

- [Thử khôi phục và xác minh dữ liệu](../operations/server-administration/backup-and-restore/restore-testing.md)
- [Khôi phục bảng đã xóa bằng PITR trên PostgreSQL tự quản lý](learning-path/03-operations-backup-and-security/khoi-phuc-bang-da-xoa-bang-pitr.md)
- [Theo dõi autovacuum và pg_stat_statements](learning-path/03-operations-backup-and-security/theo-doi-autovacuum-va-pg_stat_statements.md)
- [Xử lý idle in transaction trong ứng dụng](issues/xu-ly-bay-idle-in-transaction.md)
- [Quan sát lock và deadlock qua hai phiên](learning-path/02-query-tuning-and-concurrency/quan-sat-lock-va-deadlock-qua-hai-phien.md)
