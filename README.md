# AquaPure Bottled Water

Premium bottled-water storefront (React 19 + TanStack Start + Tailwind) with a secure REST backend
(Node.js + Express 5 + TypeScript + PostgreSQL), customer accounts and a staff admin dashboard.

## Features

| Area | What works |
|---|---|
| **Customers** | Sign up, log in/out, session restored on reload, *My Account* page with full order history |
| **Catalogue** | Products served from PostgreSQL; bundled photos for the original four, https image URLs for new ones |
| **Cart** | Persisted in the browser, quantities capped, validated on reload |
| **Checkout** | Guest or signed-in; server re-prices everything; order linked to the account; cash on delivery |
| **Orders** | Admin/staff list, filter, search by number, view, and move through `pending → confirmed → out for delivery → delivered` (or cancel) |
| **Admin dashboard** (`/admin`) | Overview (revenue, orders by status, top products, recent orders) · Products CRUD · Orders · Customers (search, edit, delete) · Contact messages (read/archive/delete) |
| **Contact form** | Stored in the database, managed from the dashboard |
| **Roles** | `customer` (self-service), `staff` (operate orders/messages), `admin` (everything incl. catalogue edits & deletes) |

```
aquapure-bottled-water-main/
├── src/                    Storefront (original UI preserved) – talks to the API
│   ├── routes/             Original pages + login, signup, account, admin
│   ├── components/admin/   Dashboard tabs (overview, products, orders, customers, messages)
│   ├── context/            CartContext (original) + AuthContext (sessions)
│   ├── lib/api.ts          Validated API client (Zod) – the only place that calls fetch()
│   ├── lib/admin-api.ts    Back-office API calls (staff token)
│   ├── hooks/use-products.ts  Live catalogue with instant bundled fallback
│   └── lib/security-headers.ts CSP & friends for the storefront host
├── backend/                Express + TypeScript + PostgreSQL API
│   ├── src/                config, db, middleware, schemas (Zod), services, routes
│   ├── migrations/         SQL schema + seed (run automatically on deploy)
│   ├── tests/              66 integration tests against a real PostgreSQL
│   └── railway.json
├── railway.json            Storefront deploy config
├── SECURITY_REPORT.md      Findings, fixes and remaining risks
└── README.md
```

## Quick start (local)

Prerequisites: Node.js ≥ 20.11, PostgreSQL ≥ 14, and [Bun](https://bun.sh) (the storefront's lockfile is `bun.lock`).

```bash
# 1. Database
createdb aquapure_dev
createdb aquapure_test            # used by the test-suite only

# 2. Backend
cd backend
cp .env.example .env              # then edit: DATABASE_URL and JWT_SECRET
#   generate a secret:  node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
npm install
npm run migrate                   # creates tables + seeds the 4 products
npm run create-admin -- --email you@example.com --name "Your Name"   # hidden password prompt
npm run dev                       # http://localhost:4000  →  GET /api/health

# 3. Storefront (new terminal, project root)
bun install
bun run dev                       # http://localhost:5173 ; /api is proxied to :4000
```

Open the site → **Sign up** as a customer, add bottles, check out, see the order under *My Account*.
Then log in with the admin account you created: the navbar shows **Dashboard** (`/admin`), where you
manage products, orders, customers and messages. Customers who try `/admin` are refused (and the API
refuses them too).

## Using the admin API directly

Public: browse products, place orders, send contact messages. Everything else needs a token.

```bash
TOKEN=$(curl -s localhost:4000/api/auth/login -H 'content-type: application/json' \
  -d '{"email":"you@example.com","password":"…"}' | jq -r .data.token)

curl localhost:4000/api/orders    -H "authorization: Bearer $TOKEN"
curl localhost:4000/api/customers -H "authorization: Bearer $TOKEN"
curl -X PUT localhost:4000/api/products/aquapure-1l -H "authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' -d '{"price":115}'
```

Tokens last 1 hour (`JWT_EXPIRES_IN_SECONDS`). The same API powers the web dashboard at `/admin`.

## API reference

Success: `{ "data": … }` (lists add `pagination`). Error: `{ "error": { code, message, details?, requestId } }`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/api/health` | public | Liveness + DB check (200 / 503) |
| GET | `/api/health/live` | public | Process-only liveness |
| POST | `/api/auth/register` | public (10/hour/IP) | Customer signup → JWT (role is always `customer`) |
| POST | `/api/auth/login` | public (strict rate limit) | Email + password → JWT |
| GET | `/api/auth/me` | any user | Current user |
| GET | `/api/orders/mine` | signed-in user | Own order history only |
| GET | `/api/admin/stats` | staff/admin | Dashboard numbers |
| GET | `/api/products` · `/:id` | public | Active products |
| GET | `/api/admin/products` | staff/admin | Includes archived |
| POST | `/api/products` | **admin** | Create |
| PUT | `/api/products/:id` | **admin** | Update (send only changed fields) |
| DELETE | `/api/products/:id` | **admin** | Delete, or archive if it has order history |
| POST | `/api/orders` | public (10/hour/IP) | Place an order (ids + quantities only; server prices it). Linked to the account when a valid token is sent |
| GET | `/api/orders` · `/:id` | staff/admin | List (`status`, `orderNumber`, `page`, `limit`) / detail |
| PATCH | `/api/orders/:id/status` | staff/admin | `pending → confirmed → out_for_delivery → delivered` (or `cancelled`) |
| POST | `/api/contact` | public (5/hour/IP) | Contact form |
| GET | `/api/contact` · PATCH `/:id` | staff/admin | Read / mark `new｜read｜archived` |
| DELETE | `/api/contact/:id` | **admin** | Delete a message |
| GET | `/api/customers` (`?q=`) · `/:id` | staff/admin | Customers with order stats |
| PATCH · DELETE | `/api/customers/:id` | **admin** | Edit name / email · delete (refused if the customer has orders) |

### Data model

`users` (roles customer/staff/admin) · `products` · `customers` (unique normalised phone) → `orders` (1‑N, delivery details
snapshotted) → `order_items` (N‑1 `products`, price/name snapshotted) · `contact_messages`.
Integrity is enforced by the database itself (CHECK, FK, UNIQUE), including `total = subtotal + delivery_fee`.

## Environment variables

Backend (`backend/.env.example`): `DATABASE_URL`, `DATABASE_SSL`, `JWT_SECRET` (≥ 32 chars, required),
`JWT_EXPIRES_IN_SECONDS`, `BCRYPT_COST`, `CORS_ORIGINS` (explicit list, no `*`), `TRUST_PROXY`,
`RATE_LIMIT_*`, `LOG_LEVEL`, optional `ADMIN_BOOTSTRAP_EMAIL/PASSWORD`. The server refuses to start
if anything required is missing or unsafe (e.g. localhost CORS origins in production).

Storefront (`.env.example`): only `VITE_API_URL`, a **public** URL baked into the bundle.

## Tests & checks

```bash
cd backend && npm test && npm run typecheck && npm run build   # 66 tests, real PostgreSQL
cd .. && bun run test && bun run typecheck && bun run build     # storefront unit tests
```

**Live end-to-end UI test** (`src/test/e2e-live.test.tsx`, skipped by default): renders the real pages and
drives signup → login → checkout → My Account → admin order lifecycle → product create/edit/delete →
messages/customers against a *running* API and database.

```bash
cd backend && npm run migrate && ADMIN_PASSWORD='Admin-E2E-Passw0rd1' npm run create-admin -- --email admin@e2e.test
npm run dev &                                        # API on :4000 (use a throw-away database!)
cd .. && VITE_API_URL=http://localhost:4000/api E2E_ADMIN_EMAIL=admin@e2e.test \
  E2E_ADMIN_PASSWORD='Admin-E2E-Passw0rd1' bunx vitest run src/test/e2e-live.test.tsx
```

Backend tests need a database whose name ends in `_test` (override with `TEST_DATABASE_URL`);
they refuse to run against anything else because they wipe data.

## Deploying on Railway

Two services + one database in one Railway project, both services from this repo.

1. **New Project → Provision PostgreSQL.**
2. **Backend service** – *New → GitHub repo*, then *Settings → Root Directory* = `/backend`
   (it picks up `backend/railway.json`: build, start with migrations, health check `/api/health`).
   Variables:
   - `NODE_ENV=production`
   - `DATABASE_URL=${{Postgres.DATABASE_URL}}` (private network; leave `DATABASE_SSL=false`)
   - `JWT_SECRET=` a fresh random value (see Quick start)
   - `CORS_ORIGINS=https://<your-storefront-domain>` (exact origin, no trailing slash)
   - `TRUST_PROXY=1`
   - First deploy only: `ADMIN_BOOTSTRAP_EMAIL` and `ADMIN_BOOTSTRAP_PASSWORD` (12+ chars, upper/lower/digit) → creates your first admin; **delete both variables after it boots**. Then sign in at `https://<storefront>/login`.
   Then *Settings → Networking → Generate Domain*.
3. **Storefront service** – *New → same repo*, Root Directory `/` (uses root `railway.json`).
   Variable: `VITE_API_URL=https://<backend-domain>/api` (needed at **build** time – redeploy after changing).
   Generate a domain, then put that domain into the backend's `CORS_ORIGINS`.
4. Check `https://<backend-domain>/api/health` → `{"status":"ok","database":"up"}`.

Notes: migrations run on every backend start and are idempotent. If your storefront stays on Lovable's
hosting instead, skip step 3 and just use that URL in `CORS_ORIGINS` and as the `VITE_API_URL` build variable.
I could not deploy to Railway from here, so `railway.json` files are written to Railway's documented
schema but untested – if the builder differs on your account, enter the same commands in the dashboard.

## Next steps (not included)

Online payments · email/SMS notifications for new orders & messages · phone/OTP verification for orders ·
password reset by email · staff-account management screen (staff are created with `npm run create-admin`) ·
customer data export/deletion tooling · Redis-backed rate limiting if you run several instances.
See `SECURITY_REPORT.md` for the full list of remaining risks.
