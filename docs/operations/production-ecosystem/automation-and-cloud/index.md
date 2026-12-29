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

## Quyết định lớp nào chịu trách nhiệm thay đổi

| Bài thực hành | Việc cần kiểm tra |
| --- | --- |
| [Terraform](terraform.md) | Khi thay storage hoặc network, xem plan có thay thế tài nguyên và làm mất đường kết nối hiện tại hay không |
| [Ansible](ansible.md) | Trên máy ảo, kiểm tra diff của file cấu hình và thử reload lần lượt từng máy trong inventory lab |
| [Kubernetes Operators](kubernetes-operators.md) | Với cụm Kubernetes, sửa custom resource và theo dõi controller tới khi trạng thái thực khớp cấu hình |

### Đọc thêm

- [CloudNativePG](cloudnativepg.md)
- [Zalando Postgres Operator](zalando-postgres-operator.md)

!!! tip "Bài tập tự kiểm tra"

    Thử thay đổi một tham số trên lab rồi chạy lại quy trình. Điều kiện đạt là không còn thay đổi ngoài dự kiến, ứng dụng kết nối được và cấu hình tồn tại sau restart.

## Liên quan

- [Tài liệu dự án · Automation & Cloud](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
