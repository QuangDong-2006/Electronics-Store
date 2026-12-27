# ElectroHub - Electronics Marketplace

Electronics marketplace built with Next.js, Express, Prisma and MySQL. The application separates buyer, seller and admin workflows and exposes a REST API for catalog, orders, seller operations and notifications.

## Stack

- Frontend: Next.js App Router, React, TypeScript, Tailwind CSS and NextAuth
- Backend: Node.js, Express, TypeScript, Prisma, Zod and JWT
- Database: MySQL
- Realtime: Server-Sent Events for notification updates

## Product workflows

- Buyers browse products, manage carts and wishlists, check out, review delivered products and track orders.
- Sellers apply for a shop, manage products, process sub-orders and issue vouchers.
- Admins review sellers and products, manage users, upload product data and broadcast notifications.
- Marketplace features include nested categories, public shop pages, addresses, order history and product ratings.

## What I contributed

I contributed to backend configuration, authentication flow and notification UI work. The commit history includes login updates, backend configuration changes, order-notification navigation and the notification drawer.

## Local setup

### Prerequisites

- Node.js 18 or later
- npm
- MySQL Server

### Backend

```powershell
cd backend
npm.cmd install
copy .env.example .env
```

Set local values in `backend/.env` using placeholders from `.env.example`, then run the Prisma migration and seed commands from the backend package scripts.

```powershell
npx.cmd prisma migrate dev
npx.cmd prisma generate
npx.cmd prisma db seed
npm.cmd run dev
```

The backend serves `http://localhost:5000` and exposes a health check at `/api/health`.

### Frontend

```powershell
cd frontend
npm.cmd install
copy .env.example .env.local
npm.cmd run dev
```

Set `NEXT_PUBLIC_API_URL` to `http://localhost:5000/api` in `frontend/.env.local`. The frontend serves `http://localhost:3000`.

## API areas

The REST API is organized around authentication, catalog, cart and orders, wishlists, addresses, seller management, admin moderation, bulk upload and notifications. The route handlers and Prisma schema are the source of truth for the current contract.

## Security note

Do not commit passwords, JWT secrets or live database URLs. Use local `.env` files based on the example files. Seed credentials, when present in a local environment, are intentionally omitted from this public README.
