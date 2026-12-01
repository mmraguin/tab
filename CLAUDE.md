# tab — Claude Reference

> Read MEMORY.md before starting any session. Move resolved entries to MEMORY-ARCHIVE.md when a feature is stable and unlikely to change.

---

## What this is

Mobile-first personal budget dashboard (Philippines, PHP). Static files: `index.html`, `style.css`, `scripts/app.js`, plus PWA files (`manifest.webmanifest`, `sw.js`) and `Images/` (`favicon.png` = favicon, apple-touch-icon and manifest icon; `logo.png` = wordmark). No framework, no build step. GitHub Pages — push to main, live in ~30 seconds. Read-only: data comes from Google Sheets via Apps Script GET endpoint.

```
WEBHOOK = 'https://script.google.com/macros/s/AKfycbxpw8-x47yAOgE8pez3NU3hPddIXJH4cM3a6Hq9G7vx9Es8CnHDHQOuH4aAyzpxdbWQfw/exec'
```

**Tab and logger use different webhooks on purpose.** The logger's write `WEBHOOK` (`...AKfycbwfl8...`) and its `TAB_WEBHOOK` (`...AKfycbxy2z...`) are separate deployments from the one above. Never copy one into another repo.

---

## Files and scripts (what each one does)

| File | What it does |
|------|--------------|
| `index.html` | Page shell: top bar, six tab pages, bottom nav, bottom sheets. Loads `style.css` and `scripts/app.js`. |
| `style.css` | All styling and colour tokens. |
| `scripts/app.js` | The whole app: fetches the sheet via `WEBHOOK`, parses it, caches it (`tab_v1`), and draws every tab, chart, search and notification. Also registers the service worker. |
| `sw.js` | Service worker. Caches the app shell so tab opens offline. Never caches sheet data. Must stay in the repo root (a service worker can only control its own folder and below). Bump `CACHE` when shell files change. |
| `manifest.webmanifest` | Makes tab installable on a phone: name, colours, icon. |
| `Images/favicon.png` | Browser-tab favicon. |
| `Images/app.png` | App icon: the home-screen / install icon (manifest and apple-touch-icon). |
| `Images/logo.png` | Wordmark in the nav and Home greeting. |
| `.gitignore` | Ignores `.DS_Store`. |
| `ROADMAP.md` | Open work only. |
| `MEMORY.md` / `MEMORY-ARCHIVE.md` | Active decisions / resolved history. |

---

## Active Projects

See MEMORY.md for full context. Current in-flight:

- **Bank statement reconciliation (Feature 2)** — not built. Scoped: CSV-first (GCash, Maya, UnionBank), PDF harder (UnionBank Credit). Match on date + amount against Activity sheet, write via logger webhook.

---

## Rules — follow these exactly

**Code style**
- `var` only — never `let` or `const`
- Function declarations, not arrow functions
- String concatenation — no template literals
- All styles go in `style.css`, never inline beyond layout values

**Dates — critical**
- Always use `parseDate(v)`. Never parse raw date strings.
- Apps Script serializes dates as UTC ISO (`2026-01-31T16:00:00.000Z`). In UTC+8, that's Feb 1 locally. `parseDate` handles this via UTC extraction → local Date construction.

**Goals tab**
- Goal progress = `available / target` where `target = yearlyGoal > 0 ? yearlyGoal : goal * 12`. Never use `totalAssigned` as fallback — causes fake 100% when goal fields are blank.
- Goals are the Budget categories in the Sinking, Emergency and Goals groups. Each is a swipeable card (one at a time); the pills above filter by group and drive the total, breakdown donut and carousel together.
- The progress chart uses the Budget sheet's own monthly `available` values (history) and projects at the monthly goal, or target ÷ 12 when the monthly goal is blank (labelled as such).

**Shared screen pattern (Home, Accounts, Goals, Budget, Insights)**
- Hero card (label + eye + big number) → three-number strip → breakdown card. Built with `heroCard()`, `strip()`, `breakdownCard()`.
- The eye hides only each tab's headline number (`money(n, true)` / `hshort`). Everything else stays visible.
- Never show cached balances as current: the header sync line shows "Updated", "Saved copy" or "Offline" with the age.

**Category identity**
- One colour per group (`--c-fixed`, `--c-essentials`, ...) and one icon per category (`CAT_ICON` regex list, falling back to `GROUP_ICON`). Add new category names to `CAT_ICON`.

**Accounts**
- Each account card uses its own 125° brand-inspired gradient (`ACC_TONE` in `scripts/app.js`, `.acc-*` in `style.css`); dark text on BanKo, UnionBank Gold/PlayEveryday, Maribank, Maya, Shopee; white on BDO, BPI, CIMB, GCash, Grab. Cash has no gradient. Keep these in sync anywhere an account card appears.
- Account names must exactly match `ACCOUNTS` array and Activity sheet col L / AccountSnapshot col B.
- `AccountSnapshot` (col E = Actual Balance) is the preferred source. Activity `Balance` rows are fallback only.

**Adding UI sections**
- New tab content goes in the appropriate `view*()` function in `scripts/app.js`; wire its tab in `index.html` (`.nav-item`) and `TABS`.
- New CSS classes go in `style.css`. Later blocks (v4–v8) override earlier ones; keep new rules at the end or fold them in.
- Use the tokens in `:root` (`--primary`, `--success`, `--warning`, `--error`, `--c-*`). Colour is never the only signal — pair it with text or an icon.

---

## Architecture

```
Google Sheets (Apps Script)
    │  HTTP GET → JSON { budget, activity, snapshot, accountSnapshot }
    ▼
normalize() → raw {b, a, s, as}   (all months kept)
parseMonth(raw, month, year) → P  (categories, txns, accBals, netWorth, nwSeries, rta, ...)
    │
    ├── viewHome()      hero net worth, strip (Left to assign / Spent / Income), tiles, spending, goals, recent
    ├── viewAccounts()  pills → hero → strip → donut → net worth line → card carousel → detail + balance history
    ├── viewActivity()  type chips, date-grouped transactions; memo leads each row
    ├── viewBudget()    Left to assign hero → strip → "where it's assigned" donut → group cards (tap → sheet)
    ├── viewGoals()     pills → hero → strip → donut → goal carousel → detail + progress chart
    └── viewInsights()  period chips → spending hero → strip → category donut (tap to drill) → net worth line
```

Top bar: month switcher + freshness line, global search (all months), bell (dismissible notifications), refresh. Floating "Log" button opens the logger. Bottom sheets: transaction, category, group, account, notifications.

**Cache:** `localStorage` key `tab_v1` → `{ b, a, s, as, ts }` (raw sheet arrays). Rendered on boot before fetch, refreshed on every successful fetch. **Do not change this key or shape** — the logger reads it on the same origin (`mmraguin.github.io`). Other keys: `tab_hide` (eye), `tab_dismissed` (notifications).

**PWA:** `sw.js` caches the app shell only (network first). Sheet data is never cached by the service worker. Bump `CACHE` in `sw.js` when adding shell files.

**Companion app:** `mmraguin.github.io/logger/` handles all writes (log transactions, reconcile accounts). Tab is read-only.

---

## Reference

### Constants

```javascript
var ACCOUNTS = [
  'BanKo', 'BDO', 'BPI', 'Cash', 'CIMB', 'GCash', 'Grab Wallet', 'Maribank', 'Maya', 'Shopee Pay', 'UnionBank', 'UnionBank Credit'
];

var GORDER = [
  'Balance', 'Income', 'Fixed', 'Essentials', 'Pets', 'Lifestyle',
  'Sinking', 'Emergency', 'Goals'
];
```

### Key computed values

| Value | Source | Used in |
|-------|--------|---------|
| Left to Assign | MonthSnapshot col J (index 9) | Budget hero, Home strip, notifications |
| Available | Budget col P (index 15) | Every category card |
| Net worth | AccountSnapshot col J (index 9), one total row per month matched via col I (index 8) date | Home + Accounts hero |
| Goal target | `yearlyGoal > 0 ? yearlyGoal : goal * 12` | Goals tab, Home goals |

### Color tokens

| Token | Meaning |
|-------|---------|
| `--primary` | Interactive / active / selected (lavender) |
| `--success` / `--warning` / `--error` | State colours, always with text or an icon |
| `--c-fixed`, `--c-essentials`, `--c-pets`, `--c-lifestyle`, `--c-sinking`, `--c-emergency`, `--c-goals` | Category group identity |

### Budget Sheet (filter by `row[5]` — MonthStart)

| Index | Field | Stored as |
|-------|-------|-----------|
| 2 | GroupID | `grpId` |
| 3 | CategoryID | `catId` — primary key |
| 4 | GroupSort | `grpSort` |
| 7 | Category name | `cat` |
| 8 | YearlyGoal | `yearlyGoal` |
| 9 | MonthlyGoal | `goal` |
| 11 | ManualAssigned | `assigned` (no rollovers) |
| 12 | AssignedThisMonth | `totalAssigned` (includes rollovers) |
| 13 | Activity | `activity` (negative = spent) |
| 14 | RolloverPrevMonth | `rollover` |
| 15 | AvailableThisMonth | `available` — **hero number** |
| 16 | NeededThisMonth | `overspent` |

### Activity Sheet (filter by `row[7]` — BillingCycle)

| Index | Field | Notes |
|-------|-------|-------|
| 4 | CategoryID | Join key → Budget row[3] |
| 6 | TransactionDate | Display date |
| 7 | BillingCycle | Period filter |
| 12 | Category | Name (shown as secondary line) |
| 13 | Group | Drives category colour |
| 14 | Memo | **Leads each Activity row** |
| 8 | Type | Income / Expense / Transfer / Balance / Reimbursement / Reconciliation |
| 9 | Amount | Negative = expense |
| 10 | Merchant | Payee |
| 11 | Payment Method | Must match ACCOUNTS |

Balance rows (`row[8] === "Balance"`) are snapshots, not transactions — not month-filtered, used as account balance fallback.

### MonthSnapshot Sheet (filter by `row[0]` — BillingCycle)

| Index | Field | Notes |
|-------|-------|-------|
| 2 | ExternalInflow | Income received |
| 5 | AssignedThisMonth | Total assigned |
| 6 | TrueExpense | Monthly outflow |
| 7 | CashEnd | (unused directly — net worth now comes from AccountSnapshot) |
| 9 | AvailableToAssign | **Left to Assign** |

### AccountSnapshot Sheet (filter by `row[0]` — BillingCycle for per-account rows)

| Index | Field | Notes |
|-------|-------|-------|
| 1 | Payment Method | Must match ACCOUNTS |
| 2 | TrueBalance | Opening balance |
| 3 | NetCashImpact | Net flow |
| 4 | Actual Balance | Closing balance — shown per-account in Accounts tab |
| 8 | (date) | Month key for the net worth total row (one row per month) |
| 9 | Net worth total | **Total net worth — Accounts tab hero** |

### Retired

The 🔍 debug panel and the pull-to-refresh gesture were not carried into the redesign. The previous tab (Plan/Spend/More tabs, serif theme) is archived in the sibling `tabv2` folder.
