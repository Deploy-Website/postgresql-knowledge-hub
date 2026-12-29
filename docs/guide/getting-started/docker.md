# Chạy PostgreSQL bằng Docker

Kịch bản development: khởi tạo PostgreSQL riêng trong Docker Engine trên Linux hoặc WSL Ubuntu.

=== "Docker CLI"

    ```bash
    docker volume create pgdocs-data
    docker run -d \
      --name pgdocs-db \
      -e POSTGRES_USER=app \
      -e POSTGRES_PASSWORD=change-me-dev-only \
      -e POSTGRES_DB=appdb \
      -p 127.0.0.1:5432:5432 \
      -v pgdocs-data:/var/lib/postgresql \
      postgres:18
    ```

=== "Compose"

    ```yaml
    services:
      postgres:
        image: postgres:18
        environment:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: change-me-dev-only
          POSTGRES_DB: appdb
        ports:
          - "127.0.0.1:5432:5432"
        volumes:
          - pgdocs-data:/var/lib/postgresql
    volumes:
      pgdocs-data:
    ```

## Kết nối khi dùng Docker CLI

```bash
docker exec -it pgdocs-db psql -U app -d appdb
```

## Thử giữ dữ liệu khi khởi động lại

Chọn một cách triển khai vì hai ví dụ cùng publish cổng 5432. Với Compose, lưu YAML thành compose.yaml và chạy trong thư mục chứa file. Lệnh bên dưới dùng tên service thay cho tên container do Compose sinh ra.

```bash
docker compose up -d
docker compose ps
docker compose exec postgres pg_isready -U app -d appdb
docker compose exec postgres psql -U app -d appdb
```

Trong psql chạy `CREATE TABLE public.volume_probe(id int PRIMARY KEY);` và `INSERT INTO public.volume_probe VALUES(1);` rồi thoát bằng `\q`. Chạy `docker compose restart postgres`, chờ pg_isready thành công và kiểm tra lại `SELECT * FROM public.volume_probe;`. Với Docker CLI dùng `docker restart pgdocs-db` và lệnh exec ở trên.

Biến POSTGRES_USER, POSTGRES_DB và mật khẩu khởi tạo chỉ tác động khi thư mục dữ liệu chưa được khởi tạo. Nếu đổi project name của Compose, kiểm tra volume thực tế bằng docker volume ls. Không xóa volume để xử lý lỗi đăng nhập. Role app của ví dụ là superuser khởi tạo, hãy tạo role hạn chế riêng cho ứng dụng.

!!! warning "Chỉ dành cho môi trường phát triển"
    Mật khẩu trong ví dụ không an toàn cho production. Trong dự án thật, quản lý secrets riêng và kiểm soát việc mở cổng kết nối.

!!! note "Lưu trữ phiên bản 18"
    Docker Official Image PostgreSQL 18 dùng bố cục volume khác phiên bản trước; kiểm tra [docker-library/postgres](https://github.com/docker-library/docs/blob/master/postgres/README.md) trước khi đổi major version.
