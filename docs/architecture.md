# TRQR — Architecture Overview

## System Architecture

TRQR is a multi-tenant SaaS product — one deployment serves every restaurant, with tenant scoping enforced on every query and stored file — deployed as a set of Docker containers behind Cloudflare and Nginx.

```
Internet
  │
  ▼
Cloudflare (CDN, DDoS protection, Turnstile CAPTCHA)
  │
  ▼
Nginx (TLS termination, reverse proxy)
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
- **dnd-kit** powers the menu editor's drag-and-drop for category and item reordering.
- **jsPDF + html2canvas** power the print export feature — the selected QR tabletop template is rendered to canvas and exported as a PDF.
- **Menu designs are data plus a component each.** A single options list (id, i18n name and description keys, accent colour) drives the Menu Designer, the print menu and the SEO example pages, so every design is named in both languages from one place; which designs a plan includes comes from the shared plan config the server enforces. Shared behaviour (search, badges, item sheet, header carousel, ordering controls) lives in one layer that every design consumes.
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
  ├─ express.json(16kb)      – Parse JSON body; tight global limit
  ├─ cookieParser            – Parse HTTP-only cookies (refresh token)
  ├─ hpp                     – HTTP Parameter Pollution protection
  ├─ xssSanitize             – Recursive XSS sanitization on body / query / params
  ├─ cors                    – Whitelist-based origin validation
  ├─ globalApiLimiter        – 600 req / 15 min rate limit across all /api routes
  │                            (Redis store, in-memory fallback during an outage)
  │
  └─ Route-specific middleware
       ├─ authenticateToken          – Verify JWT; check Redis token blacklist
       ├─ loadPlan                   – Attach restaurant plan config + grace state to req
       ├─ requireFeature             – Gate access by plan feature flag; passes during
       │                               grace only for routes that opt in
       ├─ requireMenuLimits          – Validate menu mutations against plan limits
       ├─ requireAdmin               – Role check (user.role === 'admin')
       ├─ verificationResendLimiter  – 5 resend requests / hour / IP
       └─ validate(schema)           – Zod schema validation
```

### Domain Controllers

| Controller | Responsibility |
|------------|---------------|
| `userController` | Register (atomic User+Menu+Restaurant), login, rotating token refresh + reuse detection, logout, password reset/change (with session flogout), email verification (verify / resend / change pre-verification) |
| `menuCrudController` | Menu read/write with before/after diff audit logging; item/category availability ("86") |
| `menuQrController` | QR code generation, template management, print export |
| `menuMetaController` | Restaurant name, language, currency, established year; sale recording (server-validated totals + idempotency) |
| `menuImageController` | Menu item image upload and removal |
| `menuHeroImageController` | Header carousel photos: upload, reorder, remove |
| `menuPdfController` | PDF menu upload and display-mode switch |
| `menuImportController` | AI menu import: upload, provider adapter, schema-validated draft, quota |
| `campaignController` | Campaign CRUD with scope pruning against the live menu |
| `publicOrderController` | Guest table ordering: signed table codes, server-side pricing, order status |
| `seoController` | Sitemap of public menus |
| `statsController` | Analytics aggregations (views, revenue, top items, hourly) on the Istanbul business day |
| `salesController` | Receipt list/detail + day-summary report (revenue, cash/card, comp/void/waste) |
| `tableController` | Table CRUD, order accumulation, status-safe merge/transfer, atomic `pay`, comp/void adjustments, order state-machine transitions |
| `staffAuthController` / `staffManagementController` | Staff PIN login (rotating refresh + grace window), owner-managed staff accounts, roles & permission overrides |
| `kitchenController` | KDS ticket rendering → ESC/POS thermal printer bytes (paid lines included, cancelled and voided lines left out); plan-gated to Pro |
| `realtimeController` | Server-Sent Events stream + single-use stream-ticket issuance |
| `restaurantController` | Restaurant settings, feature flags, approval threshold, override PIN, custom menu address |
| `adminController` | Platform admin: user/restaurant management, audit log queries |

---

## Database

**PostgreSQL 16** via Sequelize 6 ORM.

### Core Models

```
User
  ├── id (UUID)
  ├── username, email, passwordHash
  ├── role (user | admin)
  ├── onboardingState, lastLoginAt
  ├── emailVerified (BOOLEAN, default false)
  ├── emailVerifiedAt (TIMESTAMP, nullable)
  ├── emailVerificationTokenHash (VARCHAR 64, nullable)  ← SHA-256 of raw token
  ├── emailVerificationTokenExpiry (TIMESTAMP, nullable) ← 24h TTL
  └── verificationEmailSentAt (TIMESTAMP, nullable)      ← 60s resend cooldown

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
  ├── approvalThresholdPct, overridePinHash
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
  └── mergedIntoTableId

StaffUser
  ├── restaurantId, username (unique together), displayName
  ├── pinHash, approvalPinHash, passwordHash (managers)
  ├── role, permissions (JSONB overrides), isActive
  ├── failedLoginCount, lockedUntil, mustChangePinAt
  └── archivedDisplayName / archivedUsername / archivedAt ← reports keep a name after delete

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
  ├── tableNumber, items (JSONB)
  ├── totalAmount, paymentMethod
  └── closedAt

MenuAccessLog
  ├── restaurantPublicId
  ├── ipAddress, userAgent, referrer
  └── accessedAt

AuditLog (immutable — no updates ever)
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
- **SalesRecord** — purged after `SALES_RETENTION_DAYS` (default 365 days) via nightly cron
- **AuditLog** — never purged; append-only

---

## Authentication Flow

```
Client                          Server
  │                               │
  ├─ POST /api/users/register ──▶ │
  │  { username, email, password }│  hash password (bcrypt)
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
  │  { email, password }          │
  │  [+ Turnstile token if        │  verify password (bcrypt)
  │    brute-force detected]      │  check emailVerified → 403 if false
  │                               │  check progressive auth limit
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
  ├─ POST /api/users/refresh ───▶ │
  │  Cookie: refreshToken         │  verify refresh JWT
  │                               │  reuse check: consumed JTI? → grace-window
  │                               │    replay, else force-logout (stolen cookie)
  │                               │  ROTATE: issue new access + new refresh
  │                               │    cookie, blacklist the consumed JTI
  │◀── 200 { accessToken } ───────│  Set-Cookie: refreshToken (rotated)
  │                               │
  ├─ POST /api/users/logout ────▶ │
  │  Authorization: Bearer <jwt>  │  blacklist access + refresh JTI
  │                               │  clear refresh cookie
  │◀── 200 OK ───────────────────│
```

> **Rotating, stateless sessions.** Refresh tokens are not stored in a DB
> column — auth is the JWT signature plus Redis revocation (blacklisted JTIs +
> a per-user `flogout` timestamp). Every `/refresh` rotates the cookie and
> records the consumed JTI; a replay of an already-consumed token is treated as
> a stolen-cookie signal and force-logs-out the account, with a short grace
> window so a multi-tab / reload race isn't punished. The same model backs the
> staff PIN sessions. `change-password` / `reset-password` bump `flogout` to
> drop every other live session. Realtime (SSE) connections authenticate with a
> separate single-use, short-lived ticket so the access token never enters a URL.

---

## Plan Enforcement

Plan limits are enforced **exclusively server-side** via middleware. The client replicates limits only for UX purposes (showing upgrade prompts before a request fails).

On every menu mutation:
1. `loadPlan` middleware fetches the restaurant's current plan config
2. `requireMenuLimits` validates the incoming payload against plan limits
3. If a limit is exceeded, the API returns `403 PlanLimitExceeded` with the specific feature, limit, and current count
4. The client shows a specific, actionable error message with a revert option

Feature gates (payment tracking, campaigns, the kitchen display, analytics tier and so on) use the same `requireFeature(flagName)` middleware.

**Grace period.** When a plan lapses, `loadPlan` marks the request as in grace and remembers the plan the restaurant had (`gracePlan`). A gate passes during grace only if its route opts in with `{ duringGrace: true }` — the routes that work on what already exists (paying a table, receipts, editing or pausing a campaign, a PDF already uploaded). Routes that create something new (a campaign, a custom address, a PDF upload, AI import, a kitchen account) are gated on the current plan. A new route is therefore plan-gated by default.

**Enforcement** runs lazily on the next request and in the nightly job: it trims tables, categories, items and images to the new plan, resets a locked design, deactivates kitchen accounts when the plan has no kitchen display (before the seat limit is applied), and puts a custom address on a 90-day hold instead of deleting it.

---

## Concurrency

Several screens write to the same table and the same menu during service, so writes are checked against what the writer saw:

| Resource | Mechanism | On conflict |
|----------|-----------|-------------|
| Menu document | `menuVersion` sent as `baseVersion`; every write runs under a row lock and applies to the row's current state | `409 MenuChanged` — the editor stops saving and offers a reload |
| Sold-out flags | Not content: kept from the stored row on a full save, and toggling never moves the version | — |
| Table | Sequelize optimistic lock (`version`); saves of one table are serialised and rebuilt on the latest copy, retried once | Stale list refused; `409 StaleOrders` for rows already paid or moved |
| Full payment | Client sends the gross total it displayed (`expectedGross`) | `409 BillChanged` — nothing booked, the screen reloads |
| Payments, comps, waiter appends | Idempotency keys | The original result is replayed; a key reused for another table is refused |
| Receipt numbers | Per-restaurant advisory lock held to commit + unique index | — |
| Staff seats | Advisory lock around create and reactivate | `403` past the plan's seat cap |

---

## Deployment & CI

- **Pull requests** run GitHub Actions: eslint, `tsc`, the client test suite (Vitest) and a production build; the server test suite (Jest) against real PostgreSQL 16 and Redis 7 service containers; and `npm audit` for both trees as a report.
- **Merging to `main`** deploys only after those checks pass. The deploy script builds both images before touching anything live, validates the Nginx config, restarts only the API (databases are not recreated), reloads Nginx and health-checks the API, the SPA and the sitemap through Nginx; a failure exits non-zero with the last server log lines. The deploy wrapper refuses any commit that isn't on `origin/main`.
- **Schema changes** ship as idempotent migrations that check the current schema before altering it.
- **Backups** run nightly (database dump + image archive, owner-only permissions) and are copied off-site; a failed upload fails the job after the local backup is complete.

---

## Audit Logging

Every meaningful server action emits an audit log entry with:

- **Who**: `actorId`, `actorUsername`, `actorRole` (denormalized at write time — survives user deletion)
- **Where**: `requestId` (UUID propagated from ingress to audit record), `httpMethod`, `httpPath`
- **From**: `ipAddress` (real IP after Cloudflare extraction), `userAgent`
- **What**: `action` (dot-notation, e.g. `menu.updated`), `resourceType`, `resourceId`
- **Result**: `status` (success / failure)
- **Context**: `metadata` (JSONB) — before/after diffs for mutations, error codes for failures

The `AuditLog` model is immutable: no `UPDATE` or `DELETE` operations are performed on it anywhere in the codebase.
