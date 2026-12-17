# AquaPure – Security Inspection Report

**Scope:** the uploaded storefront (all of `src/`, configs, lockfile) and the new `backend/`.
**Method:** manual code review, `grep` for dangerous sinks, dependency audits (`bun audit`, `npm audit`),
and automated tests (66 backend, 13 storefront unit, 9 live end-to-end UI tests) that exercises the attacks below against a real
PostgreSQL. Three security controls were deliberately broken to confirm the tests catch regressions (they did).
**Not done:** no external penetration test, no load test, no real-browser/CORS run, no live Railway deployment.

## 1. Findings in the original project

| # | Area | Finding | Severity | Status |
|---|------|---------|----------|--------|
| 1 | Integrity | "Place Order" faked success with `Math.random()` and sent nothing anywhere; contact form likewise. Orders were silently lost. | High (functional) | **Fixed** – real API, server-generated order numbers |
| 2 | Missing validation | No server existed, so no authoritative validation; only HTML `maxLength`/`required` (bypassable). | High | **Fixed** – Zod on every endpoint + DB CHECK constraints |
| 3 | Price tampering (design risk) | Prices lived in the client; a backend trusting them would let anyone set their own price. | High (preventive) | **Fixed** – client sends ids + quantities only; extra fields are rejected; server prices from the DB |
| 4 | Untrusted storage | Cart restored from `localStorage` accepted any number (negative, fractional, huge, duplicates). | Medium | **Fixed** – whole numbers 1–100, deduped, id format checked; also capped in `cart.ts` |
| 5 | Headers | SSR responses carried no CSP, clickjacking, nosniff, referrer or HSTS headers. | Medium | **Fixed** – `src/lib/security-headers.ts` (production builds; verified on a built server) |
| 6 | Secrets | No secrets found in the repo. `.gitignore` did not exclude `.env`. | Low | **Fixed** – `.env*` ignored; only `.env.example` files shipped |
| 7 | XSS | No `dangerouslySetInnerHTML`, `innerHTML`, `eval` or `document.write` anywhere; React escapes all output. The static error page's inline `onclick` contains no user data. | – | No issue. Defence in depth added (below) |
| 8 | CSRF | Storefront server functions already use TanStack's CSRF middleware. New API uses Bearer tokens, not cookies, so it is not CSRF-able. | – | OK |
| 9 | Dependencies | `ws` high-severity DoS (dev-tooling path: jsdom / TanStack devtools). `minimatch` low (ESLint). | High (dev only) / Low | `ws` **fixed** via override; `minimatch` **accepted** (dev-only, low) |
| 10 | Third-party resource | Google Fonts loaded from a CDN without SRI (not possible for CSS fonts). | Low | **Remaining** – see §4 |

## 2. Controls built into the backend

| Threat | Control | Verified by test |
|--------|---------|------------------|
| **SQL injection** | Every query uses bound parameters (`$1…`); dynamic `UPDATE` column names come only from a fixed allow-list; `LIKE` search text is wildcard-escaped; all ids are validated as slug/UUID before use. | `'; DROP TABLE…` in ids, fields, search; `%`/`_` are literal |
| **Stored XSS** | Inputs are NFC-normalised, stripped of control/invisible/bidi characters, and anything that looks like an HTML tag is rejected. Image URLs must be `https:` (blocks `javascript:`/`data:`). API is JSON-only with `nosniff` and a `default-src 'none'` CSP. Output encoding (React) remains the primary defence. | `<script>`, `<img onerror>`, `<svg onload>`, `javascript:`; harmless `5 < 10`, `<3` still accepted |
| **Broken access control** | Writes to the catalogue = admin only; orders, customers and messages = staff/admin only; customer edits/deletes = admin only; customers can read only their own orders (`/orders/mine`) and every staff endpoint refuses the `customer` role. The `/admin` screen is only a convenience: the API is the guard. Role is read from the **database** on every request, not trusted from the token. Disabling a user takes effect immediately. | anonymous → 401, staff on admin route → 403, forged `role:"admin"` claim → 403, deactivated user → 401 |
| **Authentication** | bcrypt (cost 12, configurable ≥ 10 in prod) hashes; password policy 12+ chars with upper/lower/digit and ≤ 72 bytes (bcrypt limit); generic "Invalid email or password" with a dummy-hash compare so timing does not reveal valid emails; JWT pinned to HS256 with issuer + audience + 1 h expiry. | `alg:none`, wrong secret, wrong audience, expired, tampered signature |
| **Brute force / abuse** | `express-rate-limit`: global 300/15 min; orders 10/h; contact 5/h; login 10 failures/15 min **per IP and per account**. `Retry-After` + `RateLimit` headers. Health check is exempt. | 429 tests |
| **Mass assignment** | Write schemas are `.strict()`; unknown fields (`total`, `price`, `role`, `isActive`, `status`) are rejected with 400. | order & product & customer tests |
| **Business-logic abuse** | Quantities 1–100, ≤ 20 lines, inactive/unknown products refused, order status follows a strict lifecycle (no skipping, terminal states), whole order is one DB transaction. Repeat orders cannot overwrite a customer's stored name/email (phone numbers aren't secret). | transition, rollback and overwrite tests |
| **CORS** | Explicit allow-list from `CORS_ORIGINS` (no `*`, no credentials, specific methods/headers). Requests from other origins – including `null` and look-alike hosts – are refused with 403 *before* any handler runs. Production refuses to boot with localhost origins. | allowed / blocked / preflight / look-alike tests |
| **Headers** | Helmet: CSP, HSTS, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, no `X-Powered-By`; `Cache-Control: no-store` except the public catalogue. | header test |
| **Error leakage** | Central handler: known errors → precise 4xx; anything else → generic 500 + request id. Stack traces, SQL and driver messages are logged server-side only. | simulated DB failure leaks nothing |
| **Secrets** | All config via env vars (dotenv) validated by Zod at boot; none in code or in the frontend bundle; logs redact auth headers and never record bodies or query strings. | startup config; log inspection |
| **DoS hardening** | 20 kB body limit, statement/query timeouts, connection pool limits, request/header timeouts, graceful shutdown. | 413 test |

## 3. Dependency status

- Backend: `npm audit` → **0 vulnerabilities**. Packages newer than 14 days were deliberately avoided (`helmet 8.3`, `express-rate-limit 8.7.5`, TypeScript 5.9) to reduce supply-chain risk from freshly published releases.
- Storefront: `bun audit` → 1 **low** (minimatch, ESLint dev tooling, not shipped).
- Re-run `npm audit --omit=dev` (backend) and `bun audit` (frontend) regularly, e.g. in CI.

## 4. Remaining risks (please read)

1. **Session token is stored in `localStorage`** (so logins survive a reload). Any XSS bug in the storefront could therefore steal it; the mitigations are React's output escaping, no HTML injection sinks, the CSP, and a 1-hour expiry. An httpOnly-cookie session would resist XSS better but needs CSRF protection and same-site hosting. There is no token revocation list – only expiry and the per-request account check (deactivating a user in the database takes effect immediately). There is no password-reset or email-verification flow yet.
1a. **Signup reveals whether an email is registered** (409 "already exists"). Accepted for usability; limited to 10 signups/hour/IP. Staff accounts can only be created with the CLI, never through signup (tested).
2. **Order spam / fake orders.** Rate limits (10/h/IP) slow abuse but phone numbers are unverified and there is no CAPTCHA. Cash-on-delivery makes fake orders costly for you; add SMS/OTP confirmation or CAPTCHA before scaling.
3. **Rate limits are per instance (in memory).** Fine for one Railway instance; use a Redis store if you scale out. `TRUST_PROXY=1` must match your real proxy depth, otherwise limits key on the wrong IP.
4. **Account lock-out trade-off.** The per-account login limiter means someone can deliberately burn an admin's 10 attempts (temporary lock-out for 15 min). Chosen over unlimited guessing; tune `LOGIN_RATE_LIMIT_MAX`.
5. **Personal data at rest.** Names, phones, addresses and messages are stored in plain columns (relying on Railway's disk encryption). There are no retention rules or customer export/deletion endpoints yet – needed if you must comply with privacy laws.
6. **Storefront CSP allows `'unsafe-inline'` scripts**, because TanStack Start's SSR streams inline hydration scripts. Moving to nonces would tighten this. Google Fonts remain a third-party dependency (privacy/availability); self-hosting the fonts would remove it.
7. **Database TLS.** Use Railway's *private* `DATABASE_URL` (no TLS needed). If you must connect over the public proxy, `DATABASE_SSL=true` skips certificate verification (`rejectUnauthorized:false`) because of Railway's self-signed certificate.
8. **Stored text is not HTML-escaped.** Anything that later displays contact messages or addresses (an admin page, an email template) must escape output. React does this automatically; raw HTML emails would not.
9. **Order numbers are sequential** (`AP-100001…`). Harmless because lookups require staff login, but they reveal order volume to customers; also, sequences can skip numbers after failed attempts.
10. **No audit log** of staff actions, and no email/alerting on repeated failures. Add before multi-person use.
11. **Not verified:** behaviour in a real browser (CORS was tested at HTTP-header level), the Railway deployment itself, and the visual UI. The UI markup is unchanged except that the submit buttons are disabled and show "Placing order…"/"Sending…" while a request is in flight.

## 5. Operational checklist

- [ ] Generate a unique `JWT_SECRET` per environment; rotate if leaked (logs everyone out).
- [ ] Remove `ADMIN_BOOTSTRAP_*` after the first boot; use a long unique admin password.
- [ ] Set `CORS_ORIGINS` to your exact storefront origin only.
- [ ] Set `TRUST_PROXY=1` on Railway.
- [ ] Enable Railway database backups.
- [ ] Run both audits in CI and keep dependencies current.

## 6. Added in the second pass (accounts and admin dashboard)

- New attack surface: signup, login, `/orders/mine`, `/admin/stats`, delete endpoints, and the admin UI.
- Verified by tests: a visitor cannot self-assign a role (`role`/`isAdmin` rejected, no row created); a customer receives 403 on all nine staff/admin endpoints tried; customer A cannot see customer B's orders; an invalid/expired token degrades to guest checkout instead of acting as anyone; customers with orders cannot be deleted (409).
- Contact messages are rendered in the dashboard as escaped plain text; email links are URL-encoded.
- The end-to-end UI test also confirmed the data written to PostgreSQL (bcrypt hashes, order linked to the account, server-computed totals, normalised phone numbers).
