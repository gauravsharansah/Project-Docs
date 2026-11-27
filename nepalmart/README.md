**Overview** · [Architecture](ARCHITECTURE.md)

# NepalMart

A full-stack eCommerce platform designed for Nepal: phone-number accounts with SMS one-time codes, eSewa, Khalti, bank QR and Cash on Delivery payments, role-based staff panels and a delivery-agent panel.

**Live:** [nepalmart.duckdns.org](https://nepalmart.duckdns.org)<br>
**Source:** private

> The live site is a **demonstration store**. It does not sell real products. The eSewa and Khalti flows were tested with sandbox accounts.

![NepalMart demo: browsing the catalogue and adding a product to the cart](assets/demo.gif)

## Highlights

- **Order-specific QR payments.** Each QR is tied to one order and amount and expires after a set time. The server detects payment through the gateway or a signed bank webhook.
- **No overselling.** Stock is reserved with conditional atomic updates and released if an order is cancelled or expires.
- **Permission-based staff panels.** Seven roles share one permission map, and users can act only on roles ranked below their own.
- **Live updates** over Server-Sent Events, so staff changes appear on open pages.
- **Automated deployment** to Oracle Cloud, followed by a health check.

## Features

### Shopping

- Category tree with filters and specifications, search suggestions, product variants and related products
- Fixed, strikethrough, percentage discount, offer and combo pricing
- Server-synced cart in which only selected items are checked out
- Coupons, loyalty points, shipping and VAT, with a price quote before ordering
- Order tracking for guests, invoices, returns, moderated reviews, wishlist and notifications

### Payments

| Method | How payment is confirmed |
|---|---|
| Khalti | The server checks Khalti's lookup API |
| eSewa | The server checks eSewa's transaction status API |
| Bank QR | A signed webhook, or staff approval (including an uploaded receipt) |
| Cash on Delivery | Marked paid when the delivery agent completes delivery; the maximum amount is configurable |

Every QR, payment, cash collection and refund is recorded in a payment ledger with filters, a timeline and CSV export.

### Staff and delivery

| Role | Main responsibilities |
|---|---|
| Customer | Shopping, orders, returns, reviews, loyalty |
| Delivery agent | Assigned orders, delivery status, proof photo |
| Customer support | Returns, messages, review moderation, read-only orders and users |
| Catalogue manager | Products, categories, inventory, banners |
| Operations manager | Support duties, order management and assignment, payment verification |
| Store manager | Operations and catalogue, refunds, coupons, reports, settings, audit log, users |
| Owner | Store manager permissions, ranked highest for assigning roles |

Staff accounts cannot shop, and catalogue editing is separated from payment handling.

## Screenshots

| Storefront | Catalogue |
|---|---|
| ![Storefront with flash sale](assets/home.png) | ![Product catalogue with filters](assets/catalogue.png) |
| **Sign in** | **Order tracking** |
| ![Phone number sign-in](assets/sign-in.png) | ![Guest order tracking](assets/track-order.png) |

Staff panels screenshots are intentionally not displayed here.

## Technology

| Layer | Components |
|---|---|
| Frontend | React 18, Vite 5, Tailwind CSS 3, React Router 7, TanStack Query, react-hook-form |
| Backend | Node.js, Express 4, Mongoose 8 |
| Data | MongoDB |
| Authentication | JWT access and refresh tokens in HttpOnly cookies, bcrypt, SMS one-time codes |
| Integrations | eSewa, Khalti, bank QR, Cloudinary, SMTP; SMS through Aakash, Sparrow or Twilio |
| Delivery | Node test runner, GitHub Actions, PM2 on an Oracle Cloud server |

## My contribution

I designed and built the whole project: storefront, staff panels, API, payment flows, tests and deployment pipeline.
