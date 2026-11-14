# Tài liệu Thiết kế Kiến trúc Hệ thống – BrewLite (v3.1)

> **Mã công việc:** Sub-task 31.1 (Architecture Update & Delivery)  
> **Người thực hiện:** M2 (Software Architect / Tech Lead)  
> **Phiên bản:** 3.1 (Đồng bộ mã nguồn thực tế — VNPay Sandbox v2.1.0, NestJS 11, Next.js 15, Prisma 6)  
> **Hệ quản trị CSDL:** PostgreSQL 16+ (`backend/prisma/schema.prisma`)  
> **Tài liệu tổng quan bổ sung:** [`docs/architecture/overview.md`](./architecture/overview.md) · [`docs/architecture/adr/README.md`](./architecture/adr/README.md)

---

## 1. Tổng quan hệ thống (System Overview & Context)

BrewLite tuân thủ kiến trúc **Modular Monolith 3 lớp** (NestJS 11 + Prisma 6 + PostgreSQL 16 ở `backend/`) kết hợp **Next.js 15 App Router PWA** (`frontend/`):

- **Thanh toán không tiền mặt:** Luồng UI tích hợp **VNPay Sandbox v2.1.0** (`VnpayService`, ký/xác thực HMAC-SHA512, IPN & Return URL); giữ `MockPaymentGateway` (`POST /payments`) cho automated test và Swagger.
- **Idempotency kép:** Chống tạo trùng đơn (`POST /orders` bằng `@@unique([userId, idempotencyKey])`), chống trùng thanh toán (`POST /payments` bằng `idempotencyKey PK` + `requestHash` SHA-256 gồm `userId`; VNPay callback bằng khóa tất định `vnpay_{orderId}_{txNo}_{code}`).
- **Cỗ máy trạng thái tập trung (`OrderStatusService`):** Nơi duy nhất cập nhật `Order.status` qua khóa dòng `SELECT ... FOR UPDATE`, 7 trạng thái, chạy mảng hook đồng bộ (`LoyaltyHooksService`, `StockHooksService`) trong cùng transaction.
- **Khuyến mãi (`PromotionsService`):** `PERCENT` (trần `maxDiscount`) và `FIXED`, kiểm tra `isActive`, thời hạn, `minOrder`, `usageLimit`; tăng `usedCount` nguyên tử trong transaction tạo đơn `POST /orders`, hoàn lượt khi `CANCELLED`.
- **Tồn kho đồng thời (`StockService`):** Optimistic Concurrency Control (`Product.version`, retry tối đa 3 lần) lúc tạo đơn `POST /orders`, hoàn kho qua `StockHooksService` khi `CANCELLED`.

### 1.1 Sơ đồ ngữ cảnh hệ thống (C4 Context Diagram)

```mermaid
C4Context
    title Sơ đồ ngữ cảnh hệ thống BrewLite (C4 Context)

    Person(customer, "Khách hàng (Customer)", "Đặt đồ uống, áp mã khuyến mãi, thanh toán VNPay, theo dõi tiến độ đơn và hủy đơn.")
    Person(barista, "Nhân viên pha chế (Barista)", "Xem hàng đợi FIFO trên /barista, chuyển trạng thái PREPARING → READY → COMPLETED.")
    Person(admin, "Quản trị viên (Admin)", "Kế thừa quyền Barista; quản trị dữ liệu qua Adminer (:8080) / Prisma Studio (không có Admin UI riêng).")

    System(brewlite, "Hệ thống BrewLite", "Định giá từ DB, khuyến mãi, tồn kho OCC, State Machine 7 trạng thái và giao dịch Idempotent.")

    System_Ext(vnpay, "VNPay Sandbox v2.1.0 (+ Mock Gateway)", "Cổng thanh toán HMAC-SHA512 cho UI; MockPaymentGateway cho automated test.")
    SystemDb_Ext(postgres, "PostgreSQL 16", "11 bảng nghiệp vụ (Category, Product, User, Order, OrderItem, Payment, Promotion...).")

    Rel(customer, brewlite, "Xem menu, tạo đơn, áp mã, thanh toán", "HTTPS / REST API")
    Rel(barista, brewlite, "Nhận & cập nhật trạng thái pha chế (/barista)", "HTTPS / Web App")
    Rel(admin, brewlite, "Dùng API quầy + quản trị dữ liệu qua Adminer", "HTTPS / SQL")
    Rel(brewlite, vnpay, "Tạo Payment URL, xác thực IPN & Return (hoặc Mock)", "HTTPS / HMAC-SHA512")
    Rel(brewlite, postgres, "Đọc/ghi ACID (OCC & SELECT FOR UPDATE)", "Prisma Client (TCP 5432)")
```

---

## 2. Kiến trúc phân tầng Modular Monolith (3 lớp)

```mermaid
graph TD
    subgraph "Tier 1: Presentation Layer"
        Client[Next.js 15 PWA Client]
        Route[NestJS Routing & RequestLoggingMiddleware]
        Pipes[Global ValidationPipe - whitelist & forbidNonWhitelisted]
        Filters[Global HttpExceptionFilter - X-Request-Id & code]
        Guards[JwtAuthGuard / RolesGuard / ThrottlerGuard]
        Controllers[Controllers: App, Auth, Products/Categories/Toppings, Orders, Payments, Promotions]
    end

    subgraph "Tier 2: Business Logic Layer"
        AuthServ[AuthService: bcrypt salt=10, JWT HS256]
        ProdServ[ProductsService: catalog, filter không dấu, inStock]
        PriceServ[PricingService: Single Source of Truth]
        OrderServ[OrdersService: tạo đơn, hủy đơn, hàng đợi FIFO]
        StatusServ[OrderStatusService: FSM 7 trạng thái, FOR UPDATE, mảng Hooks]
        PayServ[PaymentsService + VnpayService: VNPay Sandbox & Mock Idempotency]
        PromoServ[PromotionsService: evaluate, consumeUsage, releaseUsage]
        StockServ[StockService: OCC reserve & release]
        LoyaltyServ[LoyaltyService: award & revoke điểm thưởng]
    end

    subgraph "Tier 3: Data Access Layer"
        PrismaServ[PrismaService @Global]
        TxInteractive[prisma.$transaction]
        DB[(PostgreSQL 16)]
    end

    Client -->|HTTP REST + JSON| Route --> Pipes --> Guards --> Controllers
    Controllers --> AuthServ & ProdServ & OrderServ & PayServ & PromoServ
    OrderServ --> PriceServ & PromoServ & StockServ & StatusServ & TxInteractive
    PayServ --> StatusServ & TxInteractive
    StatusServ -->|onPaid / onCancelled| LoyaltyServ & StockServ
    StatusServ -->|FOR UPDATE| TxInteractive
    StockServ -->|UPDATE WHERE version = v| TxInteractive
    TxInteractive --> PrismaServ --> DB
    Filters -.->|JSON Error + X-Request-Id| Client
```

---

## 3. Đặc tả các Module Backend (`backend/src/`)

| Module                     | Endpoints chính                                                                                                                         | Trách nhiệm chính                                                                                                                                                                   |
| :------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PrismaModule` (`@Global`) | —                                                                                                                                       | Quản lý kết nối `PrismaClient` dùng chung.                                                                                                                                          |
| `AuthModule`               | `POST /auth/register`, `POST /auth/login` (5 req/60s), `GET /auth/me`                                                                   | Bcrypt (salt=10 + dummy compare), JWT HS256 (3600s), `JwtAuthGuard`, `RolesGuard`.                                                                                                  |
| `ProductsModule`           | `GET /products`, `GET /products/:id`, `GET /categories`, `GET /toppings`                                                                | Menu đang bán, lọc danh mục, tìm không dấu (`search-text.ts`), trả cờ `inStock`.                                                                                                    |
| `PricingModule`            | Nội bộ                                                                                                                                  | Tính `unitPrice`, `lineTotal`, `subtotal` hoàn toàn từ DB (Zero Client Trust).                                                                                                      |
| `PromotionsModule`         | `POST /promotions/validate` (JWT)                                                                                                       | Kiểm tra hiệu lực mã (`PERCENT`/`FIXED`), `consumeUsage` trong transaction tạo đơn, `releaseUsage` khi hủy đơn.                                                                     |
| `OrdersModule`             | `POST /orders`, `GET /orders/me`, `GET /orders/queue`, `GET /orders/:id`, `PATCH /orders/:id/status`, `POST /orders/:id/cancel`         | Tạo đơn nguyên tử (Order + Items + `StockService.reserve` + `PromotionsService.consumeUsage`), `OrderStatusService` (FSM 7 trạng thái), `LoyaltyHooksService`, `StockHooksService`. |
| `PaymentsModule`           | `POST /payments/vnpay/create-url`, `GET /payments/vnpay/ipn`, `GET /payments/vnpay/return`, `POST /payments`, `POST /payments/simulate` | Thanh toán VNPay Sandbox v2.1.0 (`VnpayService`) và Mock Gateway (`PaymentsService` + `Idempotency-Key` + `requestHash` gồm `userId`).                                              |
| `StockModule`              | Nội bộ                                                                                                                                  | `reserve()` bằng OCC (retry tối đa 3 lần) lúc tạo đơn; `release()` hoàn kho khi hủy đơn.                                                                                            |
| `LoyaltyModule`            | Nội bộ (qua Hook)                                                                                                                       | `award()` cộng `floor(total / 10 000)` khi vào `PAID` (`WHERE pointsEarned = 0`); `revoke()` thu hồi khi `CANCELLED`.                                                               |
| `Common`                   | —                                                                                                                                       | `HttpExceptionFilter`, `RequestLoggingMiddleware` (`X-Request-Id`), `ApiErrorDto`.                                                                                                  |

---

## 4. State Machine đơn hàng (`backend/src/orders/order-state-machine.ts`)

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /orders
    PENDING --> PAID: Thanh toán thành công (VNPay / Mock)
    PENDING --> PAYMENT_FAILED: Thanh toán thất bại / khách hủy trên cổng
    PENDING --> CANCELLED: Khách / nhân viên hủy đơn
    PAYMENT_FAILED --> PENDING: Thử lại thanh toán
    PAYMENT_FAILED --> PAID: Thử lại thanh toán thành công
    PAYMENT_FAILED --> PAYMENT_FAILED: Thử lại vẫn thất bại
    PAYMENT_FAILED --> CANCELLED: Khách / nhân viên hủy đơn
    PAID --> PREPARING: Barista nhận pha (/barista)
    PAID --> CANCELLED: Khách / nhân viên hủy trước khi pha
    PREPARING --> READY: Pha chế xong
    READY --> COMPLETED: Đã giao khách
    COMPLETED --> [*]
    CANCELLED --> [*]
```

Toàn bộ 49 cặp chuyển tiếp (7 × 7) được kiểm thử trong `backend/src/orders/order-state-machine.spec.ts`. Khi đơn `PAID → CANCELLED`, transaction đồng thời hoàn kho (`StockService.release`), thu hồi điểm (`LoyaltyService.revoke`), hoàn lượt mã (`PromotionsService.releaseUsage`), và chuyển `Payment.status` từ `SUCCEEDED → REFUNDED`.

---

## 5. Danh mục Quyết định Kiến trúc (ADR Index)

| Mã ADR      | Quyết định                                                                      | Trạng thái | Tệp                                                                                               |
| :---------- | :------------------------------------------------------------------------------ | :--------- | :------------------------------------------------------------------------------------------------ |
| **ADR-001** | Monorepo npm workspaces (`frontend/` + `backend/`)                              | Accepted   | [`001-monorepo.md`](./architecture/adr/001-monorepo.md)                                           |
| **ADR-002** | PostgreSQL 16 + Prisma ORM thay vì SQLite / TypeORM                             | Accepted   | [`002-postgres-vs-sqlite.md`](./architecture/adr/002-postgres-vs-sqlite.md)                       |
| **ADR-003** | State Machine tập trung, Idempotency thanh toán & OCC tồn kho                   | Accepted   | [`003-state-machine-and-idempotency.md`](./architecture/adr/003-state-machine-and-idempotency.md) |
| **ADR-004** | Xác thực JWT stateless (HS256) + phân quyền RBAC theo `role`                    | Accepted   | [`004-jwt-stateless.md`](./architecture/adr/004-jwt-stateless.md)                                 |
| **ADR-005** | Idempotency cho `POST /orders` — unique `(userId, idempotencyKey)` + replay 200 | Accepted   | [`005-orders-idempotency.md`](./architecture/adr/005-orders-idempotency.md)                       |
