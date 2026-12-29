# Ansible

Ansible áp dụng cấu hình mong muốn lên từng máy. Khi đổi tham số log, tách bước phân phối template khỏi handler reload để nhiều thay đổi chỉ kích hoạt một lần.

## Thực hành trên dòng lệnh

```bash
ansible-inventory -i inventory.ini --graph
ansible-playbook -i inventory.ini postgres.yml --limit pg_lab --check --diff
```

## Đọc kết quả

Kiểm tra pg_lab chỉ chứa máy thử. Đọc diff của template, tìm thay đổi ngoài dự kiến rồi áp dụng trên một replica lab bằng cách bỏ --check --diff. Lần chạy kế tiếp nên báo changed=0 nếu đầu vào giữ nguyên.

!!! warning "Lưu ý khi áp dụng"

    Module không hỗ trợ check mode có thể bị bỏ qua. Tắt diff với secret. Kiểm tra pg_settings.pending_restart trước khi lên lịch khởi động lại từng node.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Ansible](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
