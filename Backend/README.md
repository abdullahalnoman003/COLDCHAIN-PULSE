<div align="center">

# 🖥️ ColdChain Pulse Backend

**FastAPI REST API for pharmaceutical cold-chain tracking: RBAC, telemetry, alerts, QR + PIN handoffs, and tamper-evident audit logs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-06B6D4?style=flat-square)](../LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python)](https://python.org)
[![Tests](https://img.shields.io/badge/Tests-28%20passing-brightgreen?style=flat-square)](tests/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-d83b39?style=flat-square)](https://www.sqlalchemy.org)

</div>

---

## 📖 Overview

The backend is a FastAPI application serving a JWT-protected REST API on port 8000. It is designed to run locally on SQLite and in production on Vercel (serverless) with hosted Postgres such as Neon or Supabase.

Core areas:

- **Auth**: JWT tokens, bcrypt password hashing, login lockout, full audit trail
- **RBAC**: 5 roles with per-route checks and row-level data scoping
- **Shipments**: dispatch, assignment, thresholds, paginated listing
- **Telemetry**: batch ingest, idempotent by `client_uuid`, alert engine on top
- **Handoffs**: QR + PIN verified pickup and delivery with GPS capture
- **Integrity**: SHA-256 hash chains on telemetry and handoffs, HMAC-signed reports
- **Reports**: CSV and PDF audit reports with an integrity verifier

---

## 🚀 Run Locally

```bash
cd Backend

# 1. Create and activate a virtual environment
python -m venv .venv
# Windows:            .venv\Scripts\activate
# macOS / Linux:      source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements-dev.txt

# 3. Configure environment
cp .env.example .env
# CORS_ORIGINS must match your frontend origin (default: http://localhost:5173)

# 4. Seed demo data (demo users + 50 shipments)
python -m app.seed --shipments 50

# 5. Start the API server
uvicorn app.main:app --reload
```

The API is now live at http://localhost:8000 with interactive docs at http://localhost:8000/docs

### IoT Simulator (optional)

```bash
python scripts/simulate.py --interval 30
```

Sends one temperature and humidity reading per in-transit shipment every 30 seconds. Every 10th shipment (id % 10 == 3) has a faulty reefer that breaches, so you can watch the alert engine work.

---

## 🔑 Demo Credentials

All demo users share password `Passw0rd!demo` and demo PIN `123456`.

| Email | Role |
|-------|------|
| `admin@medswift.io` | Administrator |
| `dispatcher@medswift.io` | Dispatcher |
| `driver1@medswift.io` | Driver |
| `clinic1@medswift.io` | Clinic Receiver |
| `auditor@medswift.io` | Auditor |

---

## 🔐 Roles and Permissions

| Role | Can |
|------|-----|
| **admin** | Everything: create users, run simulator, read audit logs |
| **dispatcher** | Create, assign, and update shipments, vehicles, alerts, reports |
| **driver** | Own shipments only: pickup handoff, push telemetry, `/sync`, acknowledge alerts |
| **clinic_receiver** | Own shipments only: delivery handoff |
| **auditor** | Read-only: shipments, alerts, reports, audit logs |

"Scoped" in the endpoint table means drivers and clinic receivers only see their own shipments.

---

## 🔌 API Endpoints

All endpoints require `Authorization: Bearer <token>` except `/health` and `/auth/login`.

| Method and Path | Who | Purpose |
|-----------------|-----|---------|
| `POST /auth/login` | public | JWT login. 5 failures locks for 15 min, every attempt audited |
| `GET /auth/me` | all | Current user profile |
| `GET/POST /users` | admin | List and create users |
| `GET/POST /vehicles` | admin, dispatcher | List and create vehicles |
| `POST /shipments` | dispatcher, admin | Create shipment. Returns `qr_token` and 2 PINs **once** |
| `GET /shipments?status=&alert_state=&page=&page_size=` | all (scoped) | Paginated list, max 200 per page |
| `GET/PATCH /shipments/{id}` | dispatcher, admin | Detail, reassign, thresholds, ETA |
| `GET /shipments/{id}/qr` | dispatcher, admin | QR payload to print |
| `GET /shipments/{id}/telemetry` | all (scoped) | Temperature history |
| `GET /shipments/{id}/handoffs` | all (scoped) | Handoff history |
| `POST /shipments/{id}/handoffs` | driver (pickup), clinic_receiver (delivery) | QR + PIN or signature, GPS, condition |
| `POST /telemetry` | admin, driver | Single reading or batch (max 1000). Idempotent via `client_uuid` |
| `POST /sync` | driver, clinic_receiver | Offline queue flush: telemetry + handoffs in one call, retry-safe |
| `GET /alerts?since=&level=&unacknowledged=` | admin, dispatcher, driver | Warning and critical alerts |
| `POST /alerts/{id}/acknowledge` | admin, dispatcher, driver | Acknowledge an alert |
| `GET /dashboard/summary` | staff, driver | Counts by status and alert state (SQL aggregates) |
| `GET /reports/shipments/{id}.csv` | admin, dispatcher, auditor | CSV audit report, HMAC-SHA256 signed |
| `GET /reports/shipments/{id}.pdf` | admin, dispatcher, auditor | PDF audit report |
| `GET /reports/shipments/{id}/verify` | admin, dispatcher, auditor | Hash chain integrity verification |
| `GET /audit-logs` | admin, auditor | Failed logins and other events |
| `POST /simulator/tick` | admin | One reading per in-transit shipment |
| `GET /health` | public | Liveness check |

---

## 🛡️ How the Key Rules Are Met

- **Alerts**: Warning fires when a temperature is within 1°C of a limit or just left the range. Critical fires after a continuous breach of 10 minutes. Timing uses the sensor's own timestamps, so late offline-synced data is judged correctly. One alert per upward transition, so there is no spam.
- **Append-only**: There are no update or delete routes for logs, an ORM guard raises `AppendOnlyError` on any update or delete attempt, and each telemetry or handoff row links to the previous row with a SHA-256 hash. `/verify` detects direct DB edits and deleted rows.
- **Security**: bcrypt hashes, JWT, role check on every route, row-level scoping, security headers, and an audit log of every login attempt.
- **Offline-first contract**: The frontend generates a `client_uuid` (UUID v4) when a reading or handoff is created, stores it in IndexedDB, and uploads it with `POST /sync` when back online. Re-sending is safe and results in duplicates being skipped.
- **Migrations**: `alembic revision --autogenerate -m "msg"` then `alembic upgrade head`.

---

## 🧪 Testing

```bash
cd Backend

pytest              # all 28 tests
pytest -k <name>    # a single test by keyword
```

Tests run on a temporary SQLite database, so no external services are needed. Coverage includes:

- Auth: locked accounts, audited failures, hashed passwords
- RBAC: a parametrized permission matrix across all roles
- Handoffs: wrong PIN, wrong QR, missing credentials, replay idempotency, delivery-requires-pickup
- Alert engine: warning thresholds, the 10 minute critical rule, short spikes that never escalate
- Sync: mixed queue with bad items, idempotent re-flush
- Integrity: ORM blocks edits, hash chain detects direct DB tampering
- Reports: CSV contains the HMAC signature, PDF starts with `%PDF`

---

## ☁️ Deployment (Vercel + Postgres)

Vercel's disk is not persistent, so use hosted Postgres (Neon or Supabase free tier).

1. Create the database and copy its URL. Run migrations and seed once from your machine:
   ```bash
   DATABASE_URL="postgresql://..." AUTO_CREATE_TABLES=0 alembic upgrade head
   DATABASE_URL="postgresql://..." python -m app.seed --shipments 50
   ```
2. Import `Backend/` as the Vercel project root (the `vercel.json` rewrite sends traffic to `api/index.py`). Set env vars:
   - `DATABASE_URL`: the Postgres URL
   - `SECRET_KEY`: long random string (32+ bytes)
   - `CORS_ORIGINS`: your frontend URL
   - `AUTO_CREATE_TABLES=0`
3. Vercel cannot run background loops, so run the simulator from any machine:
   ```bash
   python scripts/simulate.py --base-url https://<your-app>.vercel.app
   ```

---

## ⚙️ Environment Variables (`Backend/.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./coldchain.db` | SQLite for dev, Postgres for prod. `postgres://` URLs are rewritten to `postgresql+psycopg2://` automatically |
| `SECRET_KEY` | `change-me...` | JWT signing key. Use 32+ random bytes in prod |
| `CORS_ORIGINS` | `http://localhost:5173` | Comma-separated list of allowed frontend origins |
| `AUTO_CREATE_TABLES` | `1` | `1` for dev (creates tables on boot), `0` for prod (use alembic) |
| `TOKEN_MINUTES` | `480` | JWT expiry in minutes |
| `BCRYPT_ROUNDS` | `12` | bcrypt cost factor |
| `WARNING_MARGIN_C` | `1.0` | Degrees Celsius within a limit that triggers a warning |
| `CRITICAL_BREACH_MINUTES` | `10` | Continuous breach minutes before critical |
| `LOGIN_MAX_FAILURES` | `5` | Failed logins before lockout |
| `LOGIN_LOCK_MINUTES` | `15` | Lockout duration in minutes |

> ⚠️ Never commit `.env`. It is gitignored. On Vercel, set env vars in the dashboard.

---

## 📁 Project Structure

```
Backend/
├── app/
│   ├── main.py           # FastAPI entrypoint, CORS, security headers
│   ├── config.py         # Settings read from environment
│   ├── database.py       # SQLAlchemy engine and session
│   ├── models.py         # Schema + append-only guards + hash chain fields
│   ├── schemas.py        # Pydantic models
│   ├── security.py       # JWT, bcrypt, require_roles dependency
│   ├── access.py         # Row-level visibility rules
│   ├── seed.py           # Demo data
│   ├── routers/          # auth, users, shipments, telemetry, alerts, dashboard, reports, admin
│   └── services/         # alerts engine, telemetry ingest, handoffs, integrity, simulator
├── migrations/           # Alembic migrations
├── scripts/
│   ├── simulate.py       # IoT simulator driver (calls /simulator/tick)
│   └── load_check.py     # Load check helper
├── tests/                # conftest.py + test_api.py (28 tests)
├── api/index.py          # Vercel serverless entrypoint
├── alembic.ini
├── requirements.txt      # Production dependencies
├── requirements-dev.txt  # Dev dependencies (adds pytest)
├── vercel.json           # Vercel rewrite config
├── .env.example          # Environment template
└── .gitignore
```

---

## 🤝 Contributing

See the [root contributing guide](../CONTRIBUTING.md). Backend-specific expectations:

- All 28 tests must pass: `pytest`
- New endpoints need `require_roles` and should be covered by tests
- Append-only models must never gain update or delete routes
- Run `alembic revision --autogenerate` when models change

---

## 📄 License

MIT License. See the [root LICENSE](../LICENSE).
