# Automation & Cloud

Chọn một chủ thể quản lý cho mỗi tài nguyên. Terraform có thể cấp mạng và volume, Ansible cấu hình máy ảo, operator duy trì vòng đời database trên Kubernetes.

## Thực hành SQL

```sql
SELECT name, setting, source, pending_restart
FROM pg_settings
WHERE name IN ('max_connections','work_mem');
```

## Đọc kết quả

Sau triển khai, đối chiếu giá trị thực với cấu hình mong muốn và nguồn áp dụng. pending_restart cho biết cần lên lịch restart để nhận thay đổi file.

## Bài thực hành liên quan

- [Ansible](ansible.md)
- [CloudNativePG](cloudnativepg.md)
- [Kubernetes Operators](kubernetes-operators.md)
- [Terraform](terraform.md)
- [Zalando Postgres Operator](zalando-postgres-operator.md)

!!! tip "Bài tập tự kiểm tra"

    Thử thay đổi một tham số trên lab rồi chạy lại quy trình. Điều kiện đạt là không còn thay đổi ngoài dự kiến, ứng dụng kết nối được và cấu hình tồn tại sau restart.

## Liên quan

- [Tài liệu dự án · Automation & Cloud](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
