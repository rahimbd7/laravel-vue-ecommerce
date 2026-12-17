# <a id="top"></a>🛒 Laravel Vue E-commerce Frontend

The frontend is a Vue 3 and TypeScript single-page application for the Laravel Vue E-commerce platform. It provides a responsive storefront, Sanctum bearer-token authentication, shopping cart and checkout flows, wishlist management, vendor tools, and role-based administration.

[![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Pinia](https://img.shields.io/badge/Pinia-3.x-F7D336?style=for-the-badge&logo=pinia&logoColor=2C3E50)](https://pinia.vuejs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![PrimeVue](https://img.shields.io/badge/PrimeVue-4.x-4FC08D?style=for-the-badge&logo=primevue&logoColor=white)](https://primevue.org/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

---

## 🔗 Repository Links

- **GitHub Repository:** [laravel-vue-ecommerce](https://github.com/rahimbd7/laravel-vue-ecommerce)
- **Frontend Folder:** [GitHub Frontend](https://github.com/rahimbd7/laravel-vue-ecommerce/tree/main/frontend)
- **Backend API:** [Backend README](../backend/README.md)

---

## ✨ Features

### Storefront

- Product catalog, search, filtering, category browsing, collections, and new-arrival views
- Product details, variations, images, reviews, and related products
- Guest and authenticated shopping carts with persistent guest-cart continuity
- Checkout and payment-history views
- Wishlist with add, remove, toggle, count, and clear operations
- Responsive storefront navigation and footer

### Customer Dashboard

- Profile, address, and password management
- Order history and order details
- Wishlist management
- Payment history
- Vendor application

### Vendor Dashboard

- Store profile and analytics
- Product create, edit, and management workflows
- Order and status management
- Coupon creation and analytics
- Payout and shipping views

### Admin Dashboard

- User and vendor application management
- Product, category, coupon, and order management
- Revenue, sales, user, vendor, commission, and activity dashboards
- Chart and table views powered by Chart.js and PrimeVue

### Application Quality

- Role and authentication route guards
- Lazy-loaded route groups and optimized Vite manual chunks
- Offline status awareness
- Skip-link navigation and route-change announcements
- Shared toast and confirmation dialogs
- Guest 401 handling and automatic login redirect with return path

---

## 🏗️ Architecture

The SPA communicates with Laravel through one Axios client. Protected requests send the Sanctum bearer token stored in the authentication Pinia store. Guest carts send an `X-Guest-Token` header so cart state can continue without authentication.

```text
Vue Pages and Components
        |
        v
Vue Router + Route Guards
        |
        v
Pinia Stores and TypeScript API Modules
        |
        v
Axios Client (VITE_API_URL)
        |
        v
Laravel API
```

Key application areas:

| Area | Location |
| --- | --- |
| Application bootstrap | `src/main.ts`, `src/App.vue` |
| Routing | `src/router/` |
| Public and dashboard views | `src/views/` |
| Shared components | `src/components/` |
| Pinia state | `src/stores/` |
| API client and endpoints | `src/api/` |
| TypeScript models | `src/types/` |
| Reusable composables | `src/composables/` |
| Cloudinary configuration | `src/config/cloudinary.config.ts` |
| Notification utilities | `src/utils/` |

---

## 🛠️ Technology Stack

- **Framework:** Vue 3
- **Language:** TypeScript
- **Build Tool:** Vite
- **Routing:** Vue Router
- **State:** Pinia with persisted state
- **HTTP:** Axios
- **UI:** PrimeVue, Tailwind CSS 4, Font Awesome, PrimeIcons
- **Forms:** FormKit
- **Charts:** Chart.js and Vue Chart.js
- **Carousel:** Vue 3 Carousel
- **Media Uploads:** Cloudinary unsigned upload presets
- **Notifications:** PrimeVue Toast, SweetAlert2, Vue Toast Notification
- **Container:** Docker with Nginx

---

## ⚙️ Setup and Installation

### Requirements

- Node.js `20.19+` or `22.12+`
- npm
- A running Laravel backend
- Optional Cloudinary account and unsigned upload presets

### Local Development

From the repository root:

```powershell
Set-Location frontend
npm ci
npm run dev
```

The Vite development server is typically available at `http://localhost:5173`.

To build and type-check the application:

```powershell
npm run build
```

To serve an existing production build locally:

```powershell
npm run preview
```

Only type-check the source with:

```powershell
npm run type-check
```

Only compile the production bundle with:

```powershell
npm run build-only
```

---

## 🔐 Environment Variables

Create or update `frontend/.env` for local configuration:

```env
VITE_API_URL=http://localhost:8000/api
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_PRODUCT_PRESET=product_preset
VITE_CLOUDINARY_CATEGORY_PRESET=category_preset
VITE_CLOUDINARY_PROFILE_PRESET=profile_preset
```

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Laravel API base URL. Defaults to `http://localhost:8000/api`. |
| `VITE_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name. |
| `VITE_CLOUDINARY_PRODUCT_PRESET` | Unsigned upload preset for product images. |
| `VITE_CLOUDINARY_CATEGORY_PRESET` | Unsigned upload preset for category images. |
| `VITE_CLOUDINARY_PROFILE_PRESET` | Unsigned upload preset for profile and vendor images. |

Vite exposes `VITE_*` variables to browser code. Never place private API secrets or Cloudinary API secrets in this file or in frontend source. The upload configuration uses unsigned presets.

---

## 🐳 Docker

The repository includes a complete Docker stack with the Laravel API, Vue frontend, MySQL database, queue worker, and phpMyAdmin.

### Quick Start

From the repository root:

```powershell
# Optional: create the root override file
Copy-Item .env.example .env

# Build the images and start the complete stack
docker compose up --build
```

On macOS/Linux or Git Bash, use `cp .env.example .env` instead of `Copy-Item`.

| Service | URL | Notes |
| --- | --- | --- |
| Frontend | `http://localhost:5173` | Vue SPA served by Nginx |
| Backend | `http://localhost:8000/api` | Laravel 12 API |
| phpMyAdmin | `http://localhost:8081` | Database management UI |
| MySQL | `localhost:3307` | Container database port is `3306`; host port is `3307` |

On the first backend startup, the container waits for MySQL, creates the storage skeleton and link, generates an `APP_KEY` when needed, and runs migrations. The queue service processes database-queued Laravel jobs.

### Data Persistence

| Volume | Container mount | Data stored |
| --- | --- | --- |
| `db_data` | `/var/lib/mysql` | MySQL products, users, carts, orders, and application data |
| `backend_storage` | `/var/www/html/storage` | Laravel uploaded files and storage data |

Data remains after `docker compose stop`, `start`, `down`, and `up`.

> `docker compose down -v` removes the named volumes and deletes the database and uploaded storage data.

### Common Commands

```sh
docker compose up --build            # rebuild images and start the stack
docker compose up -d                 # start in the background
docker compose ps                    # show container status and health
docker compose logs -f backend       # tail backend logs
docker compose exec backend php artisan tinker
docker compose exec backend php artisan db:seed
docker compose down                  # stop containers and keep volumes
docker compose down -v               # stop containers and delete volumes
docker compose build                 # rebuild all images
docker compose build frontend        # rebuild only the frontend image
docker compose up -d frontend        # restart the frontend service
```

### Docker Configuration

Root `.env` overrides Docker Compose defaults for database credentials, published ports, and frontend build-time variables.

| Variable | Default | Purpose |
| --- | --- | --- |
| `MYSQL_DATABASE` | `ecommerce` | MySQL database name |
| `DB_USERNAME` | `laravel` | Application MySQL user |
| `DB_PASSWORD` | `secret` | Application MySQL password |
| `BACKEND_PORT` | `8000` | Laravel host port |
| `FRONTEND_PORT` | `5173` | Frontend host port |
| `PHPMYADMIN_PORT` | `8081` | phpMyAdmin host port |
| `VITE_API_URL` | `http://localhost:8000/api` | Frontend API URL baked into the bundle |
| `VITE_CLOUDINARY_*` | Preset-specific values | Frontend Cloudinary build variables |

The frontend is a static bundle. `VITE_*` variables are inlined at image-build time. Rebuild the frontend image after changing them:

```sh
docker compose build frontend
docker compose up -d frontend
```

If a local MySQL installation already uses host port `3306`, change `docker-compose.yml` or the compose port override before starting the stack. The repository currently publishes MySQL as host port `3307`.

### Frontend Container

The frontend image uses a two-stage build:

1. Node 22 installs dependencies and creates the Vite production bundle.
2. Nginx serves `dist/` on port `80`.

For a frontend-only image build:

```powershell
docker build -t laravel-vue-ecommerce/frontend ./frontend
docker run --rm -p 5173:80 laravel-vue-ecommerce/frontend
```

The Nginx configuration:

- Falls back to `index.html` for Vue Router history-mode routes
- Caches `/assets/` responses as immutable
- Serves the SPA over port `80`
- Proxies `/api/` to the Laravel container
- Proxies `/storage/` to Laravel public storage
- Exposes a container health check

### CI/CD

The repository GitHub Actions workflow validates and builds the application on pushes and pull requests to `main`:

- **Backend tests:** PHP 8.4 with Composer, SQLite, Pest, and PHPUnit
- **Frontend build:** Node 22 with `npm ci`, Vue type-checking, and Vite production build
- **Docker:** validates the Compose configuration, builds backend and frontend images, starts the MySQL/API/frontend stack, and runs smoke checks

On pushes to `main`, successful Docker builds are published to Docker Hub using repository credentials and commit SHA tags.

---

## 🧭 Route Groups

| Route group | Access | Examples |
| --- | --- | --- |
| Public storefront | Public | `/`, `/shop`, `/product/:slug`, `/cart`, `/collections` |
| Authentication | Guest | `/login`, `/register` |
| Customer | Authenticated customer | `/dashboard/customer`, `/dashboard/customer/orders`, `/dashboard/customer/wishlist` |
| Vendor | Authenticated vendor | `/dashboard/vendor`, `/dashboard/vendor/products`, `/dashboard/vendor/coupons/management` |
| Admin | Authenticated admin | `/dashboard/admin`, `/dashboard/admin/users`, `/dashboard/admin/orders`, `/dashboard/admin/settings` |

The frontend checks route metadata and role information, while the Laravel API remains responsible for server-side authorization.

---

## 📁 Source Layout

```text
frontend/
├── public/             # Static public assets
├── src/
│   ├── api/            # Axios client and API endpoint modules
│   ├── components/     # Shared and dashboard UI components
│   ├── composables/    # Reusable Vue composition utilities
│   ├── config/         # Frontend service configuration
│   ├── Layout/         # Dashboard layout
│   ├── router/         # Router and public/dashboard route modules
│   ├── stores/         # Pinia stores
│   ├── types/          # Shared and domain TypeScript types
│   ├── utils/          # Notification and helper utilities
│   ├── views/          # Page components
│   ├── App.vue         # Global application shell
│   └── main.ts         # Application bootstrap
├── Dockerfile          # Multi-stage production image
├── nginx.conf          # SPA and reverse-proxy configuration
└── vite.config.ts      # Vite plugins and bundle optimization
```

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
