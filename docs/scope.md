# Stock Control — project scope

A simple stock management app built with Laravel 13, intended as a portfolio project.

---

## What it does

- **Products** — add, edit, and delete products (name, SKU, prices, quantity, category)
- **Stock movements** — log entries every time stock comes in or goes out
- **Search** — in products
- **Pagination** — in products and stock movements
- **Authentication** — login/logout via Laravel Breeze (single user type, no roles)

---

## Out of scope

- User roles or permissions
- PDF / CSV export
- Charts or analytics
- Email notifications
- REST API

---

## Stack

- Laravel 13
- Laravel Breeze (Blade)
- Tailwind CSS
- MariaDB

---

## Data model

| Model | Key fields |
|---|---|
| `User` | name, email, password |
| `Product` | name, sku, buying_price, selling_price
| `StockMovement` | product_id, type (in/out), quantity, created_at, party, price |

Relationships: `StockMovement` belongs to `Product`.

---

## Pages & routes

| Route | Description |
|---|---|
| `GET /dashboard` | Summary cards
| `GET /products` | Product list with search
| `GET /products/create` | New product form |
| `GET /products/{id}/edit` | Edit product form |
| `DELETE /products/{id}` | Delete product |
| `GET /stock-movements` | Stock movement list with search
| `GET /stock-movements/create` | New stock movement form |
| `GET /stock-movements/{id}/edit` | Edit stock movement form |
| `DELETE /stock-movements/{id}` | Delete stock movement |

All routes behind `auth` middleware.

---

## Build order

1. Auth — Breeze install, nothing to customise
2. Migrations + Models + Relationships
3. Seeders — categories and sample products
4. Categories CRUD
5. Products CRUD
5. Stock Movements CRUD

---