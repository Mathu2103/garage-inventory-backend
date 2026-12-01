<div align="center">

# Garage Inventory Management System — Backend

### Django REST API for managing garage inventory, suppliers, stock movements, sales, and purchase orders.

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0.1-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-API-red?logo=django)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-black)

</div>

---

## Overview

The Garage Inventory Management backend is a Django REST Framework API for a garage inventory application. It provides authenticated endpoints for managing parts and stock, product categories, suppliers, stock tracking, sales and internal usage, purchase orders, dashboard summaries, and garage/user settings.

This repository is the **backend** of the application. The React frontend is maintained separately.

## Key Features

- **Authentication:** User registration, login, current-user details, and JWT token refresh.
- **Role-based access:** Admin, manager, and staff roles with different write permissions.
- **Inventory management:** Create, retrieve, update, filter, and delete inventory items, including part number, quantity, minimum stock, price, location, and supplier details.
- **Category management:** Maintain inventory categories.
- **Supplier management:** Store supplier contact and business information.
- **Stock tracking:** View stock summaries and critical items, and record restocking.
- **Sales and usage:** Record sales or workshop usage, calculate transaction totals, reduce stock, and create stock movement records.
- **Purchase orders:** Manage purchase orders and their statuses; receiving an order updates inventory quantities.
- **Dashboard data:** Provide inventory, low-stock, sales-trend, category, and pending-order summaries.
- **Settings:** Manage garage information and user preferences, export inventory as CSV, and provide a restricted inventory-clear action.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Web framework |
| Django REST Framework | REST API development |
| MySQL | Configured relational database |
| Django CORS Headers | Cross-origin requests from the frontend |
| Django Filter | API filtering |
| Simple JWT | JWT authentication |
| PyMySQL | MySQL database driver |

## Application Modules

| Module | Responsibility |
|---|---|
| `accounts` | Registration, login, user profile roles, permissions |
| `inventory` | Inventory item records and CRUD API |
| `categories` | Category management |
| `suppliers` | Supplier records |
| `stock_tracking` | Stock overview, critical stock, restocking |
| `sales_usage` | Sales and workshop usage transactions |
| `purchase_orders` | Purchase order management and receiving |
| `dashboard` | Dashboard summary data |
| `settings` | Garage settings, preferences, CSV export |

## API Routes

All API routes are served under `/api/`. The API uses JWT authentication for protected endpoints.

| Area | Base route | Available operations |
|---|---|---|
| Authentication | `/api/auth/` | Register, login, current user, refresh token |
| Inventory | `/api/items/` | Inventory item ViewSet operations |
| Categories | `/api/categories/` | Category ViewSet operations |
| Suppliers | `/api/suppliers/` | Supplier ViewSet operations |
| Stock overview | `/api/stock-tracking/overview/` | Stock summary |
| Stock items | `/api/stock-tracking/items/` | Stock item listing |
| Critical stock | `/api/stock-tracking/critical/` | Critical stock listing |
| Restock | `/api/stock-tracking/items/<id>/restock/` | Restock an item |
| Sales/usage summary | `/api/sales-usage/summary/` | Sales and usage summary |
| Weekly sales/usage | `/api/sales-usage/weekly/` | Weekly data |
| Transactions | `/api/sales-usage/transactions/` | List and record transactions |
| Purchase orders | `/api/purchase-orders/` | Purchase order ViewSet operations |
| Dashboard | `/api/dashboard/overview/` | Dashboard summary |
| Garage settings | `/api/settings/garage/` | Retrieve/update garage settings |
| User preferences | `/api/settings/me/preferences/` | Retrieve/update current user's preferences |
| Inventory CSV | `/api/settings/export/inventory/` | Export inventory (restricted) |

The ViewSet routes also provide standard detail routes for individual records. Check each app's `urls.py` and view/serializer implementation for request fields and response formats.

## Role Permissions

The backend defines three profile roles:

- **Admin**
- **Manager**
- **Staff**

Permissions vary by module. For example, staff can read inventory and record sales/usage, while inventory deletion and several management actions are restricted to managers or admins. Purchase-order receiving is also restricted to manager/admin roles.

## Project Structure

```text
garage_inventory_backend/
├── config/             # Django project configuration and root URLs
├── accounts/           # Authentication, profiles, and permissions
├── inventory/          # Inventory items
├── categories/         # Inventory categories
├── suppliers/           # Supplier management
├── stock_tracking/     # Stock levels and restocking
├── sales_usage/        # Sales and usage transactions
├── purchase_orders/    # Purchase orders and order lines
├── dashboard/          # Dashboard aggregation endpoint
├── settings/           # Garage and user settings
└── manage.py
```

## Getting Started

### Prerequisites

- Python 3.12 or later (Django 6.0.1 requires a compatible Python version)
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Mathu2103/garage-inventory-backend.git
cd garage-inventory-backend/garage_inventory_backend
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows:

```powershell
venv\Scripts\activate
```

### 3. Install dependencies

The repository does not currently include a dependency lock/requirements file. Install the packages used by the project:

```bash
pip install "Django==6.0.1" djangorestframework django-cors-headers django-filter djangorestframework-simplejwt PyMySQL
```

### 4. Configure MySQL

Create a MySQL database named `garage`, or update the database configuration in `config/settings.py` to match your local database credentials.

The current project configuration expects:

- Database: `garage`
- Host: `localhost`
- Port: `3306`
- User: `root`

**Important:** The checked-in settings file currently contains development-only settings and hard-coded database credentials. Before deploying or sharing a production instance, move secrets to environment variables, use a dedicated database user, set `DEBUG = False`, configure `ALLOWED_HOSTS`, and replace the Django secret key.

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Create an administrator account

```bash
python manage.py createsuperuser
```

### 7. Run the development server

```bash
python manage.py runserver
```

The API will be available at:

```text
http://127.0.0.1:8000/api/
```

Django admin:

```text
http://127.0.0.1:8000/admin/
```

## Frontend Integration

The companion React frontend is available here:

[Garage Inventory Frontend](https://github.com/Mathu2103/garage-inventory-frontend)

The frontend source currently calls the backend at `http://127.0.0.1:8000`. Run the backend on that address for the existing local development configuration, or update the frontend API base URL if your backend runs elsewhere.

CORS settings in `config/settings.py` currently allow common local frontend development origins, including ports `3000`, `3001`, and `5173`.

## Notes

- This repository is a fork/continuation of an existing project. Please refer to the original repository and its contributors when reusing or extending the code.
- The repository includes a local SQLite database file, but the Django settings configure MySQL as the active database. A fresh setup should follow the MySQL configuration above.
- API access is protected by the configured JWT authentication and permission classes.

## Credits

This repository is maintained as a forked project for learning and further development. Original project contributors retain credit for their work.

Original backend repository: [Kavisheak/garage-inventory-backend](https://github.com/Kavisheak/garage-inventory-backend)

---

<div align="center">

**Garage Inventory Management System — Backend**

</div>
