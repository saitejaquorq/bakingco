# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW-001 · approved · source: architecture:summary

bakingCo is a lightweight public recipe site with a separate protected admin area, built as a React SPA over a FastAPI API, scoped to the approved capabilities only (no comments/ratings).

Anonymous visitors read published recipes, browse by category, run keyword search (PostgreSQL full-text) and filter by difficulty/time, with print-friendly and copy-link/social-share views. The React 19 SPA (own origin) talks to the FastAPI 0.115 API (own origin) over HTTPS using opaque Bearer session tokens for the admin. Recipes/categories live in PostgreSQL 16; admin-uploaded photos are stored in Amazon S3 and served via CloudFront CDN worldwide. Hosted entirely on AWS.

**Related:** REQ-TECH-001, REQ-SVC-001

### ARCH-COMP-001 · approved · source: architecture:component:frontend

Public & Admin Web App: a responsive React 19 SPA serving both the public reading experience and the admin editing area.

Serves public recipe reading (pages, category browsing, search, filters, print-friendly view, copy-link/social share) and a separate form-driven admin editing area. Stores the admin session token and sends it as Authorization: Bearer on API calls.

**Related:** REQ-FEAT-PLATFORM-001, REQ-FEAT-VIEWING-001

### ARCH-COMP-002 · approved · source: architecture:component:backend

Recipe API: a FastAPI 0.115 service exposing public read/search/filter endpoints over published recipes, plus authenticated admin endpoints.

Public endpoints cover published-recipe read/search/filter. Admin endpoints (authenticated) cover recipe CRUD, publish/unpublish, category management, photo upload/remove, admin sign-in and server-side session management.

**Related:** REQ-FEAT-RECIPEMGMT-001, REQ-FEAT-ADMINAUTH-001, REQ-FEAT-CATEGORYMGMT-001

### ARCH-COMP-003 · approved · source: architecture:component:database

Recipe Database: PostgreSQL 16 storing all structured data and providing native full-text search and filtering.

Stores recipes, ingredients, steps, categories, photo references, the single admin account, and admin session tokens; provides native full-text keyword search and difficulty/time/category filtering.

**Related:** REQ-TECH-001

### ARCH-COMP-004 · approved · source: architecture:component:s3

Photo Object Storage: Amazon S3 durably stores admin-uploaded recipe images, fronted by the CDN.

Durably stores admin-uploaded recipe image files and serves them to visitors; originals referenced by the API and fronted by the CDN.

**Related:** REQ-SVC-001, NFR-010

### ARCH-COMP-005 · approved · source: architecture:component:cdn

Content Delivery Network: Amazon CloudFront caches recipe photos and static SPA assets close to visitors worldwide.

Global CDN caching recipe photos and static SPA assets close to visitors for fast page loads worldwide.

**Related:** NFR-009

### ARCH-CP-001 · approved · source: architecture:critical-path:view-recipe

Viewing a published recipe: API returns full details only for published recipes; photos served via CDN from S3; unpublished/missing recipes return 404.

Anonymous visitor opens a recipe page; the API returns full details only for published recipes, and photos are served via the CDN from S3. Unpublished or missing recipes return 404.

**Related:** REQ-FEAT-VIEWING-001

### ARCH-CP-002 · approved · source: architecture:critical-path:keyword-search

Keyword search over published recipes uses PostgreSQL full-text search restricted to published records.

Visitor runs a keyword search; the API performs PostgreSQL full-text search across title and description restricted to published recipes, returning matches or a clear empty result.

**Related:** REQ-FEAT-FINDING-001

### ARCH-CP-003 · approved · source: architecture:critical-path:admin-signin

Admin sign-in verifies hashed credentials and issues an opaque, server-stored session token.

Administrator submits email and password; the API verifies against the hashed credential, issues an opaque session token stored server-side, and returns it in the body for the SPA to store.

**Related:** REQ-FEAT-ADMINAUTH-001, NFR-001, NFR-002

### ARCH-CP-004 · approved · source: architecture:critical-path:create-recipe-upload

Creating a recipe with photo upload validates the bearer token, rejects non-images, and saves as unpublished.

Signed-in admin creates a recipe and uploads one or more images; the API validates the bearer token, rejects non-image files, stores valid images in S3, and saves the recipe as unpublished with photo references.

**Related:** REQ-FEAT-RECIPEMGMT-001, NFR-007

### ARCH-DATA-001 · approved · source: architecture:entities

Data model covers admin accounts/sessions, categories, recipes and their ingredients/steps/photos.

admin_user: id, email, password_hash, created_at. admin_session: id, admin_user_id, token_hash, expires_at, revoked_at, created_at. category: id, name, slug, created_at. recipe: id, title, slug, short_description, category_id, difficulty, prep_time_minutes, cook_time_minutes, servings, is_published, search_vector, created_at, updated_at. recipe_ingredient: id, recipe_id, position, text. recipe_step: id, recipe_id, position, instruction. recipe_photo: id, recipe_id, s3_key, content_type, position, created_at.

**Related:** REQ-FEAT-RECIPEMGMT-001, REQ-FEAT-CATEGORYMGMT-001, REQ-FEAT-ADMINAUTH-001

### ARCH-API-001 · approved · source: architecture:endpoints

Public endpoints cover recipe/category reading, search and filters; admin endpoints cover auth, recipe/category CRUD, publish state and photos.

Public: GET /recipes (list/search with q, category, difficulty, max time filters), GET /recipes/{id}, GET /categories. Auth: POST /auth/login, POST /auth/logout. Admin recipes: GET /admin/recipes, POST /admin/recipes, GET /admin/recipes/{id}, PUT /admin/recipes/{id}, DELETE /admin/recipes/{id}, POST /admin/recipes/{id}/publish, POST /admin/recipes/{id}/unpublish. Admin photos: POST /admin/recipes/{id}/photos, DELETE /admin/recipes/{id}/photos/{photo_id}. Admin categories: POST /admin/categories, PUT /admin/categories/{id}, DELETE /admin/categories/{id} (requires confirm flag when recipes assigned).

**Related:** REQ-FEAT-VIEWING-001, REQ-FEAT-FINDING-001, REQ-FEAT-RECIPEMGMT-001, REQ-FEAT-CATEGORYMGMT-001, REQ-FEAT-ADMINAUTH-001

### ARCH-DEPLOY-NODES-001 · approved · source: architecture:deployment-nodes

Deployment topology: static SPA on S3/CloudFront, FastAPI container, RDS PostgreSQL, S3 photo bucket, CloudFront CDN.

Web App (SPA): S3 static hosting + CloudFront, static React 19 build. Recipe API: FastAPI container, Python 3.12 / Uvicorn, FastAPI 0.115. Recipe Database: Amazon RDS for PostgreSQL 16. Photo Storage: Amazon S3 bucket. CDN: Amazon CloudFront global edge network.

**Related:** REQ-TECH-001

### ARCH-TECHDEC-001 · approved · source: architecture:technology-decision:frontend

React 19 chosen over Vue 3 / SvelteKit for a single responsive SPA covering public reading and admin forms.

Builds both the polished public reading experience (recipe pages, category browsing, search, filters, print-friendly view) and the admin form screens as a single responsive SPA served from its own origin; reads API base URL from VITE_API_BASE_URL and stores the admin Bearer token.

**Related:** REQ-TECH-001

### ARCH-TECHDEC-002 · approved · source: architecture:technology-decision:backend

FastAPI 0.115 chosen over Flask / Express as a lean fit for this small API's read/search/filter and admin CRUD needs.

Lean fit for public read/search/filter endpoints over published recipes and authenticated admin CRUD, publish/unpublish, photo upload and category management, with Pydantic validation covering required-field checks.

**Related:** REQ-TECH-001

### ARCH-TECHDEC-003 · approved · source: architecture:technology-decision:database

PostgreSQL 16 chosen over MySQL / SQLite for native full-text search plus clean structured recipe tables.

Recipes are structured records that map cleanly to tables; PostgreSQL 16 native full-text search (tsvector + GIN index) covers keyword search while plain columns cover category, difficulty and time filtering - no separate search service required.

**Related:** REQ-TECH-001

### ARCH-TECHDEC-004 · approved · source: architecture:technology-decision:cloud

AWS chosen over Google Cloud / Azure to host app, database and photo storage together with a global CDN.

AWS hosts the app, RDS PostgreSQL and S3 photo storage in one place, with CloudFront as the global CDN keeping recipe pages and images fast worldwide at low cost for a modest audience.

**Related:** REQ-TECH-001, REQ-SVC-001
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| frontend | Public & Admin Web App | React 19 | Responsive React SPA serving public recipe reading (pages, category browsing, search, filters, print-friendly view, copy-link/social share) and a separate form-driven admin editing area; stores the admin session token and sends it as Authorization: Bearer on API calls. | backend, cdn |
| backend | Recipe API | FastAPI 0.115 | FastAPI service exposing public read/search/filter endpoints over published recipes only, and authenticated admin endpoints for recipe CRUD, publish/unpublish, category management, photo upload/remove, admin sign-in and server-side session management. | database, s3 |
| database | Recipe Database | PostgreSQL 16 | Stores recipes, ingredients, steps, categories, photo references, the single admin account, and admin session tokens; provides native full-text keyword search and difficulty/time/category filtering. | — |
| s3 | Photo Object Storage | Amazon S3 | Durably stores admin-uploaded recipe image files and serves them to visitors; originals referenced by the API and fronted by the CDN. | — |
| cdn | Content Delivery Network | Amazon CloudFront | Global CDN that caches recipe photos (and static SPA assets) close to visitors for fast page loads worldwide. | s3 |

```mermaid
graph TD
  c_frontend["Public & Admin Web App"]
  c_backend["Recipe API"]
  c_database["Recipe Database"]
  c_s3["Photo Object Storage"]
  c_cdn["Content Delivery Network"]
  c_frontend --> c_backend
  c_frontend --> c_cdn
  c_backend --> c_database
  c_backend --> c_s3
  c_cdn --> c_s3
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### View a published recipe

Anonymous visitor opens a recipe page; the API returns full details only for published recipes, and photos are served via the CDN from S3. Unpublished or missing recipes return 404.

- **Components:** frontend, backend, database, cdn, s3
- **Modules:** recipes_public, repositories.recipe_repo, schemas.recipe
- **Key functions:** get_public_recipe(slug_or_id), recipe_repo.find_published(id), serialize_recipe(recipe)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  participant C as CloudFront
  V->>F: Open recipe URL
  F->>A: GET /recipes/{id}
  A->>D: find published recipe by id
  D-->>A: recipe or none
  alt published found
    A-->>F: 200 recipe details with photo URLs
    F->>C: GET photo objects
    C-->>F: images
    F-->>V: Render full recipe
  else unpublished or missing
    A-->>F: 404 not available
    F-->>V: Show not-found message
  end
```

### Keyword search over published recipes

Visitor runs a keyword search; the API performs PostgreSQL full-text search across title and description restricted to published recipes, returning matches or a clear empty result.

- **Components:** frontend, backend, database
- **Modules:** search_public, repositories.recipe_repo
- **Key functions:** search_recipes(q, difficulty, max_time, category), recipe_repo.full_text_search(query, filters)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  V->>F: Enter keyword and filters
  F->>A: GET /recipes?q=...&difficulty=...&max_time=...
  A->>D: full-text match on published rows with filters
  D-->>A: matching rows
  alt matches exist
    A-->>F: 200 list of recipes
    F-->>V: Show results
  else none
    A-->>F: 200 empty list
    F-->>V: Show no-results message
  end
```

### Admin sign-in and session issue

Administrator submits email and password; the API verifies against the hashed credential, issues an opaque session token stored server-side, and returns it in the body for the SPA to store.

- **Components:** frontend, backend, database
- **Modules:** auth, security.password, repositories.session_repo
- **Key functions:** login(email, password), verify_password(raw, hash), session_repo.create(admin_id)

```mermaid
sequenceDiagram
  participant Adm as Admin
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  Adm->>F: Submit email and password
  F->>A: POST /auth/login
  A->>D: load admin by email
  D-->>A: admin with password hash
  alt credentials valid
    A->>D: store new session token
    A-->>F: 200 token in body
    F-->>Adm: Enter admin area
  else invalid
    A-->>F: 401 generic error
    F-->>Adm: Show non-revealing error
  end
```

### Create recipe with photo upload

Signed-in admin creates a recipe and uploads one or more images; the API validates the bearer token, rejects non-image files, stores valid images in S3, and saves the recipe as unpublished with photo references.

- **Components:** frontend, backend, database, s3
- **Modules:** recipes_admin, photos, security.auth_dep, storage.s3_client
- **Key functions:** require_admin(token), create_recipe(payload), upload_photo(recipe_id, file), s3_client.put_object(key, bytes)

```mermaid
sequenceDiagram
  participant Adm as Admin
  participant F as React SPA
  participant A as FastAPI
  participant S as S3
  participant D as PostgreSQL
  Adm->>F: Fill form and choose images
  F->>A: POST /admin/recipes with Bearer token
  A->>A: validate token and required fields
  A->>D: insert recipe as unpublished
  F->>A: POST /admin/recipes/{id}/photos
  A->>A: validate file is supported image
  alt valid image
    A->>S: put object
    S-->>A: stored key
    A->>D: save photo reference
    A-->>F: 201 recipe with photos
  else invalid file
    A-->>F: 400 unsupported image
  end
  F-->>Adm: Show saved recipe
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web App (SPA) | S3 static hosting + CloudFront | Static React 19 build | CDN edge caching | dev |
| Recipe API | FastAPI container | Python 3.12 / Uvicorn, FastAPI 0.115 | Single small instance for dev | dev |
| Recipe Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | Single instance for dev | dev |
| Photo Storage | Amazon S3 | S3 bucket | Managed, durable object storage | dev |
| CDN | Amazon CloudFront | Global edge network | Auto edge scaling | dev |

| Source | Target | Protocol |
|---|---|---|
| Web App (SPA) | CDN | HTTPS |
| CDN | Photo Storage | HTTPS |
| Web App (SPA) | Recipe API | HTTPS |
| Recipe API | Recipe Database | TCP/TLS (PostgreSQL) |
| Recipe API | Photo Storage | HTTPS |

```mermaid
graph LR
  n_Web_App__SPA_["Web App (SPA)<br/>S3 static hosting + CloudFront"]
  n_Recipe_API["Recipe API<br/>FastAPI container"]
  n_Recipe_Database["Recipe Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Storage["Photo Storage<br/>Amazon S3"]
  n_CDN["CDN<br/>Amazon CloudFront"]
  n_Web_App__SPA_ -->|"HTTPS"| n_CDN
  n_CDN -->|"HTTPS"| n_Photo_Storage
  n_Web_App__SPA_ -->|"HTTPS"| n_Recipe_API
  n_Recipe_API -->|"TCP/TLS (PostgreSQL)"| n_Recipe_Database
  n_Recipe_API -->|"HTTPS"| n_Photo_Storage
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
