# BrewLite - Hướng Dẫn Kết Nối Database & Xử Lý Sự Cố (ST-18)

## 1. Cấu trúc Chuỗi Kết Nối (`DATABASE_URL`)

Sao chép từ `.env.example` ở gốc và `backend/.env.example`:

- **Môi trường Dev (`npm run dev:db` dùng `docker-compose.dev.yml`, port `5433` tránh đụng Postgres local):**
  ```env
  DATABASE_URL="postgresql://brewlite:brewlite@localhost:5433/brewlite?schema=public"
  ```
- **Môi trường Docker Compose full stack (`docker-compose.yml`, mạng nội bộ Docker port `5432`):**
  ```env
  DATABASE_URL="postgresql://brewlite:brewlite@postgres:5432/brewlite?schema=public"
  ```

## 2. Bảng Xử Lý Sự Cố Thường Gặp

| Hiện tượng / Báo lỗi                                              | Nguyên nhân                                                      | Cách khắc phục                                                                                                 |
| :---------------------------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **`Error: P1001: Can't reach database`**                          | Container Postgres chưa bật hoặc sai port (`5432` vs `5433`)     | Chạy `npm run dev:db` và kiểm tra `DATABASE_URL` trong `.env` và `backend/.env`                                |
| **`Error: P1000: Authentication failed`**                         | Sai `POSTGRES_USER` / `POSTGRES_PASSWORD`                        | Kiểm tra khớp với `brewlite:brewlite` trong `.env` / `docker-compose.dev.yml`                                  |
| **Xung đột Port `5432` trên Windows**                             | Máy đã cài sẵn PostgreSQL local                                  | Dùng `docker-compose.dev.yml` (mặc định map `5433:5432`) hoặc tắt service Postgres local                       |
| **Lỗi CORS khi mở `/barista` trên `:3002`**                       | `backend/.env` chưa liệt kê `http://localhost:3002`              | Cập nhật `CORS_ORIGIN=http://localhost:3000,http://127.0.0.1:3000,http://localhost:3002,http://127.0.0.1:3002` |
| **`503 Service Unavailable` ở `POST /payments/vnpay/create-url`** | Thiếu `VNP_TMN_CODE` hoặc `VNP_HASH_SECRET` trong `backend/.env` | Cấu hình thông tin Sandbox từ `https://sandbox.vnpayment.vn/devreg/` rồi khởi động lại backend                 |
