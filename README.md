# RevoCoffee — RevoShop Frontend

**RevoCoffee** is a full-stack e-commerce application for coffee beans, built with Next.js and connected to a separate Flask REST API backend.

## Project Links

- **Live Demo:** https://revocoffee.vercel.app/
- **Frontend Repository:** https://github.com/farrasahmad26/ecommerce-frontend
- **Backend Repository:** https://github.com/farrasahmad26/ecommerce-backend
- **Backend API:** https://module-2-farrasahmad26.onrender.com
- **API Documentation:** https://documenter.getpostman.com/view/57322437/2sBYApzD2K

## Overview

RevoCoffee is the frontend of RevoShop, an online store for coffee beans.

Built with the Next.js App Router, the application allows shoppers to browse and search the product catalog, filter products by category, availability, and price, manage their shopping cart, complete checkout, and track or cancel orders.

It also provides a dedicated admin dashboard with store statistics and management features for products, categories, orders, and users.

The frontend communicates with a separate REST API built with Python Flask and deployed on Render. The API URL is configured through the `NEXT_PUBLIC_API_BASE_URL` environment variable.

Authentication uses JWT tokens returned by the backend. The user session and shopping cart are persisted in the browser using `localStorage`.

## Demo Accounts

The login page provides demo accounts with a one-click **Use this account** option.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@email.com` | `Password123` |
| User | `jhon@email.com` | `Password123` |

> **Note:** These are public demonstration credentials. Do not use them for personal or sensitive information.

## Features Implemented

### Storefront Pages

| Page | Route | Description |
|---|---|---|
| Home | `/` | Hero banner, store highlights, and collection tiles linking to product categories. |
| Product Listing | `/products` | Product grid with availability, category, and price filters, sorting, and product count. Selected categories are reflected in URL query parameters. |
| Product Detail | `/products/[slug]` | Product image, price, stock status, description, and Add to Cart functionality. |
| Search | `/products/search?q=` | Product search results with filtering and sorting. |
| Categories | `/categories` | Category image tiles linking to filtered product listings. |
| Cart | `/cart` | Shopping cart with quantity updates, item removal, order notes, subtotal, and checkout. |
| Checkout | `/checkout` | Delivery address, shipping method, payment method, order summary, and validation. Login required. |
| My Orders | `/orders` | Order history, order progress, totals, and cancellation for eligible pending orders. Login required. |
| Order Detail | `/orders/[id]` | Order items, totals, customer and delivery information, notes, and activity timeline. Login required. |
| Login | `/login` | Login form, demo account shortcuts, and redirect to the previously requested page. |
| Register | `/register` | User registration with form validation. |

### Admin Dashboard

Admin dashboard pages are restricted to users with the admin role.

| Page | Route | Description |
|---|---|---|
| Store Overview | `/dashboard` | Revenue, order statistics, average order value, new customers, charts, payment and shipping breakdowns, top products, category revenue, and stock alerts. Supports 7-day, 30-day, 90-day, and 12-month periods using WIB. |
| Product Management | `/dashboard/products` | Searchable, sortable, paginated product table with activation and deactivation controls. |
| Product Editor | `/dashboard/products/new`, `/dashboard/products/[id]` | Create and edit products, including name, category, price, stock, description, and image URL. |
| Category Management | `/dashboard/categories`, `/dashboard/categories/new`, `/dashboard/categories/[id]` | Create, edit, deactivate, and reactivate categories. Categories with active products cannot be deactivated. |
| Order Management | `/dashboard/orders`, `/dashboard/orders/[id]` | Search and filter orders by status and date, view order details, and update order status. |
| User Management | `/dashboard/users`, `/dashboard/users/new`, `/dashboard/users/[id]` | Create users, change roles, reset passwords, and deactivate or reactivate accounts. Admins cannot demote or deactivate themselves. |

The admin dashboard includes a collapsible sidebar for navigating between management pages.

### Major Functionality

- **Authentication and Authorization:** Login and registration through the backend API using JWT authentication. Protected routes are handled through `ProtectedRoute`, `AdminRoute`, and `PublicOnlyRoute`.
- **Header and Navigation:** Search overlay with live suggestions, account menu, order history shortcut, logout, and admin dashboard navigation.
- **Shopping Cart:** Slide-out cart drawer with quantity updates, stock validation, item removal, order notes, and free-shipping progress. Cart data is persisted using `localStorage`.
- **Checkout:** Sends cart items, delivery details, shipping method, and payment method to the backend. The backend recalculates shipping costs and order totals.
- **Search:** Search results use URL query parameters, allowing users to refresh, share, and navigate search results.
- **Soft Delete:** Products, categories, and users are deactivated rather than permanently deleted, allowing admins to reactivate them.
- **User Feedback:** Loading skeletons, empty states, inline success and error messages, and confirmation dialogs for destructive actions.

## Technologies Used

- **Next.js 16** — App Router and application routing.
- **React 19** — UI components and hooks.
- **TypeScript** — Static typing.
- **Tailwind CSS 4** — Styling and responsive layouts.
- **Recharts** — Admin dashboard charts and data visualization.
- **lucide-react** and **react-icons** — Icons.
- **localStorage** — Browser-side session and cart persistence.
- **Playwright** — End-to-end testing.
- **Vercel** — Frontend deployment.

## Project Structure

```text
src/
├── app/             # Next.js App Router pages
│   └── dashboard/   # Admin dashboard pages
├── components/      # Reusable UI components
├── context/         # AuthContext, CartContext, AdminSidebarContext
└── lib/             # API client, checkout rules, order helpers, store statistics

tests/
├── mock-server/     # Mock backend used by automated tests
├── prod/            # Production E2E tests
└── *.spec.ts        # Playwright test specifications

screenshot/          # Screenshots used in this README
```

## How to Run the Project Locally

### Prerequisites

- Node.js 20+ and npm
- Backend API running locally or deployed

### 1. Clone the Repository

```bash
git clone https://github.com/farrasahmad26/ecommerce-frontend.git
cd ecommerce-frontend
npm install
```

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Configure the backend API URL in `.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
```

For the deployed backend, use:

```env
NEXT_PUBLIC_API_BASE_URL=https://module-2-farrasahmad26.onrender.com
```

`NEXT_PUBLIC_API_BASE_URL` must point to the backend REST API. Product, category, authentication, order, and user requests are sent to this URL.

The backend must also allow the frontend origin through its CORS configuration (`CORS_ORIGINS`).

### 3. Start the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 4. Production Build (Optional)

```bash
npm run build
npm run start
```

## Testing

The project includes **240 Playwright end-to-end tests**, covering 80 scenarios across Chromium, Firefox, and WebKit, organized into 20 spec files.

The automated test suite starts a mock backend from `tests/mock-server/server.mjs` on port `4000` and runs the Next.js development server against that mock API. The real backend is not required for the standard test suite.

### 1. Install Playwright Browsers

Run this command the first time:

```bash
npx playwright install
```

### 2. Run All Tests

```bash
npx playwright test --workers=1
```

One worker is recommended locally because the tests share a single development server.

### 3. Useful Test Commands

```bash
# Run a specific test file
npx playwright test tests/checkout.spec.ts

# Run tests in Chromium only
npx playwright test --project=chromium

# Run tests with a visible browser
npx playwright test --headed

# Open the interactive UI runner
npx playwright test --ui
```

### 4. View the HTML Report

```bash
npx playwright show-report
```

The GitHub Actions workflow (`.github/workflows/playwright.yml`) runs the standard test suite on every push to the `main` branch.

### 5. Production E2E Tests

The `tests/prod/` directory contains a separate end-to-end test suite that runs against the deployed application and its real backend without mocks.

It uses `playwright.prod.config.ts`, runs on Chromium with one worker, and is separate from the standard mock-based test suite.

| Spec | Test Journey |
|---|---|
| `auth.prod.spec.ts` | Register a new account, reject an incorrect password, log in, and log out. |
| `shopping.prod.spec.ts` | Browse products, view product details, add to cart, complete checkout using QRIS, view order details, and cancel the order. |
| `admin-crud.prod.spec.ts` | Admin logs in, creates a product, edits it, deactivates it, and verifies that it disappears from the storefront. |

Run the production tests with:

```bash
npm run test:prod
```

By default, the suite targets:

```text
https://revocoffee.vercel.app
```

You can override the target URL and admin credentials using environment variables:

```bash
BASE_URL=https://your-app.vercel.app \
E2E_ADMIN_EMAIL=... \
E2E_ADMIN_PASSWORD=... \
npm run test:prod
```

> **Warning — Production Data Modification**
>
> Production E2E tests interact with the live application and real production database. They are not mock tests and will create or modify persistent data.
>
> Each run:
>
> - Registers a new user with an `e2e<timestamp>@email.com` email address.
> - Creates and cancels an order using the demo user.
> - Creates and deactivates an `E2E Test Product <timestamp>` product.
>
> These records are not automatically cleaned up by the test suite. Run production tests only when you understand and accept these side effects. Avoid running them against a store containing important customer data.
>
> Production test reports are saved in `playwright-report-prod/`.

## Screenshots

### Storefront

#### Home
![Home page](Homepage.png)

#### Product Listing
![Product listing](Products-page.png)

#### Product Detail
![Product detail](Products-detail-page.png)

#### Search Results
![Search results](product-search-page.png)

#### Category Listing
![Category listing](category-page.png)

#### Cart Drawer
![Cart drawer](./screenshot/cart-drawer.png)

#### Cart Page
![Cart page](./screenshot/cart-page.png)

#### Checkout
![Checkout](./screenshot/checkout-page.png)

#### My Orders
![My orders](./screenshot/orders-page.png)

#### Order Detail
![Order detail](./screenshot/orders-detail-page.png)

#### Register
![Register](./screenshot/register-page.png)

#### Login
![Login](./screenshot/login-page.png)

### Admin Dashboard

#### Store Overview
![Admin dashboard](./screenshot/admin-dashboard-page.png)

#### Product Management
![Admin product management](./screenshot/admin-products-management-page.png)

#### Category Management
![Admin category management](./screenshot/admin-category-management-page.png)

#### Order Management
![Admin orders management](./screenshot/admin-orders-management-page.png)

#### User Management
![Admin user management](./screenshot/admin-user-management-page.png)

---

## Author

**Farras Ahmad Fajari**

GitHub: [@farrasahmad26](https://github.com/farrasahmad26)