# User Story 11: CRUD
---
## 1. Mô tả
Trong một hệ thống quản lý, thao tác CRUD (Create – Read – Update – Delete) là nền tảng cơ bản cho việc xử lý dữ liệu. Người dùng (thường là admin) cần có khả năng thêm mới, xem, chỉnh sửa và xóa dữ liệu trong hệ thống.

## 2. Lý thuyết
Create: Cho phép thêm bản ghi mới vào cơ sở dữ liệu.
Read: Truy vấn và hiển thị dữ liệu đã lưu.
Update: Cập nhật thông tin của bản ghi hiện có.
Delete: Xóa bản ghi không cần thiết khỏi hệ thống.
Trong Laravel, CRUD thường được triển khai bằng mô hình MVC với sự hỗ trợ của Eloquent ORM, Migration, Resource Controller và Blade Template.
## 3. Chi tiết kỹ thuật
### Create
CSRF Protection: Laravel sử dụng CSRF token (@csrf) trong form để ngăn chặn tấn công Cross-Site Request Forgery.
User Validation: Trước khi thêm dữ liệu, Laravel cung cấp cơ chế validation đảm bảo dữ liệu hợp lệ.
```
<?php
public function store(StoreUserRequest $request)
{
    $data = $request->validated();
    $data['email_verified_at'] = time();
    $data['password'] = bcrypt($data['password']);
    User::create($data);

    return to_route('user.index')
        ->with('success', 'User was created');
}
```
---
```
<?php
public function rules(): array
{
    return [
        "name" => ["required", "string", "max:255"],
        "email" => ["required", "string", "email", "unique:users,email"],
        "password" => [
            "required",
            'confirmed',
            Password::min(8)->letters()->symbols(),
        ],
    ];
}
```
### Read
Cho phép người dùng xem dữ liệu với pagination.
Authorization (quyền truy cập) có thể được áp dụng để đảm bảo chỉ những người dùng có quyền moi duoc doc du lieu
```
<?php
public function index()
{
    $query = User::query();

    $sortField = request("sort_field", 'created_at');
    $sortDirection = request("sort_direction", "desc");

    if (request("name")) {
        $query->where("name", "like", "%" . request("name") . "%");
    }
    if (request("email")) {
        $query->where("email", "like", "%" . request("email") . "%");
    }

    $users = $query->orderBy($sortField, $sortDirection)
        ->paginate(10)
        ->onEachSide(1);

    return inertia("User/Index", [
        "users" => UserCrudResource::collection($users),
        'queryParams' => request()->query() ?: null,
        'success' => session('success'),
    ]);
}
```
### Edit (Update)
CSRF Protection: Form cập nhật dữ liệu cũng cần CSRF token.
User Validation: Dữ liệu đầu vào được kiểm tra lại trước khi lưu thay đổi.
```
<?php
public function edit(User $user)
{
    return inertia('User/Edit', [
        'user' => new UserCrudResource($user),
    ]);
}

public function update(UpdateUserRequest $request, User $user)
{
    $data = $request->validated();
    $password = $data['password'] ?? null;
    if ($password) {
        $data['password'] = bcrypt($password);
    } else {
        unset($data['password']);
    }
    $user->update($data);

    return to_route('user.index')
        ->with('success', "User \"$user->name\" was updated");
}
```
### Delete
Việc xóa bản ghi được bảo vệ bằng CSRF token.
Cần có xác nhận (confirmation) để tránh xóa nhầm.
```
<?php
public function destroy(User $user)
{
    $name = $user->name;
    $user->delete();
    return to_route('user.index')
        ->with('success', "User \"$name\" was deleted");
}
```
---
# User Story 12: Authentication
---
## 1. Mô tả
Authentication (xác thực) là quá trình kiểm tra danh tính người dùng, đảm bảo chỉ những ai có tài khoản hợp lệ mới có thể truy cập hệ thống. Đây là một chức năng cốt lõi trong mọi ứng dụng web hiện đại.

## 2. Lý thuyết
Authentication: Kiểm tra “Ai đang đăng nhập?”.

Authorization: Kiểm tra “Người đó có quyền gì?”.

Trong Laravel, Authentication thường được triển khai thông qua:

Guard: Xác định phương thức xác thực (session, token).

Provider: Xác định nguồn dữ liệu người dùng (bảng users).

Middleware auth: Bảo vệ route.

Package hỗ trợ: Laravel Breeze, Jetstream, hoặc Fortify.
## 3. Chi tiết kỹ thuật
 ### Laravel Breeze
Breeze cung cấp sẵn chức năng đăng ký, đăng nhập, đăng xuất với Blade/React/Vue.
Cài đặt:
```
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
php artisan migrate
```
### An toàn Session
Laravel lưu thông tin đăng nhập trong session.
Mỗi lần đăng nhập, Laravel tạo session ID duy nhất và thay đổi session ID khi cần để chống session fixation attack.
Session có thể lưu trữ ở file, database hoặc Redis.
### CRUD User → Validation
Người dùng được quản lý thông qua bảng users.
Khi tạo mới (đăng ký), hệ thống phải kiểm tra dữ liệu:
Email: duy nhất.
Password: đủ độ dài và được mã hóa (bcrypt).
```
<?php
public function store(StoreUserRequest $request)
{
    $data = $request->validated();
    $data['email_verified_at'] = time();
    $data['password'] = bcrypt($data['password']);
    User::create($data);

    return to_route('user.index')
        ->with('success', 'User was created');
}
```




