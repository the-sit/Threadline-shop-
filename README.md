# Zuri Boutique — Shop Manager

A complete management system for a clothing shop store: dashboard, point-of-sale,
inventory/stock, expenses (money usage), and profit reports.

## What's inside

| Page | What it does |
|---|---|
| **Dashboard** | Today's sales, monthly revenue, net profit, stock value, low-stock alerts, 14-day sales trend chart, sales by category, money-flow breakdown, recent sales, top products |
| **Sales / POS** | Tap products to build a sale, choose payment method (Cash, M-Pesa, Tigo Pesa, Airtel Money, Card, Bank Transfer), complete the sale — stock is deducted automatically. Full sales history with per-sale profit; voiding a sale restores stock |
| **Inventory** | All products with cost price, selling price, margin %, and **stock remaining**. Add/edit/delete products, restock in one click, filter by category and stock level |
| **Expenses** | Record money usage: rent, salaries, utilities, transport, marketing, supplies… with a "where money goes" breakdown |
| **Reports** | This Month / Last 30 Days / All Time — revenue, cost of goods, gross profit, expenses, net profit, profit margin, daily performance, category performance, top products. Export any data as CSV |
| **Settings** | Shop name, currency, low-stock threshold, database connection fields, JSON backup export, demo data reset |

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
