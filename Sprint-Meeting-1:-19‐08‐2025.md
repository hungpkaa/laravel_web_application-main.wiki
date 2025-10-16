---

## 🧩 User Story 1: Module 1 - Giới thiệu PHP

### 1.1 Giới thiệu PHP
**PHP (Hypertext Preprocessor)** là ngôn ngữ lập trình **phía server (server-side)** phổ biến dùng để phát triển ứng dụng web.

**Một số điểm chính:**
- Được thiết kế để **nhúng vào HTML** và xử lý request trên server.  
- Thường chạy trong ngăn xếp **LAMP/LEMP** (Linux, Apache/Nginx, MySQL/MariaDB, PHP).  
- Các phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng cao, hỗ trợ:
  - Kiểu dữ liệu tường minh
  - Arrow functions
  - Match expression
- **Laravel** là framework PHP hiện đại, dựa trên đặc tính của PHP và mô hình **MVC**.



### 1.2 Cú pháp PHP

#### 🔹 Thẻ mở / đóng
```php
<?php ... ?>     // Thẻ đầy đủ (khuyến nghị)
<?= $var ?>       // Short echo, tương đương <?php echo $var ?>
<? ... ?>         // Không nên dùng (có thể bị tắt trong cấu hình)---

#### 🔹 Biến và kiểu cơ bản
Biến bắt đầu bằng dấu $, phân biệt hoa thường: $name ≠ $Name.
Kiểu: int, float, string, bool, array, object, null, resource.

```php
<?php
$age = 25;                  // int
$name = "An";               // string
$isActive = true;           // boolean
$items = ["apple", "banana"]; // array

echo "Tên: $name, tuổi: $age";       // chuỗi nội suy
echo 'Tên: ' . $name . ', tuổi: ' . $age; // nối chuỗi

var_dump($items);
print_r($items);


