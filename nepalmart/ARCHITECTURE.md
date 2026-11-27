[Overview](README.md) · **Architecture**

# NepalMart: Architecture

## System overview

```mermaid
flowchart LR
    U["Customers, staff, delivery agents<br/>React single-page app"]
    subgraph O["Oracle Cloud server"]
        W["Web server<br/>HTTPS, static files, /api proxy"]
        A["Express API<br/>managed by PM2"]
    end
    M[("MongoDB")]
    P["eSewa and Khalti"]
    B["Bank / QR provider"]
    N["SMS and email providers"]
    C["Cloudinary"]

    U --> W --> A
    A -.->|Server-Sent Events| U
    A --> M
    A -->|status checks| P
    B -->|signed webhook| A
    A --> N
    A --> C
```

## Backend layers

```mermaid
flowchart LR
    R["Routes"] --> MW["Middleware<br/>auth, permissions, validation,<br/>sanitizing, rate limits"]
    MW --> CT["Controllers"]
    CT --> SV["Services<br/>pricing, stock, orders, payments,<br/>ledger, invoices, notifications"]
    SV --> MD["Mongoose models"]
    MD --> DB[("MongoDB")]
```

## Key flows

### QR payment

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as API
    participant G as Gateway or bank
    C->>A: Place order
    A->>A: Price the order and reserve stock
    A-->>C: Time-limited QR for this order and amount
    C->>G: Scan and pay
    alt eSewa or Khalti
        A->>G: Check transaction status
        G-->>A: Paid
    else Bank
        G->>A: Webhook with HMAC-SHA256 signature
    end
    A->>A: Mark order paid and record it in the ledger
    A-->>C: Payment confirmed
```

If the payment window ends, the server checks the gateway again, then cancels the unpaid order and returns its stock. A background job runs this check every minute.

### Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> confirmed
    confirmed --> processing
    processing --> shipped
    shipped --> out_for_delivery
    shipped --> delivered
    shipped --> failed_delivery
    out_for_delivery --> delivered
    out_for_delivery --> failed_delivery
    failed_delivery --> out_for_delivery
    failed_delivery --> returned
    failed_delivery --> cancelled
    delivered --> returned
    pending --> cancelled
    confirmed --> cancelled
    processing --> cancelled
    returned --> refunded
    cancelled --> refunded
```

Allowed transitions are defined in one place and enforced by the server. Customers can cancel only while an order is pending or confirmed.

### Preventing overselling

Each reservation is a single conditional update that succeeds only if enough stock remains. If any item in an order fails, the items already reserved are released.

### Live updates

When data changes, the server sends the changed topic names and opaque IDs, not the data itself. Open pages then refetch through the normal authorized API. The hub is held in memory, which suits a single instance; running several would need a shared message bus.

## Source layout

```text
nepalmart/
├── backend/
│   ├── src/
│   │   ├── app.js, server.js    Express application and entry point
│   │   ├── config/              Settings and the role-to-permission map
│   │   ├── controllers/         Auth, product, order, payment
│   │   ├── middleware/          Auth, validation, sanitizing, security, rate limits, errors
│   │   ├── models/              Mongoose schemas
│   │   ├── routes/              API routers
│   │   ├── services/            Pricing, stock, orders, payments, ledger, search, messaging
│   │   └── utils/               Seeder, catalogue importer, order state machine, OTP
│   └── tests/                   Backend tests
├── frontend/
│   └── src/
│       ├── components/          Layout, cart, account and shared components
│       ├── context/             Auth, cart and panel state
│       ├── hooks/               Live updates, settings, session state
│       ├── pages/               Storefront, admin and staff pages
│       └── services/            API client with automatic token refresh
└── .github/workflows/           Test and deployment pipeline
```

## API areas

All endpoints are under `/api`: authentication, products, categories, cart, orders, payments, users, reviews, returns, delivery, uploads, administration and public content. Staff endpoints are checked against the permission map.

## Data model

Core entities: users, products, categories, carts, orders, payment transactions, coupons, returns, reviews, loyalty, notifications, settings and audit log.

## Security

- Access and refresh tokens in HttpOnly cookies, with refresh rotation and "log out everywhere"
- bcrypt password hashing and strong-password rules
- SMS one-time codes for registration, password reset and optional two-step staff sign-in
- Least-privilege permissions with role ranking, and an audit log of staff actions
- Helmet headers, an allowed-origin list, rate limiting, input validation and sanitizing, and parameter-pollution protection
- Signature verification for bank webhooks

## Testing and delivery

```mermaid
flowchart LR
    P["Push to main"] --> T["Backend tests"]
    T --> B["Frontend build"]
    B --> D["Sync to Oracle server"]
    D --> R["Install dependencies<br/>and restart with PM2"]
    R --> H["API health check"]
```

Backend tests cover permissions, order logic, QR payments, bank handling, search, SMS, email and HTTP behaviour. A failed test stops the deployment.
