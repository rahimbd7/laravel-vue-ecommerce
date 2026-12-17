# Model ERD and Data Flow

The generated [ERD image](backend/model-erd.svg) covers every table created by
the backend migrations: 20 Eloquent-model tables and 11 Laravel/framework
tables. Its relationship map is based on migration foreign keys, with
model-only links marked separately. The [data flow image](backend/data-flow.svg)
summarizes the Vue, API, service, and database flow.

The Mermaid ERD below focuses on the 20 application Eloquent models under
`backend/app/Models`; framework tables are shown in the generated image.

![Full migration-table ERD](backend/model-erd.svg)

![Data flow diagram](backend/data-flow.svg)

## Entity relationship diagram

```mermaid
erDiagram
    USERS {
        bigint id PK
        string uuid UK
        string role
    }
    PROFILES {
        bigint id PK
        string user_uuid FK
    }
    VENDORS {
        bigint id PK
        string user_uuid
    }
    CATEGORIES {
        bigint id PK
        bigint parent_id FK
    }
    PRODUCTS {
        bigint id PK
        bigint vendor_id FK
        bigint category_id FK
        string sku UK
    }
    PRODUCT_IMAGES {
        bigint id PK
        bigint product_id FK
    }
    PRODUCT_VARIATIONS {
        bigint id PK
        bigint product_id FK
        bigint image_id FK
    }
    PRODUCT_REVIEWS {
        bigint id PK
        bigint product_id FK
        bigint user_id FK
    }
    CARTS {
        bigint id PK
        bigint user_id FK
        string guest_token
    }
    CART_ITEMS {
        bigint id PK
        bigint cart_id FK
        bigint product_id FK
        bigint product_variation_id FK
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint vendor_id FK
        bigint coupon_id FK
    }
    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        bigint product_variation_id FK
    }
    COUPONS {
        bigint id PK
        bigint vendor_id FK
        bigint created_by_id
    }
    COUPON_USAGE {
        bigint id PK
        bigint coupon_id FK
        bigint user_id FK
        bigint order_id FK
    }
    PAYMENTS {
        bigint id PK
        bigint order_id FK
        bigint user_id FK
    }
    COMMISSION_SETTINGS {
        bigint id PK
        bigint vendor_id FK
    }
    VENDOR_BALANCES {
        bigint id PK
        bigint vendor_id FK
    }
    VENDOR_PAYOUTS {
        bigint id PK
        bigint order_id FK
        bigint vendor_id FK
    }
    TRANSACTION_LOGS {
        bigint id PK
        bigint user_id FK
        string reference_type
        bigint reference_id
    }
    WISHLISTS {
        bigint id PK
        uuid user_uuid FK
        bigint product_id FK
    }

    USERS ||--o{ PROFILES : "user_uuid references uuid"
    USERS ||..o{ VENDORS : "user_uuid references uuid (model association only)"
    CATEGORIES |o--o{ CATEGORIES : "parent_id"
    VENDORS ||--o{ PRODUCTS : "vendor_id"
    CATEGORIES |o--o{ PRODUCTS : "category_id"
    PRODUCTS ||--o{ PRODUCT_IMAGES : "product_id"
    PRODUCTS ||--o{ PRODUCT_VARIATIONS : "product_id"
    PRODUCT_IMAGES |o--o{ PRODUCT_VARIATIONS : "image_id"
    PRODUCTS |o--o{ PRODUCT_REVIEWS : "product_id"
    USERS |o--o{ PRODUCT_REVIEWS : "user_id"
    USERS |o--o{ CARTS : "user_id"
    CARTS ||--o{ CART_ITEMS : "cart_id"
    PRODUCTS ||--o{ CART_ITEMS : "product_id"
    PRODUCT_VARIATIONS |o--o{ CART_ITEMS : "product_variation_id"
    USERS ||--o{ ORDERS : "user_id (customer)"
    USERS ||--o{ ORDERS : "vendor_id (FK also targets users)"
    COUPONS |o--o{ ORDERS : "coupon_id"
    ORDERS ||--o{ ORDER_ITEMS : "order_id"
    PRODUCTS ||--o{ ORDER_ITEMS : "product_id"
    PRODUCT_VARIATIONS |o--o{ ORDER_ITEMS : "product_variation_id"
    VENDORS |o--o{ COUPONS : "vendor_id"
    USERS |o..o{ COUPONS : "created_by_id (model association only)"
    COUPONS ||--o{ COUPON_USAGE : "coupon_id"
    USERS ||--o{ COUPON_USAGE : "user_id"
    ORDERS |o--o{ COUPON_USAGE : "order_id"
    ORDERS ||--o{ PAYMENTS : "order_id"
    USERS ||--o{ PAYMENTS : "user_id"
    VENDORS |o--o{ COMMISSION_SETTINGS : "vendor_id"
    VENDORS ||--o{ VENDOR_BALANCES : "vendor_id"
    VENDORS ||--o{ VENDOR_PAYOUTS : "vendor_id"
    ORDERS ||--o{ VENDOR_PAYOUTS : "order_id"
    USERS ||--o{ TRANSACTION_LOGS : "user_id"
    USERS ||--o{ WISHLISTS : "user_uuid references uuid"
    PRODUCTS ||--o{ WISHLISTS : "product_id"
```

Solid relationships are backed by migration foreign keys; dotted relationships
are Eloquent associations without a database foreign-key constraint. `o|` means
zero or one, `||` exactly one, and `o{` zero or many. Nullable foreign keys are
shown with an optional endpoint.

### Relationship caveats

- `orders.vendor_id` references `users.id` in the migration, and
  `Order::vendor()` also targets `User`. However, `Vendor::orders()` assumes the
  same column references `vendors.id`, while both order-creation paths derive
  the value from `products.vendor_id` (which references `vendors.id`). The ERD
  therefore shows the actual `users.id` foreign key, not the conflicting
  application assumption. These IDs can differ.
- `profiles.user_uuid` is a real foreign key to `users.uuid`, but it is not
  unique. `vendors.user_uuid` is indexed but has no foreign key or uniqueness
  constraint. The Eloquent models expose both as one-to-one associations, but
  the database does not enforce one row per user.
- `carts.user_id` and `vendor_balances.vendor_id` are also not unique, although
  their models expose `hasOne` relationships.
- `coupons.created_by_id` has no foreign key even though `Coupon::creator()`
  associates it with a user. `transaction_logs.reference_type` and
  `reference_id` are loose references, not foreign keys. Coupon data attached
  to carts is stored in JSON/string fields, so it is not a cart-to-coupon
  relationship.
- The `ProductReview` migration has no `order_id` column (its proposed foreign
  key is commented out), so no review-to-order relationship is shown.
- `Category::vendors()` is a derived `hasManyThrough` association through
  products; it does not add a direct category-to-vendor foreign key.

## Data flow diagram

```mermaid
flowchart LR
    CUSTOMER[Customer / Guest]
    VENDOR[Vendor]
    ADMIN[Administrator]
    FRONTEND[Vue storefront and dashboard]
    API([Laravel REST API and auth middleware])

    CATALOG([Catalog and review endpoints])
    CART([CartController and CartService])
    CHECKOUT([CheckoutController and CheckoutService])
    ORDER([OrderController and OrderService])
    PAYMENT([PaymentService and TransactionService])
    PAYOUT([Vendor and admin payout operations])

    DB[(Application database)]

    CUSTOMER -->|browse, cart, checkout, orders| FRONTEND
    VENDOR -->|manage products and orders| FRONTEND
    ADMIN -->|manage catalog, orders, payouts| FRONTEND
    FRONTEND -->|HTTP requests and auth token / guest cookie| API
    API -->|JSON responses| FRONTEND

    API --> CATALOG
    API --> CART
    API --> CHECKOUT
    API --> ORDER
    API --> PAYMENT
    API --> PAYOUT

    CATALOG -->|read categories, vendors, products, images, variations| DB
    CATALOG -->|write reviews and wishlist entries| DB

    CART -->|read and write carts, cart items, products, variations| DB
    CART -->|guest cart identified by cookie; merge after sign-in| DB

    CHECKOUT -->|read user profile and cart contents| DB
    CHECKOUT -->|create order and order items; clear cart items| DB
    CHECKOUT -->|create payment record| PAYMENT

    ORDER -->|read products, variations and coupons| DB
    ORDER -->|create orders, order items, coupon usage; update stock| DB

    PAYMENT -->|write payments and transaction logs; update order status| DB

    PAYOUT -->|read order items, products and commission settings| DB
    PAYOUT -->|write payouts, vendor balances and transaction logs| DB
```

The two order flows are both present in the backend: the checkout endpoint uses
`CheckoutService`, while the order endpoint uses `OrderService`. The latter
contains coupon-usage recording and stock updates; those are not part of the
`CheckoutService` path shown here. Payment methods are stored in the application;
the inspected payment service does not make an external payment-gateway request.

The payout service can calculate vendor earnings and process payouts. Although
an `OrderStatusChanged` listener is registered, no dispatch of that event was
found in the scanned application code, so automatic payout triggering on order
completion is not represented as an active data flow.
