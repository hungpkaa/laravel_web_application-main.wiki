# User story 3: Module 1 - Giới thiệu PHP
---
## 1.6 Giới thiệu Laravel
---
Laravel là một framework PHP hiện đại, mã nguồn mở, được thiết kế để phát triển ứng dụng web nhanh chóng, an toàn và dễ bảo trì.

Đặc điểm chính:

Cú pháp rõ ràng, dễ đọc.
Có sẵn hệ thống routing, middleware, session, cache.
ORM Eloquent mạnh mẽ để làm việc với cơ sở dữ liệu.
Blade Template Engine để tách HTML và logic.
Hỗ trợ Queue, Event, Notification, Authentication.
## 1.7 Cài đặt môi trường phát triển Laravel
---
### Yêu cầu hệ thống

PHP >= 8.1
Composer (trình quản lý gói PHP)
Database: MySQL/PostgreSQL/SQLite
Node.js + npm (nếu cần frontend build)
### Các bước cài đặt
Cài Composer: https://getcomposer.org/
Tạo project Laravel mới:
```
composer create-project laravel/laravel example-app
```
Chạy server phát triển:
```
cd example-app
php artisan serve
```
Truy cập http://127.0.0.1:8000
Cấu hình .env:
```
APP_NAME="MyApp"
APP_ENV=local
APP_KEY=base64:...
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp
DB_USERNAME=root
DB_PASSWORD=
```
### 
Công cụ hỗ trợ
Laravel Sail: môi trường Docker cho Laravel.
Valet (Mac) hoặc Laragon (Windows): môi trường dev nhanh gọn.
## 1.8 Cấu trúc code Laravel
Sau khi cài đặt, Laravel có cấu trúc thư mục như sau:

```
example-app/
├── app/               # Code chính (Models, Controllers, Policies...)
├── bootstrap/         # File bootstrap ứng dụng
├── config/            # File cấu hình
├── database/          # Migration, Seeder, Factory
├── public/            # Public assets, index.php
├── resources/         # View (Blade), assets, lang
├── routes/            # Định nghĩa route (web.php, api.php...)
├── storage/           # Cache, logs, uploads
├── tests/             # Unit/Feature tests
└── vendor/            # Thư viện Composer
```
### Vai trò chính
app/: chứa logic chính của ứng dụng.
Models: ánh xạ bảng DB.
Http/Controllers: xử lý request.
Http/Middleware: lọc request/response.
routes/web.php: định nghĩa URL cho web.
resources/views: chứa Blade template.
database/migrations: định nghĩa cấu trúc DB.
---
# User story 4:
### Tạo project Laravel mới:

Dùng câu lệnh:

```
composer create-project laravel/laravel example-app
```
![alt](https://private-user-images.githubusercontent.com/126968392/494870493-6a4b824d-99c5-4c0a-bd79-d100457cade8.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjA2NDc2NDUsIm5iZiI6MTc2MDY0NzM0NSwicGF0aCI6Ii8xMjY5NjgzOTIvNDk0ODcwNDkzLTZhNGI4MjRkLTk5YzUtNGMwYS1iZDc5LWQxMDA0NTdjYWRlOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAxNlQyMDQyMjVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03ODljODNlYTNmYTNiYzZkMmFiYjNmMzM3YTQ1MWQ1NzRmNTI4Y2FkMjcxNWUxNDNmN2QzY2YwZjQ4NmIxNGQwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.ybBCRxfSU7xkuniJVJS8Z6_mEjZVDmzmf-Yb8Nim3DA)
### Chạy server phát triển:
```
cd example-app
php artisan serve
```
Và truy cập đường dẫn http://127.0.0.1:8000

![alt](https://private-user-images.githubusercontent.com/126968392/494870838-467973bb-8a42-44ed-8b3d-630f33007c20.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjA2NDc2NDUsIm5iZiI6MTc2MDY0NzM0NSwicGF0aCI6Ii8xMjY5NjgzOTIvNDk0ODcwODM4LTQ2Nzk3M2JiLThhNDItNDRlZC04YjNkLTYzMGYzMzAwN2MyMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAxNlQyMDQyMjVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kMWFiOTgwZjViNGVjNjA3MzlhMmZmNGE3NmE1MzZkYmJmZmJiOTdmYTQ0MDY3MzE3MTU4YWM0MDhhZDA2NDc5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.yxcQRbM-UqWrgYPADTwC9rwlWedwyRxvXho2bWVZwUo)
### Cấu hình dự án sau khi khởi tạo:
![alt](https://private-user-images.githubusercontent.com/126968392/494870988-93f27735-c5e3-4dad-a4cc-493e5bc307a9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjA2NDc2NDUsIm5iZiI6MTc2MDY0NzM0NSwicGF0aCI6Ii8xMjY5NjgzOTIvNDk0ODcwOTg4LTkzZjI3NzM1LWM1ZTMtNGRhZC1hNGNjLTQ5M2U1YmMzMDdhOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAxNlQyMDQyMjVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lZDYzYWEzZGRiMjVkMmZhNmUwY2QxNzUxZTQyNjZiZWI1YmFiNDhhNDk0YWQ4MjMxNzVhY2NiZDA0NWY2ZjJmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.upblOOisiwygurCCC24gydOT4s260x8fZvChSIim7TE)

