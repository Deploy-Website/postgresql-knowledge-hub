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

## Kiểm tra thay đổi ngoài Terraform

Sau khi DBA chỉnh parameter group trong cửa sổ sự cố, cần xác định thay đổi nào sẽ mất khi chạy pipeline lần tới. Thực hiện trong workspace lab với provider đã xác nhận đúng tài khoản.

```bash
terraform plan -refresh-only -detailed-exitcode
terraform plan -detailed-exitcode -out=review.tfplan
terraform show -no-color review.tfplan
```

Lượt đầu cho biết khác biệt giữa state và đối tượng từ xa. Lượt thường cho biết Terraform dự kiến làm gì để đạt cấu hình trong mã. Với -detailed-exitcode, 0 nghĩa là không đổi, 1 là lỗi, 2 là có thay đổi. Pipeline dùng set -e cần xử lý riêng mã 2.

Nếu thay đổi khẩn cấp cần giữ, cập nhật mã rồi lập plan mới. Nếu thay đổi buộc restart, xác minh maintenance window và pending reboot ở dịch vụ. Không dùng lại plan đã duyệt khi có thay đổi hạ tầng xen giữa.

!!! warning "Lưu ý khi áp dụng"

    Dừng nếu xuất hiện thay mới ngoài kế hoạch. File plan và state có thể chứa mật khẩu dù output đánh dấu sensitive. Giới hạn quyền đọc và tránh đưa chúng vào Git.

## Liên quan

- [Automation & Cloud](index.md)
- [Tài liệu dự án · Terraform](https://developer.hashicorp.com/terraform/cli/commands/plan)
