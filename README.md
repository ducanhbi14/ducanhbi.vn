<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trang Web Đơn Giản</title>
    <link rel="stylesheet" href="style.css"> <!-- Liên kết với file CSS -->
</head>
<body>
    <header>
        <h1>Chào Mừng Đến Với Trang Web Của Tôi</h1>
        <nav>
            <ul>
                <li><a href="#">Trang Chủ</a></li>
                <li><a href="#">Giới Thiệu</a></li>
                <li><a href="#">Liên Hệ</a></li>
                <li><a href="#login-form">Đăng Nhập</a></li> <!-- Thêm liên kết đến form đăng nhập -->
            </ul>
        </nav>
    </header>

    <section>
        <h2>Giới Thiệu</h2>
        <p>Đây là một trang web mẫu đơn giản được xây dựng bằng HTML và CSS.</p>
    </section>

    <!-- Form đăng nhập -->
    <section id="login-form">
        <h2>Đăng Nhập</h2>
        <form action="#" method="POST">
            <label for="username">Tài Khoản:</label>
            <input type="text" id="username" name="username" placeholder="Nhập tài khoản" required>

            <label for="password">Mật Khẩu:</label>
            <input type="password" id="password" name="password" placeholder="Nhập mật khẩu" required>

            <button type="submit">Đăng Nhập</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2025 Trang Web Đơn Giản. Tất cả quyền lợi được bảo lưu.</p>
    </footer>
</body>
</html>
