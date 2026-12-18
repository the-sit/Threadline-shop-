# Zuri Boutique — Shop Manager

A complete management system for a clothing shop store: dashboard, point-of-sale,
inventory/stock, expenses (money usage), and profit reports.

## What's inside

| Page | What it does |
|---|---|
| **Dashboard** | Today's sales, monthly revenue, net profit, stock value, low-stock alerts, 14-day sales trend chart (round axis values, and date labels that thin out automatically so they never overlap on a phone), sales by category, money-flow breakdown, recent sales, top products |
| **Sales / POS** | Tap products to build a sale, choose payment method (Cash, M-Pesa, Tigo Pesa, Airtel Money, Card, Bank Transfer), complete the sale — stock is deducted automatically. Full sales history with per-sale profit; voiding a sale restores stock |
| **Inventory** | All products with cost price, selling price, margin %, and **stock remaining**. Add/edit/delete products, restock in one click, filter by category and stock level |
| **Expenses** | Record money usage: rent, salaries, utilities, transport, marketing, supplies… with a "where money goes" breakdown |
| **Reports** | This Month / Last 30 Days / All Time — revenue, cost of goods, gross profit, expenses, net profit, profit margin, daily performance, category performance, top products. Export any data as CSV |
| **Settings** | Shop name, currency, low-stock threshold, database connection fields, JSON backup export, demo data reset |

## Install it like an app (Android + iPhone)

The shop manager is a full **PWA**, so it can live on the phone's home screen and
run offline:

- **Android / Chrome** — open the site, then use the **Install app** card in
  *Settings* (or the browser's own install prompt). It launches full-screen with
  no address bar and keeps working without internet.
- **iPhone / Safari** — open the site in Safari, tap **Share → Add to Home
  Screen**. It then opens full-screen like a native app.
- Data still lives in the browser, so the installed app keeps your shop data.

What makes it installable: `manifest.json` (standalone display, themed
splash, 192/512 + maskable icons, quick shortcuts to *New sale* and *Stock*), a
service worker (`sw.js`) that caches the app shell for offline use, the iOS meta
tags and `apple-touch-icon`, and HTTPS (GitHub Pages provides it).

## Dark mode

A **deep-blue dark theme** sits on top of the same design tokens:

- **Auto / Light / Dark** switch in *Settings → Appearance*; **Auto** follows the
  phone's system setting and re-applies live when the system flips.
- The choice is saved and applied **before the first paint**, so there is no
  white flash on launch, and the phone's status bar (`theme-color`) matches.
- Charts, tables, badges, modals and the glass nav all read their colours from
  the active theme — nothing is hard-coded to the light palette.

## Mobile experience

On phones the sidebar is replaced by a floating **iOS-style glass navigation bar**
that sits above the content:

- **Liquid-glass pill** — `blur(52px) saturate(210%)` so content visibly melts behind it, a specular streak, a bright rim, frosted grain, and a luminous edge around the notch (deeper `blur(56px)` and a blue-tinted pane in dark mode)
- Five tabs — **Home · Sell · Stock · Expenses · Reports** — each with its own gradient tint from the shop palette
- The active tab lifts into a white circle that pops out of the bar, while the glass is masked so a matching notch opens around it (the notch slides between tabs)
- Stock tab carries a low-stock badge that rides onto the active orb
- **Settings** stays one tap away on the avatar in the top bar (it gets an accent ring while you're on that page)
- Safe-area aware (`env(safe-area-inset-*)`) so it clears the iPhone home indicator, and 16px form fields so iOS Safari never zoom-jumps on focus

Breakpoints:

| Width | Layout |
|---|---|
| > 1100px | Sidebar + full desktop grids |
| 861–1100px | Sidebar, single-column content grids |
| ≤ 860px | Sidebar hidden, glass bottom nav appears, 2-up KPI tiles, scrollable tables |
| ≤ 560px | Tighter padding, smaller orb/bar, page subtitle hidden |
| ≤ 400px | Compact bar (60px), smallest labels |
| Landscape ≤ 900×520px | Shorter bar so the nav never eats the viewport |

## How the calculations work

- **Revenue** = sum of all sale totals
- **Cost of Goods (COGS)** = sum of (quantity × cost price) for everything sold
- **Gross Profit** = Revenue − COGS
- **Net Profit** = Gross Profit − Expenses
- **Profit Margin** = Net Profit ÷ Revenue × 100
- **Stock Value** = sum of (stock remaining × cost price)

## Current mode: Demo

Data is saved in the browser (localStorage) so you can explore freely. The
**Settings → Database Connection** page has fields for your Supabase project URL
and anon key — when you share your database details, the system switches to live
cloud storage with no code changes needed.

## Files

- `index.html` — the entire system (UI, charts, logic) in one self-contained file
- `manifest.json` — PWA manifest: name, icons, standalone display, shortcuts
- `sw.js` — service worker: offline shell (network-first pages, cached assets)
- `icons/` — app icons (192, 512, maskable, Apple touch icon, favicon)
- `.github/workflows/static.yml` — deploys the repo to GitHub Pages on every push to `main`
