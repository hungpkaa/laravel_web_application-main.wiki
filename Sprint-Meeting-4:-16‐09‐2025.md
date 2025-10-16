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

Code:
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


Code:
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


Code:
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