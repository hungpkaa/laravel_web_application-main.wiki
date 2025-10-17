# User Story 14: Phát triển Resful API trong laravel
---
## 1. Miêu tả ( What is this ? )
RESTful API (Representational State Transfer API) là một kiến trúc phần mềm dùng để thiết kế các dịch vụ web cho phép các ứng dụng giao tiếp với nhau thông qua giao thức HTTP.
Hiểu đơn giản:

RESTful API là cầu nối giúp frontend (ứng dụng client) và backend (máy chủ Laravel) trao đổi dữ liệu qua các điểm cuối (endpoint) dưới dạng JSON.

Laravel hỗ trợ mạnh mẽ cho việc xây dựng RESTful API nhờ vào các công cụ và thành phần sẵn có:

| **Thành phần**                | **Mô tả**                                                                                                                                                     |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Route (api.php)**           | Định nghĩa các endpoint cho API (ví dụ: `/api/users`,`).                                                                                        |
| **Controller (API Controller)** | Xử lý logic nghiệp vụ cho từng endpoint, thường kế thừa `App\Http\Controllers\Controller`.                                                                |
| **Model & Eloquent ORM**      | Làm việc với cơ sở dữ liệu dễ dàng và trực quan.                                                                                                           |
| **Request & Response**        | Laravel cung cấp `Request` để nhận dữ liệu và `Response` để trả về kết quả dưới dạng JSON.                                                                  |
| **Resource & Resource Collection** | Dùng để **định dạng dữ liệu trả về**, đảm bảo thống nhất cấu trúc API.                                                                                   |
| **Middleware**                | Dùng để bảo mật (ví dụ `auth:sanctum`), kiểm tra quyền truy cập, logging,...                                                                               |
## 2.Code 
```
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreProjectRequest;
use App\Http\Requests\UpdateProjectRequest;
use App\Http\Resources\ProjectResource;
use App\Models\Project;
use Illuminate\Http\Request;

class ProjectApiController extends Controller
{
    // GET /api/projects
    public function index(Request $request)
    {
        $query = Project::query();

        $sortField = $request->query('sort_field', 'created_at');
        $sortDirection = $request->query('sort_direction', 'desc');

        if ($request->filled('name')) {
            $query->where('name', 'like', '%' . $request->query('name') . '%');
        }
        if ($request->filled('status')) {
            $query->where('status', $request->query('status'));
        }

        $projects = $query->orderBy($sortField, $sortDirection)
            ->paginate($request->query('per_page', 10));

        return ProjectResource::collection($projects)
            ->additional([
                'meta' => [
                    'query' => $request->query(),
                ],
            ]);
    }

    // POST /api/projects
    public function store(StoreProjectRequest $request)
    {
        $data = $request->validated();
        // Image upload is typically multipart; for API keep it simple (expect image_path)
        $project = Project::create($data);
        return (new ProjectResource($project))
            ->response()
            ->setStatusCode(201);
    }

    // GET /api/projects/{project}
    public function show(Project $project)
    {
        return new ProjectResource($project);
    }

    // PUT/PATCH /api/projects/{project}
    public function update(UpdateProjectRequest $request, Project $project)
    {
        $data = $request->validated();
        $project->update($data);
        return new ProjectResource($project);
    }

    // DELETE /api/projects/{project}
    public function destroy(Project $project)
    {
        $project->delete();
        return response()->json(null, 204);
    }
}


```
## 3.Demo
http://[127.0.0.1:8000/api/projects](http://127.0.0.1:8000/api/projects)

<img width="1875" height="840" alt="image" src="https://github.com/user-attachments/assets/a4e92794-43b0-4f83-932d-5508f959b974" />
