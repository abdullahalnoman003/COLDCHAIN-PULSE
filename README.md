<div align="center">

# ❄️ ColdChain Pulse

**Pharmaceutical cold-chain tracking platform with real-time temperature monitoring, tamper-evident logs, and verifiable chain of custody.**

[![License: MIT](https://img.shields.io/badge/License-MIT-06B6D4?style=flat-square)](LICENSE)
[![Backend: FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi)](Backend/README.md)
[![Frontend: React + Vite](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=flat-square&logo=react)](Frontend/README.md)
[![Tests](https://img.shields.io/badge/Tests-28%20passing-brightgreen?style=flat-square)](Backend/tests/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python)](https://python.org)
[![Node 18+](https://img.shields.io/badge/Node-18%2B-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Made in Bangladesh](https://img.shields.io/badge/Made%20in-Bangladesh-006A4E?style=flat-square)](https://github.com/abdullahalnoman003)

**Live shipment visibility for temperature-sensitive medicine, from warehouse pickup to clinic delivery.**

[Quick Start](#-quick-start) · [API](#-api-overview) · [Contributing](CONTRIBUTING.md) · [License](LICENSE)

</div>

---

## 📖 About the Project

ColdChain Pulse is a cold-chain visibility platform for MedSwift Logistics. It tracks vaccine and insulin shipments in real time, escalates temperature breaches, and keeps a tamper-evident audit trail that regulators can verify.

Every telemetry reading is chained with SHA-256 hashes. Every handoff requires QR + PIN verification with GPS capture. If anyone edits the database directly, the integrity check catches it.

### ✨ Key Features

| Feature | What it does |
|---------|--------------|
| 🌡️ **Real-time monitoring** | Temperature and humidity per shipment, with a live alert engine (warning to critical escalation) |
| 🚨 **Smart alert engine** | Warning when within 1°C of a limit, critical after 10 minutes of continuous breach. No alert spam |
| 🔐 **RBAC with 5 roles** | Admin, dispatcher, driver, clinic receiver, auditor. Row-level scoping: drivers only see their own shipments |
| 📦 **QR + PIN handoffs** | Verified pickup and delivery with GPS location, condition, and signature capture |
| 🔒 **Tamper-evident logs** | Append-only telemetry, handoffs, and audit logs protected by SHA-256 hash chains |
| 📴 **Offline-first sync** | Devices queue readings locally and flush via a retry-safe sync endpoint |
| 📄 **Compliance reports** | CSV and PDF audit reports signed with HMAC-SHA256, plus a chain integrity verifier |
| 🚀 **Vercel ready** | Serverless deployment with hosted Postgres (Neon or Supabase) |

### 🛠️ Tech Stack

<div align="center">

[![Tech Stack](https://skillicons.dev/icons?i=python,fastapi,react,vite,nodejs,postgres,sqlite,git,github,vscode&perline=10)](https://skillicons.dev)

</div>

| Layer | Technology |
|-------|------------|
| Backend | FastAPI, SQLAlchemy 2.0, Alembic, PyJWT, bcrypt, ReportLab |
| Frontend | React 18, Vite 6, Lucide icons |
| Database | SQLite (dev), PostgreSQL (prod, Neon or Supabase) |
| Testing | pytest with FastAPI TestClient |
| Deployment | Vercel (backend, serverless), any static host (frontend) |

---

## 🏗️ How It Works

```
Dispatcher creates shipment ──▶ QR token + PINs shown ONCE
        │
Driver records pickup ──────▶ QR + PIN verified, GPS captured
        │
IoT sensor / simulator ─────▶ POST /telemetry (batch, idempotent)
        │                       │
        │                       ▼
        │              Alert engine: ok → warning → critical
        │                       │
Driver offline? ────────────▶ queue locally, POST /sync when back online
        │
Clinic receiver delivers ───▶ QR + PIN + condition + signature
        │
Auditor verifies ───────────▶ hash chain check + CSV/PDF report
```

---

## 📁 Repository Structure

```
COLDCHAIN-PULSE/
├── Backend/                  # FastAPI application (port 8000)
│   ├── app/
│   │   ├── main.py           # FastAPI entrypoint
│   │   ├── config.py         # Settings from environment
│   │   ├── database.py       # SQLAlchemy engine and session
│   │   ├── models.py         # DB schema with append-only guards
│   │   ├── schemas.py        # Pydantic request and response models
│   │   ├── security.py       # JWT, bcrypt, RBAC dependencies
│   │   ├── access.py         # Row-level visibility rules
│   │   ├── seed.py           # Demo data seeder
│   │   ├── routers/          # auth, users, shipments, telemetry, alerts, dashboard, reports, admin
│   │   └── services/         # alert engine, telemetry, handoffs, integrity, simulator
│   ├── migrations/           # Alembic migrations
│   ├── scripts/              # IoT simulator and load check
│   ├── tests/                # 28 pytest tests
│   ├── api/index.py          # Vercel serverless entrypoint
│   ├── .env.example          # Environment template
│   └── README.md             # Backend docs
├── Frontend/                 # React + Vite PWA (port 5173)
│   ├── src/
│   │   ├── App.jsx           # App shell and all pages
│   │   ├── api.js            # Fetch wrapper and auth helpers
│   │   ├── main.jsx          # React entrypoint
│   │   └── styles.css        # Styles
│   ├── index.html
│   ├── .env.example          # Environment template
│   └── README.md             # Frontend docs
├── .github/                  # Issue and PR templates
├── CONTRIBUTING.md            # Contribution guide
├── AGENTS.md                  # AI assistant instructions
├── LICENSE                    # MIT License
└── README.md                  # You are here
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- Git

### 1) Backend (port 8000)

```bash
cd Backend

# Create and activate a virtual environment
python -m venv .venv
# Windows:            .venv\Scripts\activate
# macOS / Linux:      source .venv/bin/activate

# Install dependencies
pip install -r requirements-dev.txt

# Configure environment
cp .env.example .env
# CORS_ORIGINS must match your frontend origin (default: http://localhost:5173)

# Seed demo data: 5 demo users, 50 shipments
python -m app.seed --shipments 50

# Start the API server
uvicorn app.main:app --reload
```

The API is now live at http://localhost:8000 with interactive docs at http://localhost:8000/docs

### 2) Frontend (port 5173)

```bash
cd Frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# VITE_API_URL=http://localhost:8000

# Start the dev server
npm run dev
```

The dashboard is now live at http://localhost:5173

### 3) IoT Simulator (optional)

Generates realistic temperature readings for every in-transit shipment:

```bash
cd Backend
python scripts/simulate.py --interval 30
```

Every 10th shipment (id % 10 == 3) has a faulty reefer unit that breaches, so you can watch alerts fire.

---

## 🔑 Demo Credentials

All demo users share password `Passw0rd!demo` and demo PIN `123456`.

| Email | Role | What they can do |
|-------|------|------------------|
| `admin@medswift.io` | Administrator | Everything: users, simulator, audit logs |
| `dispatcher@medswift.io` | Dispatcher | Create and assign shipments, vehicles, reports |
| `driver1@medswift.io` | Driver | Own shipments: pickup, telemetry, sync, ack alerts |
| `clinic1@medswift.io` | Clinic Receiver | Own shipments: delivery handoff |
| `auditor@medswift.io` | Auditor | Read-only: shipments, alerts, reports, audit logs |

---

## 🔌 API Overview

All endpoints require `Authorization: Bearer <token>` except `/health` and `/auth/login`.

| Method | Path | Who | Purpose |
|--------|------|-----|---------|
| `POST` | `/auth/login` | public | JWT login (5 failures locks for 15 min, all audited) |
| `GET` | `/auth/me` | all | Current user profile |
| `GET/POST` | `/users` | admin | User management |
| `GET/POST` | `/vehicles` | admin, dispatcher | Fleet management |
| `POST` | `/shipments` | dispatcher, admin | Create shipment (QR + PINs returned once) |
| `GET` | `/shipments` | all (scoped) | Paginated list, filter by status and alert state |
| `GET/PATCH` | `/shipments/{id}` | staff (scoped) | Detail, reassign, thresholds, ETA |
| `GET` | `/shipments/{id}/telemetry` | all (scoped) | Temperature history |
| `POST` | `/shipments/{id}/handoffs` | driver, clinic_receiver | QR + PIN handoff with GPS |
| `POST` | `/telemetry` | admin, driver | Ingest readings, idempotent via `client_uuid` |
| `POST` | `/sync` | driver, clinic_receiver | Offline queue flush, retry-safe |
| `GET` | `/alerts` | staff, driver | Warning and critical alerts |
| `POST` | `/alerts/{id}/acknowledge` | admin, dispatcher, driver | Acknowledge an alert |
| `GET` | `/dashboard/summary` | staff, driver | Counts by status and alert state |
| `GET` | `/reports/shipments/{id}.csv` | admin, dispatcher, auditor | CSV audit report |
| `GET` | `/reports/shipments/{id}.pdf` | admin, dispatcher, auditor | PDF audit report |
| `GET` | `/reports/shipments/{id}/verify` | admin, dispatcher, auditor | Hash chain integrity check |
| `GET` | `/audit-logs` | admin, auditor | Append-only event trail |
| `POST` | `/simulator/tick` | admin | One reading per in-transit shipment |

Full details in [Backend/README.md](Backend/README.md).

---

## 🔒 Security Highlights

- **JWT auth** with bcrypt hashing and timing-safe login against a dummy hash for unknown emails
- **RBAC on every route**, plus row-level scoping so drivers and receivers only see their own shipments
- **Append-only protection** in three layers: no update or delete routes, an ORM guard raising `AppendOnlyError`, and SHA-256 hash chains
- **Tamper detection**: `/reports/shipments/{id}/verify` catches direct DB edits and deleted rows
- **Security headers**: HSTS, X-Content-Type-Options, X-Frame-Options, Cache-Control no-store
- **Login lockout**: 5 failed attempts locks the account for 15 minutes, every attempt audited

---

## 🧪 Testing

```bash
cd Backend

pytest              # all 28 tests
pytest -k <name>    # a single test by keyword
```

Tests run on a temporary SQLite database, so no external services are needed. The suite covers RBAC, handoff rules, the alert engine, offline sync idempotency, append-only enforcement, hash chain tampering detection, reports, and the simulator.

Frontend build check:

```bash
cd Frontend
npm run build       # production bundle into dist/
```

---

## ☁️ Deployment (Vercel + Postgres)

The backend deploys to Vercel as a serverless function. Vercel disk is not persistent, so use hosted Postgres (Neon or Supabase free tier).

1. Create the database and copy its URL
2. Run migrations and seed once from your machine:
   ```bash
   DATABASE_URL="postgresql://..." AUTO_CREATE_TABLES=0 alembic upgrade head
   DATABASE_URL="postgresql://..." python -m app.seed --shipments 50
   ```
3. Import `Backend/` as the Vercel project root. Set env vars: `DATABASE_URL`, `SECRET_KEY` (long random string), `CORS_ORIGINS` (frontend URL), `AUTO_CREATE_TABLES=0`
4. Run the simulator from any machine:
   ```bash
   python scripts/simulate.py --base-url https://<your-app>.vercel.app
   ```

Full guide in [Backend/README.md](Backend/README.md#-deployment-vercel--postgres).

---

## 🤝 Contributing

Contributions are welcome, whether it is a typo fix, a new feature, or better docs. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

Quick summary:

1. Fork the repo and create a branch (`git checkout -b feature/your-idea`)
2. Make your change and verify it (`pytest` for backend, `npm run build` for frontend)
3. Commit with a conventional message (`feat(backend): add X`)
4. Open a pull request against `main`

---

## 👥 Contributors

<div align="center">

<a href="https://github.com/abdullahalnoman003">
  <img src="https://github.com/abdullahalnoman003.png" width="90" height="90" alt="Abdullah Al Noman" style="border-radius: 50%;" />
</a>
<br />
<sub><b><a href="https://github.com/abdullahalnoman003">Abdullah Al Noman</a></b></sub>
<br />
<sub>Maintainer · Backend API · Frontend · Security</sub>

</div>

Built your own improvement? Open a PR that adds your row to this section.

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

---

<div align="center">

**ColdChain Pulse** · Built for MedSwift Logistics · 2026

⭐ Star this repo if you found it useful

</div>
