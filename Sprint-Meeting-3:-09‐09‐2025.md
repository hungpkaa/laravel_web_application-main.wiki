# User story 5: Route
---
## Route là gì ?

Route (định tuyến) là bảng hướng dẫn: mỗi (URL + HTTP METHOD) sẽ được chuyển tới đúng nơi xử lý. Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng (controller). Nói ngắn gọn: (URL + METHOD) → (Controller / Closure).

Ví dụ đơn giản:

```
Route::get('/hello', function() { return 'Xin chào'; });
```
## Các điểm chính
HTTP method: get (lấy dữ liệu), post (gửi form/tạo), put/patch (cập nhật), delete (xóa).
Tham số động: {id} trong URL tự map vào tham số hàm.
Named route: Gắn “nhãn” giúp gọi bằng route() thay vì viết chuỗi URL → dễ bảo trì.
Middleware: Lớp lọc/bảo vệ chạy trước (auth, throttle...).
Gom nhóm: prefix, name, middleware giúp tránh lặp khi có nhiều route cùng ngữ cảnh.
## Code
```
// Admin routes - Chỉ admin mới truy cập được
Route::middleware(['auth', 'verified', 'admin'])->prefix('admin')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])
        ->name('admin.dashboard');
    
    Route::resource('user', UserController::class)->names([
        'index' => 'admin.user.index',
        'create' => 'admin.user.create',
        'store' => 'admin.user.store',
        'show' => 'admin.user.show',
        'edit' => 'admin.user.edit',
        'update' => 'admin.user.update',
        'destroy' => 'admin.user.destroy',
    ]);
    
    Route::resource('project', ProjectController::class)->names([
        'index' => 'admin.project.index',
        'create' => 'admin.project.create',
        'store' => 'admin.project.store',
        'show' => 'admin.project.show',
        'edit' => 'admin.project.edit',
        'update' => 'admin.project.update',
        'destroy' => 'admin.project.destroy',
    ]);
    
    Route::resource('task', TaskController::class)->names([
        'index' => 'admin.task.index',
        'create' => 'admin.task.create',
        'store' => 'admin.task.store',
        'show' => 'admin.task.show',
        'edit' => 'admin.task.edit',
        'update' => 'admin.task.update',
        'destroy' => 'admin.task.destroy',
    ]);
});

// User routes - Người dùng thường (chỉ xem và thao tác trong phạm vi của họ)
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])
        ->name('dashboard');

    // User chỉ được xem project và task, không được CRUD
    Route::get('/projects', [ProjectController::class, 'index'])->name('project.index');
    Route::get('/projects/{project}', [ProjectController::class, 'show'])->name('project.show');
    
    Route::get('/tasks', [TaskController::class, 'index'])->name('task.index');
    Route::get('/tasks/{task}', [TaskController::class, 'show'])->name('task.show');
    Route::get('/task/my-tasks', [TaskController::class, 'myTasks'])
        ->name('task.myTasks');
    Route::patch('/tasks/{task}/update-status', [TaskController::class, 'updateStatus'])
        ->name('task.updateStatus');
});

Route::middleware('auth')->group(function () {
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');
});

require __DIR__ . '/auth.php';
```
### Demo
<img width="1862" height="924" alt="Screenshot 2025-10-17 120844" src="https://github.com/user-attachments/assets/3354ff3c-ee77-4ac8-aa6d-418a09b79114" />

# User story 6: Controller
---
## Controller là gì?
Controller là người điều phối: nhận request (từ route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect). Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ.
Ví dụ :

```
class ProductController extends Controller {
    public function index() { return view('products.index'); }
    public function show($id) { return Product::findOrFail($id); }
}
```
Khai báo route:
```
Route::get('/products', [ProductController::class,'index']);
Route::get('/products/{id}', [ProductController::class,'show']);

```
## Các điểm chính
Gom nhóm logic theo resource (UserController, ProjectController..).
Route chỉ điều hướng – không viết query/HTML tại route.
Dependency Injection: Laravel tự cung cấp Request, service custom vào tham số hàm.
Middleware cấp controller: đặt trong __construct() để áp dụng chung.
Giữ mỗi action làm một việc rõ ràng (dễ test / đọc).
---
# User story 7: View
## View là gì?
View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ controller rồi tạo HTML cho trình duyệt. View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.

Ví dụ :
```
<!-- resources/views/products/index.blade.php -->
<h1>Danh sách sản phẩm</h1>
<ul>
    @foreach($products as $p)
        <li>{{ $p->name }} - {{ number_format($p->price) }} VND</li>
    @endforeach
</ul>
```
Controller cung cấp dữ liệu:

```
public function index() {
    $products = Product::all();
    return view('products.index', compact('products'));
}
```
## Các điểm chính
Layout tái sử dụng: @extends() + @section().
Escape mặc định: {{ }} an toàn XSS; {!! !!} chỉ khi tin tưởng nguồn.
Tái sử dụng: @include, components cho các khối lặp.
Phân trang: {{ $list->links() }} tạo sẵn HTML.
Giảm logic: Chuẩn bị dữ liệu đầy đủ ở controller (ví dụ format số, gắn cờ trạng thái).
## Demo

<img width="1508" height="815" alt="image" src="https://github.com/user-attachments/assets/42be769b-ea38-43a8-a28b-93847ac2d213" />


