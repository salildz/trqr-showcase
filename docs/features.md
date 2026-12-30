# TRQR — Feature Reference

## Menu Management

The menu builder is the core of the dashboard experience.

**Categories**
- Create, rename, reorder (drag-and-drop), and delete categories
- Live validation against plan limits (max categories, max items per category)
- Category order persisted immediately on drag
- **Mark an entire category as out of stock ("86")** in one toggle — every item under it shows as unavailable on the public menu and is blocked from new orders, without editing each item

**Menu Items**
- Add items with: name, price, description (optional), photo (optional)
- **Dietary tags** — a closed set of badges (vegan, vegetarian, gluten-free, lactose-free, contains-nuts, and one of three spice levels) picked as chips in the item dialog. Spice levels are mutually exclusive, and the server normalises the list on every write (unknown values dropped, duplicates collapsed, the hottest level kept) so a hand-edited menu can never render two chilli badges
- **English translation** — optional English name and description per item, and optional English names for categories, portions, extras groups and extras. Fallback is per field, not per item: a translated name with an untranslated description reads as English name + Turkish description, so a half-translated menu has no gaps. Orders, kitchen tickets and receipts keep the Turkish names
- **Mark a single item out of stock ("86")** without deleting it — unavailable items are greyed out on the public menu and blocked from new orders; a stale client that still tries to order one is rejected server-side
- Put a category's items in order: a button turns them into short rows that move by a handle, also with a finger, or one place at a time with arrows
- Photo upload with plan-tier size limits (512 KB on Free, up to 2 MB on Pro+). A photo is turned upright, stripped of its metadata (location included), resized and stored as WebP with a small copy for lists
- **One price reader everywhere** — an amount that can't be read one way only ("1.250.50") is marked and can't be saved, instead of being stored as another number

**Save Behavior**
- Every change saves itself; there is no Save button
- A save that would grow the menu past the plan's limits is refused with a specific error message and a one-click undo; a menu left over the limit by a downgrade can still be edited and cut down
- **Versioned saves** — the menu carries a version that goes up on every content save (the editor, the example menu, an admin edit, a category move, plan enforcement trimming the menu). The editor sends the version it loaded; a save from an older copy — a second tab, a phone left open — gets `409 MenuChanged` and changes nothing. The editor then puts its unsaved edits on top of the newer menu, category by category, and saves again; only when both sides changed the same category does it lock and name that category
- **A save state that stays on screen** — a quiet line says saving, saved or not saved. When the server can't be reached the editor retries by itself and as soon as the connection is back; leaving the page with unsaved edits asks first
- **Items are edited by id** — saving a dialog puts back only what was changed in it, so a price set on another device meanwhile is kept
- **Sold-out flags are not content** — a full save keeps the stored flag of every existing category and item, so a dish staff marked sold out during service isn't switched back on by the owner saving an edit, and toggling a flag never moves the version or blocks the owner's next save
- Every write to the menu document (editor save, sold-out toggle, reorder, image upload, header photos) runs under a row lock and applies its change to what the row holds at that moment, so two writes at the same instant both land
- Category moves (arrows and drag) go through the same versioned save, so a move can't drop edits still on their way to the server

---

## Guest Menu Experience

What a customer gets after scanning the QR. Everything here is available on **every plan, Free included**, and works identically across all nine designs — the behaviour lives in one shared layer rather than being reimplemented per design.

**Search**
- Appears automatically once a menu passes 12 items; below that the whole menu is a scroll away and a search field would just be chrome
- **Turkish-aware matching**: the query and the menu text are lowercased with the Turkish locale *and* folded onto ASCII (ı/ş/ğ/ü/ö/ç), which fixes both directions of the classic trap — "cig kofte" finds "Çiğ Köfte" from a keyboard with no Turkish letters, and "ispanak" matches an item written "ISPANAK" (whose Turkish lowercase is the dotless "ıspanak")
- Every whitespace-separated token must match, so word order is irrelevant; an item matches on its name, description, English translation or its category name, and a category-name match surfaces that whole section
- Results render as one flat list with category headings — which is what makes search meaningful on the tab-based templates, whose normal layout only ever shows a single category
- Out-of-stock items stay in the results, greyed as everywhere else, rather than quietly disappearing

**Dietary badges**
- Vegan, vegetarian, gluten-free, lactose-free, contains-nuts, and a spice level (mild / spicy / very spicy)
- Drawn from `currentColor` so each template picks them up in its own palette; contains-nuts uses a caution mark, since it is the only allergen *warning* in the set
- Normalised again at render time, so legacy or hand-edited data can never show two spice levels or an unknown tag

**Item detail sheet**
- Tapping a row opens a bottom sheet with the whole photo (never cropped to a strip), full description, badges, price and the out-of-stock state
- Only rows that have a photo or a description are tappable — a bare name-and-price row doesn't open a sheet that repeats itself
- Routeless by design (client-side state), so the SEO prerender manifest and sitemaps are untouched. Tappable rows are proper buttons: Enter/Space open them and they take a focus ring

**TR/EN switch**
- Appears in the menu header only when the menu actually carries some English text (a dish, a category, a portion or an extra) — otherwise "English" would be Turkish content under English chrome, which reads as broken rather than bilingual
- The restaurant's own menu language is the default, except that a menu with English text opens in English on a phone that doesn't ask for Turkish; a guest's choice is remembered **per restaurant** in local storage, so reading one menu in English doesn't switch every other menu that phone opens
- Page metadata and structured data keep following the restaurant's published language, so the JSON-LD can't end up claiming English over Turkish item names

**Speed**
- The page asks for the menu at the same moment as its own code, not after it; the first download carries only what the menu needs
- Lists load small copies of the photos; the large one loads when a dish is opened
- A tap on "+" or a letter in the search redraws only the rows and counters it changes. Measured on a 210-dish menu with the processor slowed four times: a tap answers in about 30 ms in all nine designs

---

## Portion-Priced Items

One item, several priced portions — Yarım/Tam, Küçük/Orta/Büyük, 30cm/40cm — instead of a separate menu item per size.

- Portions are edited on the item itself: a name and a price each, an optional picker heading, and a per-portion sold-out switch so Büyük can run out while Yarım keeps selling
- The item's own price mirrors the first (default) portion, and the public menu shows a "from" note so the default doesn't read as the only option
- Guests choose a portion in a picker sheet before the line reaches their cart; waiters and the owner dashboard pick from chips in their own add-item flows
- Campaigns discount **each portion on its own price**, and the receipt records which portion was sold — two portions that end up at the same price still bill and print as separate lines
- Ordering a portioned item **always** requires naming a portion. The server refuses a line that doesn't, rather than falling back to the default: a wrong-size charge is silent and lands on the customer's bill, while a refusal just sends the waiter or guest back to the menu
- Available on every plan — gating it would push cheaper plans back to duplicate items, which then consume their per-category item limit twice as fast


## Extras & Options

Choices a guest adds to a line — "+extra cheese ₺15", "extra sauce ₺10", "no onions" — on top of the dish and its portion.

- Options live in named groups with an at-most count, so "pick one sauce" and "pick any toppings" are both expressible
- A price difference may be **zero** ("no onions" changes the kitchen ticket, not the bill) or **negative** ("no cheese, −₺5")
- Any single option can sell out while the rest of its group keeps selling
- Guests choose them in the same sheet as the portion, with the line total updating as they pick; once a group is full its other options go untappable while the picked ones stay live, so a choice can be swapped rather than refused after the fact
- Waiters and the dashboard pick the same options from chips, with the line price following the selection
- An extra the menu can't honour — unknown, sold out, or outside its group's limits — is **refused rather than dropped**: dropping one under-charges while the kitchen still makes it
- The chosen extras are snapshotted with the names and differences in force at the time, so a receipt reprinted after a menu edit still reads true
- **Campaigns:** a discount applies to the dish by default and reaches the extras only when that campaign opts in, because halving a ₺15 cheese the kitchen still buys is a margin loss nobody agreed to. The choice is frozen into a session lock alongside the campaign, so a sitting keeps its rule
- Available on every plan


## Menu Header Carousel *(Pro and Enterprise)*

A swipeable strip of photos at the very top of the public menu — campaign posters, the room, the dish of the day.

- Owners upload photos from the Menu Designer, reorder them and remove them; the order set there is the order guests see
- Works on **all nine designs**: one shared component, and each design passes its own accent, corner radius and surface so the controls look native rather than bolted on
- Advances on its own, every five seconds unless the owner picks another time (3 to 20 seconds, previewed live before saving), and **pauses** on hover, while the guest is dragging, and whenever the browser tab is hidden — an off-screen carousel never burns a phone battery
- Honours `prefers-reduced-motion`: autoplay and slide motion switch off while the arrows and dots keep working
- A single photo renders as a fixed banner with no controls; with none uploaded the templates render exactly as before
- Photos are validated by their actual bytes (not the declared type), capped per plan in both count and file size, and a failed save rolls the stored file back so no orphans accumulate
- The internal storage path is never exposed in the public menu payload, and the carousel automatically stops being served if a restaurant drops below Pro


## QR Code & Templates

**QR Code**
- Unique QR code generated per restaurant
- Encodes a public URL pointing to the restaurant's live menu — uses the custom slug URL if one is set, otherwise falls back to the UUID-based public URL
- Downloadable as PNG from the dashboard
- The "Go to Menu" link in the dashboard also reflects the custom slug when active
- **Copyable public menu link** — the QR page shows the public menu URL up front in a read-only field with a one-tap copy button ("Copied" confirmation), plus copy/open shortcuts, so the owner can paste it straight into a social bio, WhatsApp, or Google Business without digging through the design panel

**Menu Designs (9)**

Each design sets its own typefaces, colours and layout; none is a recolour of another. Names are localised (Turkish in brackets).

| Design | Tier | Character |
|--------|------|-----------|
| **Bistro** (Lokanta) | Free | Ivory paper, a classic serif, dotted price leaders and an oxblood accent |
| **Plain** (Sade) | Free | White, Inter only, hairline section heads with an item count |
| **Index** (Dizin) | Starter | A sideways section rail, numbered dishes, a black grotesk and one orange block |
| **Hearth** (Ocak) | Starter | Kraft paper, a soft-shouldered serif and stitched rules; categories fold open |
| **Gazette** (Gazete) | Starter | A newspaper front page: today's date, the restaurant as the nameplate, a lead dish per section, the rest as briefs in two columns |
| **Tasting** (Tadım) | Pro | Warm black, ivory type and Cormorant Garamond, every dish centred with its photo above |
| **Night** (Gece) | Pro | Bottle-green ground, cream type, condensed capitals and a terracotta accent |
| **Book** (Kitap) | Pro | A claret cover stamped in gilt, a contents page, chapters in Roman numerals |
| **Tile** (Çini) | Pro | An Iznik-tile header and an arched frame for the name; cobalt, cream and turquoise, with round plate photos |

- Design access is gated by plan tier; upgrading unlocks a design at once
- The design is chosen on a dedicated Menu Designer page with a live phone preview, separate from Restaurant Settings
- The stored template ids never changed through the redesigns, so every restaurant kept its selection with no migration
- Long restaurant names are measured and fitted to the phone width instead of overflowing sideways
- Every design has its own print layout and QR tabletop card, and the guest ordering sheets follow the design's palette

**Live demo**
- A sample menu is always available at `/menu/sample` — no login or restaurant account required
- A complete Turkish restaurant dataset including item photos
- A floating switcher lets visitors preview all nine designs on the same sample data; `?template=` pins one for a shareable link

**Custom Menu URL** *(Pro and Enterprise)*
- Set a short, memorable slug for the public menu (e.g., `trqr.net/menu/yildiz-restoran`)
- Real-time availability check with 600 ms debounce — instant feedback in the input field
- Slug validation: lowercase letters, digits, and hyphens; 3–50 characters; reserved word list enforced
- Both the UUID-based URL and the custom slug resolve to the same menu (custom slug takes priority)
- If the plan drops below Pro, the address is **held for 90 days** after the grace period instead of being deleted: printed QR codes keep working, nobody else can take it, and upgrading before the date brings it back (see [Trial & Plan Lifecycle](#trial--plan-lifecycle))
- Custom addresses can't be shaped like a permanent id or equal another restaurant's id, and a lookup prefers the exact id match
- Locked with an upgrade prompt for Free and Starter plans

**QR Tabletop Card Designer**
- Each menu template has a matching QR tabletop card design
- Preview updates live as template is selected
- Export to PDF in three sizes: A5, A6, Square

---

## AI Menu Import *(Starter and above)*

Typing a full menu in by hand is the single biggest piece of friction at signup. This turns a photo of a printed menu into an editable draft.

- **Upload** up to 10 photos (JPEG/PNG/WEBP) or one PDF. Photos are downscaled client-side to a 2000px long edge before upload — a courtesy that cuts upload time and vision-token cost, never a control: every bound is re-checked server-side against magic bytes, a per-file cap, a total-size cap and a PDF page ceiling
- **Provider-agnostic by construction** — the wizard talks to a single `analyzeMenu()` interface and never learns which vendor answered. Adapters speak raw REST over the built-in `fetch`, so there is **no SDK dependency**: changing the model is an env change (`AI_MODEL`), and another vendor is one adapter file rather than a new package
- **The model is never trusted.** Structured output is requested, but the answer is validated against a Zod schema server-side regardless. On a schema failure the concrete validation issues are fed back for exactly **one repair retry** before a typed error is raised — which is what makes it safe to run a small, cheap model here
- **Turkish price parsing is explicit**, because getting it wrong is expensive: `1.250,00 TL` → `1250`, never `1.25`. The dot/comma ambiguity is resolved by a locale-independent last-separator rule, and ranges ("100-150") are refused rather than guessed
- **It skips rather than invents.** A row the model cannot read is left out and reported in a warnings list, and the review step leads with that list — telling the owner plainly which items to add by hand. Rows it read but is unsure about are highlighted separately
- **Nothing is saved until approved** — the owner edits names and prices in place, unticks items or whole categories, and chooses append-or-replace when a menu already exists. The approved rows then enter the menu through the ordinary save path, so server-side normalisation, plan limits and the undo action all apply unchanged
- **Spend is capped in layers** — plan gate (Starter+), a per-actor hourly rate limit, and a per-restaurant daily quota on the Istanbul business day. A quota slot is reserved *before* the call so concurrent uploads can't slip through together, and it is refunded when an attempt fails; an answer that found no menu counts
- **Uploaded files are never stored** — they are analysis input and are dropped when the request ends

---

## PDF Menu *(Pro and Enterprise)*

For restaurants that already have a professionally designed menu, the public menu link can serve an uploaded PDF instead of the interactive templates.

- **Upload a PDF** from the Menu Design tab (PDF only, up to 10 MB); the file is validated by magic bytes server-side, not just the declared MIME type, and rejected past a generous page ceiling so a pathological file can't hurt the guest-side renderer
- **Display mode toggle** — switch the public view between **Interactive** and **PDF**; nothing goes live until an explicit **Save** (same draft/save pattern as the language and template settings), and uploading a PDF never silently changes what guests see
- **Mobile-friendly viewer** — guests open the same menu link and get a canvas viewer that renders **one page at a time as they scroll** (`IntersectionObserver`, pdf.js) rather than rasterising the whole document up front, so a long menu never freezes a low-RAM phone and the first page shows immediately. Placeholders reserve each page's height (no layout jump), a failed page retries on scroll-back, a floating "page N / total" indicator tracks position, and an "open in new tab" button is always available as an escape hatch
- **Plan-gated and downgrade-safe** — gated to Pro+ via the `pdfMenu` plan feature; the public endpoint forces the interactive view (and hides the PDF URL) for any restaurant below Pro, so a lapsed plan can't keep serving a PDF it can no longer manage
- Stored through the same object-store abstraction as menu images and served from the same static mount

---

## Table Management

- Create tables numbered sequentially
- **Custom table names** — each table can be given a custom display name (e.g., "Garden", "VIP 1", "Terrace") that appears everywhere in the dashboard: cards, order dialogs, merge/transfer pickers, and snackbar notifications. Defaults to "Table N" when no custom name is set.
  - Stored as `customName` on the `Tables` DB row; nullable (null = use default label)
  - Rename dialog accessible via the pencil icon on every table card; supports clearing the custom name to revert to the default
  - Name changes are saved via `PUT /api/tables/:tableId/name`, then shown
- When table count is reduced, tables are deleted from the highest-numbered end, preserving custom names for all remaining tables. A table with an open bill, or with paid dishes still in the kitchen, is refused (`409 TablesInUse`, naming the tables) instead of being deleted with its unpaid lines, and the staff assignments of removed tables go with them
- A table reads as in use or free from what is on its bill
- Track per-table order accumulation
- Merge a secondary table into a primary (combined bill view); a merged secondary refuses new orders and kitchen sends, so nothing is added to a table nobody bills
- Transfer a whole table's bill to another table, or move **individual item rows** between tables (partial transfer)
- Merge and transfer are **status-safe**: combining rows keys on name + price + **status** + note, so a pending item is never folded into an already-served one (kitchen state and item notes are preserved)
- Lowering the table count asks first, naming the tables that go and the printed QR codes that stop working
- Close bill with payment method: Full payment / Equal split / Per-item — *recording payments requires Starter and above (see [Payment Tracking](#payment-tracking)); on the Free plan a bill can be closed, but no receipt or sale is recorded*

---

## Staff Accounts & Roles

Restaurant-scoped sub-accounts for waiters, kitchen, cashiers, and managers — completely separate from the billing owner account.

**Identity model**
- New `StaffUser` table, isolated from the `User` (owner) table; composite `(restaurantId, username)` unique
- 6-digit numeric PIN (bcrypt-hashed) for fast in-restaurant login — mobile devices auto-open the numeric keypad
- Distinct JWT type (`type: 'staff'`) and a separate refresh cookie (`staffRefreshToken`) so an owner and a staff member can stay signed in on the same physical device
- Wrong PINs lock the account for 15 minutes **on that network only**, with a wider backstop across networks, so a few wrong PINs from somebody else's network don't lock a waiter out mid-shift. An unknown name, a wrong PIN and a locked account all get the same answer. The owner's Staff page shows a locked member with an unlock button
- The sign-in page offers the usernames that last signed in on that device (up to five, for 30 days), so on a shared tablet a waiter taps a name and types only the PIN

**Table assignment mode** *(per-restaurant setting)*
- `free` (default) — every waiter sees every table, picks up whichever is free. Matches the most common small-restaurant workflow with zero setup.
- `assigned` — each table is assigned to one or more specific waiters; a waiter only sees their own tables. Managers and the owner still see everything. Server-side filter (not client-only), so SSE events also respect the assignment.
- Switching modes is a single toggle in the Staff tab; in `assigned` mode a multi-select table picker appears next to each waiter row.
- Move a whole bill or single lines to another table from the table page (`tables.transfer` permission).

**Role + permission system**
- Four built-in roles: `manager`, `waiter`, `kitchen`, `cashier`
- Permission flags include `tables.takeOrder`, `tables.cancelItem`, `tables.merge`, `tables.transfer`, `payments.collect`, `payments.applyDiscount`, `payments.refund`, `kitchen.view`, `kitchen.markReady`, `kitchen.reprintTicket`, `staff.manage`, `reports.viewDay`
- Owner-side override panel (hidden behind an "Advanced" accordion so the default flow stays a single role-pick): every role has defaults, but a single user's flags can be fine-tuned (e.g., "waiter Mehmet can apply discounts, others can't", or "this waiter can take orders but not collect payments" for restaurants with a dedicated cashier)
- Contextual checks live in the controller — not in the JSON, where they'd be brittle: in `assigned` mode a waiter only touches their own tables, and cancelling food the kitchen has started needs a reason and, past the approval limit, a manager's PIN

**Approval settings (owner-only, Staff tab)**
- **Manager override PIN** — a restaurant-level 6-digit PIN that authorises discounts, comps, voids and refunds past the limit from any staff terminal, so a restaurant with no manager-role staff still has a working approver (stored bcrypt-hashed; only "set / not set" is ever exposed)
- **Approval threshold (%)** — how much of a bill a non-manager may give away on their own before a manager PIN is required; owner-tunable 0–100 (default 5, `0` = always require approval)
- **Amount cap (₺)** — an optional second limit in lira beside the percentage; whichever is reached first asks. Both count comps, voids, cooking cancels, discounts and refunds of one bill **together** (see [Comp & Void](#comp--void))

**Staff management UI (owner-only)**
- New "Staff" tab in the dashboard
- Create, edit, deactivate users; system-generated initial PIN displayed once with copy
- "Reset PIN" issues a new PIN shown once; the staff app then shows a reminder to pick a personal one (not a forced change)
- Plan-tier seat limits enforced server-side: Starter 3, Pro 10, Enterprise 50. Reactivating an account takes a seat under the same lock and cap as creating one, so create → deactivate → create → reactivate can't exceed the plan, and a downgrade can't be undone by switching everyone back on
- **Kitchen accounts need Pro** — creating a kitchen account, moving someone into the kitchen role or reactivating one is refused below Pro; the role picker says so ("Kitchen — Pro plan"). Existing kitchen accounts can still be edited
- Changing a member's role, permissions or PIN ends their older sessions, so open realtime streams reconnect with the new rights

---

## Waiter App

A mobile-first, permission-gated slice of the dashboard purpose-built for phone and tablet use during service.

- Available on **Starter and above**; route lives under `/staff/waiter` after PIN login
- Bottom-nav layout (Tables · Open Orders · Profile)
- Take orders directly from the menu: a dish with no choices is added with one tap and its row turns into − n +. Add per-item notes ("no onion", "extra spicy"), then **Send to Kitchen** in one batch
- Lines the kitchen hasn't seen change with − and +, no dialog; for lines already started, the reason is picked from chips. A line with a note stays apart from a plain one, and lines keep their place while they change
- **A refusal is explained** — when an order doesn't go through, the cart says why (connection, sold out, menu changed, table merged…), takes out only a line that has sold out and keeps the rest
- Collect payments (full / equal split / per-item) when `payments.collect` is granted; discounts gated separately by `payments.applyDiscount`. The success screen hands over the receipt as a PDF and can correct a wrongly tapped method with a manager's PIN
- **Calls from tables** — a guest calling the waiter or asking for the bill buzzes on any tab, with an "On my way" button; the table's card, its page and a count on the Tables tab show it until someone takes it. Cashiers see tables asking for the bill first
- "Ready" banner, on any tab, when the kitchen marks an order ready on a table the waiter can see (via the SSE realtime channel). The plates one table gets together share one banner
- **Sound and vibration, set on the phone** — a speaker in the top bar opens the settings: sound normal, loud or off (played as it is chosen), vibration, and whether plates from the kitchen or calls from the tables stay silent. The sound is on from the start and has a wooden, marimba-like voice, made by the page itself: one note for a plate at the pass, two for a table. A silenced alert still shows, and a device at the counter can keep its screen on
- **Notifications while the phone is locked** — turned on in the same place, on each device. A tap opens the table it is about. When a colleague takes the call the notification changes quietly to say so, opening the app clears what is over, and signing out stops them. A plate, a call, a bill and a guest order to approve each go only to the people who would see them in the app. On an iPhone the app has to be on the home screen first. The message is encrypted for the one browser it goes to, so the push service passes it on without being able to read it
- **Nobody forgotten** — a table that still waits after a minute and a half is announced again, and once more after another. When the phone was locked or offline, one line says what was missed: "While you were away: 2 tables asked for the waiter or the bill, 3 plates are ready"
- The device stays signed in for 30 days, so the waiter doesn't re-enter the PIN every shift
- **Managers and cashiers** also get a day report; managers get a **Stock** page to mark dishes sold out from the phone during service
- **Serving is instant** — "Served" and "Serve all" ask once, then take the lines off the screen at once and put them back if the server refuses. Approving a guest order and sending to the kitchen wait for the server. Writes to the same table run one after another (the server checks each against the table's version); different tables run in parallel
- **Stable lists** — tables sort by number and lines by when they went to the kitchen, so serving a plate never reshuffles the screen
- If the lines are added but the send to the kitchen fails, the table page says so and offers to send again; an idempotency key makes a retried append land once. With a dish added since the lost answer, the retry adds only that dish
- The payment screen reloads on any change to its table (comp, void, accepting a guest order, close, merge, transfer)

---

## Kitchen Display System (KDS)

Real-time order feed targeted at a tablet or in-store screen in the kitchen.

- Available on **Pro and above**; route `/staff/kitchen`, optimised for landscape full-screen. The plan gate is enforced server-side on send-to-kitchen, ticket rendering and the kitchen stream (a restaurant in its grace period keeps working)
- Cards appear automatically when a waiter sends an order (SSE-driven, no polling)
- Each card shows table number + custom name, who sent the order, line items with portion, extras and notes, and a live "preparing" timer that turns amber at 15 minutes and red at 25
- **Paid dishes stay on the ticket** — when a table pays for a dish that is still cooking, the line leaves the bill but stays on the kitchen screen with a plain "Paid" caption until it is served. A partly paid line splits: the unpaid rest stays on the bill, the paid part stays with the kitchen
- **Comped while cooking, voided while cooking** — a dish given on the house is still made, called ready and served, with an "On the house" caption on the service lists; one that is voided is struck through and the kitchen is told to stop. Both can still be stopped later, without money changing hands
- **A card per table** — when a ticket's dishes are moved to another table, each table keeps its own card, and a party that changes tables takes its plates in the kitchen along
- **"Ready" button** marks the whole order ready, which clears the card and pushes a banner to the waiter's phone; an "Undo" button stays for a few seconds, and prep-time figures leave the undone tap out
- **Sounds** for new tickets and for cancelled dishes, told apart without looking up (three notes rising and three falling), at a normal or loud level. On from the start, remembered per device. A cancelled card nobody has acknowledged sounds twice more, and the screen says so when the browser holds the sound back until the first tap. With notifications turned on, new and cancelled orders arrive while the screen is closed, too
- **Cancelled while cooking** — the ticket stays up as "cancelled, stop" until a cook taps "Seen" (15 minutes at most), so a plate isn't finished for nobody
- **Thermal ticket printing**:
  - **Pro**: WebUSB — the kitchen screen's browser sends the ticket straight to a USB thermal printer, without a print dialog. The server writes its ESC/POS bytes itself: a ticket needs only a handful of commands
  - **Made to be read from the stove** — the table and the dishes in large letters, when it was sent and by whom, portion, extras and note. A long dish goes on below itself instead of being cut in the middle of a word
  - **58 or 80 mm, Turkish letters included** — a printer can be asked neither how wide its paper is nor where it keeps "ğ" and "ş". So a trial ticket shows a rule as wide as the paper and a numbered line for each place the letters may be, and somebody picks what came out right. Once per printer
  - **No ticket lost, none printed twice** — every ticket goes the same way: into a queue in the browser's storage, its content from the server, onto paper, out of the queue. One window prints at a time (Web Locks), and a ticket sent while no kitchen screen was open comes out when the next one opens
  - **What waits comes out by itself** — after new paper, a loose cable or a lost connection, in the order it was sent. The server is asked about an old ticket first: one that was cancelled meanwhile does not come out, and one whose party moved says its new table
  - **The screen says what is wrong** — not connected, not allowed, in use by another program, not printing (paper, cover), no answer from the server, and how many tickets wait. Another printer can be chosen right there and takes them over
  - **Poison-ticket recovery** — a ticket the printer won't take, though it takes others, is set aside after a few attempts so it can't hold up the ones behind it, and the screen names its table until somebody has seen it. Switching the printer off for new paper is not held against the ticket that waited
  - **Reprint** (gated by `kitchen.reprintTicket`) prints what the card has now, marked as a repeat. What people typed can only come out as letters, never as a command to the printer
  - **Enterprise** *(planned)*: optional "TRQR Print Agent" — a small Node binary running on a Raspberry Pi or mini-PC in the restaurant LAN, queues jobs and handles network/USB printing offline-safely
- **Offline awareness**: a persistent banner appears the moment connectivity drops, so kitchen and waiter staff can tell a network outage from an app fault. If only the live stream is down, screens refresh every 15 seconds and say so, and a ticket that arrived meanwhile is printed once
- **Multiple kitchen stations** *(Enterprise, planned)*: menu items will be taggable with a station (`grill`, `cold`, `bar`, `dessert`) and routed to separate printer queues; the order line already has a field for it server-side

---

## Kitchen Page (Dashboard) *(Pro and Enterprise)*

The owner can follow the kitchen from the dashboard without signing in to a kitchen account.

- Live tickets over the `tables` stream, using the same ticket model and card as the KDS
- A ready-to-serve list, sorted by how long each plate has waited
- Stat tiles: active tickets, items preparing and ready, the oldest ticket
- Today's prep times from kitchen performance, when the analytics tier allows it
- The page **never prints**, so the kitchen tablet doesn't double-print
- With no kitchen account and nothing in flight, it shows a setup card explaining that "Send to Kitchen" appears once a kitchen account exists, with a button to Staff

---

## Service Page *(Pro and Enterprise)*

For owners who run the floor from one screen: everything waiting on someone, table by table.

- Tables that called the waiter or asked for the bill, at the top, with a button to take the call
- Guest orders waiting for approval — approve or reject per line or per table (reject-all asks first)
- Plates the kitchen has called ready — "Served" per line, or "Serve all" for every preparing and ready line on the table (asks first)
- With an active kitchen account, unsent lines show with "Send to Kitchen"
- Live over the `tables` stream; actions apply on screen at once and roll back on failure; tables keep their order while plates go out
- Below Pro the page shows an upgrade prompt; a restaurant in its grace period keeps using it
- **Live counts in the side menu** — whichever page is open, Service shows the tables waiting on someone and Kitchen the tickets still cooking, in the wide and the collapsed menu and on the phone. One realtime stream serves the whole dashboard
- **Sound in the panel, off until it is turned on** — a speaker in the top bar turns it on for that browser. A table calling, asking for the bill or with an order to approve, and a plate that is ready, are then heard and written at the top of whichever page is open, over a dialog too, and announced again when nobody goes. On a computer it is heard from behind another window, and what came in the meantime is still there to be read

---

## Realtime & Order State Machine

The plumbing that makes the waiter app and KDS feel live.

**Order item state machine**
- Each line item carries a stable UUID (replaces today's array-index identity, which races under concurrent edits)
- States: `pendingApproval` (guest orders) → `pending` → `preparing` → `ready` → `served`; anything not yet served can be cancelled, a served line only comped or voided
- `pending` items are visible to the waiter but not yet to the kitchen — they batch on "Send to Kitchen"
- Existing open tables backfilled to `served` during migration so nothing dumps onto the kitchen screen on day one

**Realtime channel — Server-Sent Events**
- `GET /api/realtime/stream?channel=kitchen|tables|all` — restaurant-scoped, heartbeat every 25 s, re-checks token revocation about every 75 s
- Authenticated with a **single-use stream ticket**: the client `POST`s for a short-lived (30 s) opaque ticket over a normal Authorization-header request, then opens the stream with that ticket — the access token never rides in the EventSource URL (and so never lands in proxy/CDN logs or browser history)
- Event types: `order.customerPlaced`, `order.itemAdded`, `order.itemPaid`, `order.itemCancelled`, `order.adjusted`, `order.statusChanged`, `order.sentToKitchen`, `table.merged`, `table.unmerged`, `table.transferred`, `table.closed`, `table.renamed`, `kitchen.ticketRendered`, plus the guest calls
- Single Node `EventEmitter` per process now; planned move to Redis Pub/Sub when we add a second backend instance
- EventSource on the client with capped exponential-backoff reconnect, a heartbeat watchdog, and refresh single-flight (a burst of reconnects shares one token refresh). The watchdog restarts when a hidden tab is shown again, and an open started before the tab was hidden can't create a second stream that delivers every event twice
- Screens refetch on a leading and a trailing edge, so the last event of a burst is never dropped; only the newest response writes the screen, and a reconnect triggers a resync
- Staff open the `kitchen` channel only with `kitchen.view`, `tables` only with `tables.view`; one account can hold at most six streams, a staff phone opens one for the whole app, and the per-restaurant cap follows the plan's staff seats; the kitchen stream receives payments and adjustments without money fields, plus table close, merge and transfer events
- **Optimistic floor actions** — a shared hook shows each action on top of the server's list as soon as it is pressed, keeps it while a list fetched *before* the write arrives, drops it once a list fetched *after* the write arrives (that list already carries the change), and takes it back off if the write fails. The server's line moves (ready, served, approve, reject, send to kitchen) are mirrored on the client as idempotent patches

**Why SSE, not WebSockets**
- Traffic is one-way (server → client); waiter / KDS actions are plain REST mutations
- Survives Cloudflare / Nginx by default with the right `Cache-Control` and `X-Accel-Buffering: no` headers
- Plain HTTP; reconnect, heartbeat and ticket are a thin layer on top

---

## Concurrency & Data Integrity

The rules that keep two screens, two waiters or a retried request from corrupting a bill or a menu.

- **Stale writes are refused** — the menu has a version (`409 MenuChanged`; the editor then puts the two copies together, or asks when both changed one category), each table has an optimistic-lock version, and a full payment carries the total on screen (`409 BillChanged`). The dashboard's full-order save carries the table version, so a stale list is refused instead of dropping a guest's QR order; saves of one table are serialised and rebuilt on the server's latest copy
- **Rows the table no longer holds** — an order id that was already paid or moved from another screen gets `409 StaleOrders` instead of coming back as a new line billed twice; a repeated id gets `400 DuplicateOrderId`
- **Raising the quantity of a line already sent** creates new pending units at today's price, through the sold-out check; an unsent line folds them back in when the price is unchanged
- **Cancel, comp and move name the line** — with its state and its note: the served one, not the one cooking, and the plain one, not the "no chilli" one. The dialogs list them apart; if the line changed meanwhile, they close and say so
- **Clearing a table** — staff can't erase lines still on the bill with one request (`403 UseCancelOrAdjust`; the owner keeps the full close); unapproved guest orders survive the close, and the close is audited
- **No dangling references** — the menu is a JSON tree without foreign keys, so deletes clean up after themselves: campaign scopes drop deleted categories and items (and a campaign whose every target is gone is flagged in the editor rather than widened to "all"), staff table assignments go with deleted tables, and a guest cart saved before a menu change is checked against the menu on load
- **Snapshots** — line names, portions, extras and table numbers are saved with the order, so receipts and reports read true after the menu changes

---

## Payment Tracking

Available on Starter and above.

- Record sales when a table's bill is closed
- Ways to pay: full, equal split, per-item
- **Cash or card is one tap** — two buttons carrying the amount, nothing picked in advance, so a hurried tap can't book a card payment as cash
- **An equal split where everyone pays their own way** — one screen lists each person's share to the kuruş (₺100 between three is 33.34 + 33.33 + 33.33), each with its own cash or card, and buttons that fill the rest in one tap. It stays one receipt, stored with its parts, and every report adds cash and card from those parts
- **Correcting the method** — the owner can fix a wrongly booked method on any receipt; staff can do it from the success screen with a manager's PIN, within the same business day. Each correction is logged from and to
- **Percentage discount** — apply a 0–100% discount at the payment confirmation step; raw subtotal, discount line, and discounted total shown in the breakdown
- Items and totals stored per transaction in `SalesRecord`, including `discountPercent`, `discountAmount`, and `splitType`
- **Atomic** — a single `POST /tables/:id/pay` endpoint books the `SalesRecord` and updates the table in one DB transaction; an optimistic-lock conflict rolls both back, so a retry can never half-settle a bill (the old two-call flow could double-collect or drop the revenue record on a network blip)
- **Server-validated totals** — the receipt lines and total are derived from the table's own billable rows; the client-supplied total is cross-checked and rejected if it doesn't add up, so the amount on the books can't be tampered with from the client. The manager-approval discount threshold is evaluated against the server-computed gross
- **Idempotent** — each pay action carries an idempotency key; a dropped response replayed on retry returns the original receipt instead of charging twice, also when the server lost its power in between: the key is saved in the same transaction as the receipt. A replay aimed at another table is refused, and the dashboard reuses a key only to retry the same payment. When no answer comes back, the screen doesn't claim that the payment failed: it asks the server what became of it, for as long as it takes, and ends in the receipt or in "not recorded". That is final, the server refuses this payment should it still arrive. Whoever has left the screen is told the next time the table's payment is opened
- **The bill on screen is the bill that's paid** — the dashboard and the waiter app send the gross total that was on screen; if the server's total differs, it answers `409 BillChanged`, books nothing, and both screens reload the bill. The payment dialog waits for the server, so a refused payment never shows the "paid" step
- **Paid dishes stay with the kitchen** — paying for a preparing or ready dish moves it off the bill into a separate kitchen list stamped with the payment time, so the ticket doesn't vanish mid-cook and the waiter still sees the plate as ready. Money paths read the bill only, so totals, receipts and comps are unaffected
- Unapproved guest orders are left out of the total, the split picker and the allocator; an equal split needs two or more people and shows each share
- **Unique receipts** — receipt numbers (`YYYYMMDD-NNNN`) are issued under a per-restaurant advisory lock held to commit, backed by a unique index, so two concurrent payments can never share a number
- **One way in** — a sale is booked only by paying a table, so nothing can appear on the books that wasn't on a bill
- Used as input for the Analytics revenue charts

---

## Refunds

Available on Starter and above.

- Refund a whole receipt or single lines of it, from the receipt. A refund is **a receipt of its own** that points at the original; the original never changes
- The amount follows the discount the receipt was sold with, and the last refund pays back exactly what is left, so no kuruş is lost to rounding
- What is left to refund is checked under the restaurant's receipt lock, so two refunds at the same moment can't both take the last unit
- Revenue, the cash / card split and top products go down on the day the money goes back; bill counts and averages count sales only
- A plate that was paid for but is still cooking can be stopped in the kitchen and refunded in one step
- Owners refund from the Receipts page. In the staff app, Open Orders can stop a paid dish that is still cooking and give the money back (`payments.refund` permission). That refund counts against the bill's one approval limit, and on a receipt whose business day has ended it needs a manager's PIN whatever the amount

---

## Campaigns & Happy Hour *(Pro and Enterprise)*

Scheduled, scoped discounts that apply themselves — on the menu the guest sees, on the bill the waiter takes, and in the numbers the owner reads the next morning.

- **Define once, applies everywhere** — a campaign is a discount type (percentage off, fixed amount off, or a flat override price), a scope (whole menu, selected categories, or selected items), a weekly schedule (days + one or more time windows), and optional calendar bounds. Managed from a dedicated dashboard tab with inline validation that mirrors the server's schema
- **Overnight windows are first-class** — a 22:00→02:00 window wraps past midnight and belongs to the day it *started*: a Friday-only campaign is still live at Saturday 01:00, and a Saturday-only one is not. All schedule reasoning runs on the Istanbul business clock
- **The session lock (the happy-hour rule)** — a table that opens during a discount window keeps that campaign for its **whole sitting**: later rounds stay discounted after the window closes, even if the campaign is deleted mid-meal. The reverse also holds — a campaign that only starts mid-sitting is never applied retroactively, and a session that opened outside every window is sealed against it. A per-item mode is available for flash-style pricing that re-resolves at each order instead
- **One campaign per line, and only ever cheaper** — when several campaigns cover an item, the most advantageous price wins; a campaign that wouldn't lower the price is simply not applied, so a "discount" can never make a line more expensive
- **Display can't drift from billing** — the public menu leads with a compact **"-%20" discount badge**, then the struck-through base price beside the live campaign price. Drawn in `currentColor` only, so each of the nine designs renders it in its own palette with zero per-template work. The base price itself is untouched and the order path re-derives every billed line server-side: what the guest sees and what the receipt charges come from the same engine. Fractional campaign prices are shown **to the kuruş** (₺110,50 — never rounded to ₺111), because a shown price that differs from the billed price is a complaint waiting at the register
- **The owner sees it too** — item rows in the menu editor carry a live "-%20 · ₺104" chip sourced from the public menu endpoint (the very engine that prices guests), so the editor can never disagree with what the guest is being shown
- **Campaigns follow the plan** — a restaurant downgraded off campaigns stops discounting bills (a grace period still counts), and a new party with no live campaign replaces the previous party's frozen discount
- **Deleted targets** — when a category or item a campaign targets is deleted, it is dropped from the campaign's scope; if nothing live is left, saving refuses rather than widening the campaign to the whole menu
- **Never more than the cart showed** — the cart says what total it showed. If prices moved meanwhile (a happy hour that ended between opening the cart and sending it), the server books nothing, and the cart shows the new prices and asks the guest to send again. A lower price simply goes through
- **Reported, not just applied** — a campaign-priced line lands on the receipt carrying its base price and campaign id, so the day summary, the printable Z-report, the waiter's day-end view and the day-end email all show the campaign giveaway as its own number, separate from manual discounts

---

## Order from the Table (QR) *(Pro and Enterprise)*

Guests scan the QR on their own table and order from the menu; payment stays at the register. Off by default — the owner flips a three-state mode when ready.

- **The table QR is a credential, not a link** — it encodes a signed code (HMAC over the table id and a reprint counter) verified by pure recomputation against the table row the order path loads anyway: zero extra queries per guest request, no token store. "Reprint the QRs" bumps the counter and instantly kills every previously printed code — the recovery story for a leaked or photographed code is one tap plus a reprint
- **Approve mode (default)** — every guest order lands in a dedicated awaiting-approval state that can reach neither the kitchen nor the bill until a waiter accepts it. The waiter app and the owner dashboard both flag the table and offer per-line or whole-batch approve/reject; a rejected line is marked as refused, so the guest sees it wasn't taken; it was never made and never owed, so it leaves no ghost kitchen card and no entry in the waste report
- **Auto mode** — for settled venues: guest lines go straight to the kitchen under a ticket id, riding the same event the waiter's Send-to-Kitchen emits, so the KDS and thermal auto-print work unchanged. The first order of a visit passes a Cloudflare Turnstile check, usually without the guest noticing; an order that can't pass is held for a waiter, as in approve mode, never refused
- **One price engine** — the guest payload carries no prices at all; the server resolves every line from the menu through the same campaign-aware engine as waiter orders (happy-hour session lock included). The guest schema is strict: an unexpected field on a public endpoint is refused loudly, not silently stripped
- **The guest page is the ordinary public menu** grown an ordering layer — every one of the nine designs gets the add-to-order control for free through the shared row component, and the order sheets follow the design's palette. The cart is client-side until submit and survives reloads; after submitting, the guest polls order status (approved / preparing / ready / served) — no SSE for guests by design, dozens of idle streams per venue is a scale trap
- **Abuse is layered** — venue-NAT-sized IP limits, a per-table limit keyed on the signed code, a per-phone session limit, a cap on open unapproved orders per table, strict bounds (20 lines, qty ≤ 10, note ≤ 120 chars), and printer-control-byte stripping on notes at intake
- **Stale carts are cleaned on load** — the cart kept on the phone is checked against the menu, by item id first and then by name (the same way the server resolves a stale id); lines whose dish, portion or extra no longer exists are removed and named in a snackbar
- Guest ordering keeps running through a grace period, like any other feature the restaurant already uses
- **Call the waiter / ask for the bill** — a button on the same menu, wherever ordering from the table is on. The guest reads that the staff were told, then that someone is on the way. One table's same call alerts at most once every three minutes, a call nobody closed stops counting after thirty, paying or closing the table clears its calls, and a transfer or merge takes them along
- **Owner controls** — a three-state mode with plan gating on enable (turning it off is always allowed, downgrade included), an A4 print sheet of every table's QR as dashed cut-out cards, and a per-table on/off switch (the bar table, the winter terrace)

---

## Comp & Void

Available on Starter and above (reuses the `payments.applyDiscount` permission).

Item-level bill adjustments for the real-world "there's a hair in this dish" / wrong-item / customer-return cases — works even on an **already-served** line, which the plain pre-kitchen cancel cannot touch.

- **Two types** — *comp* (complimentary: food was made/served but not charged) and *void* (removed as an error or a customer return), tracked separately for reporting
- **Quantity-aware** with a **mandatory reason**; available both on the owner dashboard (table cart) and the waiter table-detail screen
- Removed lines stay **visible on the bill** (struck through, labelled as comped or returned) for guest + staff transparency, but are excluded from every total, payment picker and "amount owed"
- **One approval limit per bill** — a non-manager may give away up to a **configurable limit** on their own: a percentage of the bill (default 5%, owner-tunable 0–100%; `0` = everything needs approval) and, optionally, an amount in lira. Comps, voids, dishes cancelled while cooking, discounts and refunds of one bill all count together, and the count follows the bill through part payments, splits, merges and transfers; the next party at the table starts from zero. Beyond the limit a **manager PIN** is required (verified server-side — the POS "swipe a manager" pattern), asked for while the amount is being entered; one PIN approves one action. Owners and managers act directly. Two valid approvers: any active manager's login PIN, **or** an owner-set restaurant **override PIN** (Staff settings) so a restaurant with no manager-role staff still has a working approver.
- **Brute-force-hardened PIN** — the manager-approval PIN has its own per-`(restaurant, staff)` lockout (5 wrong PINs → 15-minute cool-off), refused *before* the bcrypt check and degrading open if Redis is down. Failed and locked-out attempts are audit-logged (`manager.approval.failed` / `.lockedOut`); a `429` carries a `Retry-After`. The UI then guides the waiter to have a manager sign in with their own account.
- **Idempotent** — each adjustment request carries an idempotency key, so a double-tap or network retry replays the original result instead of comping the line twice.
- **Unpaid lines leave only through a recorded path** — staff take a line off a bill by cancelling, comping or voiding it, never by editing the order; what was removed before payment has its own figure in the day summary
- Every adjustment is written to an **append-only `OrderAdjustment` ledger** (item, amount, type, `fromStatus`, reason, staff, **who approved it** — manager id or "override" — and timestamp) — the foundation for comp/void/waste reporting and for the day-end list of approved actions. The existing pre-kitchen cancel feeds the same ledger so food-waste reporting is complete.
- Backed by a generalised order-item state machine: terminal `comped` / `voided` statuses alongside `cancelled`, all part of the shared `NON_BILLABLE` set

---

## Receipt History

Available on Starter and above.

Each completed payment generates a uniquely numbered receipt (`YYYYMMDD-NNNN`, sequential per restaurant per day). The Receipts dashboard page provides:

**Filters**
- Date range (from / to)
- Payment method (cash / card / all; a mixed split shows under both)

**Receipt list**
- Paginated table (20 per page) with receipt number, table, date, payment method and total
- Click any row to open an itemised detail dialog
- Per-receipt PDF export (80mm thermal receipt format), also for staff who take payments
- An equal split shows what each person paid

**Sales export** *(Pro and Enterprise)*
- The chosen date range as **Excel** (a sheet of receipts and a sheet of lines) or **CSV** (receipts, or one row per product line); up to a year at a time
- Real dates in Istanbul time, money as numbers, a frozen header with filters; labels follow the panel's language, and the CSV its separators
- Refunds, discounts, cash and card parts, split, staff member, refund reason and manager approval are columns of their own, and each receipt's lines add up to its total
- Text that a spreadsheet could run as a formula is neutralised. The file is written without a third-party library, one export at a time, so a large one never slows the restaurants in service

**Plan enforcement**
- Receipts and Day Summary pages are visible to all plans, including the free tier
- Users without a qualifying plan see an upgrade card in place of the list, with a one-click path to the Subscription page
- The API returns 403 if the plan does not include `paymentTracking`; the UI handles this gracefully without an error page

---

## Day Summary Report

Available on Starter and above.

Select any calendar date and load an aggregate breakdown:

| Metric | Description |
|--------|-------------|
| Order Count | Number of sale receipts for the day; a bill paid in parts gives several |
| Total Revenue | Sum of all `totalAmount` values |
| Cash Revenue | Revenue from cash payments |
| Card Revenue | Revenue from card payments |
| Total Discount | Sum of all `discountAmount` values |
| Comps | Value comped off bills, from the `OrderAdjustment` ledger |
| Voids | Value voided/returned off bills |
| Waste | Value of items that had reached the kitchen (`fromStatus` ≠ pending) and were never sold |
| Removed before payment | Lines taken off a bill before the kitchen saw them |
| Avg Order Value | Sales before refunds ÷ number of sale receipts |

**Done with a manager's PIN** — at the top, one row per action over the approval limit or on a closed day's receipt: time, table, kind, amount, lines, who did it, who approved it and why, with filters by kind and by person. The same list is on the staff day report, in the PDF and in the day-end email. A day without any shows nothing.

**The business day** — a restaurant open past midnight sets the hour its day starts, and the whole night counts as one day in every report.

**Top Items table** — items ranked by quantity sold for the day.

**Top Adjustments table** — comped / voided / cancelled items ranked by value, with their type.

**PDF export** — generates an A4-format summary report via jsPDF + html2canvas.

---

## Day-End Report Email *(Pro and Enterprise)*

The same day-summary figures, delivered automatically. Owners opt in and pick a send hour; the report then arrives by email after each business day closes — no need to open the dashboard.

- **Opt-in, per restaurant** — off by default; a toggle plus an Istanbul send-hour selector (0–23) live on the Restaurant Settings page. The chosen hour defaults to 01:00 (day close + 1h buffer so late-night sales have settled)
- **Self-healing hourly job** — a cron tick works out which day is owed and whether it was already sent entirely from state, following the restaurant's own business-day start, so a day missed to a restart or downtime is sent at the next chance, and two ticks in the same day are idempotent (one email)
- **Contents** — revenue, receipt count, average bill, cash/card split, discount, comp/void totals, what was done with a manager's PIN and the top 5 products, in Turkish, with amounts in the currency's own format
- **Quiet on empty days** — a day with no sales, refunds, comps or voids is stamped and skipped (no email), which matters for the many inactive accounts; a failed send is retried hourly, six times at most
- **Plan-gated** — gated to Pro+ via the `dayEndReportEmail` plan feature; the settings endpoint and the job both enforce it, so a restaurant without the feature is never mailed; a grace period keeps it
- Shares one aggregation service with the on-screen Day Summary, so the emailed numbers are byte-for-byte identical to the dashboard

---

## Analytics

Five tabs share one date range (Today / Last 7 Days / Last 30 Days / a range of your own, up to a year), all on the restaurant's business day. A range that starts after it ends, or spans more than a year, is refused.

**Summary cards** — total and today's menu views, unique visitors, orders, revenue and average order value for the range.

| Tab | What it shows |
|-----|---------------|
| **Overview** | Daily menu views; revenue and orders by day |
| **Sales** | Revenue and menu traffic by hour, the peak hour, payment-method breakdown, top products with quantity and average price |
| **Staff** | A performance table per staff member: bills, orders sent, items served, average bill, revenue share, comps and voids. A deleted account keeps its row, without its name and tagged "Archived" |
| **Kitchen** | Kitchen tickets, items prepared, average prep time, prep time by hour and as a trend, slowest items |
| **Comp / Void** | Comp, void/refund, cancel, removed-before-payment and waste totals, their share of revenue, a trend, by staff, and the most-removed items |

The analytics tier (Basic / Standard / Advanced) gates the depth of each tab per plan. Top products aggregate inside PostgreSQL rather than pulling a year of sales rows into memory. Menu views and activity logs are kept for a limited time; a range that reaches further back shows those days as gaps with a note, not as zeros.

---

## Public Menu — Branding

Every public menu includes a "Powered by TRQR" watermark footer by default. The watermark:

- Is styled to match each template's color palette (dark on light themes, light/accent on dark themes)
- Is automatically hidden for Pro and Enterprise restaurants (`removeBranding` feature flag)
- Is never shown in the Dashboard print preview or Menu Designer preview mode
- Follows the `removeBranding` flag, which the backend resolves from the restaurant's active plan

---

## Print Export

- Select template and paper size (A3 / A4 / A5)
- Preview renders live in browser
- Prints through the browser's own dialog, where it can also be saved as a PDF
- Menu items with images show photo thumbnails in all templates, on paper and in the PDF
- English names and descriptions print when the menu is printed in English

---

## Admin Panel

Platform administrators have access to a separate panel at `/admin`.

**Overview**
- Platform totals: restaurants, users, menu views, revenue
- Plan distribution breakdown, with running trials and grace periods counted apart from paid plans

**Restaurant Management**
- List all restaurants with search (name, email, public ID)
- Change plan tier per restaurant
- Switch single features on or off independently of the plan
- Edit restaurant name
- Delete restaurant (transactional cleanup of all associated data)

**User Management**
- List all users with search
- Change user role
- Reset password
- Delete user

**Audit Logs**
- Filter by: action, actor (partial match), IP address, resource type, resource ID, status, date range
- Paginated results
- Detail view per log entry: full HTTP context, before/after diff in metadata, actor info

---

## Onboarding

New restaurants are guided through a checklist:
1. Restaurant details
2. First category
3. Menu items
4. Menu design (paid plans)
5. QR code

Each step tracks completion state independently. The checklist can be closed or skipped at any time and closes itself once every step is done.

---

## Security

### Email Verification

All accounts must verify their email address before they can log in.

**Verification flow**
1. User registers → verification email sent immediately
2. Account is hard-blocked from login until the email link is clicked
3. Stale refresh token cookies for unverified accounts are also rejected — no session-based bypass
4. Link contains a 256-bit random token (raw hex in email, SHA-256 hash stored in DB); expires in 24 hours

**Resend & email change before verification**
- Resend button with a 2-minute per-user cooldown (DB-tracked), 3 per hour per IP, and a Turnstile check from the second try
- Email address can be changed before verification — requires password confirmation; issues a new token

**Email delivery**
- Provider-agnostic service layer (SMTP today; another provider is one file)
- Default: Google Workspace SMTP via Nodemailer
- HTML template in Turkish or English, following the language of the page it was asked for on

### Email Change (Authenticated)

Verified users can change their registered email address from the Restaurant Management page.

**Flow**
1. User enters new email + current password in the change-email form
2. Password is verified server-side; new address is checked for uniqueness
3. A confirmation email (HTML with logo, in Turkish or English) is sent to the **new** address with a signed token (SHA-256 hash stored, 24 h TTL)
4. Until confirmed, the Restaurant page shows the pending address with a button that cancels the change
5. On confirmation, `user.email` is atomically updated; a final uniqueness check guards against race conditions (another user registering the same address between request and confirm)
6. If the token has expired or the address was taken, the confirmation page shows a clear error with a path to request a new link

**Security details**
- 60 s per-user resend cooldown (DB-tracked `emailChangeSentAt`)
- Hashed token storage — raw token never persisted
- Clearing all pending-change fields on cancel or successful confirm
- Edge case: if the address is claimed between request and confirmation, the pending change is cleared and `EmailNowTaken` is returned

---

### Authentication

- **JWT Access Tokens** — 15-minute expiry, verified on every protected request
- **Rotating Refresh Tokens with reuse detection** — HTTP-only refresh cookies (`Secure`, `SameSite=Strict`) that **rotate on every use** for both owner and staff sessions. Redis keeps one record per session that names the good cookie; a request bearing a used-up one means two parties hold the same cookie — a stolen-cookie replay — and force-logs-out the account. A short **grace window** absorbs the benign case (two browser tabs / a reload firing `/refresh` near-simultaneously) so it doesn't kick a legitimate user off every device. When the new cookie was never used, the answer was lost on a weak signal: the old one renews again and the lost one is withdrawn, so if it did reach somebody else, its next use ends every session. There is no DB token column, so an owner can also stay signed in on more than one device.
- **Session invalidation on credential change** — `change-password` and `reset-password` flog out every live session (access + refresh) via a per-user timestamp; `change-password` hands the current device a fresh token so the user who just changed their password stays signed in there while every other device is dropped.
- **Redis Token Blacklist** — Revoked access tokens blacklisted by JTI; checked on every authenticated request and about every 75 s on an open SSE stream
- **Staff PIN lock per account + network** — wrong PINs are counted before bcrypt runs, lock the account on that network only, and answer exactly like any other refused sign-in; the owner can lift the lock from the Staff page
- **No account enumeration** — Login returns one generic `InvalidCredentials` for both an unknown identifier and a wrong password, and the not-found path burns a cost-matched bcrypt so timing doesn't reveal existence either; resend-verification answers an unknown email exactly like a real send. The true reason is still recorded in the audit log.
- **Progressive CAPTCHA, outage-safe** — Cloudflare Turnstile triggered after repeated failed login attempts; verification fails safe on a provider outage (5 s timeout → `503` with `Retry-After`, never a hung request)
- **Owner login lock per account + IP** — wrong passwords count per account and IP in a one-hour window. Ten from one IP lock the account for that IP only, so the owner's own device still gets in; a backstop locks the whole account for 15 minutes after 50 failures across all IPs, and a device the owner has signed in on before is spared that wider lock. Both locks are checked before bcrypt and answer `429 AccountTemporarilyLocked` with `Retry-After`, which the sign-in button counts down. A correct password clears only its own IP's count, so the owner logging in doesn't wipe the count of an attack in progress
- **bcrypt Password Hashing** — Passwords hashed before storage; never stored in plaintext
- **Logout always works** — it never falls back to an unverified decode (an invalid cookie is simply cleared), and it ends the whole session, so neither a copied cookie nor a renewal on its way at that moment brings it back
- **Text stays text** — what people type is stored as typed and escaped where it is shown; a menu heading like "Kids <12" reads the same everywhere. Keys that could reach an object's prototype are dropped from every request body
- **Enforced Content-Security-Policy** — scripts run only from the site itself, Cloudflare's Turnstile and analytics hosts, or with a per-request nonce, and violations are reported
- **Email lookups ignore case**, and usernames can't contain `@`, so a username can never be mistaken for an email
- **Atomic signup** — User + Menu + Restaurant are created in a single transaction, so a mid-sequence failure can't leave a half-provisioned account
- **Rate Limiting, actor-keyed and outage-safe** — Per-IP progressive limiter on auth endpoints; global limiter across all API routes keyed by **verified actor id** (owner/staff) rather than IP, so a restaurant behind one NAT isn't throttled collectively, with a separate wider bucket for guest menu views. Every limiter store falls back to an in-process memory store when Redis doesn't answer, and skips Redis entirely while the connection is down, so an outage neither returns 500s on every route nor lifts the limits
- **Dedicated manager approval PIN** — A manager can set an approval PIN separate from their login PIN; once set, only it green-lights discounts, comps, voids and refunds past the limit, so a PIN entered in front of other staff never doubles as a login credential (the check is brute-force-locked either way)
- **Forgot Password** — Secure token-based reset flow:
  - 256-bit random token; SHA-256 hash stored in DB — raw token never persisted
  - 1-hour TTL; one-time use (cleared immediately on consumption)
  - Per-account 60-second resend cooldown; per-IP 5/hour rate limit
  - All active sessions invalidated on successful reset
  - Reset email in Turkish or English via SMTP
  - No user-enumeration — endpoint always responds with 200 regardless of whether the email exists

---

## Trial & Plan Lifecycle

Every new account starts on the **Pro plan** with a **3-day free trial**. No credit card is required.

**Trial period**
- New registrations are placed on the Pro plan with `trialEndsAt = registration time + 3 days`; the trial plan and length are config values, and expiry checks use the configured trial plan
- Full Pro access during the trial: all nine designs, the kitchen display, campaigns, table ordering and the rest
- A countdown banner is shown in the dashboard during the trial

**Expiry → grace period**
- When a trial or a paid term ends (detected lazily on the next request, or by the nightly job), the plan drops and a **3-day grace period** begins. The nightly job records the end if the owner hasn't been back, so nobody gets a fresh window by signing in weeks later
- A warning banner on every dashboard page shows the enforcement date and an "Upgrade Plan" shortcut; the dashboard opens exactly what the server still runs
- No data is modified during grace

**What grace keeps — and what it doesn't**
- Grace keeps **what the restaurant already uses, from the plan it actually had** (stored as `gracePlan`, so grace never opens a feature the restaurant didn't have before): taking payments, receipts, the sales export and the day summary, listing / editing / pausing / removing campaigns, a PDF menu that is already uploaded, guest table ordering, the kitchen display, the day-end email, and analytics
- Anything that **creates something new** is gated on the current plan: a new campaign, setting a custom address, a PDF upload, AI menu import, a new kitchen account, or creating / reactivating staff past the current seat limit
- Routes opt in to grace explicitly (`requireFeature(name, { duringGrace: true })`), so a new feature is plan-gated by default and never opened by a lapsed plan by accident

**Enforcement**

After the grace period (lazily on the next request, or by the nightly job), the new plan's limits are applied:
- **Tables** — clamped to the plan limit from the highest number down; a table with an open bill or with paid dishes still in the kitchen counts as in use and is kept. Staff assignments of removed tables are deleted
- **Categories / items per category** — kept in display order up to the limit; campaign scopes drop whatever was removed
- **Item images** — counted across the menu; images beyond the plan's count are removed from the highest-order items first
- **Menu design** — a design the plan doesn't include resets to Bistro (`classic`)
- **Kitchen accounts** — deactivated when the new plan has no kitchen display, *before* the seat limit is applied, so the remaining seats go to accounts that can still work
- **Custom menu address** — **held for 90 days** (`menuSlugReleaseAt`) instead of deleted. It keeps resolving to the same menu and nobody else can take it, while new QR codes, table QRs and the sitemap switch to the permanent id; the QR and Restaurant pages show the date the old address stops working. Upgrading before that date brings the same address back. After it, the address stops resolving at once and the nightly job releases it

---

## SEO & Marketing

- **Dynamic SEO Landing Pages**: Multiple dedicated landing pages (QR Menu, Digital Menu, Contactless Menu) optimized for search engines in both Turkish and English.
- **Service & Product Pages**: Specialized pages detailing pricing, system features, and example templates.
- **Dynamic Meta Tags**: Full Open Graph and Twitter Card support on all marketing pages via React Helmet Async.
- **Contact**: Contact pages in both languages with a direct email address for support and enterprise inquiries.

---

## Blog System

A lightweight, fully integrated blog system for content marketing and user education.

- **Blog Index**: A grid of articles with category, excerpt and reading time.
- **Article Pages**: Articles in sections with headings and related posts.
- **Bilingual Content**: Separate articles for Turkish (`/blog`) and English (`/en/blog`) audiences.
- **SEO Optimized**: Each post includes custom meta tags, canonical URLs, and structured data ready for search engines.

---

## Restaurant Settings

Configurable per restaurant from the Restaurant Management page:

| Setting | Description |
|---------|-------------|
| **Restaurant Name** | Display name shown on the public menu header |
| **Table Count** | Number of active tables; clamped to plan limit |
| **Established Year** | Optional founding year shown on supported menu templates |
| **Currency** | Display currency for all prices (see below) |
| **Business Day Start** | The hour a business day begins, for restaurants open past midnight |
| **Custom Menu URL** | Short slug for the public menu (Pro and Enterprise) |
| **Email** | Change the registered email address with confirmation flow |
| **Password** | Change account password |

---

## Multi-Currency Support

Restaurants can configure the currency used throughout the platform — in the dashboard, on the live public menu, on receipts, in analytics totals, and in print exports.

**Supported currencies**

| Code | Symbol | Name |
|------|--------|------|
| TRY | ₺ | Turkish Lira (default) |
| USD | $ | US Dollar |
| EUR | € | Euro |
| GBP | £ | British Pound |

**Where the currency symbol appears:**
- All price columns in Table Management (order accumulation and bill view)
- Payment steps — totals, subtotals, discount breakdown
- Receipt PDF exports
- Day Summary Report — revenue KPIs and top-item revenue
- Analytics — revenue cards and charts
- Print Menu export — item prices in all nine designs
- Public guest menu — item prices across all nine designs

**Implementation:**
- Currency stored as a `VARCHAR(8)` column (`currency`) on the `Menu` model; default `TRY`
- Updated via `PUT /api/menu/currency` (authenticated, Zod-validated)
- Frontend: `CurrencyContext` (React context + `useCurrency()` hook) provides `currencyCode` and `currencySymbol` to all dashboard and payment components; initialised from the menu fetch on Dashboard mount
- Public menu: `MenuCurrencyContext` (a React context in `publicMenu/menuContexts.ts`) resolved from the `getMenuByPublicId` response

---

## Legal & Privacy

- Privacy policy, terms of use, KVKK information notice and cookie policy, each in Turkish and English and linked from every public page; a new account accepts the terms at sign-up
- Retention periods and cookie lifetimes in the texts come from the same configuration the server uses, and a test holds the two together
- All cookies are strictly necessary, so there is no consent banner to click away
- Guest menu views are counted with a pseudonym that changes every day, not with an IP address

---

## Internationalization

Every user-facing string in the dashboard, public menu, and error messages is localized in:
- **Turkish** (primary language)
- **English**

The panel's language is picked per device from the top bar. The guest menu's language is a setting of its own on the Menu Design page.
