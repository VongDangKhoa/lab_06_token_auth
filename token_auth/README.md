# lab_06_token_auth

Hướng dẫn kiểm thử project `token_auth` — ví dụ xác thực bằng token (JWT-like hoặc custom token) và bảo vệ route profile.

Các file chính:

- `app.js` — Express server và cấu hình route
- `routes/auth.js` — register, login, profile (sử dụng token)
- `models/User.js` — Mongoose model user (hash password bằng bcryptjs)
- `img/` — ảnh minh họa các bước test (image1.png → image6.png)

---

## Yêu cầu

- Node.js, npm
- MongoDB chạy cục bộ tại `mongodb://127.0.0.1:27017` (mặc định DB: `sessionAuth` hoặc tương tự)

## Cài đặt & chạy

1. Chuyển vào thư mục `token_auth/token_auth` và cài dependencies:

```powershell
cd lab_06_token_auth/token_auth
npm install
```

2. Chạy server:

```powershell
node app.js
```

Ảnh minh họa server đã khởi động:

![1 - server start](img/image1.png)

---

## Các bước kiểm thử (theo ảnh)

### Bước 1 — Kiểm tra profile không có token (GET /auth/profile)

Gọi `GET /auth/profile` mà không có token sẽ trả lỗi 401/unauthorized.

Ảnh minh họa: thử truy cập profile khi chưa có token

![2 - profile without token](img/image2.png)

### Bước 2 — Register (POST /auth/register)

Endpoint: `POST /auth/register`

Ví dụ:

```powershell
curl -X POST http://localhost:3000/auth/register -H "Content-Type: application/json" -d '{"username":"alice","password":"pass123"}'
```

Ảnh minh họa register thành công / request và response:

![3 - register](img/image3.png)

### Bước 3 — Kiểm tra database (tùy chọn)

Kiểm tra collection users trong MongoDB để đảm bảo user đã được lưu (password đã hash).

Ảnh minh họa database show:

![4 - show database](img/image4.png)

### Bước 4 — Login (POST /auth/login) và nhận token

Endpoint: `POST /auth/login` — gửi username/password, server trả về token (trong body hoặc header)

Ví dụ (lưu token từ response):

```powershell
curl -X POST http://localhost:3000/auth/login -H "Content-Type: application/json" -d '{"username":"alice","password":"pass123"}'
```

Ảnh minh họa request login và token được trả về:

![5 - login and token](img/image5.png)

### Bước 5 — Truy cập profile bằng token (GET /auth/profile)

Sau khi có token, gọi `/auth/profile` kèm header Authorization (hoặc query param tùy implement):

Ví dụ nếu token dùng header `Authorization: Bearer <token>`:

```powershell
curl -H "Authorization: Bearer <TOKEN>" http://localhost:3000/auth/profile
```

Thay `<TOKEN>` bằng giá trị token bạn nhận được từ login.

Ảnh minh họa: truy cập profile thành công bằng token

![6 - profile with token](img/image6.png)

