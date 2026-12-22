# Managing Kernel Resources

Một container chạy báo cáo bị restart dù dashboard host còn 12 GiB RAM. Hãy kiểm tra giới hạn áp lên **tiến trình PostgreSQL**, tìm bằng chứng OOM và phân biệt lỗi cấp phát bộ nhớ với lỗi filesystem.

## Khoanh vùng bằng SQL

Lấy PID qua kết nối trực tiếp và giữ phiên mở. Nếu qua pool ở chế độ transaction, phiên sau có thể được gán backend khác.

```sql
SELECT pg_backend_pid(), pg_postmaster_start_time();
SELECT name, setting, unit, context
FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'max_connections',
               'max_files_per_process', 'huge_pages',
               'shared_memory_type', 'dynamic_shared_memory_type');
```

`shared_buffers` là vùng dùng chung. Sort và hash có thể cấp phát riêng theo toán tử và worker. Cộng RSS của toàn bộ backend có thể đếm lặp trang dùng chung.

## Kiểm tra Linux với cgroup v2

Chạy Bash trong cùng PID namespace với PostgreSQL. Thay `12345` bằng PID vừa lấy. Ví dụ giả định cgroup v2 mount tại `/sys/fs/cgroup` và đường dẫn trong `/proc` tương ứng với mount đó.

```bash
pid=12345
ps -p "$pid" -o pid,ppid,user,comm
cat "/proc/$pid/limits"
cat "/proc/$pid/cgroup"
cg=$(awk -F: '$1=="0" {print $3}' "/proc/$pid/cgroup")
if [ -n "$cg" ]; then
  for f in memory.current memory.max memory.events pids.current pids.max; do
    printf '%s\n' "$f"
    cat "/sys/fs/cgroup$cg/$f"
  done
fi
```

Xác minh `comm` là tiến trình mong đợi. Nếu không thấy file, kiểm tra mount namespace, controller được bật và quyền đọc. `max` ở cgroup con vẫn có thể chịu trần từ cgroup cha. Phép đo `memory.current` tính cho toàn cgroup và có thể gồm page cache.

### Đọc hai mẫu thay vì một ảnh chụp

Ví dụ giả định cùng một cgroup, không bị tạo lại giữa hai lần lấy mẫu.

| Chỉ số | 14h00 | 14h05 | Diễn giải |
| --- | ---: | ---: | --- |
| `memory.max` | 4 GiB | 4 GiB | Host còn RAM vẫn có thể đụng trần nhóm |
| `memory.current` | 3,8 GiB | 1,1 GiB | Giá trị sau sự cố không cho biết đỉnh |
| `oom_kill` trong `memory.events` | 0 | 1 | Một tiến trình thuộc phạm vi thống kê đã bị OOM killer giết |

Đối chiếu log kernel theo giờ và PID để xác định nạn nhân và nguyên nhân. Kiểm tra cùng lúc số job báo cáo và mức song song. Giảm concurrency của nhóm job, chạy lại cùng dữ liệu và so sánh đỉnh RAM, thời gian hoàn thành, temp I/O và phần tăng `oom_kill`.

```bash
journalctl -k --since '30 minutes ago' | grep -Ei 'oom|out of memory|killed process'
df -h /dev/shm
df -i /dev/shm
```

## Xử lý theo chữ ký lỗi

| Dấu hiệu | Kiểm tra | Hành động có phạm vi |
| --- | --- | --- |
| `could not resize shared memory segment` và `No space left on device` | Khi dùng POSIX dynamic shared memory, xem `/dev/shm` trong đúng container | Thử giảm worker trong phiên, đo lại rồi mới điều chỉnh mount |
| `Too many open files` | `Max open files` của backend, số mục trong `/proc/PID/fd`, giới hạn service | Xác định tiến trình giữ descriptor. Thay đổi `ulimit` của shell không sửa service đã chạy |
| `could not fork` | `pids.current`, `pids.max`, giới hạn user, RAM | Hạn chế reconnect và kiểm tra pool trước khi tăng trần |
| Hết chỗ khi ghi file trong `base/pgsql_tmp` | Filesystem chứa temp tablespace, inode, quota | Xác định truy vấn spill, dừng job theo quy trình, tránh xóa file server đang dùng |

!!! warning "Tránh chỉnh sysctl theo mẫu cũ"
    Kiểm tra `shared_memory_type` trước khi suy luận từ `SHMMAX`. PostgreSQL dùng `mmap` cho vùng chính trên phần lớn hệ Unix hiện đại. Huge pages cấu hình tường minh và Transparent Huge Pages là hai cơ chế khác nhau. Với `huge_pages=on`, thiếu huge page có thể làm server không khởi động.

## Câu hỏi phỏng vấn

??? question "Vì sao pod vừa restart nhưng oom_kill hiện bằng 0?"
    Pod hoặc cgroup có thể đã được tạo lại. Tra sự kiện, termination reason và số liệu của instance trước, kiểm tra cả cgroup cha và log node.

??? question "Giảm work_mem có luôn giải quyết được áp lực bộ nhớ?"
    Chỉ giúp phần cấp phát phụ thuộc tham số này. Kiểm tra bộ nhớ dùng chung, số backend, worker, job bảo trì và tiến trình khác trong cgroup. Giảm quá mức có thể chuyển tải sang đĩa tạm.

## Liên quan

- [PostgreSQL – Kernel resources](https://www.postgresql.org/docs/current/kernel-resources.html) · [Linux – cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Thực hành đo sort tràn đĩa](../server-configuration/resource-consumption.md)
