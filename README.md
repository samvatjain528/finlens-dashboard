# FinLens — Finance Dashboard

A clean, dark-themed single-page finance dashboard built with vanilla JavaScript and Chart.js.

---

## 🚀 Quick Start

No build tools, no npm, no dependencies to install.

```bash
# Option 1 — Just open the file
open index.html

# Option 2 — Serve locally (avoids any CORS issues)
npx serve .
# or
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

---

## 📋 Features

### Dashboard Overview
- **4 Summary Cards** — Total Balance, Income, Expenses, and Transaction Count with savings rate indicators
- **Monthly Cash Flow Chart** — Line chart comparing income vs expenses over the last 6 months (Chart.js)
- **Spending Breakdown Donut** — Visual category breakdown of all expenses with a custom legend
- **Recent Transactions** — Quick-view table of the 5 most recent entries

### Transactions Section
- Full table of all 60+ pre-loaded transactions
- **Search** — Filter by description or category keyword
- **Filter dropdowns** — By type (income/expense), category, and month
- **Column sorting** — Click any column header (Date, Description, Amount) to sort ascending/descending
- **Pagination** — 10 transactions per page with navigation controls
- **Admin actions** — Edit and delete buttons per row (Admin role only)

### Role-Based UI
Switch roles via the dropdown in the sidebar:

| Feature | Admin | Viewer |
|---|---|---|
| View all data | ✅ | ✅ |
| Add transaction | ✅ | ❌ |
| Edit transaction | ✅ | ❌ |
| Delete transaction | ✅ | ❌ |

Role is persisted in `localStorage` across sessions.

### Insights Page
- **Top Spending Category** — Ranked bar breakdown of all expense categories
- **Month-over-Month Change** — % change in spending vs the previous month (color-coded: green = less spending, red = more)
- **Savings Rate** — Income minus expenses as a percentage, with health indicator
- **Average Monthly Expenses** — Calculated across all recorded months
- **Monthly Spending Bar Chart** — Highlights the most recent month in gold
- **Income vs Expenses Comparison** — Side-by-side monthly comparison chart

### Additional
- **Export CSV** — Download all transactions as a `.csv` file
- **LocalStorage Persistence** — All added/edited/deleted transactions persist across browser refreshes
- **Toast Notifications** — Feedback on save, update, delete, and export actions
- **Responsive Layout** — Sidebar collapses on mobile with a hamburger menu; grid adapts to screen width

---

## 🛠 Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Vanilla JS (ES6+) | Zero setup, fully portable, easy to evaluate |
| Charts | Chart.js 4.4 (CDN) | Mature, well-documented, great defaults |
| Styling | Pure CSS with variables | Full control, no framework overhead |
| Fonts | Playfair Display + Plus Jakarta Sans (Google Fonts) | Distinctive pairing — editorial display + clean body |
| State | In-memory JS + localStorage | Simple, effective, no boilerplate |
| Persistence | localStorage | Transactions and role survive refresh |

---

## 🗂 Project Structure

```
finance-dashboard/
├── index.html      ← Entire application (HTML + CSS + JS, self-contained)
└── README.md
```

The entire app lives in one file for maximum portability. In a production setting this would be split into:
```
src/
├── components/    (Dashboard, Transactions, Insights, Modal)
├── state/         (transactions store, role store)
├── utils/         (formatters, filters, exporters)
└── styles/        (CSS modules or Tailwind config)
```

---

## 🧩 State Management Approach

State is managed via plain JavaScript module-level variables with a clear update cycle:

```
User Action → Update State → Save to localStorage → Re-render affected view
```

Key state variables:
- `transactions` — master array of all transaction objects
- `role` — current user role ('admin' | 'viewer')
- `filteredTx` — derived filtered/sorted view of transactions
- `sortField` / `sortDir` — current sort state
- `currentPage` — pagination state

This mirrors how a Context + useReducer pattern works in React, just without the framework layer. Easy to migrate if needed.

---

## 🎨 Design Decisions

- **Dark theme by default** — reduces eye strain and looks professional in a finance context
- **Gold accent (#e6a817)** — conveys value, wealth, and trust without being gaudy
- **Playfair Display for numbers** — serif numerals look more "financial" and are easier to scan
- **Colored top-border on stat cards** — quick visual scanning without overwhelming color
- **Empty states** — all tables handle zero-result states gracefully with descriptive messages

---

## 📦 Mock Data

60 pre-seeded transactions covering October 2024 – March 2025, with realistic:
- Salary and freelance income
- Food, transport, bills, shopping, health, entertainment categories
- Varied amounts and dates

All data is editable in-app (Admin mode) and persists to localStorage.
