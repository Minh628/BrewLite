# BrewLite — Traceability Matrix (T-Trace)

> **Owner:** Thanh Tùng (M1) · **Phiên bản:** v2.0 (đồng bộ cấu trúc `backend/`, `frontend/`, `backend/test/`, `frontend/e2e/` và Playwright E2E)
> **Mục tiêu:** Liên kết yêu cầu (`FR`/`NFR`) ↔ Use-case ↔ Sơ đồ ↔ Code/API ↔ Test tự động theo `Assignment2-BrewLite.pdf` mục 8.

---

## 1. Ký hiệu

- **FR-xx / NFR-xx:** mã yêu cầu trong `docs/requirements/srs.md`.
- **UC-xx:** mã use-case trong `docs/diagrams/use-case-overview.puml`.
- **Diagram:** `A1` activity (`docs/diagrams/activity-e2e.*`), `S1` sequence (`docs/diagrams/sequence-checkout.*`), `C1` class (`docs/diagrams/class-domain.*`), `D1` deployment (`docs/diagrams/deployment.*`), `U1` use-case tổng quát (`docs/diagrams/use-case-overview.*`), `U6` zoom UC-06 (`docs/diagrams/uc-checkout.*`).
- **Test:** đường dẫn spec thực tế tại `backend/test/`, `backend/src/`, `frontend/src/`, `frontend/e2e/` và `tests/integration/`.

---

## 2. Ma trận FR

| FR    | Use-case / User story      | Diagram    | Code / API                                                                                                        | Test thực tế trong repo                                                                                                                                     |
| ----- | -------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-01 | UC-01 Xem menu             | A1, U1, C1 | `GET /products` · `backend/src/products/products.controller.ts`, `products.service.ts`                            | `backend/test/products/products.service.spec.ts`, `products.e2e-spec.ts`, `frontend/src/components/product/ProductGrid.spec.tsx`                            |
| FR-02 | UC-02 Lọc / Tìm            | A1, U1     | `GET /products?category=&q=` · `backend/src/products/search-text.ts`, `frontend/src/lib/menu-query.ts`            | `backend/test/products/products-filter.spec.ts`, `products-filter.e2e-spec.ts`, `frontend/src/lib/menu-query.spec.ts`                                       |
| FR-03 | UC-03 Chi tiết sản phẩm    | A1, U1, C1 | `GET /products/:id` · `backend/src/products/products.service.ts`, `ProductDetailClient.tsx`                       | `backend/test/products/products.service.spec.ts`, `products.e2e-spec.ts`, `frontend/e2e/checkout.spec.ts`                                                   |
| FR-04 | UC-01 / UC-02              | U1         | `GET /categories`, `GET /toppings` · `categories.controller.ts`, `toppings.controller.ts`                         | `backend/test/products/products-filter.e2e-spec.ts`, `products.e2e-spec.ts`                                                                                 |
| FR-05 | UC-04 Giỏ hàng (persist)   | A1, U1     | `frontend/src/store/cart.ts` (`zustand + persist`)                                                                | `frontend/e2e/checkout.spec.ts` + verify thủ công reload tab                                                                                                |
| FR-06 | UC-04 Gộp dòng giỏ         | A1         | `frontend/src/store/cart.ts` (`add` theo `(productId, size, toppingIds[])`)                                       | `frontend/e2e/checkout.spec.ts`                                                                                                                             |
| FR-07 | UC-04 Tính giá FE/BE       | A1         | `frontend/src/lib/pricing.ts` + `backend/src/pricing/pricing.service.ts`                                          | `frontend/src/lib/pricing.spec.ts`, `backend/test/pricing/pricing.service.spec.ts`                                                                          |
| FR-08 | UC-04, UC-06 Hết hàng      | A1, U6     | `ProductCard.tsx`, `ProductDetailClient.tsx`, `frontend/src/app/checkout/page.tsx` (`mapOrderError`)              | `backend/test/stock/stock-concurrent.e2e-spec.ts`, `frontend/src/components/product/ProductGrid.spec.tsx`                                                   |
| FR-09 | UC-07 Đăng ký              | A1, U1     | `POST /auth/register` · `backend/src/auth/auth.service.ts`, `frontend/src/lib/auth-schemas.ts`                    | `backend/test/auth.e2e-spec.ts`, `backend/test/auth/auth.service.spec.ts`, `backend/src/auth/auth.service.spec.ts`, `frontend/src/lib/auth-schemas.spec.ts` |
| FR-10 | UC-08 Đăng nhập            | A1, U1     | `POST /auth/login` · `backend/src/auth/auth.service.ts`, `frontend/src/store/auth.ts`                             | `backend/test/auth.e2e-spec.ts`, `backend/test/auth/auth.e2e-spec.ts`, `frontend/src/store/auth.spec.ts`, `frontend/src/lib/auth.api.integration.spec.ts`   |
| FR-11 | UC-09 Profile              | U1         | `GET /auth/me` · `backend/src/auth/auth.controller.ts`                                                            | `backend/test/auth.e2e-spec.ts`, `backend/test/auth/auth.e2e-spec.ts`                                                                                       |
| FR-12 | UC-08 Rate-limit login     | U1         | `@Throttle({ default: { limit: 5, ttl: 60000 } })` trong `backend/src/auth/auth.controller.ts`                    | `backend/test/security.e2e-spec.ts`                                                                                                                         |
| FR-13 | **UC-06 Đặt đơn**          | A1, S1, U6 | `POST /orders` · `backend/src/orders/orders.controller.ts`, `create-order.dto.ts`                                 | `backend/test/orders/orders.e2e-spec.ts`, `orders.service.spec.ts`, `backend/test/integration/checkout-payment.spec.ts`                                     |
| FR-14 | UC-06 Server tính giá      | S1, U6     | `backend/src/orders/orders.service.ts` (`priceItems`) + `PricingService`                                          | `backend/test/orders/orders.service.spec.ts`, `backend/test/pricing/pricing.service.spec.ts`                                                                |
| FR-15 | UC-06 Tồn kho OCC          | A1, S1, U6 | `backend/src/orders/orders.service.ts` + `backend/src/stock/stock.service.ts` (`reserve`)                         | `backend/test/stock/stock-concurrent.e2e-spec.ts`, `backend/test/prisma/schema-constraints.spec.ts`                                                         |
| FR-16 | UC-06 Idempotency đơn      | A1, S1, U6 | `backend/src/orders/orders.service.ts` + `@@unique([userId, idempotencyKey])`                                     | `backend/test/orders/orders-idempotency.spec.ts`, `backend/test/orders/orders.e2e-spec.ts`                                                                  |
| FR-17 | UC-05, UC-06 Khuyến mãi    | A1, S1, U6 | `POST /promotions/validate` · `backend/src/promotions/promotions.service.ts`, `checkout/page.tsx`                 | `backend/test/promotions/promotions.service.spec.ts`, `backend/test/orders/orders.e2e-spec.ts`                                                              |
| FR-18 | UC-06 Idempotency payment  | S1, U6     | `POST /payments` · `backend/src/payments/payments.controller.ts`, `payments.service.ts`                           | `backend/test/payments/payments.e2e-spec.ts`, `backend/src/payments/payments.service.spec.ts`, `tests/integration/checkout-payment.spec.ts`                 |
| FR-19 | UC-06 VNPay & Mock         | A1, S1, U6 | `VnpayService` (`/payments/vnpay/*`) + `MockPaymentGateway` (`POST /payments`)                                    | `backend/src/payments/vnpay.service.spec.ts`, `mock-payment.gateway.spec.ts`, `backend/test/payments/payments.e2e-spec.ts`                                  |
| FR-20 | UC-06 Điểm thưởng          | A1, S1, U6 | `backend/src/loyalty/loyalty.service.ts` (`award`), `loyalty-hooks.service.ts`                                    | `backend/test/loyalty/loyalty.service.spec.ts`, `loyalty.db.spec.ts`, `backend/test/orders/loyalty-hooks.service.spec.ts`                                   |
| FR-21 | UC-10 Lịch sử đơn          | U1         | `GET /orders/me` · `backend/src/orders/orders.controller.ts`, `frontend/src/app/orders/page.tsx`                  | `backend/test/orders/orders-history.e2e-spec.ts`                                                                                                            |
| FR-22 | UC-10, UC-11 Chi tiết đơn  | U1, U6     | `GET /orders/:id` · `backend/src/orders/orders.controller.ts`, `orders.service.ts` (`findById`)                   | `backend/test/orders/orders-history.e2e-spec.ts`                                                                                                            |
| FR-23 | UC-11 Theo dõi trạng thái  | A1, U6     | `frontend/src/app/orders/[id]/page.tsx` (polling 5 s khi `PAID`/`PREPARING`), `StatusBadge.tsx`                   | `frontend/src/components/StatusBadge.spec.ts`, `frontend/e2e/checkout.spec.ts`                                                                              |
| FR-24 | UC-12 Hủy đơn (Customer)   | A1, U1     | `POST /orders/:id/cancel` · `orders.controller.ts`, `orders.service.ts` (`cancel`), `orders/[id]/page.tsx`        | `backend/test/orders/orders.service.spec.ts`, `backend/test/orders/orders.e2e-spec.ts`                                                                      |
| FR-25 | UC-14, UC-15 State Machine | A1, S1, C1 | `backend/src/orders/order-state-machine.ts`, `order-status.service.ts`                                            | `backend/src/orders/order-state-machine.spec.ts` (49 cặp), `order-status.service.spec.ts`                                                                   |
| FR-26 | UC-14 Cập nhật trạng thái  | A1, U1     | `PATCH /orders/:id/status` · `orders.controller.ts`, `backend/src/auth/guards/roles.guard.ts`                     | `backend/test/security.e2e-spec.ts`, `backend/test/orders/orders.e2e-spec.ts`                                                                               |
| FR-27 | UC-13 Hàng đợi quầy        | A1, U1     | `GET /orders/queue` · `orders.controller.ts`, `orders.service.ts`, `frontend/src/app/barista/page.tsx`            | `backend/test/security.e2e-spec.ts`, `frontend/e2e/demo-recording.spec.ts`                                                                                  |
| FR-28 | UC-15 Hook `CANCELLED`     | A1, S1     | `loyalty-hooks.service.ts`, `stock-hooks.service.ts`, `order-status.service.ts`, `PromotionsService.releaseUsage` | `backend/test/orders/loyalty-hooks.service.spec.ts`, `backend/test/loyalty/loyalty.db.spec.ts`                                                              |

---

## 3. Ma trận NFR

| NFR    | Use-case liên quan  | Diagram | Code / cấu hình                                                                        | Test / kiểm chứng                                                                                 |
| ------ | ------------------- | ------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| NFR-01 | UC-01, UC-02        | —       | `backend/src/products/products.service.ts`                                             | `scripts/perf/products.js` (`docs/perf-report.md`: p95 = 7,2 ms @10 conn)                         |
| NFR-02 | UC-06               | S1      | `backend/src/orders/orders.service.ts`                                                 | `scripts/perf/orders.js` (`docs/perf-report.md`: p95 = 16,0 ms @10 conn)                          |
| NFR-03 | UC-01 (FE PWA)      | D1      | `frontend/src/app/manifest.ts`, `frontend/public/sw.js`                                | Kiểm tra thủ công Lighthouse Mobile                                                               |
| NFR-04 | UC-11, UC-13        | A1      | `frontend/src/app/orders/[id]/page.tsx`, `frontend/src/app/barista/page.tsx`           | `frontend/e2e/checkout.spec.ts` + demo thủ công                                                   |
| NFR-05 | UC-08, UC-09        | U1      | `backend/src/auth/auth.service.ts`, `jwt.strategy.ts`                                  | `backend/test/auth.e2e-spec.ts`                                                                   |
| NFR-06 | UC-07, UC-08, UC-09 | U1      | `backend/src/auth/auth.service.ts` (select whitelist)                                  | `backend/test/security.e2e-spec.ts`, `backend/test/auth.e2e-spec.ts`                              |
| NFR-07 | UC-08, toàn bộ API  | —       | `backend/src/app.module.ts` (`ThrottlerModule`), `auth.controller.ts` (`@Throttle`)    | `backend/test/security.e2e-spec.ts`                                                               |
| NFR-08 | Tất cả endpoint     | D1      | `backend/src/main.ts` (`helmet()`, `enableCors`)                                       | `backend/test/security.e2e-spec.ts`                                                               |
| NFR-09 | Tất cả endpoint     | —       | `backend/src/common/filters/http-exception.filter.ts`                                  | `backend/test/security.e2e-spec.ts`                                                               |
| NFR-10 | UC-08               | —       | `backend/src/auth/auth.service.ts` (bcrypt salt=10 + dummy compare)                    | `backend/test/auth/auth.service.spec.ts`, `backend/src/auth/auth.service.spec.ts`                 |
| NFR-11 | UC-01 → UC-06 (FE)  | —       | Tailwind mobile-first                                                                  | `frontend/e2e/checkout.spec.ts` (375×667), `docs/evidence/brewlite-demo-mobile.mp4`               |
| NFR-12 | Tất cả API          | D1      | `backend/src/common/logging/request-logging.middleware.ts`, `http-exception.filter.ts` | `backend/test/logging/request-logging.e2e-spec.ts`                                                |
| NFR-13 | UC-07, UC-08        | —       | `frontend/src/app/login/page.tsx`, `register/page.tsx`                                 | `docs/a11y-auth.md` (Lighthouse 100/100, axe-core 0 serious/critical)                             |
| NFR-14 | —                   | —       | **Won't** — không làm i18n ở MVP                                                       | n/a                                                                                               |
| NFR-15 | Health check & CD   | D1      | `GET /health` · `backend/src/app.controller.ts`                                        | `backend/test/app.controller.spec.ts`, `backend/test/app.e2e-spec.ts`, `.github/workflows/cd.yml` |
| NFR-16 | Local / Docker      | D1      | `docker-compose.yml`, `docker-compose.dev.yml`, `backend/docker-entrypoint.sh`         | `docker compose up --build`                                                                       |
| NFR-17 | UC-13, UC-06        | —       | `frontend/package.json` (`dev:barista`), `frontend/next.config.ts`                     | Manual: `:3000` (khách) + `:3002` (barista) song song                                             |

---

## 4. Ma trận Use-case ngược (UC → FR/NFR)

| UC    | Tên                                         | FR liên quan                  | NFR liên quan                          |
| ----- | ------------------------------------------- | ----------------------------- | -------------------------------------- |
| UC-01 | Xem menu                                    | FR-01, FR-04                  | NFR-01, NFR-03, NFR-11                 |
| UC-02 | Lọc / Tìm                                   | FR-02                         | NFR-01                                 |
| UC-03 | Chi tiết sản phẩm                           | FR-03                         | NFR-11                                 |
| UC-04 | Quản lý giỏ hàng                            | FR-05, FR-06, FR-07, FR-08    | NFR-11                                 |
| UC-05 | Áp mã giảm giá                              | FR-17                         | —                                      |
| UC-06 | **Đặt và thanh toán đơn hàng**              | FR-13..FR-20 + FR-25 (`PAID`) | NFR-02, NFR-04, NFR-07, NFR-09, NFR-12 |
| UC-07 | Đăng ký                                     | FR-09                         | NFR-06, NFR-10, NFR-13                 |
| UC-08 | Đăng nhập                                   | FR-10, FR-12                  | NFR-05, NFR-07, NFR-10, NFR-13         |
| UC-09 | Profile `/auth/me`                          | FR-11                         | NFR-05, NFR-06                         |
| UC-10 | Lịch sử đơn                                 | FR-21, FR-22                  | NFR-11                                 |
| UC-11 | Theo dõi trạng thái                         | FR-22, FR-23, FR-25           | NFR-04, NFR-11                         |
| UC-12 | Hủy đơn (`PENDING`/`PAYMENT_FAILED`/`PAID`) | FR-24, FR-25, FR-28           | —                                      |
| UC-13 | Hàng đợi quầy (`/barista`)                  | FR-27                         | NFR-04, NFR-17                         |
| UC-14 | Chuyển trạng thái đơn                       | FR-25, FR-26                  | NFR-07                                 |
| UC-15 | Hủy đơn (nhân viên — qua API)               | FR-24, FR-25, FR-28           | —                                      |
| UC-16 | Xem / sửa dữ liệu (Adminer / Studio)        | — (ngoài UI)                  | NFR-15                                 |

---

## 5. Danh sách file test thực tế trong repo

- **Backend Unit / Integration / E2E:** `backend/src/**/*.spec.ts` (6 file: `auth.service`, `order-state-machine`, `order-status.service`, `mock-payment.gateway`, `payments.service`, `vnpay.service`), `backend/test/**/*.spec.ts` & `*.e2e-spec.ts` (25 file), và `tests/integration/checkout-payment.spec.ts`.
- **Frontend Unit / Component / E2E:** `frontend/src/**/*.spec.{ts,tsx}` (8 file: `StatusBadge`, `ProductGrid`, `api`, `auth-schemas`, `auth.api.integration`, `menu-query`, `pricing`, `auth`) và `frontend/e2e/` (`checkout.spec.ts`, `demo-recording.spec.ts`).

---

## 6. Gap analysis còn lại

| Hạng mục                                                     | Hiện trạng                                                                                                | Ghi chú                                                |
| :----------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- | :----------------------------------------------------- |
| Unit test riêng cho `useCart` (`frontend/src/store/cart.ts`) | Đã được phủ gián tiếp bởi `frontend/e2e/checkout.spec.ts`, chưa có file Vitest riêng                      | Tùy chọn bổ sung `cart.spec.ts`                        |
| Nút hủy đơn trên UI `/barista` (UC-15)                       | API `POST /orders/:id/cancel` đã hỗ trợ `BARISTA`/`ADMIN`; trang `/barista` chưa gắn nút hủy              | Có thể thao tác qua Swagger hoặc thêm nút ở `/barista` |
| Lighthouse PWA / Performance CI gate (NFR-03)                | Đã có `manifest.ts` + `sw.js`, kiểm tra thủ công khi demo                                                 | Chưa gắn bước Lighthouse trong `ci.yml`                |
| URL Production thật & screenshot CI                          | Đã sẵn `cd.yml`, `deployment.md`, `runbook-rollback.md`; chờ cấu hình platform secrets để bật deploy thật | Cập nhật ngay khi chốt URL production                  |
