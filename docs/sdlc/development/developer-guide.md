# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `0d0c4d1` · model `auto`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
Social-media ("Circle") is a Quorq-generated two-application monorepo: a Vite + React 19 single-page frontend in `frontend/` and a FastAPI service in `backend/`. The frontend screens were generated from an approved design and still run on seeded sample data; they call the API through a generated openapi-fetch client (`src/api/client.ts` + `src/api/schema.ts`) whose base URL comes from `VITE_API_BASE_URL`. The backend is scaffolded from the approved API spec: `app/main.py` builds the FastAPI app with CORS, a `/health` liveness route and an auth router (`POST /auth/login`, `GET /auth/me`), most routes returning the typed `StubResponse` placeholder until implemented. Persistence is SQLAlchemy 2.0 with Alembic migrations that run automatically on startup; `DATABASE_URL` defaults to a local SQLite file so a fresh clone runs with no database server, while `docker-compose.yml` provides PostgreSQL 16 for the test suite and production-like runs.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js 20+ and npm (Vite 6, React 19, TypeScript 5.6)
- Python 3.12 (the backend image is python:3.12-slim)
- pip and ideally a virtualenv (the Playwright config expects backend packages in backend/.venv)
- Docker + Docker Compose (for the PostgreSQL 16 service used by the backend tests)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. git clone the repository and cd into it
2. cd frontend && npm install
3. npm run dev  # Vite dev server, defaults to http://localhost:5173
4. In a second terminal: cd backend && python -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
5. .venv/bin/python -m uvicorn app.main:app --reload  # API on http://localhost:8000, migrations run at startup against the default SQLite file
6. Optional, for PostgreSQL: docker compose up -d db  (from the repository root), then export DATABASE_URL=postgresql+psycopg://app:<database-password>@localhost:5432/app before starting uvicorn or running pytest
7. Optional: copy .env.example and fill in values such as DATABASE_URL, ALLOWED_ORIGINS, VITE_API_BASE_URL before running either app
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA. |
| frontend build | `cd frontend && npm run build` | Bundles the app for production. Does not typecheck. |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally (Playwright uses it on port 4173). |
| typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit over src/. |
| lint | `cd frontend && npm run lint` | ESLint over the whole frontend; `npm run lint:fix` applies fixable issues. |
| format | `cd frontend && npm run format` | Prettier write over the frontend; `npm run format:check` verifies only. |
| gen:api | `cd frontend && npm run gen:api` | Exports the backend OpenAPI document and regenerates src/api/schema.ts with openapi-typescript. |
| backend dev | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI service with reload; applies Alembic migrations and seeds on startup. |
| ruff | `cd backend && ruff check .` | Lints the backend; `ruff format .` reformats it. |
| db | `docker compose up -d db` | Starts the PostgreSQL 16 container defined in docker-compose.yml on port 5432. |
| backend image | `cd backend && docker build -t social-media-backend .` | Builds the backend container, which serves uvicorn on port 8000 as an unprivileged user. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer/` | VS Code dev container definition. |
| `.quorq/` | Platform handoff metadata (handoff.json). |
| `backend/` | FastAPI service: requirements.txt, Dockerfile, alembic.ini, pytest.ini, ruff.toml. |
| `backend/app/` | Application code: main.py (app factory, CORS, lifespan, /health), database.py, models.py, schemas.py, api_model.py, auth.py, seed.py. |
| `backend/app/routers/` | Generated routers, one per architecture component that owns endpoints. |
| `backend/alembic/` | Migration environment and script template; versions/0001_initial.py is the initial schema. |
| `backend/scripts/` | Utility scripts: export_openapi.py (used by gen:api) and smoke.py. |
| `backend/tests/` | Pytest suite split into unit/ and integration/ (test_auth.py, test_health.py) with shared conftest. |
| `frontend/` | Vite + React SPA: package.json, vite.config.ts, tsconfig.json, eslint/prettier config, playwright.config.ts, index.html. |
| `frontend/src/` | Application source: main.tsx entry (BrowserRouter with Vite BASE_URL), index.css, test-setup.ts, screens and App shell. |
| `frontend/src/api/` | Generated API layer: client.ts (openapi-fetch) and schema.ts generated from the backend OpenAPI document. |
| `frontend/src/lib/` | Shared helpers: api.ts (base URL and session token storage), ui.tsx, icons.tsx, navigate.ts. |
| `frontend/e2e/` | Playwright acceptance specs and support helpers. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend layering: models.py (SQLAlchemy 2.0 Mapped/mapped_column), schemas.py (Pydantic), routers/ for endpoints, database.py for engine/session and the get_db request-scoped dependency.
- All Pydantic models extend ApiModel (app/api_model.py), so JSON fields are camelCase while Python stays snake_case.
- Unimplemented endpoints return the typed StubResponse placeholder so the service always starts and its OpenAPI document is complete.
- Schema changes go through Alembic migrations in alembic/versions/, never create_all; migrations are applied in the FastAPI lifespan on startup.
- Configuration comes from environment variables with local-friendly defaults: DATABASE_URL (SQLite fallback), ALLOWED_ORIGINS (falls back to the Vite dev origins), VITE_API_BASE_URL and VITE_API_PROJECT_ID on the frontend.
- Frontend HTTP goes through the generated client in src/api/client.ts; src/lib/api.ts only holds configuration and the localStorage session-token helpers, and bare fetch is avoided.
- TypeScript path alias `@/` resolves to frontend/src (tsconfig paths + Vite resolve.alias).
- Vitest component tests live beside the components they cover under src/ and match *.test\|spec.ts(x); Playwright specs live in e2e/ and are excluded from Vitest.
- Every test runner writes JUnit XML into reports/junit/ (pytest.xml, vitest.xml, playwright.xml) for the platform's test case sheet; pytest test names carry the test case id (e.g. tc102).
- Python formatting and linting are ruff-only (backend/ruff.toml); frontend uses ESLint flat config plus Prettier.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs tests/ with pythonpath=. and writes reports/junit/pytest.xml. The suite expects PostgreSQL (see TESTING.md). |
| backend coverage | `cd backend && pytest --cov=app --cov-report=json` | Same suite with pytest-cov coverage output. |
| frontend unit tests | `cd frontend && npm test` | Vitest component tests in jsdom (vitest run --passWithNoTests), with JUnit output in reports/junit/vitest.xml. |
| e2e install | `cd frontend && npm run test:e2e:install` | Downloads the Chromium browser Playwright needs. |
| e2e | `cd frontend && npm run test:e2e` | Playwright specs from e2e/. Without E2E_BASE_URL it boots backend/.venv uvicorn on :8000 and the built frontend on :4173; with E2E_BASE_URL set it runs against that deployment. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Browser console shows CORS errors when the SPA calls the API. | The backend only allows http://localhost:5173 and http://127.0.0.1:5173 by default. Set ALLOWED_ORIGINS to a comma-separated list containing the frontend's actual origin before starting uvicorn. |
| Backend tests fail to connect to a database. | tests/conftest.py expects PostgreSQL. Run `docker compose up -d db` and export DATABASE_URL=postgresql+psycopg://app:<database-password>@localhost:5432/app, then re-run pytest; see TESTING.md. |
| `pytest` cannot `import app`. | Run pytest from the backend/ directory so pytest.ini's `pythonpath = .` applies. |
| Startup fails with "alembic.ini is missing beside app/". | Start the app from backend/ with alembic.ini and alembic/ present; the Dockerfile copies both into the image for the same reason. |
| `npm run test:e2e` fails because the backend never comes up. | The Playwright webServer runs `backend/.venv/bin/python -m uvicorn ...`. Create that virtualenv and install requirements.txt into it, or set E2E_BASE_URL to a running deployment to skip local boot. |
| `npm run build` succeeds but deployment/typecheck fails. | The build does not typecheck. Run `npm run typecheck` (tsc --noEmit) and fix the reported errors. |
| src/api/schema.ts is out of date with the API. | Run `npm run gen:api` from frontend/ (it uses backend/.venv/bin/python unless PYTHON is set) to re-export the OpenAPI document and regenerate the types. |
<!-- sdlc:auto:end troubleshooting -->
