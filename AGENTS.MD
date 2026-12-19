# AGENTS.md — Quy tắc tài liệu PostgreSQL Knowledge Hub
## 1. Mục tiêu
Tài liệu phải:
- Chính xác, thực tế và có thể chạy được.
- Viết bằng tiếng Việt, giữ thuật ngữ PostgreSQL tiếng Anh khi phù hợp.
- Cân bằng giữa giải thích khái niệm, ví dụ SQL và lưu ý vận hành.
- Phù hợp nội dung áp dụng thực tế, phỏng vấn.

## 2. Cấu trúc trang
Mỗi tài liệu nên theo thứ tự:
1. Tiêu đề cấp 1.
2. Mô tả ngắn mục tiêu của bài.
3. Nội dung chính với tiêu đề cấp 2/cấp 3.
4. Ví dụ SQL có bối cảnh.
5. Lưu ý, giới hạn hoặc gotchas.
6. Liên kết tham khảo hoặc bài liên quan.

Khuyến nghị tên heading:
- `## Tổng quan`
- `## Mô hình dữ liệu`
- `## Cú pháp`
- `## Ví dụ`
- `## Lưu ý`
- `## Liên quan`

## 3. Quy tắc viết
- Các nội dung không được bịa đặt, phải bám sát thực tế trong khi sử dụng
- Dùng giọng văn hướng dẫn, ngắn gọn và trực tiếp.
- Giải thích khái niệm trước khi đưa lệnh phức tạp.
- Một đoạn ngắn nên tập trung vào một ý.
- Không dùng từ mơ hồ như “nhanh”, “nhiều”, “một chút”; đưa số liệu hoặc điều kiện cụ thể.
- Phân biệt rõ vai trò lệnh SQL, cấu hình server và shell command.
- Không trình bày ví dụ chưa kiểm chứng là phương án khuyến nghị.

## 4. Tài liệu liên quan
- File Markdown sử dụng các component trong: https://squidfunk.github.io/mkdocs-material/reference/
- Khung sườn tìm hiểu các bài viết bám theo: https://roadmap.sh/postgresql-dba
- Tài liệu document chính thức của Postgresql Offical: https://www.postgresql.org/docs/current/

## 5. Sau khi hoàn thành bài viết
- Commit và push lên github tương ứng, không cần hỏi lại quyền.
- Thao tác an toàn cho phép permit all
