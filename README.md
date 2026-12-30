<div align="center">

<img src="assets/branding/logo.png" alt="TRQR Logo" width="200" />

### Restaurant Management System with Digital QR Menus

**Menu management, table tracking, payments, and analytics — all in one dashboard.**

[![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](https://trqr.net)
[![Stack](https://img.shields.io/badge/stack-React%2019%20%2B%20Node.js%2022%20%2B%20PostgreSQL-blue?style=flat-square)](#tech-stack)
[![i18n](https://img.shields.io/badge/languages-TR%20%2F%20EN-orange?style=flat-square)](#internationalization)
[![License](https://img.shields.io/badge/source-private-lightgrey?style=flat-square)](#source-code)

---

[Live Demo](#demo) · [Features](#features) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [Plans](#subscription-plans) · [Screenshots](#screenshots)

</div>

---

## Overview

TRQR is a full-stack SaaS platform for restaurant management. At its core is a QR-based digital menu system — guests scan the table QR code, browse the menu instantly on their phone, and place orders with no app download required.

But TRQR goes well beyond menus. Restaurant owners get a complete operational dashboard: manage tables and live orders, follow the kitchen and the floor from their own screen, track payments with split-bill support, monitor revenue and traffic analytics, pick one of nine menu designs and print matching QR tabletop cards, and run the whole system in Turkish or English — all in real time from a single interface. Waiters get a phone app, the kitchen gets a tablet display with thermal printing, and guests can order from their table.

Built with a strong emphasis on production security, plan-based access control, and a clean, fast user experience.

---

## Features

### For Restaurant Owners

| Feature | Description |
|---------|-------------|
| **Menu Builder** | Drag-and-drop order for categories and items, and an item editor. Add names, prices, descriptions, and photos. The price field accepts both Turkish and English number formats (decimal comma or dot, thousands grouping) and echoes the parsed amount back live, so "2.500" is never silently stored as ₺2.50. Toggle a single item — or a whole category — to "out of stock" ("86") instantly; unavailable items are greyed out on the public menu and blocked from new orders. The editor always says whether the last change is saved, and retries on its own when the connection drops. Every save carries the menu version it was loaded from: when the menu was changed elsewhere meanwhile (a second tab, a phone left open), edits to different categories are put together, and only a category changed in both places stops and asks. Sold-out flags set by staff during service survive the owner's full saves. |
| **AI Menu Import** *(Starter and above)* | Getting a menu into the system is the biggest friction at signup, so it can be done from a photo. Upload up to 10 photos of a printed menu — or a single PDF — and a vision model returns a structured draft: categories, item names, descriptions and prices. Nothing is written until the owner reviews it. The provider is behind an adapter (`AI_PROVIDER` / `AI_MODEL` are env vars, no SDK dependency), and the model's answer is **never trusted**: every response is validated against a Zod schema server-side, with one automatic repair retry that feeds the concrete validation errors back to the model. Turkish price formats are the hard part and are handled explicitly — `1.250,00 TL` becomes `1250`, never `1.25`. Rows the model cannot read are **skipped and reported**, never guessed, and the review step leads with that list. Spend is capped by plan gate, per-actor rate limit, and a per-restaurant daily quota on the Istanbul business day; an attempt that fails is refunded, an answer that found no menu counts. Uploaded images are analysis input only and are never stored. |
| **Guest Menu Experience** | The customer-facing menu is built for someone standing at a table with a phone. **Search** appears on menus past 12 items and folds Turkish letters both ways — a guest typing "cig kofte" finds "Çiğ Köfte", and "ispanak" matches an item written "ISPANAK" — matching on name, description, English translation or category, in any word order. **Dietary badges** (vegan, vegetarian, gluten-free, lactose-free, contains-nuts, three spice levels) render on the row and in a tap-to-open **item detail sheet** with the whole photo, description and price. A **TR/EN switch** appears once the menu has any English text (dishes, categories, portions and extras can all carry an English name) and is remembered per restaurant on that phone. Photos are resized on upload and lists load a small copy, and a tap or a letter redraws only what it changes, so a long menu stays quick on an old phone. All of it works on every plan, Free included, and across all nine designs. |
| **Menu Design** | Dedicated Menu Designer page with a live phone preview (separate from Restaurant Settings). **Nine designs**, each with its own typography, colour and layout rather than a recoloured base: a bistro carte, a plain page, an architect's index, kraft paper, a newspaper front page, a tasting card, an evening menu, a bound book and an Iznik-tile menu. Each has a matching QR tabletop card and print layout, long restaurant names are measured to fit the phone width, and access is gated by plan tier. See [Menu Templates](#menu-templates). |
| **QR Code & Tabletop Designer** | Unique QR code per restaurant with a built-in tabletop card designer. Preview all templates live, customise the card message, and export as PDF in A5, A6, or Square format. When a custom menu URL is set, the QR code encodes the slug URL; falling back to the UUID-based public URL otherwise. |
| **Custom Menu URL** | Pro and Enterprise restaurants can define a short, memorable slug for their public menu (e.g., `trqr.net/menu/yildiz-restoran`). Real-time availability checking with debounce. If the plan falls below Pro, the address is **held for 90 days** rather than deleted: printed QR codes keep working, no other restaurant can claim it, and upgrading within that window brings it back. |
| **Print Menu** | Print the full menu, dish photos included, or save it as a PDF from the print dialog. Choose template and paper size (A3, A4 or A5); the preview renders live in the browser. |
| **PDF Menu** *(Pro and Enterprise)* | Upload a PDF and serve it on the public menu link instead of the interactive templates — ideal for restaurants that already have a professionally designed menu. Guests get a mobile-friendly viewer that renders the PDF page-by-page to a canvas as they scroll (so a long menu never freezes a low-RAM phone and the first page shows immediately), with a "page N / total" indicator and an open-in-new-tab escape hatch. Switching between interactive and PDF mode is an explicit save, and the public view automatically falls back to the interactive menu if the plan drops below Pro. |
| **Table Management** | Configure table count, assign custom names (e.g., "Garden", "VIP 1"), track per-table orders, merge tables, transfer a whole table or move individual items between tables, and close bills. Order state survives a merge/transfer (a pending item never silently becomes "served"). |
| **Staff & Kitchen System** | Owner-managed staff accounts with 6-digit PIN login (waiter / kitchen / cashier / manager roles, plus per-user permission overrides). A mobile waiter app for taking orders and collecting payment at the table from the **Starter** plan; a live Kitchen Display System (KDS) with thermal ticket printing and kitchen accounts from **Pro**. Staff seat count scales with the tier, and reactivating an account takes a seat just like creating one. |
| **Kitchen Page** *(Pro and Enterprise)* | The owner can follow the kitchen from the dashboard without a kitchen login: live tickets with timers that turn amber at 15 minutes and red at 25, a ready-to-serve list sorted by how long each plate has waited, stat tiles (active tickets, items preparing and ready, oldest ticket) and today's prep times. The page never prints, so the kitchen tablet doesn't double-print. With no kitchen account yet, it shows a setup card that links to Staff. |
| **Service Page** *(Pro and Enterprise)* | For owners who run the floor from one screen: guest orders waiting for approval and plates the kitchen has called ready, table by table. Approve or reject per line or per table, mark a plate served, or serve a whole table at once. Every action shows on screen the moment it's pressed and rolls back if the server refuses it, and tables keep their order (by number) while plates are served, so nothing jumps under the owner's finger. With the panel's sound turned on, a call, an order to approve or a ready plate is heard and shown on whichever page is open. |
| **Live Counts in the Menu** *(Pro and Enterprise)* | Whichever page is open, Kitchen and Service carry a number in the dashboard's side menu: tickets being cooked, and tables that are calling, waiting for approval or have plates ready. A guest calls the waiter and the number goes up; a waiter takes the call and it goes down. One realtime stream feeds the whole dashboard. |
| **Payment Tracking** | Record full payments, equal splits, or per-item payments. Cash and card are two buttons carrying the amount, with nothing picked in advance; in an equal split each person can pay their own way, to the kuruş, and it stays one receipt. A payment booked under the wrong method can be corrected, and every correction is logged. Apply percentage discounts at checkout; all transactions stored with full line-item detail. Payments are **atomic** — the sale record and the table update commit in a single transaction, totals are recomputed server-side (the client total is never trusted), and each pay action carries an idempotency key so a dropped network response can't double-charge. When no answer comes back at all, nobody is asked to pay again: the screen asks the server what became of that payment and ends in the receipt or in "not recorded", which is final. A full payment also sends the total that was on screen: if the bill changed in the meantime (another waiter added a round), the server books nothing and the screen reloads the bill. Paying for a dish that is still cooking doesn't pull it off the kitchen screen. Receipts are numbered uniquely per restaurant per day. |
| **Refunds** | Owners give back a whole receipt or single lines of it. A refund is a receipt of its own that points at the original, so the original never changes; the amount follows the discount it was sold with, revenue is reduced on the day the money goes back, and one line can't be refunded twice. In the staff app, a plate that was paid for but is still cooking can be stopped and refunded in one step; when that receipt's business day has already ended, it takes a manager's PIN. |
| **Order from the Table (QR)** *(Pro and Enterprise)* | Guests scan their table's own QR and order from the menu; payment stays at the register. Off by default; an **approve mode** (default) holds every guest order for one-tap waiter approval — it reaches neither the kitchen nor the bill until accepted — while auto mode sends straight to the kitchen. Table QRs are **signed credentials** (HMAC over table id + a reprint counter): reprinting from the dashboard instantly kills every previously printed code. Prices are always resolved server-side through the same campaign-aware engine as waiter orders; if they moved since the guest opened the cart (a happy hour that just ended), the order is not billed at the higher price: the cart shows the new total and asks again. In auto mode the first order of a visit passes a quiet robot check, and an order that can't is held for a waiter rather than refused. Includes a per-table on/off switch, an A4 print sheet of every table QR plus single-table reprints, and layered rate limits, the strict ones keyed on the signed code rather than anything the caller picks. The guest side is built to be corrected and trusted: tapping a cart line reopens its portion and extras, removing offers an undo, and the server's own account of what it accepted — items, total, and whether a waiter still has to approve it — is shown and kept across reloads. A cart sent again after a lost answer stays the same order, even with a dish added since: only what is new is booked. |
| **Call the Waiter / Ask for the Bill** *(Pro and Enterprise)* | The same table menu has a button for the two things a guest otherwise waves for. The call buzzes on the waiters' phones with an "On my way" button and shows on the table's card, on the owner's Service page and as a count in the menus; once someone takes it, the guest reads that the waiter is coming. The cashier sees tables asking for the bill first. Repeats are spaced out, and paying or closing the table clears its calls. |
| **Campaigns & Happy Hour** *(Pro and Enterprise)* | Scheduled, scoped discounts that apply themselves. Define a percentage off, a fixed amount off, or a flat price; scope it to the whole menu, selected categories or selected items; schedule it by weekday and time window (overnight windows like 22:00–02:00 wrap correctly and belong to the day they started); optionally bound it by calendar dates. The public menu shows a "-%20" discount badge and the live discounted price (kuruş-exact) next to the struck-through base price — and the menu editor shows the same live price on each item row — while the order path bills it automatically — with a **session lock**: a table that opens during happy hour keeps its discount for the whole sitting, even after the window closes. At most one campaign applies per line (the most advantageous price wins — a campaign can never make an item *more* expensive), the discounted price flows into the receipt with its campaign provenance, and day-end reporting shows exactly how much each day's campaigns gave away, separate from manual discounts. |
| **Menu Header Carousel** *(Pro and Enterprise)* | A swipeable strip of photos at the very top of the public menu — campaign posters, the room, the dish of the day — working across all nine designs, each passing its own accent so the controls look native. It advances on its own but pauses on hover, while the guest drags, and whenever the tab is hidden, and honours `prefers-reduced-motion` by dropping the motion while keeping arrows and dots usable. A single photo becomes a fixed banner; with none uploaded every template renders exactly as before. Owners upload, reorder and remove from the Menu Designer, and choose how long each photo stays (3 to 20 seconds). Photos are validated by their actual bytes, capped per plan, and the internal storage path is never exposed on the public menu. |
| **Portion-Priced Items** | One menu item can carry several priced portions — Yarım/Tam, Küçük/Orta/Büyük — instead of needing a separate item per size, which duplicated the photo and description and burned the per-category item limit twice for one dish. The menu shows a "from" price and the guest picks a portion when they order; waiters and the dashboard pick the same way. A portion can sell out on its own while its siblings keep selling, campaigns discount each portion on its own price, and the receipt records which portion was sold. Ordering a portioned item always requires naming a portion: the server refuses rather than defaulting, because putting the wrong size on a bill is silent. Available on every plan. |
| **Extras & Options** | Choices a guest adds to a line — "+extra cheese ₺15", "no onions", "extra sauce" — grouped, each with its own price difference, and each able to sell out on its own. A guest picks them in the same sheet as the portion, with the line total updating as they choose; waiters and the dashboard pick from chips. Ordering an extra the menu can't honour is refused rather than dropped, because dropping one under-charges while the kitchen still makes it. A campaign discounts the dish by default and reaches the extras only when that campaign says so — halving a ₺15 cheese the kitchen still buys is a margin loss nobody agreed to. Available on every plan. |
| **Comp & Void** | Take an individual line — even an already-served dish — off the bill as a **comp** (complimentary, e.g. a quality complaint) or a **void/return** (wrong item), quantity-aware and with a mandatory reason. Removed lines stay visible on the bill (struck through) for transparency but are never charged. Gated by the discount permission, and by the bill's approval limit (next row). Every adjustment is idempotent and lands in an append-only ledger that records who approved it. |
| **One Approval Limit per Bill** | Comps, voids, dishes cancelled while cooking, discounts and refunds all count against **one** limit per bill: a percentage (default 5%) and, if the owner sets one, an amount in lira. The limit follows the bill through splits, merges and transfers. Past it, a non-manager needs a **manager's PIN** (a manager taps in, or an owner-set restaurant override PIN); the PIN field appears while the amount is being entered, one PIN approves one action, and guesses are locked out. |
| **Receipt History** | Every completed payment stored as a numbered receipt (`YYYYMMDD-NNNN`). Filter by date/payment method, view itemised details, export individual receipts as PDF. |
| **Sales Export** *(Pro and Enterprise)* | Download a date range as Excel (one sheet of receipts, one of lines) or CSV: real dates and numbers, a frozen header with filters, refunds, discounts, cash and card parts, staff member and manager approval. Each receipt's lines add up to its total. |
| **Day Summary Report** | Aggregate report for any calendar date: orders, revenue, cash/card split, avg order value, discounts, **comps / voids / food-waste totals**, lines removed before payment, top items, and top adjustments by value. What was done with a manager's PIN is listed at the top, one by one: who did it, who approved it, why and for how much, with filters. A restaurant open past midnight sets the hour its day starts, and the night counts as one day. Exportable as PDF. |
| **Day-End Report Email** *(Pro and Enterprise)* | Opt-in daily email of the day-end summary — revenue, receipts, cash/card, comps/voids, top 5 products and the actions a manager's PIN approved — sent automatically after each business day closes, at an owner-chosen hour. A self-healing hourly job derives the target day and "already sent?" from state (so a missed day is sent at the next chance, and double-ticks never double-send); days with no sales, refunds, comps or voids are skipped, so inactive accounts aren't mailed. Shares one aggregation service with the on-screen Day Summary, so the numbers match exactly. |
| **Analytics Dashboard** | Five tabs — Overview, Sales, Staff, Kitchen and Comp / Void — covering menu views, revenue and orders, top-selling items, hourly traffic, staff and kitchen performance, and adjustments. Date range filtering (Today / Last 7 Days / Last 30 Days / a range of your own, up to a year) on the restaurant's business day; the depth of each tab follows the plan's analytics tier. Days older than the logs behind a chart are drawn as gaps with a note, never as zeros. |
| **Subscription Management** | Live plan status, trial countdown and grace period warnings in the dashboard; a plan change is requested with a prefilled e-mail. |
| **Help Center** | In-dashboard articles for every page — kitchen setup, the Service page, staff PINs, split bills, why a stale menu save is refused — in Turkish and English. |
| **Onboarding Wizard** | Step-by-step setup checklist for new restaurants: restaurant details, first category, menu items, design (paid plans), QR code. It can be closed or skipped at any time. |
| **Multi-Currency** | Set the display currency (TRY ₺, USD $, EUR €, GBP £) from Restaurant Settings. Currency symbol updates everywhere: table management, payment steps, receipts, analytics, print export, and the live public menu. |
| **Bilingual UI** | Full Turkish and English support throughout the entire dashboard, public menu, and email flows. |

### For Guests

- Instant menu access by scanning the table QR code — no app install
- Clean, responsive menu display on any device
- Category-based navigation with item photos, prices, and descriptions
- Template-matched visual design consistent with the restaurant's brand, in any of nine designs
- Search that folds Turkish letters, dietary badges, an item detail sheet and a TR/EN switch
- Ordering from the table's own QR on Pro restaurants: pick a portion and extras, review the cart, and follow the order's status; a cart saved before a menu change is checked against the menu on load and drops dishes that no longer exist
- Calling the waiter or asking for the bill from the same menu, with an answer on screen when someone is on the way
- "Powered by TRQR" watermark shown on menus from Free and Starter plans; automatically removed for Pro and Enterprise restaurants

### For Staff (Waiters & Kitchen)

- **PIN login** at `/staff/login` — staff sign in with the restaurant's menu slug (or ID) + username + 6-digit PIN, independently of the owner account, on shared phones and tablets; a device remembers the usernames that last signed in on it, so a waiter taps a name and types only the PIN
- **Waiter app** (mobile-first) — table grid with live occupancy and an "awaiting payment" state, add a dish with one tap, change an unsent line with − and +, add per-item notes, send to kitchen, mark items served, collect payment (full / equal split / per-item, with discounts) and hand over the receipt as a PDF; when an order is refused, the cart says why and keeps the rest
- **Comp / Void at the table** — pull an individual line (including a served dish) off the bill as a comp or a void/return with a reason, right from the table detail screen; gated by permission, and anything past the bill's approval limit prompts for a manager PIN inline
- **Calls from tables** — a guest calling the waiter or asking for the bill is announced on any tab, with an "On my way" button; the table's card shows it until someone takes it, and it is announced again when nobody goes
- **Alerts set on each device** — a sound of its own for each event, normal, loud or off, vibration, and which kind stays silent; after a locked phone wakes, one line says what was missed
- **Notifications while the phone is locked** — turned on per device, for waiters, cashiers, managers and the kitchen; when a colleague takes the call, the notification says so quietly
- **Kitchen Display System (KDS)** (tablet, Pro) — live order tickets, one card per send, with elapsed timers, mark a whole ticket ready in one tap (with a few seconds to undo it), sounds for new tickets and cancelled dishes (off, normal or loud), and auto-print to a WebUSB thermal printer. A ticket cancelled while cooking stays up as "stop" until a cook has seen it. A dish that was paid for while still cooking stays on its ticket with a plain "Paid" caption until it is served, and one given on the house is still made and brought. The print queue is built so that every ticket comes out once and none gets lost: what waits for paper, a cable or the connection comes out by itself in the order it was sent, only one window prints at a time, the screen says what is wrong, and a ticket the printer won't take is set aside instead of holding up the others. Tickets are made for 58 or 80 mm paper, with the table and the dishes in large letters and the name of who sent them. For a cook who works from the paper on the rail, a dish cancelled while it is being made has a paper of its own: it looks nothing like an order, names the ticket it is about and what is left of the dish, and only comes out where that ticket did
- **Offline-aware** — a persistent banner appears across the waiter and kitchen apps the moment the connection drops, so staff know it's the network, not the app; a failed request surfaces a clear "connection lost" message instead of failing silently. What is safe to repeat goes again by itself, and where nobody can know whether a request arrived the screen says exactly that, instead of "failed". If only the live stream drops, screens keep refreshing on a timer and say so
- **Open Orders** view — preparing and ready items grouped by table, with a buzz + toast the moment the kitchen marks something ready; "Served" and "Serve all" ask once, act at once and roll back if the server refuses, and tables stay in a stable order while plates go out
- **Day-end report** — managers and cashiers can pull a shift/day summary (orders, revenue, cash/card split) from the staff app, scoped to their restaurant and computed on its business day
- **Stock** — managers mark dishes sold out from their phone during service; the flag never conflicts with the owner editing the menu at the same time
- **Role- and permission-based** — every action gated by the staff member's effective permissions; assigned-table mode scopes a waiter to their own tables
- **Bilingual** — Turkish / English switch right in the staff login, waiter, and kitchen app bars

### For Platform Admins

- Full restaurant and user management
- Per-restaurant plan overrides and switches for single features
- Immutable audit log with actor, IP and HTTP context, and a before/after diff for menu saves, settings and staff edits
- Platform-wide analytics overview

---

## Screenshots

*Taken from a demo restaurant on the current build (December 2026).*

### Dashboard

| Menu Builder | Analytics |
|---|---|
| ![Menu Builder](assets/screenshots/dashboard-menu-builder.png) | ![Analytics](assets/screenshots/dashboard-analytics.png) |

| QR Code & Tabletop | Menu Designer |
|---|---|
| ![QR Code](assets/screenshots/qr-designer.png) | ![Menu Designer](assets/screenshots/dashboard-menu-designer.png) |

| Table Management | Restaurant Settings |
|---|---|
| ![Tables](assets/screenshots/dashboard-tables.png) | ![Restaurant Settings](assets/screenshots/dashboard-restaurant.png) |

| Kitchen | Service |
|---|---|
| ![Kitchen](assets/screenshots/dashboard-kitchen.png) | ![Service](assets/screenshots/dashboard-service.png) |

| Receipts & Export | Day Summary, with what a manager's PIN approved |
|---|---|
| ![Receipts](assets/screenshots/dashboard-receipts.png) | ![Day Summary](assets/screenshots/dashboard-day-summary.png) |

| Campaigns | Staff |
|---|---|
| ![Campaigns](assets/screenshots/dashboard-campaigns.png) | ![Staff](assets/screenshots/dashboard-staff.png) |

| Print Menu | A table calls while the owner reads the statistics |
|---|---|
| ![Print Menu](assets/screenshots/dashboard-print-export.png) | ![Alert in the panel](assets/screenshots/dashboard-alerts.png) |

### Public Menu — 9 Designs

| Bistro *(Free)* | Plain *(Free)* | Index *(Starter)* |
|---|---|---|
| ![Bistro](assets/screenshots/menu-classic.jpg) | ![Plain](assets/screenshots/menu-minimal.jpg) | ![Index](assets/screenshots/menu-modern.jpg) |

| Hearth *(Starter)* | Gazette *(Starter)* | Tasting *(Pro)* |
|---|---|---|
| ![Hearth](assets/screenshots/menu-rustic.jpg) | ![Gazette](assets/screenshots/menu-gazette.jpg) | ![Tasting](assets/screenshots/menu-elegant.jpg) |

| Night *(Pro)* | Book *(Pro)* | Tile *(Pro)* |
|---|---|---|
| ![Night](assets/screenshots/menu-neon.jpg) | ![Book](assets/screenshots/menu-book.jpg) | ![Tile](assets/screenshots/menu-tile.jpg) |

### Order from the Table

| Menu with order buttons | Cart |
|---|---|
| ![Guest ordering](assets/screenshots/guest-order-menu.jpg) | ![Guest cart](assets/screenshots/guest-order-cart.jpg) |

### On the Phone — Owner & Waiter

| Owner Dashboard | Staff PIN Login | Waiter Tables |
|---|---|---|
| ![Mobile Dashboard](assets/screenshots/mobile-dashboard.png) | ![Staff Login](assets/screenshots/staff-login.png) | ![Waiter Tables](assets/screenshots/waiter-tables.png) |

| Open Orders | Table Detail | Collect Payment | Equal Split |
|---|---|---|---|
| ![Open Orders](assets/screenshots/waiter-orders.png) | ![Table Detail](assets/screenshots/waiter-table.png) | ![Collect Payment](assets/screenshots/waiter-payment.png) | ![Equal Split](assets/screenshots/waiter-split.png) |

### Kitchen Display (KDS)

![Kitchen Display](assets/screenshots/kitchen-display.png)

| What comes out of its printer, drawn from the bytes the server sends: a trial ticket, an order on both paper widths, and a cancellation |
|---|
| ![Kitchen ticket](assets/screenshots/kitchen-ticket.png) |

### Marketing Pages

| Landing Page | Pricing |
|---|---|
| ![Landing Page](assets/screenshots/landing-hero.png) | ![Pricing](assets/screenshots/landing-pricing.png) |

### Authentication

| Login & Sign Up |
|---|
| ![Login](assets/screenshots/auth-login.png) |

---

## Tech Stack

### Frontend

| Layer | Technology |
|-------|-----------|
| Framework | React 19 + TypeScript 5.8 |
| Build Tool | Vite 6 |
| UI Components | Material UI (MUI) 7 |
| Styling | Emotion (CSS-in-JS) |
| Routing | React Router 7 |
| Animations | Framer Motion 12 |
| Drag & Drop | dnd-kit |
| i18n | i18next + react-i18next |
| PDF Export | jsPDF + html2canvas |
| PDF Viewer | pdf.js |
| SEO | React Helmet Async |
| CAPTCHA | Cloudflare Turnstile |
| HTTP Client | Axios |
| Testing | Vitest + Testing Library; playwright-core for whole evenings in a real browser: a guest, a waiter, the kitchen, the till and an owner work with the production build at the same time |

### Backend

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js 22 |
| Framework | Express 5 |
| Database | PostgreSQL 16 |
| ORM | Sequelize 6 |
| Caching / Token Blacklist | Redis (ioredis) |
| Authentication | JWT + HTTP-only refresh tokens |
| Validation | Zod 4 |
| File Uploads | Multer 2 |
| Image Processing | sharp (upright, metadata stripped, WebP, small copies) |
| Logging | Pino (structured JSON logs) |
| Scheduled Jobs | node-cron |
| Notifications | Web Push (VAPID), encrypted on `node:crypto` |
| Password Hashing | bcryptjs |
| Testing | Jest 30 + Supertest, much of it on the assembled server with a database that has the live one's structure; the client's types held against the server's real answers; a load test that plays whole evenings |

### Infrastructure

| Layer | Technology |
|-------|-----------|
| Containerization | Docker + Docker Compose |
| Reverse Proxy | Nginx |
| CDN / DDoS Protection | Cloudflare |
| Hosting | Self-hosted Docker host behind Cloudflare; the API container runs as a non-root user with all Linux capabilities dropped |
| CI / CD | One command checks a commit in throwaway containers: lint, type check, client and server test suites (server tests against real PostgreSQL and Redis), a production build, a backup taken and put back, and at the end people at work with the finished site in a real browser, and reports the result on the commit. Merging to `main` deploys through GitHub Actions, which refuses code without a passing check, with a health check through Nginx |
| Backups | Nightly database dump and image archive, copied off-site, with a mail when a run fails and a monthly restore test; a dump that is cut off is refused before it replaces anything; a fresh dump before any release that changes the schema |
| Environment Config | `.env` file per environment; production refuses to start with missing or reused JWT secrets |

---

## Architecture

```mermaid
graph TD
    A[Internet] --> B["Cloudflare\nTLS · CDN · DDoS Protection · Turnstile"]
    B --> C["Nginx\nStatic Files · Reverse Proxy"]
    C --> D["React SPA\nVite · TypeScript · MUI"]
    C --> E["Express API\nNode.js 22 · JWT · Zod · Pino"]
    E --> F[("PostgreSQL 16\nSequelize ORM")]
    E --> G[("Redis\ncache · rate limits · token blacklist")]
    E --> H["File Storage\nmenu item images"]
```

See [`docs/architecture.md`](docs/architecture.md) for detailed component descriptions.

---

## Menu Templates

TRQR includes nine menu designs. Each one sets its own typefaces, colours and layout, and has a matching QR tabletop card and print layout. Names are localised: the Turkish dashboard shows the Turkish name.

| Design (TR) | Tier | Style |
|-------------|------|-------|
| **Bistro** (Lokanta) | Free | Ivory paper, a classic serif and dotted price leaders — the printed carte of an old restaurant |
| **Plain** (Sade) | Free | A white page, one grey and Inter; prices in a straight column, only space between dishes |
| **Index** (Dizin) | Starter | A sideways section rail, numbered dishes, a black grotesk and one orange block — an architect's index |
| **Hearth** (Ocak) | Starter | Kraft-paper ground, a soft-shouldered serif and stitched rules; sections fold open |
| **Gazette** (Gazete) | Starter | A newspaper front page: today's date, the restaurant as the nameplate, a lead dish per section and the rest as briefs |
| **Tasting** (Tadım) | Pro | Warm black, ivory type and a fine Garamond, every dish on the centre line — a tasting-menu card |
| **Night** (Gece) | Pro | Bottle-green ground, cream type, condensed capitals and a single terracotta accent, for evening service and bars |
| **Book** (Kitap) | Pro | A claret cover stamped in gilt, a contents page and chapters in Roman numerals, for fine dining |
| **Tile** (Çini) | Pro | A header of Iznik tiles and an arched frame for the name — cobalt, cream and turquoise, with round plate photos |

The template ids stored per restaurant never changed through the redesigns, so every restaurant kept its selection without a migration. The public sample menu at `/menu/sample` has a switcher that previews all nine on the same data.

---

## Subscription Plans

> **Every new account starts on the Pro plan — free for the first 3 days.** No credit card required. After the trial, accounts move to the Free plan unless upgraded. A 3-day grace period follows any expiry: what the restaurant already uses keeps working (open bills, existing campaigns, the day-end email), nothing new can be added, and only then do the lower plan's limits apply. A custom menu address is held for 90 days rather than released.

| | **Free** | **Starter** | **Pro** | **Enterprise** |
|---|---|---|---|---|
| **Price** | ₺0 | ~~₺1,999~~ ₺999 / mo | ~~₺2,999~~ ₺1,499 / mo | Custom |
| **Trial** | — | — | **3 days free** | — |
| Tables | 5 | 15 | 40 | 100 |
| Categories | 5 | 15 | 30 | 50 |
| Items per Category | 15 | 30 | 50 | 100 |
| Items with Photos | 12 | 60 | 200 | 1,000 |
| Photo Size | 512 KB | 1 MB | 2 MB | 2 MB |
| Menu Designs | Bistro, Plain | + Index, Hearth, Gazette | All nine | All nine |
| Analytics | Basic | Standard | Advanced | Advanced |
| Payment Tracking | — | ✓ | ✓ | ✓ |
| Staff Accounts | — | 3 | 10 | 50 |
| Waiter App | — | ✓ | ✓ | ✓ |
| Kitchen Display (KDS), Kitchen Accounts | — | — | ✓ | ✓ |
| Kitchen & Service Pages | — | — | ✓ | ✓ |
| Sales Export (Excel / CSV) | — | — | ✓ | ✓ |
| Remove Branding | — | — | ✓ | ✓ |
| Priority Support | — | — | ✓ | ✓ |
| Custom Menu URL | — | — | ✓ | ✓ |
| Menu Search, Dietary Badges, TR/EN Menu | ✓ | ✓ | ✓ | ✓ |
| AI Menu Import | — | ✓ | ✓ | ✓ |
| Campaigns & Happy Hour | — | — | ✓ | ✓ |
| Menu Header Carousel | — | — | 8 photos | 12 photos |
| Portion-Priced Items | ✓ | ✓ | ✓ | ✓ |
| Extras & Options | ✓ | ✓ | ✓ | ✓ |
| Order-from-Table via QR, Call the Waiter | — | — | ✓ | ✓ |
| PDF Menu | — | — | ✓ | ✓ |
| Day-End Report Email | — | — | ✓ | ✓ |

Plan limits are enforced **server-side** — no client-side bypassing.

---

## Security Highlights

TRQR is built with a production security mindset throughout.

- **No account enumeration** — Login returns a single generic error for both an unknown identifier and a wrong password (the miss path burns a cost-matched bcrypt so response time doesn't leak account existence either), and resend-verification answers an unknown address exactly like a real one. The full reason still lands in the audit log for investigation.
- **Progressive CAPTCHA, outage-safe** — Cloudflare Turnstile is triggered after repeated failed login attempts (hard block past the threshold); verification fails safe on a provider outage — a 5 s timeout returns `503` with `Retry-After` rather than hanging the request or wrongly rejecting a human.
- **Rotating refresh tokens with reuse detection** — Short-lived access tokens; HTTP-only cookie refresh tokens that **rotate on every use**. A replayed (already-consumed) refresh token is treated as a stolen-cookie signal and force-logs-out the account, with a short grace window so a benign multi-tab/reload race doesn't trip it. A phone the new cookie never reached (signal lost, browser closed) renews with the old one, and the cookie that got lost is withdrawn. Password change/reset invalidate every other live session. The legacy plaintext refresh column has been dropped — the JWT signature plus Redis revocation are the sole source of truth.
- **Sign-in locks that don't lock out the owner** — Ten wrong passwords from one IP lock that account for that IP only; a backstop locks the whole account for 15 minutes after 50 failures across all IPs within an hour, and a device the owner has signed in on before is spared that wider lock. Staff PINs are locked the same way, per account and network, and the owner can lift the lock from the Staff page. Both locks are checked before bcrypt runs and answer `429` with `Retry-After`, and a correct password clears only its own IP's count.
- **Single-use SSE stream tickets** — The realtime (Server-Sent Events) channel is authenticated with a short-lived, single-use ticket instead of the access token, so the token never lands in a URL, proxy log, or browser history. Staff open the kitchen stream only with the kitchen permission and the tables stream only with the tables permission, one account can hold at most six streams, and the kitchen stream carries payment events without money fields.
- **Session hygiene** — Changing a staff member's role, permissions or PIN ends their older sessions; signing out ends the whole session, so a copied cookie can't be rotated afterwards; deleting a restaurant or user signs everyone out; admin checks re-read the role from the database instead of trusting the token.
- **Manager-PIN approval, brute-force locked** — Discounts, comps, voids and refunds past a bill's one approval limit require a manager PIN (or an owner-set override PIN); the check is rate-limited and locks out after repeated failures, and what was approved is listed in the day-end report. A manager can set a **dedicated approval PIN** distinct from their login PIN, so the code entered in front of other staff to approve an adjustment never doubles as a login credential.
- **Typed text is never a printer command** — The server writes the bytes of a kitchen ticket itself, and text has one way in: plain characters, and the letters of the printer's own table. Whatever is typed into a note, a dish or a name comes out as letters, never as a command (cash drawer, cutter). Tested with every character up to U+FFFF.
- **Zod Validation** — All incoming API data validated against strict schemas before reaching business logic; JSONB row payloads are whitelisted (no passthrough) so client junk can't accumulate in the database.
- **Text stays text** — What people type is stored exactly as typed and escaped where it is shown: React on screen, explicit escaping in emails, the sitemap and the printed menu. Object keys that could reach a prototype are dropped from every request body
- **Tenant isolation** — Every delete of a stored file (item image, header photo, menu PDF, downgrade cleanup) checks that the key sits under the caller's own restaurant; image fields in a menu save are carried forward from the stored item, never taken from the client; the public menu never exposes storage keys; and a custom menu address can't be shaped like another restaurant's id.
- **Stale writes are refused** — The menu, each table and each full payment carry the version or total the screen was showing. A save over a newer copy of the menu gets `409 MenuChanged` and the editor puts the two together or asks, a table edit from a stale list is refused instead of dropping a guest's QR order, and a full payment against a bill that changed gets `409 BillChanged` — nothing is booked, and the screen reloads.
- **Helmet + Nginx headers** — HSTS, Permissions-Policy, X-Frame-Options, nosniff, referrer policy and an **enforced** Content-Security-Policy (scripts only from the site itself, Cloudflare's Turnstile and analytics hosts, or with a per-request nonce; violations reported), with the edge headers centralised so a per-location cache rule can't silently drop them.
- **Rate Limiting, per-actor and outage-safe** — Tiered limiters per endpoint category (auth, uploads, global). Authenticated traffic is keyed by **verified actor id** rather than IP, so a whole restaurant behind one NAT isn't throttled as a single client; guest menu views get their own wider bucket. Every limiter falls back to an in-process store when Redis doesn't answer, so a Redis outage neither takes the API down nor lifts the limits — Turnstile and the hard block still apply.
- **Robot check on guest orders** — In auto mode a guest's first order of a visit passes Cloudflare Turnstile; one that can't is held for a waiter, never dropped
- **Privacy by default** — Guest menu views are counted with a pseudonym that changes every day instead of an IP address. The traffic log the law asks for does hold addresses and is deleted after 365 days; view, audit and sales records each have a fixed period. The privacy policy, KVKK notice, terms and cookie policy are published in both languages with periods read from the same config the server uses
- **Request Correlation** — Every request gets a UUID at ingress; propagated to audit logs
- **Immutable Audit Log** — Sign-ins, payments, discounts, cancellations, settings and other actions that matter are logged with actor, IP, HTTP context and resource, with a before/after diff for menu saves, settings and staff edits; retained on a rolling window by a scheduled cleanup job
- **Plan Enforcement** — Server-side middleware validates feature access and resource limits on every mutation
- **Container hardening** — The API container runs as a non-root user with all Linux capabilities dropped, `no-new-privileges` and a read-only config mount; production refuses to start with missing or identical JWT secrets.
- **Dependency hygiene** — `npm audit` runs for both the client and server trees with every check, and dependencies are kept current as part of routine maintenance.

---

## Internationalization

Full bilingual support in **Turkish** and **English** — including dashboard, error messages, email flows, and the public menu page.

The panel's language is picked per device from the top bar. The guest menu's language is a setting of its own, and a menu with English text can be switched by the guest.

---

## Demo

🌐 **Live Product:** [https://trqr.net](https://trqr.net)

---

## Source Code

**This repository is a public showcase only. The application source code is private.**

TRQR is a commercial product. The source code — including the frontend, backend, database migrations, infrastructure configuration, and all business logic — is maintained in a private repository and is not available for public access or contribution.

This showcase exists to document the product's architecture, features, and technical decisions for portfolio and reference purposes.

For licensing inquiries, collaboration, or white-label arrangements, please reach out via the contact section below.

---

## About

Built and maintained by **Salih Yıldız**.

- **Portfolio:** [yildizsalih.com](https://yildizsalih.com)
- **GitHub:** [@salildz](https://github.com/salildz)

---

<div align="center">

*TRQR — Bringing restaurant menus into the digital era.*

</div>
