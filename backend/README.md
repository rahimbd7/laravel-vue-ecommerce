# <a id="top"></a>🛒 Laravel Vue E-commerce Backend

The backend is the Laravel REST API for the Laravel Vue E-commerce application. It handles authentication, product discovery, carts, checkout, orders, vendor operations, payouts, and administration.

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Sanctum](https://img.shields.io/badge/Laravel-Sanctum-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/docs/sanctum)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Vite](https://img.shields.io/badge/Vite-Assets-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

---

## 🔗 Repository Links

- **GitHub Repository:** [laravel-vue-ecommerce](https://github.com/rahimbd7/laravel-vue-ecommerce)
- **Backend Folder:** [GitHub Backend](https://github.com/rahimbd7/laravel-vue-ecommerce/tree/main/backend)
- **Docker Guide:** [DOCKER.md](../DOCKER.md)

---

## Architecture

The Vue frontend sends HTTP requests to Laravel. API routes apply authentication and role middleware, controllers validate and coordinate requests, domain services implement business operations, and Eloquent models persist data in MySQL.

### Entity relationship diagram

The ERD includes all tables created by the backend migrations. It distinguishes database foreign keys from model-level associations.

<div align="center">
  <img src="./model-erd.svg" alt="Backend entity relationship diagram" width="95%">
</div>

### Data flow diagram

The data flow shows the main path from the frontend through API and service layers to the database and supporting services.

<div align="center">
  <img src="./data-flow.svg" alt="Backend data flow diagram" width="95%">
</div>

For relationship assumptions and schema caveats, see [MODEL_DIAGRAMS.md](../MODEL_DIAGRAMS.md).

## Technology

- Laravel 12 and PHP (the Docker image uses PHP 8.4; `composer.json` declares PHP `^8.2`)
- MySQL with Eloquent ORM
- Laravel Sanctum bearer tokens for API authentication
- Vite for this module's Laravel assets; the Vue application is maintained separately

## API overview

Routes in `routes/api.php` are served under `/api`. Product catalog routes include a `/v1` segment; most other API areas are currently unversioned.

| Area | Example routes | Access |
| --- | --- | --- |
| Authentication | `POST /api/register`, `POST /api/login` | Public |
| Catalog | `GET /api/v1/products`, `GET /api/categories`, `GET /api/vendors` | Public browsing |
| Cart | `/api/cart` | Guest or authenticated |
| Customer | `GET /api/me`, `/api/profile`, `/api/orders`, `/api/checkout/summary`, `POST /api/checkout/process` | Authenticated; some routes require the customer role |
| Vendor | `/api/vendor/...`, vendor product management | Authenticated vendor; some actions require admin approval |
| Administration | `/api/admin/...` | Authenticated admin |

Protected requests use the Sanctum token returned by registration or login:

```http
Authorization: Bearer <token>
```

Guest carts are supported and can be associated with an authenticated customer. Checkout creates order and payment records. The shared response trait uses a `status`, `message`, and `data` structure; some endpoints return a different shape.

## Local development

### Requirements

- PHP 8.4 is recommended to match the Docker image and locked dependency requirements
- Composer
- MySQL, with a database configured for this application
- Node.js and npm only if you need to build or serve this module's Vite assets

### Install and run

From the repository root, enter `backend/` and install the PHP dependencies:

```powershell
Set-Location backend
composer install
Copy-Item .env.example .env
```

On macOS/Linux or Git Bash, use `cp .env.example .env` instead of `Copy-Item`.

Configure the `DB_*` values in `.env` for a reachable MySQL database, then run:

```powershell
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

The API is available at `http://127.0.0.1:8000/api`; the Laravel health endpoint is `http://127.0.0.1:8000/up`. The seeders create development data, including an admin account; do not use seeded credentials in a production environment.

## Docker

For the complete application stack, run from the repository root:

```sh
docker compose up --build
```

The backend container waits for MySQL and runs database migrations when its web process starts. See the repository's [Docker guide](../DOCKER.md) for stack configuration and service details.

## Tests

Run the backend test suite from `backend/`:

```sh
composer test
```

PHPUnit is configured to use an in-memory SQLite database and isolated cache, session, and queue drivers for tests.

## Code layout

| Path | Responsibility |
| --- | --- |
| `app/Http/Controllers/API/` | API request handling |
| `app/Http/Requests/` | Request validation |
| `app/Http/Resources/` | API resource formatting |
| `app/Services/` | Domain operations such as checkout, carts, products, and payouts |
| `app/Models/` | Eloquent models and relationships |
| `app/Http/Middleware/` | Authentication, role, and vendor access checks |
| `routes/api.php` | API routes |
| `database/migrations/` | Database schema |
| `database/seeders/` | Development seed data |
| `tests/` | PHPUnit/Pest tests |

## Data-model caveat

The current schema has a mismatch around `orders.vendor_id`: its migration foreign key targets `users.id`, while product vendor associations use `vendors.id`. The checkout flow derives the order vendor from the product. Review the ERD notes before changing vendor order relationships or relying on this field.

---

## 📞 Contact

- **Author:** Md Rahim Uddin
- **Email:** rahimbd7@gmail.com || rahim.remote.work@gmail.com
- **GitHub:** [@rahimbd7](https://github.com/rahimbd7)
- **Repository:** [laravel-vue-ecommerce](https://github.com/rahimbd7/laravel-vue-ecommerce)

---

<div align="center">
  <strong>All rights reserved by @Md Rahim Uddin</strong><br>
  <a href="#top">Back to top ⬆️</a>
</div>
