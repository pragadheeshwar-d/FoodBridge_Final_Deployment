# FoodBridge

A full-stack surplus food redistribution platform connecting **food donors** (restaurants, caterers, hotels, households) with **verified receivers** (NGOs, shelters, food banks) in real time. Built with **React + TypeScript + Vite** on the frontend and **Python Flask + SQLAlchemy + Flask-SocketIO** on the backend.

---

## Key Features

- **Authentication & Role-Based Access Control (RBAC)**
  - JWT authentication (`Flask-JWT-Extended`) with salted `bcrypt` password hashing.
  - Dedicated workflows and protected routes for **Donor**, **Receiver**, and **Admin** roles.
  - Email verification and password reset flows via `Flask-Mail`.
- **Trust, Verification & Security**
  - FSSAI & government registration ID verification (`backend/routes/fssai_routes.py`, `backend/routes/verification.py`) with an Admin manual review portal.
  - Single-use UUID QR code pickup tokens (`qr_token` + `qr_used` flag) to prevent replay attacks during food handoffs.
- **Smart Matching, Freshness & Geospatial Routing**
  - Rule-based food freshness scoring (`backend/services/freshness.py`) and donor–receiver matching/allocation (`backend/services/matching_engine.py`, `backend/services/allocation.py`).
  - Interactive **OpenStreetMap + Leaflet** maps for pickup pin selection, live operations, and available food/needs discovery.
  - Geocoding via **Nominatim** and route calculation via **OSRM** (`backend/services/map_service.py`).
- **Real-Time Communication**
  - Live donation alerts, pickup status updates, and donor–receiver chat powered by **Flask-SocketIO** (`backend/socket_events.py`, `src/lib/socket.ts`).
  - WebRTC audio call support (`src/services/webrtcService.ts`, `src/components/call/AudioCallModal.tsx`).
- **Certificates, Analytics & Exports**
  - Automated QR-verified **PDF completion certificates** generated with `ReportLab` (`backend/services/certificate_service.py`).
  - Role-specific analytics dashboards (`Recharts`) and daily/weekly/monthly report exports in **PDF, CSV, and Excel** (`openpyxl`).

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite 6, TailwindCSS 3, React Router v7, Axios, Socket.IO Client v4, Leaflet / React-Leaflet, Recharts, Framer Motion, `html5-qrcode` |
| **Backend** | Python 3, Flask 3.1, Flask-SQLAlchemy (SQLAlchemy 2.0), Flask-Migrate, Flask-JWT-Extended, Flask-SocketIO, Eventlet, Flask-Mail, Flask-CORS, `bcrypt`, `qrcode`, `ReportLab`, `openpyxl`, `geopy`, `thefuzz` |
| **Database** | MySQL (`PyMySQL`), PostgreSQL (`psycopg2-binary`), or SQLite (local development) |
| **Deployment** | Vercel (Frontend via `vercel.json`), Render (Backend & DB via `render.yaml`) |

---

## Project Structure

```text
FoodBridge/
├── backend/
│   ├── app.py                  # Flask app factory, DB setup, and startup seeding
│   ├── config.py               # Environment & app configuration
│   ├── extensions.py           # SQLAlchemy, JWT, Mail, CORS, Migrate, SocketIO
│   ├── init_db.py              # Database initialization & admin seeding script
│   ├── models.py               # SQLAlchemy database models
│   ├── run.py                  # Eventlet + SocketIO server entrypoint
│   ├── socket_events.py        # Real-time Socket.IO event handlers
│   ├── requirements.txt        # Python dependencies
│   ├── routes/                 # REST API Blueprints (auth, donations, pickups, admin, chat, etc.)
│   ├── services/               # Freshness, matching, allocation, QR, PDF certificates, maps
│   ├── migrations/             # Flask-Migrate / Alembic migrations
│   └── tests/                  # Backend unit/integration tests
├── database/
│   └── schema.sql              # Reference SQL schema
├── src/
│   ├── App.tsx                 # Root router & providers
│   ├── components/             # UI, donor, receiver, map, chart, call, and auth components
│   ├── context/                # Auth, Call, NotificationPopup, Theme, and Toast contexts
│   ├── hooks/                  # Custom hooks for chat, stats, notifications, and realtime sync
│   ├── lib/                    # Axios API client, Socket.IO client, types, date/image helpers
│   ├── pages/                  # Auth, Donor, Receiver, Admin, and Landing pages
│   ├── services/               # Frontend API service modules
│   └── utils/                  # Frontend utilities
├── DEPLOY_STEPS.md             # Render + Vercel deployment guide
├── PROJECT_REPORT.md           # Detailed architecture & API report
├── render.yaml                 # Render blueprint
├── vercel.json                 # Vercel routing config
├── vite.config.ts              # Vite dev server (port 5190) & API/Socket proxy
└── package.json                # Frontend dependencies & scripts
```

---

## Local Development Setup

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**
- **Python** (3.11+ recommended; see `.python-version`)
- **MySQL** or **PostgreSQL** (optional — **SQLite** works out of the box for local development)

### 1. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:
- **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
- **Windows (CMD):** `venv\Scripts\activate.bat`
- **macOS / Linux:** `source venv/bin/activate`

Install dependencies and configure environment:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Edit `backend/.env` as needed. For local development without MySQL, you can use SQLite:

```env
DATABASE_URL=sqlite:///foodbridge.db
FRONTEND_URL=http://localhost:5190
```

Initialize the database and start the backend server:

```bash
python init_db.py
python run.py
```

The backend runs at `http://127.0.0.1:5000` (health check: `GET /api/health`).

### 2. Frontend Setup

From the repository root:

```bash
npm install
cp .env.example .env
npm run dev
```

The frontend runs at `http://localhost:5190` (configured in `vite.config.ts`, which proxies `/api` and `/socket.io` to `http://127.0.0.1:5000`).

To build for production:

```bash
npm run build
```

---

## Default Seeded Accounts

On startup, `backend/app.py` seeds default accounts for testing:

| Role | Email | Password |
|---|---|---|
| **Admin** | `admin@foodbridge.org` (or `admin@foodbridge.com`) | `Admin@123` |
| **Donor** | `donor@foodbridge.org` | `Donor@123` |
| **Receiver** | `receiver@foodbridge.org` | `Receiver@123` |

> **Note:** Change default passwords and secrets (`SECRET_KEY`, `JWT_SECRET_KEY`, `ADMIN_PASSWORD`) before deploying to production.

---

## Environment Variables

### Frontend (`.env` at repository root)
| Variable | Description | Default / Example |
|---|---|---|
| `VITE_API_URL` | Backend REST API base URL | `http://localhost:5000` |
| `VITE_SOCKET_URL` | Backend Socket.IO server URL | `http://localhost:5000` |

### Backend (`backend/.env`)
| Variable | Description | Example |
|---|---|---|
| `SECRET_KEY` | Flask session/signing secret | `change-me` |
| `JWT_SECRET_KEY` | JWT signing key | `change-me` |
| `DATABASE_URL` | SQLAlchemy connection URI | `sqlite:///foodbridge.db` or `mysql+pymysql://root:password@127.0.0.1/foodbridge` |
| `FRONTEND_URL` | Allowed CORS origin & email link base URL | `http://localhost:5190` |
| `JWT_ACCESS_TOKEN_EXPIRES` | Access token lifetime | `1d` |
| `UPLOAD_FOLDER` | Directory for uploaded files | `uploads` |
| `MAIL_SERVER` / `MAIL_PORT` | SMTP host & port | `smtp.gmail.com` / `465` |
| `MAIL_USE_TLS` / `MAIL_USE_SSL` | SMTP transport security | `False` / `True` |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | SMTP credentials | — |
| `MAIL_DEFAULT_SENDER` | Sender address for emails | `noreply@foodbridge.com` |
| `RESEND_API_KEY` | Optional Resend API key | — |

---

## API Overview

Core backend Blueprints registered in `backend/app.py`:

- `/api/health` — Service health check
- `/api/auth` — Registration, login, JWT profile, email verification, password reset
- `/api/donations` — Create, list, filter, update, and delete food donations
- `/api/pickups` — Pickup requests, approvals, QR generation, and QR verification
- `/api/food_needs` — Receiver food need requests and donor responses
- `/api/dashboard` — Donor and receiver statistics & analytics
- `/api/chat` — Donor–receiver messaging
- `/api/notifications` — User notifications
- `/api/verification` & `/api/fssai` — Organization & FSSAI verification workflows
- `/api/admin` — User approvals, platform metrics, and report exports

---

## Runtime Directories & Reference Docs

- Uploaded profile avatars: `backend/uploads/profile/`
- Donation photos: `backend/uploads/donations/`
- Generated QR completion PDFs: `backend/uploads/certificates/`
- Verification documents: `backend/uploads/verification/`
- Application logs: `backend/logs/foodbridge.log`
- Deployment instructions: [DEPLOY_STEPS.md](./DEPLOY_STEPS.md)
- Detailed technical report: [PROJECT_REPORT.md](./PROJECT_REPORT.md)
- Database schema reference: [database/schema.sql](./database/schema.sql)
