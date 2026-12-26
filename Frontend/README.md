<div align="center">

# 🌐 ColdChain Pulse Frontend

**React + Vite operations dashboard for cold-chain tracking: live shipments, alerts, QR + PIN handoffs, and compliance reports.**

[![License: MIT](https://img.shields.io/badge/License-MIT-06B6D4?style=flat-square)](../LICENSE)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite)](https://vitejs.dev)
[![Node](https://img.shields.io/badge/Node-18%2B-339933?style=flat-square&logo=node.js)](https://nodejs.org)

</div>

---

## 📖 What It Does

| Page | Who | What happens there |
|------|-----|--------------------|
| 📊 **Dashboard** | everyone | Metric cards (active, in transit, open alerts, compromised), recent shipments, live alerts |
| 📦 **Shipments** | everyone (scoped) | Search, filter by status, create shipments (admin and dispatcher), open a detail drawer with temperature chart and custody timeline |
| 🚨 **Alerts** | everyone | Warning and critical alerts, acknowledge (admin, dispatcher, driver) |
| 📄 **Reports** | admin, dispatcher, auditor | Verify chain integrity, download CSV or PDF audit reports |
| 👥 **Fleet & Users** | admin, dispatcher | Manage user accounts and refrigerated vehicles |
| 📜 **Audit Log** | admin, auditor | Append-only trail of logins and events |
| 🚚 **Handoff** | driver, clinic_receiver | Record pickup or delivery with QR payload, PIN, GPS, condition, and notes |

The UI is responsive: the sidebar collapses to a hamburger menu under 760px width.

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or newer
- Backend running at http://localhost:8000 (see the [Backend README](../Backend/README.md))

### Install and Run

```bash
cd Frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# VITE_API_URL=http://localhost:8000

# Start the dev server
npm run dev
# → http://localhost:5173

# Production build
npm run build
# → dist/

# Preview the production build
npm run preview
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | `http://localhost:8000` | Backend API base URL |

### CORS Requirement

The backend must list your frontend origin in `Backend/.env` under `CORS_ORIGINS` (default `http://localhost:5173`). If it does not, the browser blocks all API calls.

---

## 🛠️ Tech Stack

- **React 18**: UI, all in `src/App.jsx` (split into components as it grows)
- **Vite 6**: dev server and build tool, runs on port 5173
- **Lucide React**: icon set
- **Fetch API**: thin wrapper in `src/api.js` with JWT injection and error handling
- **localStorage**: session keys `ccp_token` and `ccp_user`
- **Offline-first contract**: the PWA generates a `client_uuid` (UUID v4) for every reading and handoff at creation time, stores it in IndexedDB, and uploads with `POST /sync` when back online. Re-sending is safe.

---

## 🔌 How the API Layer Works

`src/api.js` exports:

- `api(path, options)`: fetch wrapper. Injects `Authorization: Bearer <token>` from localStorage, sets JSON headers, parses responses, and throws `Error(data.detail)` on failures
- `login(email, password)`: posts to `/auth/login`
- `downloadReport(path, filename)`: fetches a report with auth, turns the blob into a file download
- `getToken()` / `clearSession()`: token and session helpers

---

## 📁 Project Structure

```
Frontend/
├── src/
│   ├── main.jsx       # React entrypoint
│   ├── App.jsx        # App shell, routing by state, all page components
│   ├── api.js         # Fetch wrapper, auth helpers, report downloads
│   └── styles.css     # All styles, responsive breakpoints
├── index.html         # HTML entry
├── .env               # Runtime env (gitignored)
├── .env.example       # Env template
├── package.json       # Scripts: dev, build, preview
├── vite.config.js     # Vite config, port 5173
└── .gitignore         # dist, node_modules, .env
```

---

## 🧪 Build Verification

```bash
cd Frontend
npm run build
```

Expected result: `dist/` containing `index.html` and hashed JS and CSS bundles. `dist/` and `node_modules/` are gitignored.

---

## 🤝 Contributing

See the [root contributing guide](../CONTRIBUTING.md). Frontend-specific expectations:

- `npm run build` must pass
- Keep the existing style and naming conventions
- New icons come from `lucide-react`
- Extract components into `src/components/` when `App.jsx` grows

---

## 📄 License

MIT License. See the [root LICENSE](../LICENSE).
