# Ansible

Ansible áp dụng cấu hình mong muốn lên từng máy. Khi đổi tham số log, tách bước phân phối template khỏi handler reload để nhiều thay đổi chỉ kích hoạt một lần.

## Thực hành trên dòng lệnh

```bash
ansible-inventory -i inventory.ini --graph
ansible-playbook -i inventory.ini postgres.yml --limit pg_lab --check --diff
```

## Đọc kết quả

Kiểm tra pg_lab chỉ chứa máy thử. Đọc diff của template, tìm thay đổi ngoài dự kiến rồi áp dụng trên một replica lab bằng cách bỏ --check --diff. Lần chạy kế tiếp nên báo changed=0 nếu đầu vào giữ nguyên.

## Triển khai thay đổi trên một replica

Giả sử playbook đã có task quản lý file cấu hình và handler reload. Từ máy điều phối, xác nhận inventory chỉ có đúng host thử. Đặt biến giới hạn trong inventory lab, không dùng secret trên dòng lệnh.

```bash
ansible-playbook -i inventory.ini postgres.yml --syntax-check
ansible-playbook -i inventory.ini postgres.yml --limit pg2 --list-hosts
ansible-playbook -i inventory.ini postgres.yml --limit pg2 --check
ansible-playbook -i inventory.ini postgres.yml --limit pg2
```

Chỉ chạy dòng cuối khi đã đọc thay đổi và xác nhận pg2 là replica. Từ kết nối mới trực tiếp pg2, đối chiếu `SELECT name, setting, sourcefile, pending_restart FROM pg_settings WHERE name='log_min_duration_statement';` với giá trị đã khai báo. Kiểm tra pg_file_settings.error nếu reload chưa nhận.

Nếu giá trị lệch, tìm file include được đọc sau hoặc ALTER SYSTEM ghi đè. Quay lại phiên bản template trước, chạy lại trên đúng pg2 và kiểm tra WAL replay. Với cụm Patroni, xác định tham số do Patroni quản lý trước khi ghi file trực tiếp.

!!! warning "Lưu ý khi áp dụng"

    Module không hỗ trợ check mode có thể bị bỏ qua. Tắt diff với secret. Kiểm tra pg_settings.pending_restart trước khi lên lịch khởi động lại từng node.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Ansible](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
