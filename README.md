# <a id="top"></a>🛒 Laravel Vue E-commerce

A multi-vendor e-commerce application with a **Vue 3 + TypeScript storefront** and a **Laravel 12 REST API** backed by MySQL. Customers can browse and shop, vendors can manage their stores, and administrators can oversee the marketplace.

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

---

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Technology](#technology)
- [Quick start with Docker](#quick-start-with-docker)
- [Local development](#local-development)
- [Environment configuration](#environment-configuration)
- [Tests and CI](#tests-and-ci)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Known data-model caveat](#known-data-model-caveat)
- [Contact](#contact)

## Features

### Storefront and customer

- Browse products, categories, vendors, product variations, and reviews
- Search and filter the product catalog
- Guest and signed-in shopping carts, including guest-cart continuity
- Checkout, order history, payment records, and wishlist management
- Customer profile, addresses, and vendor applications

### Vendor

- Manage store profile, products, and orders
- Create and manage coupons
- Review sales, earnings, commissions, and payout information

### Administrator

- Manage users, vendors, catalog, orders, and coupons
- Review dashboard analytics, commissions, and payouts

The frontend uses role-aware navigation for customer, vendor, and admin experiences. Protected operations are also enforced by the Laravel API using Sanctum authentication and role middleware.

## Architecture

```text
Customer / Vendor / Admin
            |
            v
      Vue 3 frontend
            |  HTTP + Sanctum token / guest-cart token
            v
      Laravel REST API
            |
            v
 Controllers -> Domain services -> Eloquent models
            |
            v
       MySQL database
```

### Entity relationship diagram

The full migration-level ERD contains **31 tables**: 20 application model tables and 11 Laravel/framework support tables. Solid arrows indicate migration-enforced foreign keys; model-only associations are distinguished separately.

<div align="center">
  <img src="./backend/model-erd.svg" alt="Entity relationship diagram for all migration-created tables" width="100%">
</div>

### Data flow diagram

The data-flow diagram follows requests from customer, vendor, and administrator actions through the Vue client and Laravel API, into commerce services and database groups.

<div align="center">
  <img src="./backend/data-flow.svg" alt="Application data flow diagram" width="100%">
</div>

## Technology

| Area | Stack |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite, Vue Router, Pinia |
| UI | PrimeVue, Tailwind CSS, FormKit |
| Backend | PHP 8.4 Docker image, Laravel 12, Eloquent |
| Authentication | Laravel Sanctum bearer tokens |
| Database | MySQL 8 |
| Media | Cloudinary unsigned upload presets |
| Deployment | Docker Compose, Nginx |

## Quick start with Docker

### Requirements

- Docker Desktop or Docker Engine with Docker Compose

From the repository root, copy the example Compose configuration and start the application:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

On macOS/Linux or Git Bash, use `cp .env.example .env` instead of `Copy-Item`.

The Compose stack starts MySQL, the Laravel API, a queue worker, the Vue frontend, and phpMyAdmin. On first startup, the backend waits for MySQL, prepares storage, generates an application key if needed, and runs migrations.

| Service | Address after setup |
| --- | --- |
| Vue storefront | [http://localhost:5173](http://localhost:5173) |
| Laravel API | [http://localhost:8000/api](http://localhost:8000/api) |
| Laravel health check | [http://localhost:8000/up](http://localhost:8000/up) |
| phpMyAdmin | [http://localhost:8080](http://localhost:8080) |
| MySQL from host tools | `127.0.0.1:3307` |

The root `.env.example` sets phpMyAdmin's host port to `8080`; without a root `.env`, Compose falls back to `8081`. The MySQL container listens on `3306`, published to host port `3307`.

### Useful Compose commands

```sh
docker compose ps
docker compose logs -f backend
docker compose logs -f frontend
docker compose exec backend php artisan tinker
docker compose exec backend php artisan db:seed
docker compose down
```

MySQL data and backend storage persist in the `db_data` and `backend_storage` volumes. `docker compose down` keeps them; **`docker compose down -v` deletes them**, including database contents and uploaded files.

## Local development

For module-specific requirements and full setup details, see the [backend guide](./backend/README.md) and [frontend guide](./frontend/README.md).

### Backend API

Requires PHP 8.4 (recommended to match the Docker image and lockfile), Composer, and a configured MySQL database.

```powershell
Set-Location backend
composer install
Copy-Item .env.example .env
```

Set the `DB_*` values in `backend/.env` for your local database, then run:

```powershell
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

The API is served at `http://127.0.0.1:8000/api`. Seed data is for development only; do not use seeded accounts or credentials in production.

### Frontend

Requires Node.js `20.19+` or `22.12+` and npm. Set `VITE_API_URL` in `frontend/.env` to the running backend URL:

```env
VITE_API_URL=http://localhost:8000/api
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_PRODUCT_PRESET=your-product-preset
VITE_CLOUDINARY_CATEGORY_PRESET=your-category-preset
VITE_CLOUDINARY_PROFILE_PRESET=your-profile-preset
```

Then install dependencies and start Vite:

```powershell
Set-Location frontend
npm ci
npm run dev
```

The frontend is available at `http://localhost:5173`. Vite variables are included in browser code at build time: never put private credentials or Cloudinary API secrets in frontend environment variables.

## Environment configuration

The root [`.env.example`](./.env.example) contains development defaults for Docker Compose, including database credentials, backend/frontend/phpMyAdmin host ports, and frontend build-time settings. The MySQL host mapping is currently fixed at `3307:3306` in `docker-compose.yml`. Copy the example to `.env` to use or override its defaults. Review and change development values before using any deployment configuration; do not commit `.env` files or production secrets.

`VITE_*` settings are compiled into the static frontend bundle. After changing them for Docker, rebuild the frontend:

```sh
docker compose build frontend
docker compose up -d frontend
```

## Tests and CI

Run backend tests from `backend/`:

```sh
composer test
```

Build and type-check the frontend from `frontend/`:

```sh
npm ci
npm run build
```

The [GitHub Actions workflow](./.github/workflows/ci-cd.yml) runs backend tests, the frontend type-check/build, Compose validation, and a full-stack smoke check on pushes and pull requests to `main`. Successful builds on `main` can be published to Docker Hub using the repository's configured GitHub Actions secrets.

## Project structure

```text
.
├── backend/                 # Laravel REST API, services, models, migrations, tests
├── frontend/                # Vue SPA, routes, stores, components, views
├── .github/workflows/       # CI/CD workflow
├── docker-compose.yml       # Local full-stack services and volumes
├── MODEL_DIAGRAMS.md        # Relationship notes and Mermaid model ERD
├── DOCKER.md                # Docker setup and operational commands
└── case-study.pdf           # Project case study with connected model ERD
```

## Documentation

- [Backend API guide](./backend/README.md)
- [Frontend guide](./frontend/README.md)
- [Model ERD and relationship notes](./MODEL_DIAGRAMS.md)
- [Docker setup guide](./DOCKER.md)
- [Project case study](./case-study.pdf)

## Known data-model caveat

The `orders.vendor_id` migration foreign key targets `users.id`, while product vendor IDs reference `vendors.id`; order creation derives the vendor value from the product. These ID spaces may differ, creating a constraint or association mismatch. The ERD and [model notes](./MODEL_DIAGRAMS.md) document the discrepancy.

---

## Contact

- **Author:** Md Rahim Uddin
- **Email:** rahimbd7@gmail.com || rahim.remote.work@gmail.com
- **GitHub:** [@rahimbd7](https://github.com/rahimbd7)
- **Repository:** [rahimbd7/laravel-vue-ecommerce](https://github.com/rahimbd7/laravel-vue-ecommerce)

<div align="center">
  <a href="#top">Back to top ⬆️</a>
</div>
