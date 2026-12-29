# Terraform

Terraform quản lý vòng đời hạ tầng như mạng, instance và parameter group. Kiểm tra trước liệu thay đổi dung lượng có buộc thay mới database hay không.

## Thực hành trên dòng lệnh

```bash
terraform init
terraform workspace show
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

## Đọc kết quả

Chạy trong module đã cấu hình backend lab. Xác nhận account và region qua provider. Tìm dòng forces replacement và tổng số resource bị destroy. Đối chiếu thuộc tính gây thay mới với khả năng sửa tại chỗ của dịch vụ.

!!! warning "Lưu ý khi áp dụng"

    Dừng nếu xuất hiện thay mới ngoài kế hoạch. File plan và state có thể chứa mật khẩu dù output đánh dấu sensitive. Giới hạn quyền đọc và tránh đưa chúng vào Git.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Terraform](https://developer.hashicorp.com/terraform/cli/commands/plan)
