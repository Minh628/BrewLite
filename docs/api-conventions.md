# Quy ước thiết kế & Tích hợp API (API Conventions)

Tài liệu chuẩn hóa giao thức giao tiếp, định dạng dữ liệu, quy ước xử lý lỗi và cấu hình bảo mật giữa Frontend (`frontend/`) và Backend (`backend/`) cho hệ thống BrewLite (Sub-task 14.3, đồng bộ mã nguồn hiện tại).

---

## 1. Địa chỉ gốc & Tài nguyên (Base URL & Resources)

- **Backend Base URL (Local):** `http://localhost:3001`
- **Frontend URL (Local):** `http://localhost:3000` (khách hàng) · `http://localhost:3002` (quầy Barista)
- **Swagger UI:** `http://localhost:3001/api-docs`
- **Health Check Endpoint:** `GET /health` (Public, kiểm tra kết nối PostgreSQL qua `SELECT 1`)
- **Domain API Resources:**
  - Danh mục, Sản phẩm & Topping: `/categories`, `/products`, `/toppings`
  - Xác thực & Hồ sơ: `/auth`
  - Khuyến mãi: `/promotions`
  - Đơn hàng & Hàng đợi quầy: `/orders`
  - Thanh toán (VNPay Sandbox + Mock test): `/payments`

---

## 2. Tiêu đề HTTP (Request & Response Headers)

| Header            | Bắt buộc                                                   | Mô tả / Giá trị mẫu                                                       |
| :---------------- | :--------------------------------------------------------- | :------------------------------------------------------------------------ |
| `Content-Type`    | Có (với `POST`, `PUT`, `PATCH`)                            | `application/json`                                                        |
| `Accept`          | Khuyến nghị                                                | `application/json`                                                        |
| `Authorization`   | Có (với endpoint bảo vệ)                                   | `Bearer <JWT_TOKEN>`                                                      |
| `Idempotency-Key` | **Bắt buộc** ở `POST /payments`; tùy chọn ở `POST /orders` | Chuỗi UUID v4 chống tạo trùng đơn / trừ tiền lặp                          |
| `X-Request-Id`    | Tùy chọn (server tự sinh nếu không gửi)                    | Mã tương quan request trả về trong header + JSON lỗi để tra log (`PB-23`) |

---

## 3. Chính sách CORS (Cross-Origin Resource Sharing)

Backend cấu hình CORS động tại `backend/src/main.ts`:

- **Biến môi trường:** `CORS_ORIGIN` (mặc định `http://localhost:3000`, hỗ trợ nhiều domain ngăn cách bằng dấu phẩy).
- **Hỗ trợ local dev:** Cho phép mọi origin từ `localhost` và `127.0.0.1` ở mọi cổng (bao gồm `:3000` của khách và `:3002` của quầy `/barista`) cùng request không có header `Origin` (Swagger/curl/Postman).
- **Credentials:** `credentials: true`.
- **Allowed Methods:** `GET, HEAD, PUT, PATCH, POST, DELETE, OPTIONS`.
- **Allowed Headers:** `Content-Type, Authorization, Idempotency-Key, Accept, X-Request-Id`.
- **Exposed Headers:** `Idempotency-Key, X-Request-Id`.

---

## 4. Kiểm tra sức khỏe hệ thống (Health Check)

- **Method & Path:** `GET /health`
- **Thành công (`200 OK`):**
  ```json
  {
    "status": "ok",
    "timestamp": "2026-11-10T06:50:00.000Z",
    "uptime": 34.56,
    "service": "brewlite-backend",
    "database": "connected",
    "version": "1.0.0"
  }
  ```
- **Lỗi DB (`503 Service Unavailable`):** `status: "error"`, `database: "disconnected"`.

---

## 5. Quy chuẩn Mã phản hồi HTTP (HTTP Status Codes)

| Mã trạng thái              | Ý nghĩa                 | Khi nào sử dụng                                                                                                        |
| :------------------------- | :---------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| `200 OK`                   | Thành công / Replay     | `GET`, `PATCH`, `POST /auth/login`, `POST /promotions/validate`, hoặc replay idempotent (`Idempotent-Replayed: true`). |
| `201 Created`              | Tạo mới thành công      | Tạo mới `User`, `Order`, `Payment`.                                                                                    |
| `400 Bad Request`          | Dữ liệu / nghiệp vụ sai | Sai DTO validation, truyền thừa field bị chặn, sản phẩm không tồn tại, hoặc lỗi `PROMO_*`.                             |
| `401 Unauthorized`         | Chưa xác thực           | Thiếu, sai hoặc hết hạn JWT Bearer token.                                                                              |
| `403 Forbidden`            | Không đủ quyền          | Vai trò không phù hợp (`FORBIDDEN_ROLE`), không phải chủ đơn, hoặc gọi `/payments/simulate` ở production.              |
| `404 Not Found`            | Không tìm thấy          | Tài nguyên không tồn tại hoặc đơn không thuộc quyền sở hữu của user.                                                   |
| `409 Conflict`             | Xung đột nghiệp vụ      | Trùng email, `OUT_OF_STOCK`, `INVALID_TRANSITION`, `ORDER_NOT_PAYABLE`.                                                |
| `422 Unprocessable Entity` | Sai payload idempotency | `IDEMPOTENCY_KEY_REUSED` khi gửi lại cùng key ở `POST /payments` với payload khác.                                     |
| `429 Too Many Requests`    | Vượt giới hạn tần suất  | Vượt rate-limit (`POST /auth/login` 5 req/60s hoặc global 100 req/60s), kèm `Retry-After`.                             |
| `500 Internal Error`       | Lỗi máy chủ             | Ngoại lệ hệ thống (ẩn stack trace khi `NODE_ENV=production`).                                                          |
| `503 Service Unavailable`  | Dịch vụ chưa sẵn sàng   | DB mất kết nối (`GET /health`) hoặc chưa cấu hình `VNP_TMN_CODE`/`VNP_HASH_SECRET`.                                    |

---

## 6. Định dạng phản hồi lỗi chuẩn hóa (`HttpExceptionFilter`)

```json
{
  "statusCode": 400,
  "message": ["tên trường không hợp lệ"],
  "error": "Bad Request",
  "code": "PROMO_EXPIRED",
  "path": "/promotions/validate",
  "timestamp": "2026-11-10T06:50:00.000Z",
  "requestId": "0b6f8a52-3f7c-4a5e-9d0e-6f1c2b7a9e11"
}
```

- Trường `code` xuất hiện cho các mã lỗi nghiệp vụ (`PROMO_*`, `OUT_OF_STOCK`, `INVALID_TRANSITION`, `ORDER_NOT_PAYABLE`, `IDEMPOTENCY_KEY_*`, `FORBIDDEN_ROLE`). Riêng `OUT_OF_STOCK` kèm thêm `productId`.
- Ở `NODE_ENV=production`, lỗi `>= 500` được rút gọn thành `{ statusCode: 500, message: "Internal server error", requestId, timestamp }`.

---

## 7. Quy tắc xác thực dữ liệu đầu vào (`ValidationPipe`)

1. **Whitelist (`true`):** Loại bỏ mọi thuộc tính không khai báo trong DTO.
2. **ForbidNonWhitelisted (`true`):** Trả `400 Bad Request` nếu client gửi trường lạ không hợp lệ.
3. **Transform (`true` + `enableImplicitConversion: true`):** Tự động chuyển đổi kiểu dữ liệu theo DTO.
