# User story 1: Module 1 - Giới thiệu PHP

## 1.1 Giới thiệu PHP

**PHP (Hypertext Preprocessor)** là ngôn ngữ lập trình phía server (server-side) phổ biến để phát triển ứng dụng web. Một số điểm chính:

* Được thiết kế để nhúng vào HTML và xử lý request trên server.
* Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).
* Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...
* Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.

## 1.2 Cú pháp PHP

### Thẻ mở / đóng

* Dùng thẻ đầy đủ: `<?php ... ?>` (khuyến nghị).
* Short echo: `<?= $var ?>` tương đương `<?php echo $var ?>` (an toàn, bật mặc định).
* Tránh dùng `<? ... ?>` (short open tag) vì có thể bị tắt trong cấu hình.

### Biến và kiểu cơ bản

* Biến bắt đầu bằng dấu `$`, phân biệt hoa thường: `$name` $\neq$ `$Name`.
* Kiểu: `int`, `float`, `string`, `bool`, `array`, `object`, `null`, `resource`.
```<?php
$age = 25; // int
$name = "An"; // string
$isActive = true; // boolean
$items = ["apple", "banana"]; // array

echo "Tên: $name, tuổi: $age"; // chuỗi nội suy
echo 'Tên: ' . $name . ', tuổi: ' . $age; // nối chuỗi với .

var_dump($items);
print_r($items);
```
###Comment
```
// comment 1 dòng
/* comment nhiều dòng */
# cũng comment 1 dòng
```

