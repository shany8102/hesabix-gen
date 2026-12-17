# Hesabix — حسابیکس

## Run your shop. Keep your books. Own your data.

Hesabix is a desktop app for shops that want simple sales and real accounting
in one place. It works on your own computer. It works offline. No cloud account
is needed.

Use it for a supermarket, a clothing shop, a small wholesale business, or any
shop that sells products or services.

---

## Why you will like it

**One app instead of many files.**
No more scattered spreadsheets, handwritten notes, and separate invoice apps.
Customers, products, stock, sales, cash, banks, and accounts live together in
one private database.

**Your data stays yours.**
Everything is stored in a local SQLite file on your computer. Optional
encrypted backups protect it with AES-256.

**Real accounting, not just invoices.**
Hesabix keeps a proper double-entry ledger. Every sale, purchase, and payment
posts a balanced journal entry. Reports you can trust come out of the box.

**Built for Persian and English.**
Switch between Persian (right-to-left, Jalali dates) and English
(left-to-right) at any time. Invoices print in PDF with correct Persian
shaping.

**Fast and modern.**
A clean sidebar, command palette (`Ctrl+K`), keyboard shortcuts, dark and
light glass themes, a system tray, and live refresh between screens.

**Smart when you want it.**
Optional AI is off by default. When you turn it on, it can suggest categories,
read receipts, find duplicates, and forecast sales. AI never changes your
financial records on its own.

---

## What it does

| Area | What you get |
| --- | --- |
| 🏠 **Home & Dashboard** | Key numbers at a glance: today's sales, cash and bank balance, money owed to you and by you, low-stock alerts, sales trends, top products. |
| 👥 **Parties** | Customers and suppliers in one list with balances, statements, and related invoices. Import from CSV and export to Excel. |
| 📦 **Products** | Items and services with barcode, SKU, category, price, tax rate, and reorder point. |
| 🏷️ **Inventory** | Stock levels, movements, adjustments, low-stock alerts, and valuation by FIFO, LIFO, or average cost. |
| 🛒 **Sales** | Invoices with discounts, tax, returns, and payments. Print Persian or English PDFs. Get reminded about unpaid bills. |
| 🧾 **Purchases** | Supplier bills, stock-in, returns, and supplier payments. |
| 🏦 **Banking & Cash** | Cash and bank accounts, transfers, statement import, and reconciliation. |
| 📒 **Accounting** | Chart of accounts, balanced journal entries, posting, reversal, fiscal years, and periods. |
| 📈 **Reports** | Balance sheet, income statement, trial balance, cash flow, ratios, tax summary, and aging — with export to PDF and Excel. |
| 🔧 **Tools** | Encrypted backup and restore, notifications, CSV import wizard, and a central export hub. |
| ⚙️ **Settings** | Language, theme, company details, database, email, AI, taxes, and updates. |

---

## Screenshots

<!-- How to add the four images: 1. Start the app with `python -m app.main`.
     2. Open each screen: Home, Dashboard, Sales, Reports. 3. Take a
     screenshot of the window (on Windows, press Win+Shift+S, or use the
     Snipping Tool). 4. Save it in the `docs/screenshots/` folder of the
     `hesabix-gen` repository (https://github.com/shany8102/hesabix-gen) as
     `home.png`, `dashboard.png`, `sales.png`, or `reports.png`. Use the same
     name as the screen, in lower case. -->

| Home | Dashboard |
| --- | --- |
| ![Home screen](docs/screenshots/home.png) | ![Dashboard screen](docs/screenshots/dashboard.png) |
| **Home** — summary, quick actions, and activity. | **Dashboard** — key numbers, trends, and alerts. |

| Sales | Reports |
| --- | --- |
| ![Sales screen](docs/screenshots/sales.png) | ![Reports screen](docs/screenshots/reports.png) |
| **Sales** — invoices, discounts, tax, and payments. | **Reports** — balance sheet, income statement, and more. |

**How to add these images:** Start the app with `python -m app.main`. Open
Home, Dashboard, Sales, and Reports. Take a screenshot of each window (on
Windows, press `Win+Shift+S` or use the Snipping Tool). Save them in the
`docs/screenshots/` folder of the `hesabix-gen` repository
(<https://github.com/shany8102/hesabix-gen>) as `home.png`, `dashboard.png`,
`sales.png`, and `reports.png`. The names must match in lower case.

---

## Who it is for

- Shop owners and managers who want clear numbers without an accountant on
  speed dial.
- Small bookkeeping offices that serve several shops.
- Businesses that need Persian right-to-left support, or teams that prefer
  English.
- Anyone who wants strong security and no monthly cloud bill.

---

## Get started

```bash
pip install -r requirements.txt
python -m app.main          # start the app
```

Runs on Windows 10/11 (installer included), and from source on Linux and macOS.

---

**Hesabix — simple enough for every day, solid enough for real books.**
