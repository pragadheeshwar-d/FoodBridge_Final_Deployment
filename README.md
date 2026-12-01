<div align="center">

# 🍲 FoodBridge

**Real-Time Surplus Food Redistribution Platform**

Connecting **food donors** (restaurants, caterers, hotels, households) with **verified receivers** (NGOs, shelters, food banks) using live geolocation, rule-based freshness scoring, and tamper-proof QR handoffs.

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)

[Features](#-key-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Quick Start](#-local-development-setup) • [Demo Accounts](#-default-seeded-accounts) • [API](#-api-overview) • [Deployment](#-deployment)

</div>

---

## ✨ Key Features

| Category | Capabilities |
| :--- | :--- |
| 🔐 **Auth & RBAC** | `Flask-JWT-Extended` access/refresh tokens, `bcrypt` salted password hashing, email verification & password reset (`Flask-Mail`), and strict role guards (`donor`, `receiver`, `admin`). |
| 🛡️ **Verification & Trust** | FSSAI & government ID verification workflows (`backend/routes/fssai_routes.py`, `backend/routes/verification.py`) with an Admin manual review portal. |
| 📱 **Replay-Proof QR Handoffs** | Single-use UUID `qr_token` generation & verification (`qr_used` flag) to guarantee authentic pickups and prevent replay attacks. |
| 🧠 **Freshness & Matching** | Rule-based food freshness scoring (`freshness.py`) and automated donor–receiver matching & allocation (`matching_engine.py`, `allocation.py`). |
| 🗺️ **Maps & Routing** | Interactive **OpenStreetMap + Leaflet** maps, **Nominatim** geocoding, and **OSRM** pickup routing (`map_service.py`). |
| ⚡ **Real-Time Comms** | Instant donation alerts, live dashboard updates, donor–receiver chat via **Flask-SocketIO**, and WebRTC audio calls. |
| 📄 **Certificates & Reports** | Automated QR-verified **PDF completion certificates** (`ReportLab`) plus daily/weekly/monthly exports in **PDF, CSV, and Excel** (`openpyxl`). |

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Client ["🌐 Frontend (React 18 + Vite + TypeScript)"]
        UI["Donor / Receiver / Admin Portals"]
        Map["Leaflet + OpenStreetMap"]
        SIO_C["Socket.IO Client + WebRTC"]
    end

    subgraph API ["⚙️ Backend (Flask 3.1 + Eventlet)"]
        Auth["JWT + bcrypt + RBAC"]
        Routes["REST Blueprints (/api/*)"]
        SIO_S["Flask-SocketIO Events"]
        Services["Freshness • Matching • QR • PDF Certs"]
    end

    subgraph Data ["🗄️ Storage & External APIs"]
        DB[("MySQL / PostgreSQL / SQLite")]
        Uploads["Local Uploads (Profiles, Donations, PDFs)"]
        Ext["Nominatim • OSRM • Flask-Mail • FSSAI"]
    end

    UI <-->|"HTTPS / REST"| Auth --> Routes
    SIO_C <-->|"WebSocket"| SIO_S
    Routes --> Services
    Services --> DB
    Services --> Uploads
    Services --> Ext
```

---

## 🛠 Tech Stack

<table>
  <tr>
    <th>Frontend</th>
    <th>Backend</th>
    <th>Database & Hosting</th>
  </tr>
  <tr>
    <td>
      • React 18 & TypeScript<br/>
      • Vite 6 & TailwindCSS 3<br/>
      • React Router v7 & Axios<br/>
      • Socket.IO Client v4<br/>
      • Leaflet & React-Leaflet<br/>
      • Recharts & Framer Motion<br/>
      • <code>html5-qrcode</code>
    </td>
    <td>
      • Python 3 & Flask 3.1<br/>
      • SQLAlchemy 2.0 & Flask-Migrate<br/>
      • Flask-JWT-Extended & <code>bcrypt</code><br/>
      • Flask-SocketIO & Eventlet<br/>
      • Flask-Mail & Flask-CORS<br/>
      • <code>qrcode</code> & ReportLab<br/>
      • <code>openpyxl</code>, <code>geopy</code>, <code>thefuzz</code>
    </td>
    <td>
      • MySQL (<code>PyMySQL</code>)<br/>
      • PostgreSQL (<code>psycopg2-binary</code>)<br/>
      • SQLite (Local Dev)<br/>
      • Vercel (Frontend)<br/>
      • Render (Backend & DB)
    </td>
  </tr>
</table>

---

## 📂 Project Structure

<details>
<summary><strong>Click to expand repository layout</strong></summary>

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

</details>

---

## 🚀 Local Development Setup

### Prerequisites
- **Node.js** (v18+) & **npm**
- **Python** (3.11+ recommended; see `.python-version`)
- **MySQL** or **PostgreSQL** *(optional — **SQLite** works out of the box for local development)*

### 1️⃣ Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:
- **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
- **Windows (CMD):** `venv\Scripts\activate.bat`
- **macOS / Linux:** `source venv/bin/activate`

Install dependencies, configure `.env`, initialize the database, and start the server:

```bash
pip install -r requirements.txt
cp .env.example .env
```

> **Tip for quick local setup:** Set `DATABASE_URL=sqlite:///foodbridge.db` and `FRONTEND_URL=http://localhost:5190` in `backend/.env` to run without a local MySQL/PostgreSQL server.

```bash
python init_db.py
python run.py
```

✅ Backend runs at **`http://127.0.0.1:5000`** (`GET /api/health`).

### 2️⃣ Frontend Setup

From the repository root:

```bash
npm install
cp .env.example .env
npm run dev
```

✅ Frontend runs at **`http://localhost:5190`** (configured in `vite.config.ts` with proxies for `/api` and `/socket.io`).

To create a production build:

```bash
npm run build
```

---

## 👤 Default Seeded Accounts

`backend/app.py` automatically seeds demo accounts on startup for local testing:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@foodbridge.org` *(or `admin@foodbridge.com`)* | `Admin@123` |
| **Donor** | `donor@foodbridge.org` | `Donor@123` |
| **Receiver** | `receiver@foodbridge.org` | `Receiver@123` |

> ⚠️ **Security Note:** Update `SECRET_KEY`, `JWT_SECRET_KEY`, and `ADMIN_PASSWORD` in production.

---

## ⚙️ Environment Variables

<details>
<summary><strong>Frontend (<code>.env</code>) & Backend (<code>backend/.env</code>) configuration</strong></summary>

### Frontend (`.env` at root)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `VITE_API_URL` | Backend REST API base URL | `http://localhost:5000` |
| `VITE_SOCKET_URL` | Backend Socket.IO server URL | `http://localhost:5000` |

### Backend (`backend/.env`)
| Variable | Description | Example |
| :--- | :--- | :--- |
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

</details>

---

## 🔌 API Overview

| Prefix | Purpose |
| :--- | :--- |
| `/api/health` | Service health check |
| `/api/auth` | Registration, login, JWT profile, email verification, password reset |
| `/api/donations` | Create, list, filter, update, and delete food donations |
| `/api/pickups` | Pickup requests, approvals, QR generation, and QR verification |
| `/api/food_needs` | Receiver food need requests and donor responses |
| `/api/dashboard` | Donor and receiver statistics & analytics |
| `/api/chat` | Donor–receiver real-time messaging |
| `/api/notifications` | User notifications |
| `/api/verification` & `/api/fssai` | Organization & FSSAI verification workflows |
| `/api/admin` | User approvals, platform metrics, and report exports |

---

## ☁️ Deployment & Documentation

- **Deployment Guide:** [DEPLOY_STEPS.md](./DEPLOY_STEPS.md) (Render backend + Postgres via `render.yaml`, Vercel frontend via `vercel.json`)
- **Full Technical Report:** [PROJECT_REPORT.md](./PROJECT_REPORT.md)
- **Database Schema Reference:** [database/schema.sql](./database/schema.sql)
