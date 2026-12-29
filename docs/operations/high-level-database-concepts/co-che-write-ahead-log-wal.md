---
title: Cơ chế Write-Ahead Log (WAL)
description: Bản chất WAL, Checkpoint, Crash Recovery, tinh chỉnh hiệu năng và các bẫy vận hành Production.
icon: material/file-document-edit
status: new
---

# Write-Ahead Log (WAL)

!!! abstract "Nguyên lý cốt lõi"
    Đối với trang dữ liệu được bảo vệ bằng WAL, bản ghi WAL mô tả thay đổi phải được flush bền vững trước khi PostgreSQL ghi trang đã sửa ra đĩa. Nhờ đó, khi commit đồng bộ, server có thể xác nhận giao dịch sau khi flush WAL mà chưa cần ghi ngay mọi trang dữ liệu. Bảng tạm và phần dữ liệu của bảng UNLOGGED có quy tắc khác.

## 1. Luồng xử lý & Crash Recovery

1. **WAL Buffer -> `pg_wal`:** Giao dịch ghi thay đổi vào WAL Buffer, sau đó tiến trình **WAL Writer** (hoặc backend khi `COMMIT`) xả tuần tự xuống các segment mặc định 16 MiB (xem `SHOW wal_segment_size;`) trong `pg_wal`.
2. **Checkpoint:** Tiến trình **Checkpointer** định kỳ xả các *Dirty Pages* từ `shared_buffers` xuống file bảng trên đĩa và ghi dấu mốc Checkpoint vào WAL.
3. **Crash Recovery:** Khi khởi động lại sau sự cố mất điện, PostgreSQL bắt đầu redo từ vị trí được chỉ ra bởi checkpoint hợp lệ gần nhất. Replay có thể gồm thay đổi vật lý của giao dịch chưa commit. MVCC quyết định phiên bản nào thấy được sau phục hồi.

```mermaid
flowchart LR
    Client(["Ứng dụng COMMIT"]) --> WALBuf["WAL Buffer - RAM"]
    Client -.-> SharedBuf["Shared Buffers - RAM<br/>Dirty Pages"]

    WALBuf -->|1. Ghi tuần tự trước| WALDisk[("pg_wal - Disk")]
    SharedBuf -->|2. Checkpointer xả định kỳ| DataDisk[("Data Files - Disk")]

    WALDisk -.->|3. Crash Recovery: Replay từ Checkpoint gần nhất| DataDisk
```

## 2. Tinh chỉnh & Vận hành Thực chiến

| Tham số / Khái niệm | Vai trò & Khuyến nghị Production |
| :--- | :--- |
| **`fsync = on`** | Ép OS xả dữ liệu xuống đĩa vật lý. **Bắt buộc giữ `on`** để tránh hỏng DB khi mất điện. |
| **`synchronous_commit`** | Giữ `on` với ghi cần xác nhận bền vững. Khi đặt `off`, có thể mất giao dịch vừa báo thành công nếu server gặp sự cố trước khi WAL được flush. |
| **`wal_level`** | `replica` (mặc định, hỗ trợ Streaming Replication & PITR) hoặc `logical` (hỗ trợ Logical Replication / CDC). |
| **`max_wal_size` & `checkpoint_timeout`** | Đo WAL sinh ra trong giờ cao điểm, tần suất checkpoint và dung lượng đĩa. `max_wal_size` là ngưỡng mềm, không giới hạn cứng pg_wal. |

=== "PITR & Replication"
    * **PITR (Point-in-Time Recovery):** Kết hợp Physical Backup (`pg_basebackup`, `pgBackRest`, `WAL-G`) với WAL Archiving để khôi phục DB tới mốc giao dịch được chọn nếu có đủ WAL.
    * **Replication:** Physical streaming truyền WAL vật lý. Logical replication giải mã thay đổi từ WAL và gửi các thay đổi logic thuộc publication.

=== "Lệnh kiểm tra thực tế"
    ```sql
    -- Xem vị trí LSN (Log Sequence Number) hiện tại trên Primary
    SELECT pg_current_wal_lsn();

    -- Kiểm tra các Replication Slot đang giữ lại file WAL
    SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
    FROM pg_replication_slots;
    ```

!!! warning "Sự cố đầy ổ cứng do `pg_wal`"
    Nếu `archive_command` bị lỗi hoặc một **Replication Slot** bị ngắt kết nối lâu ngày, PostgreSQL không thể xóa các file WAL cũ, dẫn đến tràn ổ đĩa và sập DB. Nếu giới hạn bằng `max_slot_wal_keep_size`, một slot chậm có thể mất WAL cần thiết sau checkpoint và phải khởi tạo lại consumer. Theo dõi khoảng cách LSN, lưu lượng phát sinh và dung lượng trước khi chọn mức giới hạn.

## Liên quan

- [Đo checkpoint](../server-administration/reliability-and-wal/wal-configuration-checkpoints.md)
- [Nguyên lý WAL](https://www.postgresql.org/docs/current/wal-intro.html)
- [Độ bền khi commit bất đồng bộ](https://www.postgresql.org/docs/current/wal-async-commit.html)
