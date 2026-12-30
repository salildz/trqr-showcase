# TRQR — Architecture Overview

## System Architecture

TRQR is a multi-tenant SaaS product — one deployment serves every restaurant, with tenant scoping enforced on every query and stored file — deployed as a set of Docker containers behind Cloudflare and Nginx.

```
Internet
  │
  ▼
Cloudflare (TLS, CDN, DDoS protection, Turnstile CAPTCHA)
  │
  ▼
Nginx (static files, reverse proxy)
  │
  ├── /* ──────────────▶ React SPA (Vite, static files)
  │
  └── /api/* ──────────▶ Express API (Node.js 22)
                              │
                    ┌─────────┼──────────┐
                    ▼         ▼          ▼
               PostgreSQL   Redis     File Storage
               (primary DB) (rate     (menu images,
                            limits,   header photos,
                            token     PDF menus)
                            blacklist)
```

---

## Frontend

The client is a **React 19 SPA** built with Vite. It communicates with the API exclusively over HTTPS using Axios with an interceptor layer for token refresh and error normalization.

**Key design decisions:**

- **MUI v7** provides the entire design system. Dashboard components (cards, tables, dialogs) are assembled from a small set of reusable primitives: `DashboardSurfaceCard`, `DashboardActionStack`, `DashboardStateCard`.
- **Plan enforcement is duplicated client-side** — not for security (server enforces), but for UX: plan-limit warnings and upgrade prompts are shown before a request is even made.
- **i18next** handles all string externalization. Turkish is the primary language; English is a full translation.
- **dnd-kit** powers the menu editor's drag-and-drop for the order of categories and of the items in them.
- **jsPDF + html2canvas** export the QR tabletop cards, receipts and day summaries as PDFs; the printed menu uses the browser's own print dialog.
- **Menu designs are data plus a component each.** A single options list (id, i18n name and description keys, accent colour) drives the Menu Designer, the print menu and the SEO example pages, so every design is named in both languages from one place; which designs a plan includes comes from the shared plan config the server enforces. Shared behaviour (search, badges, item sheet, header carousel, ordering controls) lives in one layer that every design consumes.
- **Rows that rest.** Lists that can reach hundreds of rows (the guest menu, the menu editor, the staff lists) are memoised row by row. A small hook gives handlers a stable identity, a fast-changing value such as the cart's count travels in a context of its own, and a server answer is merged so that every object that didn't change keeps its identity. Tests count what is drawn, so one unstable prop fails the build instead of slowing a phone.
- **Optimistic floor actions.** Service, Kitchen, the KDS and the waiter's open orders apply each action on top of the server's list at once (`useOptimisticSnapshot`), queue writes per table (`useKeyedQueue`) because the server checks each write against the table's version, and mirror the server's line moves as idempotent patches.

---

## Backend

The API is an **Express 5** application running on Node.js 22. All business logic is organized into controller files grouped by domain.

### Middleware Stack (in execution order)

```
Request
  │
  ├─ extractRealIp          – Extract actual client IP from Cloudflare CF-Connecting-IP header
  ├─ requestIdMiddleware     – Assign UUID to req.requestId; set X-Request-ID response header
  ├─ helmet                  – HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
  ├─ express.json(16kb)      – Parse JSON body; tight global limit, wider for the menu and campaigns
  ├─ cookieParser            – Parse HTTP-only cookies (refresh token)
  ├─ bodyGuard               – Drop keys that could reach an object's prototype; text is stored as typed
  ├─ cors                    – Whitelist-based origin validation
  ├─ globalApiLimiter        – 600 req / 15 min rate limit across all /api routes
  │                            (Redis store, in-memory fallback during an outage)
  │
  └─ Route-specific middleware
       ├─ authenticateToken          – Verify JWT; check Redis token blacklist
       ├─ loadPlan                   – Attach restaurant plan config + grace state to req
       ├─ requireFeature             – Gate access by plan feature flag; passes during
       │                               grace only for routes that opt in
       ├─ requireAnalyticsTier       – Gate analytics by the plan's tier
       ├─ authenticateStaff,         – PIN sessions of staff; one permission per action
       │  requirePermission
       ├─ authenticateAny            – Owner or staff, for the routes both use
       ├─ requireMenuLimits          – Validate menu mutations against plan limits
       ├─ requireAdmin               – Role check (user.role === 'admin')
       ├─ verificationResendLimiter  – 3 resend requests / hour / IP
       └─ validate(schema)           – Zod schema validation
```

### Domain Controllers

| Controller | Responsibility |
|------------|---------------|
| `userController` | Register (atomic User+Menu+Restaurant), login, rotating token refresh + reuse detection, logout, password reset/change (with session flogout), email verification (verify / resend / change pre-verification) |
| `menuCrudController` | Menu read/write with before/after diff audit logging; item/category availability ("86") |
| `menuQrController` | QR code generation, template management, print export |
| `menuMetaController` | Restaurant name, language, currency, established year, custom menu address, example menu |
| `menuImageController` | Menu item image upload and removal |
| `menuHeroImageController` | Header carousel photos: upload, reorder, remove |
| `menuPdfController` | PDF menu upload and display-mode switch |
| `menuImportController` | AI menu import: upload, provider adapter, schema-validated draft, quota |
| `campaignController` | Campaign CRUD with scope pruning against the live menu |
| `publicOrderController` | Guest table ordering: signed table codes, server-side pricing, order status, waiter and bill calls |
| `seoController` | Sitemap of public menus |
| `statsController` | Analytics aggregations (views, revenue, top items, hourly) on the Istanbul business day |
| `salesController` | Receipt list/detail, refunds, payment-method corrections, Excel / CSV export, day-summary report (revenue, cash/card, comp/void/waste, approved actions) |
| `tableController` | Table CRUD, order accumulation, status-safe merge/transfer, atomic `pay`, comp/void adjustments, order state-machine transitions |
| `staffAuthController` / `staffManagementController` | Staff PIN login (rotating refresh + grace window), owner-managed staff accounts, roles & permission overrides |
| `kitchenController` | KDS ticket rendering → ESC/POS thermal printer bytes for the printer's own paper and letters, found at whichever table its party sits by now (paid lines included, cancelled and voided lines left out); plan-gated to Pro |
| `realtimeController` | Server-Sent Events stream + single-use stream-ticket issuance |
| `restaurantController` | Table count, assignment and ordering mode, approval limits, override PIN, business-day start, day-end report settings |
| `adminController` | Platform admin: user/restaurant management, plans and feature flags, audit log queries |

---

## Database

**PostgreSQL 16** via Sequelize 6 ORM.

### Core Models

```
User
  ├── id (UUID)
  ├── username, email, password (bcrypt hash)
  ├── role (user | admin)
  ├── onboardingCompleted, onboardingStep, lastLoginAt
  ├── emailVerified (BOOLEAN, default false)
  ├── emailVerifiedAt (TIMESTAMP, nullable)
  ├── emailVerificationTokenHash (VARCHAR 64, nullable)  ← SHA-256 of raw token
  ├── emailVerificationTokenExpiry (TIMESTAMP, nullable) ← 24h TTL
  └── verificationEmailSentAt (TIMESTAMP, nullable)      ← 2 min resend cooldown

Menu
  ├── id (UUID)
  ├── restaurantPublicId  ──────────────── index
  ├── restaurantName
  ├── menuData (JSONB)           ← categories → items tree (portions, extras, sold-out flags)
  ├── menuVersion                ← bumped on every content save; stale saves get 409
  ├── menuTemplate, menuLanguage
  ├── menuSlug, menuSlugReleaseAt ← custom address; held 90 days after a downgrade
  ├── menuDisplayMode, menuPdfUrl
  ├── currency (VARCHAR 8)       ← TRY | USD | EUR | GBP; default TRY
  └── establishedYear

Restaurant
  ├── id (UUID)
  ├── menuId (FK → Menu)
  ├── tableCount, plan
  ├── trialEndsAt, subscriptionEndsAt
  ├── gracePeriodEndsAt, gracePlan ← grace keeps only what this plan had
  ├── tableAssignmentMode, tableOrdering
  ├── approvalThresholdPct, approvalAmountCap, overridePinHash
  ├── businessDayStartHour       ← when a day begins, for venues open past midnight
  ├── dayEndReportEnabled, dayEndReportHour, lastDayEndReportFor
  └── featureFlags (JSONB)       ← per-restaurant plan overrides

Table                            (optimistic lock: version)
  ├── id (UUID)
  ├── restaurantId (FK → Restaurant)
  ├── tableNumber, customName, isOccupied
  ├── orders (JSONB)             ← the bill: lines with UUIDs and a state machine
  ├── paidKitchenOrders (JSONB)  ← paid lines still cooking; read by kitchen screens only
  ├── campaignContext (JSONB)    ← the session's frozen campaign prices
  ├── tokenVersion               ← table QR reprint counter (signed codes)
  ├── orderingDisabled
  ├── waiterCalledAt, billRequestedAt ← a guest's call, until someone takes it
  └── mergedIntoTableId

StaffUser
  ├── restaurantId, username (unique together), displayName
  ├── pinHash, approvalPinHash (managers)
  ├── role, permissions (JSONB overrides), isActive
  ├── failedLoginCount, lockedUntil, mustChangePinAt
  └── archivedDisplayName / archivedUsername / archivedAt ← for the owner's records; reports show a deleted account

StaffAssignedTable
  └── staffUserId, tableId       ← who serves which table in `assigned` mode

Campaign
  ├── restaurantId, name, active, priority
  ├── type, value, rounding       ← percent / amount off / flat price
  ├── scope, schedule, dateRange  ← categories or items; weekday windows; optional bounds
  └── lockPolicy, appliesToAddons ← session lock; whether extras are discounted

OrderAdjustment (append-only)
  ├── restaurantPublicId, tableNumber, sessionId
  ├── itemName, itemPrice, quantity, amount
  ├── type (comp | void | cancel), fromStatus, reason
  ├── staffUserId, actorType, approvedByManagerId, approverType
  └── idempotencyKey

SalesRecord
  ├── restaurantPublicId         ← denormalized for retention independence
  ├── tableNumber, items (JSONB), receiptNumber
  ├── totalAmount, paymentMethod (cash | card | mixed)
  ├── payments (JSONB)           ← each person's share of a mixed split
  ├── kind (sale | refund), refundOfId, reason
  ├── billId                     ← one id for every receipt of a bill
  ├── approvedByManagerId, staffUserId, idempotencyKey
  └── closedAt

MenuAccessLog
  ├── restaurantPublicId
  ├── visitor key, userAgent, referrer ← a pseudonym that changes daily, not an address
  └── accessedAt

AuditLog (immutable — no updates)
  ├── actorId, actorUsername, actorRole
  ├── requestId (UUID, indexed)
  ├── httpMethod, httpPath
  ├── ipAddress, userAgent
  ├── action, resourceType, resourceId
  ├── status (success | failure)
  └── metadata (JSONB)          ← before/after diffs, error context
```

### Data Lifecycle

- **MenuAccessLog** — purged after `LOG_RETENTION_DAYS` (default 90 days) via nightly cron
- **SalesRecord** — kept for five full calendar years, then purged by the nightly cron
- **AuditLog** — append-only; purged after `AUDIT_RETENTION_DAYS` (default 180 days)
- **OrderAdjustment** — never purged; the ledger behind the comp / void / waste reports

---

## Authentication Flow

```
Client                          Server
  │                               │
  ├─ POST /api/users/register ──▶ │
  │  { username, email, password, │  hash password (bcrypt)
  │    restaurantName,            │
  │    termsVersion }             │
  │                               │  generate 256-bit token → SHA-256 hash stored
  │                               │  send verification email (non-blocking)
  │◀── 201 { email } ────────────│
  │                               │
  │  [user clicks link in email]  │
  │                               │
  ├─ GET /api/users/verify-email ▶│
  │  ?token=<raw-hex>             │  hash token → compare with stored hash
  │                               │  set emailVerified=true, clear token
  │◀── 200 OK ───────────────────│
  │                               │
  ├─ POST /api/users/login ──────▶│
  │  { identifier, password }     │  check progressive auth limit
  │  [+ Turnstile token if        │  verify password (bcrypt)
  │    brute-force detected]      │  check emailVerified → 403 if false
  │                               │
  │◀── 200 { accessToken } ───────│
  │    Set-Cookie: refreshToken   │  (HTTP-only, Secure, SameSite=Strict)
  │                               │
  │  ... subsequent requests ...  │
  │                               │
  ├─ GET /api/menu ─────────────▶ │
  │  Authorization: Bearer <jwt>  │  verify JWT signature + expiry
  │                               │  check Redis blacklist
  │◀── 200 { menu } ─────────────│
  │                               │
  │  ... token expires ...        │
  │                               │
  ├─ POST …/refresh-token ──────▶ │
  │  Cookie: refreshToken         │  verify refresh JWT
  │                               │  look the session up in Redis:
  │                               │    traded in a moment ago (other tab)
  │                               │      → the pair the session has now
  │                               │    its successor never used (lost on
  │                               │      the way) → withdraw that, go on
  │                               │    any older one → stolen copy,
  │                               │      force-logout
  │                               │  ROTATE: issue new access + new
  │                               │    refresh cookie, update the record
  │◀── 200 { accessToken } ───────│  Set-Cookie: refreshToken (rotated)
  │                               │
  ├─ POST /api/users/logout ────▶ │
  │  Authorization: Bearer <jwt>  │  blacklist access JTI, end the session
  │                               │  clear refresh cookie
  │◀── 200 OK ───────────────────│
```

> **Rotating sessions.** Refresh tokens are not stored in a DB column — auth is
> the JWT signature plus Redis: one small record per session that names its good
> cookie, a blacklist of revoked access tokens, and a per-person `flogout`
> timestamp. Every renewal rotates the cookie. A used-up cookie that comes back
> is treated as a stolen copy and force-logs-out the account, with a short grace
> window so a multi-tab / reload race isn't punished, and a phone that never
> received the new cookie can renew with the old one. The same model backs the
> staff PIN sessions. `change-password` / `reset-password` move `flogout` on to
> drop every other live session. Realtime (SSE) connections authenticate with a
> separate single-use, short-lived ticket so the access token never enters a URL.

---

## Plan Enforcement

Plan limits are enforced **exclusively server-side** via middleware. The client replicates limits only for UX purposes (showing upgrade prompts before a request fails).

On every menu mutation:
1. `loadPlan` middleware fetches the restaurant's current plan config
2. `requireMenuLimits` validates the incoming payload against plan limits
3. If the save would grow the menu past a limit, the API returns `403 PlanLimitExceeded` with the specific feature, limit, and current count; a menu left over the limit by a downgrade can still be edited and cut down
4. The client shows a specific, actionable error message with a revert option

Feature gates (payment tracking, campaigns, the kitchen display and so on) use the same `requireFeature(flagName)` middleware; the analytics tier has `requireAnalyticsTier`.

**Grace period.** When a plan lapses, `loadPlan` marks the request as in grace and remembers the plan the restaurant had (`gracePlan`). A gate passes during grace only if its route opts in with `{ duringGrace: true }` — the routes that work on what already exists (paying a table, receipts, editing or pausing a campaign, a PDF already uploaded). Routes that create something new (a campaign, a custom address, a PDF upload, AI import, a kitchen account) are gated on the current plan. A new route is therefore plan-gated by default.

**Enforcement** runs lazily on the next request and in the nightly job: it trims tables, categories, items and images to the new plan, resets a locked design, deactivates kitchen accounts when the plan has no kitchen display (before the seat limit is applied), and puts a custom address on a 90-day hold instead of deleting it.

---

## Concurrency

Several screens write to the same table and the same menu during service, so writes are checked against what the writer saw:

| Resource | Mechanism | On conflict |
|----------|-----------|-------------|
| Menu document | `menuVersion` sent as `baseVersion`; every write runs under a row lock and applies to the row's current state | `409 MenuChanged` — the editor puts its edits on top of the newer menu, and asks only when both changed the same category |
| Sold-out flags | Not content: kept from the stored row on a full save, and toggling never moves the version | — |
| Table | Whoever changes a table takes a turn at it: requests for one table wait for each other, those for different tables don't. Behind that an optimistic lock (`version`) | Two waiters at one table are both served, one after the other. A stale list is refused; `409 StaleOrders` for rows already paid or moved |
| Full payment | Client sends the gross total it displayed (`expectedGross`) | `409 BillChanged` — nothing booked, the screen reloads |
| Refunds | Receipt lock, with what is left re-checked inside it | A second refund of the same unit is refused |
| The approval limit of a bill | Measured again under the restaurant's receipt lock before a comp, cancel, discount or refund is written, in one transaction with its ledger row | The one that would pass the limit asks for a manager's PIN |
| A guest's order | Client sends the total its cart showed | `409 PricesChanged` if it would cost more — nothing booked |
| Payments, refunds, comps, cancels, lines moved to another table, waiter appends, guest orders | Idempotency keys; requests with the same key take turns, so a double tap is one action. The key and the first answer are written to PostgreSQL in the transaction of the work itself, so a power cut leaves both or neither, and are kept for seven days | The original result is replayed to both; a key reused for another table is refused. A guest whose order was paid or cancelled before the repeat came is told so and keeps the cart |
| A request whose answer got lost | Sent a second time by itself if it carries a key or only says how things are to be. The same button keeps its key until the table has been read again. A payment is not sent again: the server is asked what became of it | The receipt, or "not recorded"; after that the server refuses this payment, should it still arrive. Of a cart that has changed since, only what is new is added |
| Receipt numbers | Per-restaurant advisory lock held to commit + unique index | — |
| Staff seats | Advisory lock around create and reactivate, the account itself read and written under a row lock | `403` past the plan's seat cap |
| A plan that ran out | Looked at again under a row lock before the nightly job takes it down | One that was renewed in the meantime stays |

---

## Deployment & CI

- **Checks** run with one command in throwaway Linux containers, on the commit rather than the working folder: eslint, `tsc`, the client test suite (Vitest) and a production build; the server test suite (Jest) against real PostgreSQL 16, built to the live database's own structure, and Redis 7; the backup scripts, which take a dump of a database with something in every column, spoil it, put it back and compare every row; and `npm audit` for both trees as a report. The result is reported on the commit.
- **Client and server are held against each other.** A test plays an evening over HTTP and writes every answer down; the type checker compares them with what the client says it is given, so a field that is renamed, dropped or empty on one side stops the release. The rules both sides keep a copy of (prices under campaigns, what a cart comes to, the business day) are asked the same questions, thousands at a time.
- **A load test** plays whole evenings with one command, in containers without a way out: restaurants of 40 tables and ten screens each, guests ordering, waiters, a kitchen, payments whole, shared or by the dish. Its scenarios are a rush, up to fifteen restaurants at once, a whole shift signing in, a restart in the middle of service, and several people at one table in the same instant. A run fails if the books are not right to the last receipt, if anything was left undone, or if a promised time is missed. On one core of a desktop PC, 95 of 100 requests for the tables of a busy restaurant are answered within 100 ms.
- **Merging to `main`** starts the deploy through GitHub Actions, which refuses code whose files haven't passed the checks. The deploy script builds the frontend and the server image before touching anything live, validates the Nginx config, restarts only the API (databases are not recreated), reloads Nginx and health-checks the API, its health endpoint (migrations done, database answering) and the SPA through Nginx; a failure exits non-zero with the last server log lines. The deploy wrapper refuses any commit that isn't on `origin/main`.
- **While the API is replaced** (a few seconds) Nginx, and then the new server until its migrations are through, answers a fixed `503 ServerUpdating`. The app recognises it, says that the system is being updated, watches the health endpoint and goes on where it was: reads, session renewals and changes that carry a key wait for the new server and are sent again, and it knows the key if the old one had carried the change out before it stopped. A change without a key is never repeated by itself.
- **Schema changes** ship as migrations that each run in a transaction of their own, together with the record that they ran, so one lands whole or not at all. A release that carries any takes a fresh, verified database dump first, and stops if it can't.
- **Backups** run nightly (database dump + image archive, owner-only permissions) and are copied off-site; a failed upload fails the job after the local backup is complete, a failed run sends a mail, and a monthly restore test loads a backup into a scratch database and checks what came back.

---

## Audit Logging

Every meaningful server action emits an audit log entry with:

- **Who**: `actorId`, `actorUsername`, `actorRole` (denormalized at write time — survives user deletion)
- **Where**: `requestId` (UUID propagated from ingress to audit record), `httpMethod`, `httpPath`
- **From**: `ipAddress` (real IP after Cloudflare extraction), `userAgent`
- **What**: `action` (dot-notation, e.g. `menu.updated`), `resourceType`, `resourceId`
- **Result**: `status` (success / failure)
- **Context**: `metadata` (JSONB) — before/after diffs for menu saves, settings and staff edits, error codes for failures

The `AuditLog` model is immutable: no `UPDATE` or `DELETE` operations are performed on single entries anywhere in the codebase; whole days leave together when the retention period ends.
