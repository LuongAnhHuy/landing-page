# 🧸 Beebe.squishy Landing Page

Landing page bán đồ chơi squishy (HTML/CSS/JS thuần, không framework) — đã **ghép API login** với backend Product Management System chạy local.

## Cách chạy (kèm backend)

> ⚠️ **Phải mở qua `http://localhost:5500`**, không mở file trực tiếp (file:// bị CORS chặn).

**Bước 1 — Start database (Docker):**
```powershell
docker-compose up -d
```

**Bước 2 — Start backend (terminal 1, từ thư mục gốc project):**
```powershell
mvn clean spring-boot:run "-Dspring-boot.run.profiles=dev"
```
Backend chạy tại `http://localhost:8080/api`.

**Bước 3 — Start frontend (terminal 2):**
```powershell
cd landing-page
npx serve -l 5500
```
Hoặc dùng VS Code **Live Server** (extension): chuột phải `index.html` → *Open with Live Server*.

**Bước 4 — Mở `http://localhost:5500`**, bấm **🔐 Đăng nhập** trên navbar:
- Tài khoản default: `admin` / `admin`
- Thành công: navbar hiện `👋 username (ROLE)` + nút Đăng xuất
- Token lưu trong `localStorage` (`beebe_token`, `beebe_user`), tự khôi phục phiên khi reload

## Cấu hình liên quan

| Vị trí | Nội dung |
|---|---|
| `landing-page/script.js` | `API_BASE = http://localhost:8080/api` — đổi nếu backend chạy port khác |
| `src/main/resources/application-dev.yml` | CORS allowed-origins đã gồm `http://localhost:5500` (và 127.0.0.1:5500) |

## Cấu trúc

```
landing-page/
├── index.html   # Trang chính + modal login
├── script.js    # UI logic + module auth (gọi /api/auth/login)
├── style.css    # Style + style modal login
└── images/      # Ảnh sản phẩm, banner, icon
```

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân |
|---|---|
| "Không kết nối được server (8080)" | Backend chưa chạy hoặc sai port |
| Bấm login không phản hồi, console báo CORS | Đang mở file:// — phải qua http://localhost:5500 |
| 401 "Invalid username or password" | Sai tài khoản, hoặc user bị INACTIVE |
