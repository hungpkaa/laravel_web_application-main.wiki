# User Story 8: Database Model
---
##Database Model là gì?
Trong Laravel, Model là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới một bảng trong database, giúp lập trình viên:

Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
Quản lý quan hệ giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
Định nghĩa các quy ước đặc biệt như: tên bảng, khóa chính, timestamp.
Tách biệt rõ ràng giữa business logic và cấu trúc dữ liệu, giúp mã nguồn dễ bảo trì.
## Quy ước chung

Tên bảng: Dùng dạng số nhiều, viết hoa chữ cái đầu (ví dụ:User, Project, Task).
Khóa chính: Không sử dụng id mặc định, mà lần lượt là userID, tourID, categoryID, v.v.
Trong model cần khai báo:
```
protected $table = 'Users';
protected $primaryKey = 'userID';
```
Sử dụng created_at và updated_at làm timestamp mặc định của Laravel.
## Các bảng chính
### 1. Users
id (BIGINT, PK, AUTO_INCREMENT)

name (VARCHAR(255))

email (VARCHAR(255), unique)

email_verified_at (TIMESTAMP, nullable)

password (VARCHAR(255), hashed)

remember_token (VARCHAR(100), nullable)

created_at (TIMESTAMP)

updated_at (TIMESTAMP)


### 📋 2. Bảng projects
id (BIGINT, PK, AUTO_INCREMENT)

name (VARCHAR(255))

description (LONGTEXT, nullable)

due_date (TIMESTAMP, nullable)

status (VARCHAR(255))

image_path (VARCHAR(255), nullable)

created_by (BIGINT, FK → users.id)

updated_by (BIGINT, FK → users.id)

created_at (TIMESTAMP)

updated_at (TIMESTAMP)



### 📋 3. Bảng tasks
id (BIGINT, PK, AUTO_INCREMENT)

name (VARCHAR(255))

description (LONGTEXT, nullable)

image_path (VARCHAR(255), nullable)

status (VARCHAR(255))

priority (VARCHAR(255))

due_date (VARCHAR(255), nullable)

assigned_user_id (BIGINT, FK → users.id)

created_by (BIGINT, FK → users.id)

updated_by (BIGINT, FK → users.id)

project_id (BIGINT, FK → projects.id)

created_at (TIMESTAMP)

updated_at (TIMESTAMP)


# User Story 9: Migration
---
## Migration là gì?
Trong Laravel Framework, Migration là một cơ chế cho phép định nghĩa, quản lý và thay đổi cấu trúc cơ sở dữ liệu (Database Schema) bằng mã nguồn PHP thay vì phải viết các câu lệnh SQL thủ công.

Migration thường được ví như “Version Control cho cơ sở dữ liệu” (giống như Git đối với source code), giúp lập trình viên theo dõi, quản lý, và chia sẻ các thay đổi trong cơ sở dữ liệu một cách dễ dàng, đồng bộ và an toàn.
##Lệnh Migration thường dùng:
php artisan make:migration create_users_table → tạo file migration mới.

php artisan migrate → chạy tất cả các migration chưa thực hiện.

php artisan migrate:rollback → quay lại migration gần nhất.

php artisan migrate:fresh → xóa toàn bộ DB và migrate lại từ đầu.

php artisan migrate:status → xem
## Code
1. Migration users table:
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```
2. Migration projects table:
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('projects', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->longText('description')->nullable();
            $table->timestamp('due_date')->nullable();
            $table->string('status');
            $table->string('image_path')->nullable();
            $table->foreignId('created_by')->constrained('users');
            $table->foreignId('updated_by')->constrained('users');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('projects');
    }
};
```
3. Migration tasks table:
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('tasks', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->longText('description')->nullable();
            $table->string('image_path')->nullable();
            $table->string('status');
            $table->string('priority');
            $table->string('due_date')->nullable();
            $table->foreignId('assigned_user_id')->constrained('users');
            $table->foreignId('created_by')->constrained('users');
            $table->foreignId('updated_by')->constrained('users');
            $table->foreignId('project_id')->constrained('projects');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('tasks');
    }
};
```
---
# User Story 10: Eloquent ORM
---
## Eloquent ORM là gì?
Eloquent ORM là hệ thống Object Relational Mapping (ORM) tích hợp trong Laravel, cung cấp một lớp Active Record để làm việc với cơ sở dữ liệu.

Mỗi model Eloquent đại diện cho một bảng trong cơ sở dữ liệu, còn mỗi instance (đối tượng) của model tương ứng với một dòng (record) trong bảng.

Nhờ Eloquent, lập trình viên có thể:

Truy vấn dữ liệu (SELECT, INSERT, UPDATE, DELETE) thông qua cú pháp hướng đối tượng trong PHP.

Quản lý và ánh xạ quan hệ giữa các bảng (one-to-one, one-to-many, many-to-many, …) dễ dàng.

Tận dụng cú pháp expressive, fluent (mạch lạc, dễ đọc) thay vì phải viết SQL thủ công.
##  Đặc điểm chính
Mapping bảng ↔ model: mỗi model ánh xạ tới một bảng.

Active Record pattern: mỗi đối tượng model tương ứng với một bản ghi.

Quan hệ rõ ràng: hỗ trợ hasOne, hasMany, belongsTo, belongsToMany.

Truy vấn mạch lạc: sử dụng các phương thức thay cho câu lệnh SQL.

Hỗ trợ Mutators & Accessors: xử lý dữ liệu trước khi lưu hoặc trả về.

Tích hợp với Migration, Seeder, Factory: dễ dàng xây dựng database hoàn chỉnh.