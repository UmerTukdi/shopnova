# ShopNova — Full-Stack E-Commerce Platform

![Next.js](https://img.shields.io/badge/Next.js-16.3.4-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9.9-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-Test_%2F_Mock_Mode-0C2451?style=flat-square&logo=razorpay&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live_Portfolio_Deployment-2EA043?style=flat-square)

**Live Demo:** [https://shopnova-omega.vercel.app](https://shopnova-omega.vercel.app)

ShopNova is a full-stack e-commerce web application built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **MongoDB (Mongoose)**, **Razorpay**, and **Tailwind CSS v4**. It implements a complete customer shopping journey alongside an RBAC-protected `/admin` operations console.

---

## Project Status

- **Status:** Live portfolio deployment on Vercel ([shopnova-omega.vercel.app](https://shopnova-omega.vercel.app)).
- **Scope Note:** Configured for portfolio demonstration and placement evaluation. Registration uses a hardcoded demo OTP (`123456` — no SMTP/SMS provider connected) and supports either Razorpay Test Mode or explicit `PAYMENT_MODE=mock`.

---

## Key Features

### Customer Storefront
- **Catalog Filtering & Search:** Filter by category, price range, stock availability, and minimum rating; debounced search and multi-criteria sorting (price, newest, rating, popularity, discount).
- **Product Details & Verified Reviews:** Multi-image gallery, stock enforcement, and review submission restricted strictly to authenticated buyers with a confirmed paid/delivered order containing the product (`403 Forbidden` otherwise).
- **Guest-to-User Cart Sync:** `localStorage` guest cart automatically merges into the persisted MongoDB cart upon login or registration (`/api/cart/sync`).
- **Cart-Independent Buy Now:** Instant checkout flagged `isBuyNow: true` without altering or clearing the customer's existing cart.
- **4-Step Checkout & Payment Flexibility:** Saved address selection/creation (`Home` / `Work` / `Other`), order review, and Razorpay Test Mode or explicit `PAYMENT_MODE=mock` checkout.
- **Order Tracking & Printable Invoices:** Visual order status timeline (`Placed → Paid → Processing → Shipped → Delivered`) and invoice printing.

### Authentication & Security
- **OTP Registration Flow:** Register → Verify 6-digit OTP → Account activated → HTTP-only JWT cookie issued.
- **Cryptographic Controls:** Passwords hashed with `bcryptjs`; OTPs hashed with HMAC-SHA256 and verified using `crypto.timingSafeEqual`, with 10-minute expiry, 5-attempt limit, and 60-second resend cooldown.
- **Unverified Login Protection:** Blocks login for unverified accounts and redirects to `/verify-otp`.

### Admin Control Center (`/admin`)
- **Database Aggregation Dashboard:** MongoDB `$group` and `$facet` pipelines computing total paid revenue, confirmed order counts, customer counts, low-stock alerts, and revenue trends.
- **Product & Inventory Management:** CRUD operations with soft delete, server-side validation (`MRP >= Price`), low-stock badges (`<= 5` units), and inline atomic stock updates.
- **Order Fulfillment State Machine:** Enforces valid transitions (`PENDING → CONFIRMED → PROCESSING → SHIPPED → DELIVERED / CANCELLED`).
- **Server-Side Admin RBAC:** Every `/admin` page and `/api/admin/*` endpoint verifies both the JWT session and database `user.role === 'admin'`.

---

## Architecture

```mermaid
flowchart LR
    Client[Next.js App Router UI] --> Auth[JWT + HMAC OTP Auth]
    Client --> StoreAPI[Storefront & Order APIs]
    Client --> AdminAPI[RBAC Admin APIs]
    StoreAPI --> Pay[Razorpay / Mock Payment]
    Pay --> Verify[HMAC-SHA256 Verify + Atomic Stock $inc]
    Auth --> Mongo[(MongoDB / Mongoose)]
    StoreAPI --> Mongo
    AdminAPI --> Mongo
    Verify --> Mongo
```

### Folder Structure

```text
shopnova/
├── scripts/
│   ├── seed.js                        # Seeds categories, products, users, addresses, reviews & orders
│   ├── verify-admin-flow.js           # Automated admin RBAC & management API checks
│   ├── verify-checkout-flow.js        # Automated checkout & payment verification checks
│   └── e2e-complete-customer-flow.js  # Full customer journey verification script
├── src/
│   ├── app/
│   │   ├── (auth)/                    # Login, register, verify-otp pages
│   │   ├── admin/                     # Admin dashboard, products, orders, users, inventory
│   │   ├── api/                       # Route handlers (auth, admin, addresses, cart, categories, orders, payment, products, seed)
│   │   ├── cart/ checkout/ orders/ order-success/ products/ profile/
│   │   └── page.tsx                   # Storefront homepage
│   ├── components/                    # Navbar, Footer, ProductCard, RazorpayScript
│   ├── context/                       # AuthContext, CartContext
│   ├── lib/                           # db.ts, auth.ts, otp.ts, razorpay.ts, utils.ts
│   └── models/                        # Mongoose schemas (User, Product, Order, Cart, Address, Category, Payment)
└── package.json
```

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 16.3.4 (App Router), React 19.2.8 |
| **Language** | TypeScript 5, Node.js |
| **Database** | MongoDB with Mongoose 9.9.4 |
| **Auth & Security** | JWT (HTTP-only cookies), `bcryptjs`, HMAC-SHA256 OTP (`crypto.timingSafeEqual`) |
| **Payments** | Razorpay Node.js SDK 2.9.8 + HMAC-SHA256 verification (with explicit `mock` mode) |
| **Styling** | Tailwind CSS v4, Lucide Icons |

---

## API Overview

| Domain | Endpoints |
| :--- | :--- |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/verify-otp`, `POST /api/auth/resend-otp`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET / PATCH /api/auth/me` |
| **Storefront & Cart** | `GET /api/products`, `GET /api/products/[id]`, `POST /api/products/[id]/reviews`, `GET /api/categories`, `GET / POST /api/cart`, `POST /api/cart/sync` |
| **Orders & Payments** | `GET / POST /api/addresses`, `PATCH / DELETE /api/addresses/[id]`, `GET / POST /api/orders`, `GET /api/orders/[id]`, `POST /api/payment/create-order`, `POST /api/payment/verify` |
| **Admin (RBAC)** | `GET /api/admin/stats`, `GET / POST /api/admin/products`, `PATCH / DELETE /api/admin/products/[id]`, `GET /api/admin/orders`, `PATCH /api/admin/orders/[id]/status`, `GET /api/admin/inventory`, `GET /api/admin/users`, `PATCH /api/admin/users/[id]` |

---

## Setup Instructions

### Prerequisites
- Node.js 18+ and npm
- MongoDB (local instance or MongoDB Atlas connection string)

### 1. Clone & Install
```bash
git clone https://github.com/UmerTukdi/shopnova.git
cd shopnova
npm install
```

### 2. Configure Environment
Create `.env.local` in the repository root:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/shopnova
JWT_SECRET=replace_with_a_long_random_secret

# 'razorpay' (Test Mode) or 'mock' (local standalone simulation)
PAYMENT_MODE=mock

# Required when PAYMENT_MODE=razorpay
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_YourKeyId
RAZORPAY_KEY_ID=rzp_test_YourKeyId
RAZORPAY_KEY_SECRET=YourRazorpaySecretKey
```

### 3. Seed Database & Run
```bash
npm run seed
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

### Seeded Demo Accounts & OTP
| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@shopnova.com` | `Admin@123` |
| **Customer** | `user@shopnova.com` | `User@123` |
| **Demo** | `demo@shopnova.com` | `Demo@123` |

- **Demo OTP:** `123456` (development/evaluation only; replace with SMTP/SMS delivery before production use).

---

## Verification & Quality Checks

```bash
# Lint & production build
npm run lint
npm run build

# Optional API flow checks (run while dev server is active on localhost:3000)
node scripts/verify-admin-flow.js
node scripts/verify-checkout-flow.js
node scripts/e2e-complete-customer-flow.js
```
