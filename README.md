# 🛍️ KinaHub

**KinaHub** is a modern, scalable e-commerce and CRM platform designed to connect local sellers with customers through intelligent, location-aware shopping experiences. Originally developed as an On-the-Job Training (OJT) project, it has evolved into a fully deployed full-stack application with cloud-native infrastructure.

![KinaHub storefront homepage](docs/screenshot.webp)

---

## 📽️ Project Demo

https://github.com/user-attachments/assets/ca7bd1c9-caa4-48f9-94cd-3f67d75cb37a

---

## 🎬 Full Walkthrough Video

https://github.com/user-attachments/assets/410296e2-23d3-401f-85bc-2aef7b2b1a85

---

## 👤 Creator

**Bikram Gole**
Project Developer & Maintainer

* GitHub: https://github.com/BikramGole
* GitHub: https://github.com/kinahubofficial

---

## 🚀 Core Features

### 🛒 Customer Experience

* **Location-Based Shopping:** Discover products from nearby sellers for faster delivery.
* **Advanced Filtering System:** Sort by category, price, and product ratings.
* **Smart Cart System:** Automatic delivery fee calculation and multi-item checkout.
* **Wishlist, search, and bilingual UI:** Browse in English or Nepali and save products for later.
* **Reviews and order history:** Customers can review products and track their orders.

### 🤖 Kina AI Assistant

* **LLM-Powered Chat Assistant:** Integrated via OpenRouter for intelligent shopping help.
* **AI Insight Panels:** Product summaries, recommendations, and buying signals.
* **Cart Optimization:** Suggests bundling items from the same store to minimize delivery costs.
* **Confidence Ranking:** Highlights high-value and reliable product choices.
* **Offline fallback:** Runs with deterministic local responses when no API key is configured.

### 💼 Seller & CRM Dashboard

* **Store Management:** Customize store branding, delivery zones, and rules.
* **Inventory Control:** Full CRUD functionality for product listings.
* **AI CRM Insights:** Alerts for trending products and low stock levels.
* **Analytics Dashboard:** Track revenue, sales performance, and order metrics.

### 🛡️ Platform

* **Authentication:** JWT access/refresh tokens, email OTP login, Google OAuth, and password reset flows.
* **Admin dashboard:** Manage users, products, stores, orders, and CRM insights.
* **Monitoring:** Sentry error tracking on the frontend and backend, plus security headers on Vercel.
* **Resilience:** A keep-alive cron job and cache warmup keep the free-tier backend responsive.

---

## 🧱 Tech Stack

### Frontend

* React 19 + TypeScript 6
* Vite 8
* Tailwind CSS 4
* React Router 7
* Framer Motion
* Axios, Sentry, Lucide icons

### Backend

* Django 6 + Django REST Framework
* SimpleJWT + Google Auth + OTP flows
* Gunicorn + WhiteNoise (static files)

### Database

* PostgreSQL (Neon Cloud) in production
* SQLite (`backend/db.sqlite3`) for local development

### AI Integration

* OpenRouter API (client-side LLM orchestration)

### Cloud & Infrastructure

* Vercel (Frontend Hosting)
* Render (Backend Hosting + keep-alive cron)
* Neon (Database)
* Cloudinary (Media Storage)
* Sentry (Error Tracking)

---

## ⚙️ System Architecture

KinaHub follows a **decoupled client-server architecture**:

### 1. Backend (Django API)

* JWT-based authentication system
* Handles products, stores, orders, cart, wishlist, and CRM logic
* RESTful API endpoints under `/api/`
* Function-based views using `@api_view` and `@permission_classes`

### 2. Frontend (React SPA)

* Built with Vite for fast performance
* Communicates with backend via Axios (`src/lib/api.ts`)
* Fully responsive UI with smooth animations
* Vite dev server proxies `/api` to `http://localhost:8000`

### 3. AI Layer

* Rule-based optimization engine (cart + seller grouping)
* Optional conversational AI via OpenRouter
* Local deterministic fallback when no key is configured

---

## 📁 Project Structure

```text
KinaHub/
├── backend/
│   ├── core/          # Django settings, URLs, WSGI/ASGI
│   ├── users/         # Auth, profiles, OTP, Google OAuth
│   ├── products/      # Product CRUD, categories, search, pricing
│   ├── sellers/       # Seller stores and dashboards
│   ├── orders/        # Cart, checkout, and order management
│   ├── wishlist/      # Saved products
│   ├── crm/           # CRM insights and admin analytics
│   ├── templates/     # Email and error templates
│   ├── scripts/       # Seed and maintenance scripts
│   ├── requirements.txt
│   └── manage.py
├── frontend/
│   ├── src/
│   │   ├── pages/         # Storefront, auth, seller, admin, CRM, AI shopping
│   │   ├── components/    # Navbar, product cards, cart, AI widget, SEO
│   │   ├── context/       # Auth, cart, theme providers
│   │   ├── lib/           # API client, AI, checkout, orders, i18n helpers
│   │   ├── layouts/       # Root and dashboard layouts
│   │   └── hooks/         # Custom React hooks
│   ├── public/
│   └── package.json
├── docs/screenshot.webp   # Storefront screenshot
├── start.sh               # One-command local launcher (Linux/macOS)
├── start.bat / start.ps1  # Windows launchers
├── render.yaml            # Render services (API + keep-alive cron)
└── vercel.json            # Vercel headers and build config
```

---

## 🏃 Local Development Setup

### Linux / macOS (one command)

```bash
chmod +x start.sh
./start.sh
```

Useful flags:

* `./start.sh --offline` — skip the OpenRouter prompt and use the local AI fallback
* `./start.sh --no-browser` — do not open the browser automatically
* `./start.sh --reset-api-key` — change the saved OpenRouter key

### Windows

```cmd
start.bat
```

### What the scripts do

* Create/activate the Python virtual environment and install backend requirements
* Run Django migrations
* Install frontend dependencies
* Start Django on port `8000` and Vite on `http://localhost:5173`
* Optionally prompt for an OpenRouter API key
* Open `http://localhost:5173`

### Manual setup

```bash
# Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8000

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

### Environment variables

Add a `backend/.env` (or `.env.local`) file:

```env
DEBUG=True
SECRET_KEY=change-me
ALLOWED_HOSTS=localhost,127.0.0.1
FRONTEND_URL=http://localhost:5173
DATABASE_URL=postgres://user:pass@host/db   # optional; defaults to SQLite
GOOGLE_OAUTH2_CLIENT_ID=your-google-client-id
SELLER_REGISTRATION_CODE=your-code
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret
SENTRY_DSN=your-sentry-dsn                 # optional
OPENROUTER_API_KEY=your-openrouter-key     # optional (AI features)
EMAIL_HOST_USER=your-smtp-user             # optional (email OTP/reset)
EMAIL_HOST_PASSWORD=your-smtp-password
```

Add a `frontend/.env.local` file:

```env
VITE_API_URL=http://localhost:8000
VITE_GOOGLE_CLIENT_ID=your-google-client-id
VITE_OPENROUTER_API_KEY=your-openrouter-key  # optional
VITE_SENTRY_DSN=your-sentry-dsn              # optional
```

> **Production:** `render.yaml` runs `migrate`, `seed_all`, `restore_images`, and `warmup_cache` at start. Keep `DEBUG=False` and provide explicit `SECRET_KEY` and `ALLOWED_HOSTS` values.

---

## 🔌 API Overview

| Area | Base path |
| --- | --- |
| Auth (login, OTP, Google, refresh) | `/api/auth/`, `/api/token/` |
| Products and categories | `/api/products/` |
| Sellers and stores | `/api/sellers/` |
| Cart, checkout, orders | `/api/` (orders app) |
| CRM and analytics | `/api/crm/` |
| Wishlist | `/api/wishlist/` |
| Health check | `/ping/` |

---

## 🧰 Useful Commands

```bash
# Backend
python manage.py migrate
python manage.py seed_all          # seed demo stores and products
python manage.py restore_images    # repair product images
python manage.py warmup_cache      # prefill homepage cache
python manage.py test              # run Django tests

# Frontend
npm run dev        # start Vite dev server
npm run build      # type-check and production build
npm run lint       # ESLint
npm run preview    # preview production build
```

---

## 🚢 Deployment

* **Frontend:** Vercel project rooted at `frontend/`; set `VITE_API_URL`, `VITE_GOOGLE_CLIENT_ID`, and optional Sentry/OpenRouter variables.
* **Backend:** Render web service defined in `render.yaml` (`kinahub-backend`) with Python 3.12, Gunicorn, and a 10-minute keep-alive cron pinging `/ping/`.
* **Database:** Neon PostgreSQL via `DATABASE_URL`.
* **Media:** Cloudinary credentials on Render.

---

## 🧠 Project Status

* Fully functional and deployed
* Independently built and maintained by a solo developer
* Actively evolving with new AI and scalability features

---

## 📌 Vision

KinaHub aims to become a **localized commerce ecosystem**, empowering small businesses with tools typically available only to large-scale platforms—enhanced by AI-driven decision support.

---

## Star History

<a href="https://www.star-history.com/?repos=BikramGole%2FKinaHub&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=BikramGole/KinaHub&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=BikramGole/KinaHub&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=BikramGole/KinaHub&type=date&legend=top-left" />
 </picture>
</a>

---
