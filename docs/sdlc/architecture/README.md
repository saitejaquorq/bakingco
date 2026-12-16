# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:components

Baseline three-tier component split: React web frontend, FastAPI API service, PostgreSQL database.

web: Web Frontend (React) - SPA served to the browser, renders UI and calls the API with a Bearer token. api: API Service (FastAPI) - HTTP API handling authentication, business logic and data access. db: Database (PostgreSQL) - persistent storage for users and application data. Note: the architecture input's own summary states it was produced as 'a minimal, schema-valid baseline using the default reference stack' because 'no approved requirements were available in this session' -- however, approved requirements (version 1, full recipe-domain scope) were in fact supplied for this project. This component list is generic auth-service scaffolding and does not yet name recipe, category, or photo-handling components implied by the approved requirements.

**Related:** REQ-STACK-001

### ARCH-002 · approved · source: architecture:critical-paths

Only critical path documented is a generic user sign-in flow using an opaque bearer token.

User Sign-in: user submits credentials; API verifies them, creates a server-side session, and returns an opaque token in the response body that the frontend stores and sends as Authorization: Bearer on subsequent calls. No critical paths are documented for the recipe-domain flows (viewing, search, filtering, photo upload, publish/unpublish, category management) despite these being in the approved requirements and planning epics.

**Related:** REQ-FEAT-ADMINSIGNIN

### ARCH-003 · approved · source: architecture:entities

Only generic auth entities (users, sessions) are modelled; recipe and category entities implied by requirements are absent.

users: id, email, password_hash, is_active, created_at. sessions: id, user_id, token, expires_at, revoked_at. Conflict to confirm: the approved requirements describe recipes as structured records (title, description, ingredients, steps, category, difficulty, prep/cook time, servings) plus categories and S3 photo references, and the approved planning epics (EPIC-001, EPIC-002, EPIC-005, EPIC-006) build on those entities, but no recipes, categories, or photos tables appear in this data model.

**Related:** REQ-FEAT-MANAGERECIPES, REQ-FEAT-MANAGECATEGORIES

### ARCH-004 · approved · source: architecture:endpoints

Only generic auth endpoints are specified; no recipe, category, search/filter, or photo-upload endpoints are documented.

POST /auth/login - authenticate and return an opaque session token in the response body. POST /auth/logout - revoke the current session token. GET /me - return the authenticated user's profile. No endpoints exist here for recipe CRUD, publish/unpublish, category CRUD, keyword search, difficulty/time filtering, or S3 photo upload/removal, all of which are required by the approved requirements and planning epics.

**Related:** REQ-FEAT-ADMINSIGNIN

### ARCH-005 · approved · source: architecture:deployment-nodes

Baseline deployment nodes cover static frontend hosting, a containerized API, and managed PostgreSQL; S3 and CDN nodes are not listed.

Frontend Host: static SPA hosting, React build artifacts. API Service: container service, FastAPI on Uvicorn. Database: managed PostgreSQL. Note: requirements specify Amazon S3 for photo storage (REQ-SVC-001) and a global CDN for fast worldwide delivery (NFR-009), but neither an S3 storage node nor a CDN node is listed among the deployment nodes here.

**Related:** REQ-STACK-001, REQ-SVC-001

### ARCH-006 · approved · source: architecture:technology-decisions

Technology decisions align with the approved stack (React, FastAPI, PostgreSQL, AWS) even though the architecture document calls itself a generic default-reference baseline.

Frontend: React (alternatives considered: Vue, Svelte) - default reference frontend serving the SPA and sending Authorization Bearer tokens. Backend: FastAPI (alternatives: Django REST Framework, Express) - default reference backend providing the HTTP API and session management. Database: PostgreSQL (alternatives: MySQL, SQLite) - default reference database for relational data and sessions. Cloud: AWS (alternatives: GCP, Azure) - default reference cloud for hosting API, database and static frontend. These choices match the stack the product owner approved in requirements (REQ-STACK-001), though the architecture input frames them as defaults chosen in the absence of requirements rather than as decisions made against the actual approved requirements.

**Related:** REQ-STACK-001
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Web Frontend | React | Single-page application served to the browser; renders UI and calls the API with a Bearer token. | api |
| api | API Service | FastAPI | HTTP API handling authentication, business logic, and data access. | db |
| db | Database | PostgreSQL | Persistent storage for users and application data. | — |

```mermaid
graph TD
  c_web["Web Frontend"]
  c_api["API Service"]
  c_db["Database"]
  c_web --> c_api
  c_api --> c_db
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### User Sign-in

User submits credentials; the API verifies them, creates a server-side session, and returns an opaque token in the response body that the frontend stores and sends as Authorization: Bearer on subsequent calls.

- **Components:** web, api, db
- **Modules:** auth, sessions, users
- **Key functions:** login(email, password), create_session(user_id), verify_token(token)

```mermaid
sequenceDiagram
  participant Web
  participant API
  participant DB
  Web->>API: POST /auth/login with credentials
  API->>DB: fetch user and verify password hash
  DB-->>API: user record
  API->>DB: create session with opaque token
  API-->>Web: 200 with token in body
  Web->>API: GET /me with Authorization Bearer token
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Frontend Host | Static SPA hosting | React build artifacts | CDN/static | dev |
| API Service | Container service | FastAPI on Uvicorn | horizontal | dev |
| Database | Managed PostgreSQL | PostgreSQL | vertical | dev |

| Source | Target | Protocol |
|---|---|---|
| Frontend Host | API Service | HTTPS |
| API Service | Database | TCP/TLS |

```mermaid
graph LR
  n_Frontend_Host["Frontend Host<br/>Static SPA hosting"]
  n_API_Service["API Service<br/>Container service"]
  n_Database["Database<br/>Managed PostgreSQL"]
  n_Frontend_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TCP/TLS"| n_Database
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
