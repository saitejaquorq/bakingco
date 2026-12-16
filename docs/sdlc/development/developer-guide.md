# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `fa534c1` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
bakingCo is a generated two-part application: a FastAPI backend and a Vite + React 19 single-page frontend, produced by the Quorq AI SDLC platform. The frontend is a fully approved, screen-reviewed SPA that currently runs against seeded sample data rather than live API calls. The backend has no approved architecture yet beyond its health check and a generated auth router (login/me), so most of its surface is scaffolded stub routes returning typed placeholders. Data persistence uses SQLAlchemy models with Alembic migrations, defaulting to a local SQLite file but designed to run against PostgreSQL 16 (the approved database) via `DATABASE_URL`.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm/Vite/React 19 tooling)
- Python 3.12
- pip
- Docker and Docker Compose (for the PostgreSQL service in docker-compose.yml)
- PostgreSQL 16 (only required if not using the default local SQLite database, e.g. for backend tests)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository and copy the environment template: cp .env.example .env, then fill in values as needed.
2. (Optional, for PostgreSQL) Start the database service: docker-compose up -d db
3. Install backend dependencies: cd backend && pip install -r requirements.txt
4. Start the backend (this applies Alembic migrations and seeds initial data on startup): uvicorn app.main:app --reload
5. In a separate terminal, install frontend dependencies: cd frontend && npm install
6. Start the frontend dev server: npm run dev
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI backend locally with auto-reload; applies migrations and seeds data on startup via the app's lifespan hook. |
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA. |
| frontend build | `npm run build` | Bundles the frontend app for production (does not typecheck). |
| frontend preview | `npm run preview` | Serves the production build locally. |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit to typecheck the frontend. |
| db service | `docker-compose up -d db` | Starts a PostgreSQL 16 container for local/integration use (user/db 'app'). |
| generate API client | `npm run gen:api` | Exports the backend's OpenAPI spec and regenerates the typed frontend API client/schema from it. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer` | Dev container configuration for a consistent local development environment. |
| `.quorq` | Platform metadata/handoff file from the Quorq AI SDLC generator. |
| `backend` | FastAPI service: app code, Alembic migrations, tests, and scripts. |
| `backend/app` | Application package: entrypoint, database setup, models, schemas, auth, and routers. |
| `backend/app/routers` | One router module per architecture component that owns endpoints. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts (alembic/versions). |
| `backend/scripts` | Utility scripts, e.g. exporting the OpenAPI spec and a smoke test script. |
| `backend/tests` | Pytest test suite, split into integration/ and unit/ subfolders. |
| `frontend` | Vite + React 19 SPA: approved screens running on seeded sample data. |
| `frontend/src` | Application source: entrypoint, API client, reusable blocks, and lib utilities. |
| `frontend/src/api` | Generated/typed API client (client.ts, schema.ts) produced from the backend's OpenAPI spec. |
| `frontend/src/blocks` | Composable UI building blocks (forms, tables, lists, pages, theming) the screens are built from. |
| `frontend/src/lib` | Shared frontend utilities: API base config/session token handling, navigation, icons, UI helpers. |
| `frontend/e2e` | Playwright end-to-end acceptance tests and support helpers (e2e/support). |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models extend a shared ApiModel base so JSON request/response fields are camelCase while Python code stays snake_case.
- Each entity has a paired Create/Read schema pattern (e.g. UserCreate/UserRead) in app/schemas.py.
- SQLAlchemy models use typed Mapped columns on a shared Base from app/database.py.
- One FastAPI router per approved architecture component; unimplemented endpoints return a typed StubResponse rather than erroring, keeping the service startable and its OpenAPI spec complete.
- Database schema is managed exclusively via Alembic migrations (never create_all); migrations run automatically at app startup in main.py's lifespan handler.
- Backend tests are split into tests/integration and tests/unit, with JUnit XML written to reports/junit/pytest.xml for the platform's test reporting.
- Frontend uses a '@' path alias for src/, Tailwind CSS v4 via the Vite plugin, and component tests colocated beside the components they cover (src/**/*.test.tsx).
- Frontend API types/client are generated (not hand-written) via the gen:api script from the backend's OpenAPI document.
- Session auth token is stored in localStorage and sent as a bearer token on API calls, since frontend and backend run on different origins.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `pytest` | Runs the backend pytest suite (integration/unit); requires PostgreSQL per TESTING.md. Writes JUnit XML to reports/junit/pytest.xml. |
| backend lint | `ruff check .` | Lints the backend Python code. |
| backend format check | `ruff format .` | Formats/checks formatting of backend Python code. |
| frontend unit tests | `npm test` | Runs Vitest component tests under src/, with coverage and JUnit output to reports/junit/vitest.xml. |
| frontend lint | `npm run lint` | Runs ESLint across the frontend app; used as a gate during development. |
| frontend e2e | `npm run test:e2e` | Runs Playwright acceptance tests from frontend/e2e; builds/boots the app (and backend) locally unless E2E_BASE_URL is set. Run npm run test:e2e:install first to fetch the browser. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with an error about alembic.ini being missing. | Ensure alembic.ini and the alembic/ directory remain beside backend/app/ (the Dockerfile copies both into the image); do not delete them. |
| Frontend requests to the backend are blocked by the browser with a CORS error. | Set ALLOWED_ORIGINS (comma-separated list) as an environment variable for the backend so CORS allows the frontend's origin; defaults to the local Vite dev server origins (localhost:5173). |
| `pytest` fails to import the app module when run from backend/. | Run pytest from the backend/ directory so pytest.ini's pythonpath = . setting is honored, or ensure you're invoking pytest from that directory. |
| Backend tests fail or error about database connectivity. | Backend tests require PostgreSQL (see TESTING.md); start it with docker-compose up -d db and configure DATABASE_URL accordingly, rather than relying on the default SQLite file. |
| `npm run build` succeeds but the app has type errors. | Run npm run typecheck (tsc --noEmit) separately, since build does not typecheck; fix reported errors before relying on the build for correctness. |
| Playwright e2e tests fail to start the backend. | The e2e webServer config expects a Python virtualenv at backend/.venv; create it and install backend/requirements.txt there, and run npm run test:e2e:install to fetch the Chromium browser first. |
<!-- sdlc:auto:end troubleshooting -->
