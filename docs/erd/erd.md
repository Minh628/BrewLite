# Thiết kế CSDL & Sơ đồ ERD – Dự án BrewLite

> **Nguồn sự thật CSDL:** [`backend/prisma/schema.prisma`](../../backend/prisma/schema.prisma)  
> **Định dạng DBML:** [`docs/erd/erd.dbml`](./erd.dbml) · **Chi tiết & State Machine:** [`docs/erd/erd_v2.md`](./erd_v2.md)  
> **Hệ quản trị CSDL:** PostgreSQL 16+ / Prisma ORM 6  
> _(Lưu ý: Đã đồng bộ từ bản thiết kế nháp Sprint 1 sang đúng schema thực tế 11 bảng, 6 enum, khóa chính `Int autoincrement`.)_

---

## 1. Sơ đồ thực thể quan hệ (ERD - Mermaid)

```mermaid
erDiagram
    Category ||--o{ Product : "chứa"
    Product ||--|{ ProductSize : "có các size (Cascade)"
    Product ||--o{ ProductTopping : "cho phép (Cascade)"
    Topping ||--o{ ProductTopping : "áp dụng cho (Cascade)"

    User ||--o{ Order : "đặt hàng"
    Order ||--|{ OrderItem : "gồm các món (Cascade)"
    Product ||--o{ OrderItem : "được chọn (Restrict)"
    OrderItem ||--o{ OrderItemTopping : "kèm topping (Cascade)"
    Topping ||--o{ OrderItemTopping : "ghi nhận giá (Restrict)"
    Order ||--o{ Payment : "thanh toán (Restrict)"
    Promotion }o..o{ Order : "áp mã qua promoCode"

    Category {
        int id PK
        string name UK
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    Product {
        int id PK
        int categoryId FK
        string name UK
        string description
        int price
        string imageUrl
        int stock
        int version
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    ProductSize {
        int productId PK,FK
        Size size PK
        int extraPrice
    }

    Topping {
        int id PK
        string name UK
        int price
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    ProductTopping {
        int productId PK,FK
        int toppingId PK,FK
    }

    User {
        int id PK
        string email UK
        string passwordHash
        int loyaltyPoints
        Role role
        datetime createdAt
    }

    Order {
        int id PK
        int userId FK
        OrderStatus status
        int total
        int subtotal
        int discount
        string promoCode
        int pointsEarned
        string idempotencyKey
        datetime createdAt
        datetime updatedAt
    }

    OrderItem {
        int id PK
        int orderId FK
        int productId FK
        Size size
        int qty
        int unitPrice
        int lineTotal
    }

    OrderItemTopping {
        int orderItemId PK,FK
        int toppingId PK,FK
        int price
    }

    Payment {
        string idempotencyKey PK
        int orderId FK
        int amount
        PaymentMethod method
        PaymentStatus status
        string requestHash
        string cardLast4
        string failureReason
        datetime createdAt
    }

    Promotion {
        int id PK
        string code UK
        DiscountType type
        int value
        int minOrder
        int maxDiscount
        datetime startsAt
        datetime endsAt
        int usageLimit
        int usedCount
        boolean isActive
    }
```

---

## 2. Quy ước đặt tên & Kiểu dữ liệu thực tế

| Đối tượng              | Quy ước thực tế trong `backend/prisma/schema.prisma`                                   | Ví dụ                                            |
| :--------------------- | :------------------------------------------------------------------------------------- | :----------------------------------------------- |
| **Bảng (Table)**       | `PascalCase` (danh từ số ít)                                                           | `Product`, `Order`, `OrderItem`, `Payment`       |
| **Cột (Column)**       | `camelCase`                                                                            | `categoryId`, `loyaltyPoints`, `idempotencyKey`  |
| **Khóa chính (PK)**    | `Int @id @default(autoincrement())` (riêng `Payment` dùng `idempotencyKey String @id`) | `id Int @id @default(autoincrement())`           |
| **Tiền tệ (Currency)** | `Int` (VND, số nguyên không thập phân)                                                 | `price`, `subtotal`, `discount`, `total`         |
| **Enum (6 enum)**      | `Role`, `Size`, `OrderStatus`, `PaymentMethod`, `PaymentStatus`, `DiscountType`        | `OrderStatus.PENDING`, `PaymentStatus.SUCCEEDED` |

---

## 3. Quyết định thiết kế cốt lõi trong Schema

1. **Snapshot giá trên `OrderItem` & `OrderItemTopping`:** Lưu `unitPrice`, `lineTotal`, `OrderItemTopping.price` tại thời điểm đặt hàng; đặt `Restrict` trên `productId` và `toppingId` để bảo toàn lịch sử đơn.
2. **Optimistic Concurrency Control (`Product.version`):** Giữ kho lúc `POST /orders` bằng `UPDATE "Product" SET stock = stock - qty, version = version + 1 WHERE id = ? AND version = ? AND stock >= qty` (retry tối đa 3 lần).
3. **Idempotency ở tầng DB:** `Order` dùng `@@unique([userId, idempotencyKey])`; `Payment` dùng `idempotencyKey String @id` kết hợp `requestHash` SHA-256.
4. **Chống cộng điểm lặp không cần bảng phụ:** Lưu `Order.pointsEarned` và cập nhật có điều kiện `WHERE pointsEarned = 0` trong `LoyaltyService.award`.
