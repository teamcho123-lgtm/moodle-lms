# Moodle LMS Self-Hosted (Docker)

Môi trường **Moodle 5.3.2+ LTS** (`MOODLE_503_STABLE`) tự cài đặt đầy đủ qua Docker Compose, tối ưu cho làm đồ án, nghiên cứu mã nguồn, học quản trị LMS chuyên sâu, cài đặt plugin tự do (qua giao diện web hoặc CLI) và vận hành thực tế.

## Cài đặt nhanh từ GitHub (Quick Start)

```bash
# 1. Clone repo kèm submodule mã nguồn Moodle 5.3 LTS
git clone --recurse-submodules https://github.com/teamcho123-lgtm/moodle-lms.git
cd moodle-lms

# 2. Tạo file biến môi trường và thư mục dữ liệu
cp .env.example .env
mkdir -p moodledata

# 3. Build và khởi chạy các container
docker compose up -d --build
```

Sau khi container chạy, bạn có thể cài đặt Moodle qua trình duyệt tại http://localhost:8080 hoặc chạy trình cài đặt CLI (`admin/cli/install.php`).

## 1. Kiến trúc & Công nghệ đã cài

| Dịch vụ (`service`) | Thành phần | Ghi chú |
| :--- | :--- | :--- |
| `web` | `moodlehq/moodle-php-apache:8.4` | PHP 8.4 + Apache, tự động trỏ DocumentRoot vào `moodle/public/` và cấu hình `FallbackResource /r.php` |
| `db` | `postgres:17-alpine` | PostgreSQL 17 (đáp ứng chuẩn Moodle 5.3 LTS), lưu dữ liệu tại volume `pg_data` |
| `redis` | `redis:7-alpine` | Lưu session (`\core\session\redis`) và sẵn sàng cho MUC cache |
| `cron` | `moodle-lms-web:local` | Chạy `admin/cli/cron.php --keep-alive=0` mỗi 60 giây |
| `mailpit` | `axllent/mailpit:latest` | Bắt toàn bộ email gửi ra (`mailpit:1025`) để kiểm thử local |

> **Phân quyền đồng bộ:** User `www-data` trong container được map trùng UID/GID (`1000:1000`) với user host nên bạn vừa sửa code trực tiếp bằng IDE trên máy, vừa cài/xóa plugin trực tiếp từ Moodle Web UI mà không bị lỗi permission.

## 2. Đường dẫn truy cập & Tài khoản mặc định

- **Moodle LMS:** http://localhost:8080
  - **Username:** `admin`
  - **Password:** `MoodleAdmin@2026!`
  - **Email:** `admin@example.com`
- **Mailpit Web UI (xem email hệ thống):** http://localhost:8025

## 3. Cấu trúc thư mục

```text
moodle-lms/
├── .env                  # Biến môi trường thực tế (không commit)
├── .env.example          # Mẫu biến môi trường
├── docker-compose.yml    # Khai báo 5 dịch vụ: web, db, redis, cron, mailpit
├── docker/
│   ├── php/moodle.ini    # Cấu hình PHP (max_input_vars=5000, memory_limit=512M, upload=256M)
│   └── web/Dockerfile    # Build web image map UID/GID 1000:1000
├── moodle/               # Mã nguồn Moodle 5.3 LTS (webroot nằm ở moodle/public/, config ở moodle/config.php)
└── moodledata/           # Dữ liệu file tải lên, cache, session/temp ngoài webroot
```

## 4. Lệnh Docker vận hành hằng ngày

```bash
# Khởi chạy toàn bộ hệ thống (chạy ngầm)
docker compose up -d

# Xem trạng thái các container
docker compose ps

# Theo dõi log web và cron
docker compose logs -f web cron

# Dừng hệ thống (giữ nguyên dữ liệu DB & moodledata)
docker compose down

# Reset sạch toàn bộ để cài lại từ đầu (CẨN THẬN: xóa sạch DB, Redis, file upload & config.php)
docker compose down -v
rm -rf moodledata/* moodle/config.php
```

## 5. Cài đặt Plugin tự do

Moodle 5.1–5.3 đặt toàn bộ mã nguồn web và thư mục plugin bên trong `moodle/public/`:

### Cách 1: Cài trực tiếp trên Giao diện Web (Khuyên dùng)
1. Đăng nhập tài khoản `admin`.
2. Vào **Site administration -> Plugins -> Install plugins**.
3. Tải lên file `.zip` (hoặc cài trực tiếp từ Moodle Plugins directory) và bấm nâng cấp cơ sở dữ liệu.

### Cách 2: Cài thủ công bằng mã nguồn / Git
Giải nén plugin vào đúng loại thư mục trong `moodle/public/` (ví dụ: `moodle/public/mod/<tên_plugin>`, `moodle/public/theme/<tên_theme>`, `moodle/public/blocks/<tên_block>`, `moodle/public/local/<tên_plugin>`), sau đó chạy lệnh nâng cấp CLI:

```bash
docker compose exec -u www-data web php /var/www/html/admin/cli/upgrade.php --non-interactive
```

## 6. Các lệnh Moodle CLI quản trị thường dùng

```bash
# Chạy cron thủ công một lần
docker compose exec -u www-data web php /var/www/html/admin/cli/cron.php --keep-alive=0

# Xóa toàn bộ cache (rất hữu ích khi dev theme/plugin)
docker compose exec -u www-data web php /var/www/html/admin/cli/purge_caches.php

# Nâng cấp database sau khi thêm plugin hoặc pull code mới
docker compose exec -u www-data web php /var/www/html/admin/cli/upgrade.php --non-interactive

# Kiểm tra sức khỏe hệ thống
docker compose exec -u www-data web php /var/www/html/admin/cli/checks.php

# Bật / tắt chế độ bảo trì (Maintenance mode)
docker compose exec -u www-data web php /var/www/html/admin/cli/maintenance.php --enable
docker compose exec -u www-data web php /var/www/html/admin/cli/maintenance.php --disable

# Công cụ Symfony Console mới của Moodle 5.3
docker compose exec -u www-data web php /var/www/html/bin/moodle list
```

## 7. Cập nhật Moodle & Chuyển nhánh khi cần tương thích plugin cũ

- **Cập nhật bản vá bảo mật Moodle 5.3 LTS:**
  ```bash
  cd moodle && git pull origin MOODLE_503_STABLE && cd ..
  docker compose exec -u www-data web php /var/www/html/admin/cli/upgrade.php --non-interactive
  ```
- **Lưu ý nếu dùng plugin bên thứ ba cũ:** Một số plugin cộng đồng chưa kịp cập nhật cho Moodle 5.3 (do thay đổi cấu trúc `/public` từ Moodle 5.1+). Nếu cần tương thích rộng nhất cho các plugin cũ hơn, bạn có thể clone nhánh `MOODLE_405_STABLE` (Moodle 4.5 LTS) vào một bản sao riêng với PHP 8.3.

## 8. Checklist khi đưa lên Production (vận hành thật)

1. **Đổi toàn bộ mật khẩu mặc định:** Cập nhật `POSTGRES_PASSWORD`, `MOODLE_ADMIN_PASS` trong `.env` và `moodle/config.php` (kèm đổi mật khẩu user `admin` trên web).
2. **HTTPS & Reverse Proxy:** Đặt Nginx, Caddy hoặc Traefik phía trước container `web` (chỉ mở cổng nội bộ), đổi `$CFG->wwwroot` sang `https://lms.tenmien.com` và cấu hình thêm trong `moodle/config.php`:
   ```php
   $CFG->sslproxy = true;
   // Hoặc nếu reverse proxy truyền port/header khác: $CFG->reverseproxy = true;
   $CFG->routerconfigured = true;
   ```
3. **Email thật:** Gỡ dịch vụ `mailpit` khỏi `docker-compose.yml` và cấu hình SMTP thật trong **Site administration -> Server -> Email -> Outgoing mail configuration** (hoặc dùng `admin/cli/cfg.php`).
4. **Sao lưu định kỳ:** Backup database PostgreSQL (`pg_dump`) và thư mục `moodledata/` tự động mỗi ngày.
5. **Tắt debug:** Đảm bảo không bật chế độ Developer Debug trên môi trường người dùng thật.

## 9. Tài liệu thực hành nghiệp vụ & Presales

- [Hướng dẫn thực hành Moodle LMS cho vị trí Presales / Solution Consultant](docs/presales-moodle-practice-guide.md): Lộ trình ~75 phút tự tay xây dựng khóa học demo (`SCORM`, `Quiz`, `Activity completion`, `Restrict access`, `Grades / Reports`) và rà soát 5 nhóm quản trị trọng yếu trong `Site administration`.
- [Đề xuất Giải pháp Mẫu (Mini Solution Proposal) & Bộ câu hỏi Khảo sát (Discovery Checklist)](docs/solution-proposal-and-discovery.md): Hồ sơ mẫu Presales cho doanh nghiệp 1.500 nhân sự (kiến trúc triển khai, bảng sizing CCU, lộ trình 8 tuần, Compliance Matrix RFP) và checklist khảo sát 3 tệp khách hàng (*Doanh nghiệp – Trường Đại học – Khối Nhà nước*).
- [Cẩm nang chuyên sâu SCORM 1.2 vs SCORM 2004 vs xAPI & Articulate Storyline / ActivePresenter](docs/scorm-xapi-authoring-deep-dive.md): Phân tích kỹ thuật, checklist Publish to LMS và 5 lỗi triển khai SCORM kinh điển kèm cách xử lý thực tế.
