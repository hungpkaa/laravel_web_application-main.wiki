# 🧩 User Story 1: Module 1 - Giới thiệu PHP

## 🔹 Biến và kiểu cơ bản
<?php
$age = 25;                  // int
$name = "An";               // string
$isActive = true;           // boolean
$items = ["apple", "banana"]; // array

echo "Tên: $name, tuổi: $age";       // chuỗi nội suy
echo 'Tên: ' . $name . ', tuổi: ' . $age; // nối chuỗi

var_dump($items);
print_r($items);

// comment 1 dòng
/* comment nhiều dòng */
# cũng comment 1 dòng

$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;

if ($age >= 18) {
    echo "Người lớn";
} elseif ($age >= 13) {
    echo "Thiếu niên";
} else {
    echo "Trẻ em";
}

$status = ($age >= 18) ? 'adult' : 'minor';
$username = $_GET['user'] ?? 'guest';

switch ($role) {
    case 'admin':
        echo 'Quản trị';
        break;
    case 'user':
        echo 'Người dùng';
        break;
    default:
        echo 'Khác';
}

$result = match ($status) {
    'ok' => 'Thành công',
    'error' => 'Lỗi',
    default => 'Không rõ',
};

for ($i = 0; $i < 5; $i++) echo $i;

$i = 0;
while ($i < 5) echo $i++;

do {
    echo "thực hiện ít nhất 1 lần";
} while (false);

$fruits = ['apple', 'banana'];
foreach ($fruits as $index => $fruit) echo "$index - $fruit";

function sum(int $a, int $b = 0): int {
    return $a + $b;
}

function maybeString(?string $s): ?string {
    return $s;
}

function addAll(...$numbers) {
    return array_sum($numbers);
}

function greet(string $first, string $last) {
  return "Hello $first $last";
}

$mul = function($a, $b) {
    return $a * $b;
};

$sum = fn($a, $b) => $a + $b;

$dsn = 'mysql:host=127.0.0.1;dbname=testdb;charset=utf8mb4';
$user = 'dbuser';
$pass = 'dbpass';

try {
    $pdo = new PDO($dsn, $user, $pass, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);
    $stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
    $stmt->execute(['email' => 'an@example.com']);
    $user = $stmt->fetch();
    print_r($user);
} catch (PDOException $e) {
    echo 'Lỗi kết nối: ' . $e->getMessage();
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $name = htmlspecialchars($_POST['name'] ?? '', ENT_QUOTES, 'UTF-8');
  echo "Xin chào, " . $name;
}

$hash = password_hash('123456', PASSWORD_DEFAULT);
if (password_verify('123456', $hash)) echo "Đăng nhập thành công";

// routes/web.php
Route::get('/hello', function () {
    return 'Hello, world!';
});

$user = App\Models\User::find(1);
echo $user->name;

cd example-app
echo ^<?php > test.php
php test.php
