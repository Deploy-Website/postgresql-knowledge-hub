# SELinux và PostgreSQL trên RHEL

Sau khi chuyển data directory từ đường dẫn mặc định sang `/srv/pgdata16`, PostgreSQL báo `Permission denied` khi mở `PG_VERSION`. Owner và mode nhìn có vẻ đúng. Bài này hướng dẫn xác định lớp nào từ chối truy cập trước khi sửa quyền.

## Phân biệt ba lớp quyền

| Lớp | Dấu hiệu | Nguồn bằng chứng |
| --- | --- | --- |
| Quyền Unix, ACL và mount | User chạy service không đi qua được thư mục cha hoặc filesystem chỉ đọc | `namei`, `getfacl`, `findmnt` |
| SELinux | Tiến trình trong domain bị từ chối thao tác trên file hoặc port | AVC cùng thời điểm, `scontext`, `tcontext`, `tclass` |
| PostgreSQL | Đã kết nối tới server, truy vấn báo thiếu quyền bảng | SQLSTATE, ACL, membership |

SELinux kiểm tra domain của tiến trình và nhãn đối tượng theo policy. Shell chạy dưới cùng UID có thể thuộc domain khác với service. Việc `sudo -u postgres` đọc được file chưa đủ để kết luận service có quyền.

## 1. Thu thập bằng chứng trước khi thay đổi

Ví dụ cho VM RHEL dùng systemd, SELinux và audit, có `semanage` từ `policycoreutils-python-utils`. Xác nhận tên unit thực tế trước, ví dụ dưới đây giả định gói dùng `postgresql-16.service`. Dùng trên máy thử nghiệm với quyền quản trị OS.

```bash
systemctl list-unit-files 'postgresql*'
getenforce
sudo systemctl show postgresql-16.service -p User -p ExecStart -p EnvironmentFiles
sudo journalctl -u postgresql-16.service --since '15 minutes ago' --no-pager
sudo findmnt -T /srv/pgdata16
sudo namei -l /srv/pgdata16/PG_VERSION
sudo ls -Zd /srv /srv/pgdata16 /srv/pgdata16/PG_VERSION
sudo matchpathcon -V /srv/pgdata16/PG_VERSION
sudo ausearch -m AVC,USER_AVC -ts recent -i
```

Ghi mốc thời gian lúc thử start và đối chiếu audit. Nếu `Permissive`, các denial có thể được ghi nhưng SELinux không thực thi chặn theo chế độ đó. Nếu không thấy AVC, kiểm tra audit có hoạt động, quyền Unix, mount, sandbox của systemd và đúng đường dẫn.

### Đọc một AVC minh họa

```text
avc: denied { open } for comm="postgres" name="PG_VERSION"
scontext=system_u:system_r:postgresql_t:s0
tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
```

Tiến trình `postgresql_t` bị chặn thao tác `open` trên file mang type `default_t`. Xác định file đúng volume và tra policy của máy. Lỗi `name_bind` trên `tcp_socket` lại chỉ sang nhãn cổng, không sửa bằng đổi nhãn file.

## 2. Khai báo nhãn bền vững cho thư mục dữ liệu

Chỉ áp dụng nếu thư mục dành riêng cho dữ liệu lab, cluster đã dừng, volume đúng, policy dùng `postgresql_db_t` cho data và chưa có mapping tùy chỉnh trùng. Kiểm tra cả các mount con. Tránh áp quy tắc này cho thư mục chứa chung log, chứng chỉ và backup.

```bash
sudo semanage fcontext -l | grep postgresql_db_t
sudo semanage fcontext -l -C
sudo semanage port -l | grep postgresql_port_t
```

Lưu quy tắc cũ trước khi thay. `semanage fcontext` khai báo mapping lâu dài. `restorecon -n` cho xem trước, chưa đổi nhãn file.

```bash
sudo semanage fcontext -a -t postgresql_db_t '/srv/pgdata16(/.*)?'
sudo restorecon -nRv /srv/pgdata16
```

Nếu danh sách vượt phạm vi dự kiến, dừng tại đây. Khi mọi đường dẫn đã khớp kế hoạch, áp nhãn và thử khởi động bằng đúng unit.

```bash
sudo restorecon -Rv /srv/pgdata16
sudo matchpathcon -V /srv/pgdata16/PG_VERSION
sudo systemctl start postgresql-16.service
sudo systemctl is-active postgresql-16.service
sudo ausearch -m AVC,USER_AVC -ts recent -i
```

Đối chiếu **thời gian mới** để tránh tính cả denial cũ. Kết nối tới đúng service và kiểm tra bằng SQL quản trị.

```sql
SHOW data_directory;
SELECT system_identifier FROM pg_control_system();
SELECT pg_is_in_recovery(), pg_postmaster_start_time();
```

So identifier với mốc trước khi di chuyển. Nếu sai, giữ traffic đóng và kiểm tra lại mount. Để hoàn nguyên mapping **vừa thêm mới** khi đã dừng lab, dùng `sudo semanage fcontext -d '/srv/pgdata16(/.*)?'`, xem trước `restorecon -nRv` rồi áp lại nhãn theo policy cũ khi phù hợp. Nếu đã có mapping riêng từ trước, phục hồi bản ghi ban đầu.

!!! danger "Tránh mở rộng quyền để thử"
    Không dùng `chmod -R 777`, tắt SELinux toàn máy hay đưa toàn bộ AVC vào `audit2allow`. Với lỗi bind port, tra mapping hiện tại, xung đột service và chính sách của tổ chức trước khi thay nhãn cổng. Đổi nhãn cổng không tự mở firewall.

## Câu hỏi phỏng vấn

??? question "Tại sao sửa bằng chcon rồi một thời gian sau lỗi quay lại?"
    `chcon` đổi nhãn hiện tại. Relabel hoặc `restorecon` có thể đưa file về mapping mà policy định nghĩa. Kiểm tra mapping bền vững bằng `semanage fcontext` và đối chiếu với nhãn thực.

??? question "Có AVC gần giờ lỗi là đủ kết luận SELinux chặn server?"
    Cần khớp tiến trình, thời điểm, path hoặc port, thao tác bị từ chối và chế độ enforcing. AVC của service khác hoặc sự kiện permissive không chứng minh nguyên nhân.

## Liên quan

- [Red Hat – Cấu hình SELinux cho đường dẫn và cổng tùy chỉnh](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/configuring-selinux-for-applications-and-services-with-non-standard-configurations_using-selinux)
- [Red Hat – Điều tra SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/troubleshooting-problems-related-to-selinux_using-selinux) · [Ví dụ riêng cho PostgreSQL](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/sect-managing_confined_services-postgresql-configuration_examples)
- [Kiểm tra startup](../installation-and-server-setup/starting-the-server.md)
