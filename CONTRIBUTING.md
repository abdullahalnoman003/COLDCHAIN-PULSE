# Contributing to ColdChain Pulse

Thank you for considering a contribution. This project welcomes help from everyone: bug fixes, new features, docs improvements, and good issue reports.

## Ways to Contribute

- 🐛 Report a bug (open an issue with the bug template)
- 💡 Suggest a feature (open an issue with the feature template)
- 🔧 Fix something (follow the pull request flow below)
- 📝 Improve the docs (READMEs, this file, code comments)
- 🧪 Add tests that cover untested behavior

## Development Setup

You need Python 3.10+ and Node.js 18+.

```bash
# Backend
cd Backend
python -m venv .venv
# Windows:            .venv\Scripts\activate
# macOS / Linux:      source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
python -m app.seed --shipments 50
uvicorn app.main:app --reload        # http://localhost:8000

# Frontend (in a second terminal)
cd Frontend
npm install
cp .env.example .env                 # VITE_API_URL=http://localhost:8000
npm run dev                          # http://localhost:5173
```

## Before You Open a Pull Request

All of these must pass:

```bash
# Backend: all 28 tests
cd Backend
pytest

# Frontend: production build
cd Frontend
npm run build
```

## Pull Request Flow

1. Fork the repository
2. Create a branch from `main`:
   ```bash
   git checkout -b feature/your-idea
   # or: fix/the-bug, docs/the-topic
   ```
3. Make your change. Keep commits small and focused
4. Verify with the checks above
5. Push and open a pull request against `main`. Fill in the PR template

## Commit Message Convention

Use conventional commits:

| Prefix | Use for |
|--------|---------|
| `feat(backend):` | New backend endpoint or behavior |
| `feat(frontend):` | New UI feature |
| `fix(backend):` | Backend bug fix |
| `fix(frontend):` | Frontend bug fix |
| `docs:` | README or docs changes |
| `test:` | Test additions or changes |
| `chore:` | Tooling, deps, config |

Example: `feat(backend): add shipment CSV export filter`

## Code Style

### Backend (Python)

- Follow the existing structure: routes in `app/routers/`, logic in `app/services/`
- Every endpoint needs `require_roles(...)` from `app/security.py`
- New models need an Alembic migration: `alembic revision --autogenerate -m "msg"`
- `TelemetryLog`, `Handoff`, and `AuditLog` are append-only. Never add update or delete routes for them
- Add tests for new behavior in `tests/test_api.py`

### Frontend (React)

- Keep the existing style; components live in `src/App.jsx` until they are large enough to extract
- Icons come from `lucide-react`
- API calls go through the `api()` wrapper in `src/api.js`, never raw fetch
- Keep the UI responsive (test under 760px width)

## Reporting Security Issues

Do not open a public issue for security problems. Email the maintainer instead, or open a private security advisory on GitHub if available.

## Questions?

Open a discussion or an issue with your question. Tag it clearly so it is easy to spot.
