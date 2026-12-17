# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:summary

bakingCo is a lightweight, publicly readable recipe site on React/FastAPI/PostgreSQL/AWS, with S3 photo storage and CloudFront CDN.

Version 1, approved. Anonymous visitors browse, search (PostgreSQL full-text search), filter, read, print and share published recipes with no account. A single administrator signs in via email/password, receiving an opaque server-side session token sent as a Bearer token on admin calls. The admin performs CRUD on recipes/categories, publishes/unpublishes, and uploads photos stored durably in S3 and served via CloudFront. Comments and ratings are explicitly out of scope.

**Related:** REQ-TECHSTACK, REQ-SERVICES

### ARCH-COMP-WEB-FRONTEND · approved · source: architecture:component:web_frontend

Public & Admin Web Frontend: React 19 SPA serving both the public reading experience and the protected admin editing area.

Serves recipe pages, category browse, keyword search, difficulty/time filters, print-friendly view, copy-link and social share, plus the separate admin area. Reads API base URL from VITE_API_BASE_URL and stores the admin session token.

**Related:** REQ-FEAT-VIEWING, REQ-FEAT-FINDING, REQ-FEAT-PRINTSHARE, REQ-FEAT-MANAGERECIPES

### ARCH-COMP-API-BACKEND · approved · source: architecture:component:api_backend

Recipe API Backend: FastAPI 0.115 service exposing public read endpoints and protected admin endpoints.

Public endpoints for published recipes, search, categories and filters; protected admin endpoints for authentication, recipe/category CRUD, publish/unpublish and photo upload management. Enforces that only published recipes are exposed publicly and admin actions require a valid session token.

**Related:** REQ-FEAT-ADMINSIGNIN, REQ-FEAT-MANAGERECIPES, REQ-FEAT-MANAGECATEGORIES

### ARCH-COMP-DATABASE · approved · source: architecture:component:database

PostgreSQL 16 database storing recipes, categories, photo references, the single admin account and sessions.

Stores recipes, ingredients, steps, categories, photo references, the hashed admin account and server-side sessions. Provides native category/difficulty/time filtering and built-in full-text keyword search over recipe titles and descriptions.

**Related:** REQ-TECHSTACK

### ARCH-COMP-OBJECT-STORE · approved · source: architecture:component:object_store

Amazon S3 durably stores admin-uploaded recipe photos; the database holds only object keys/URLs.

Recipe Photo Storage (Amazon S3) durably stores admin-uploaded recipe image files and serves them to visitors, keeping large files out of the database.

**Related:** REQ-SERVICES, NFR-010

### ARCH-COMP-CDN · approved · source: architecture:component:cdn

Amazon CloudFront serves SPA static assets and caches recipe photos at the edge for fast worldwide loading.

Global CDN (Amazon CloudFront) serves the SPA static assets and caches recipe photos from S3 at edge locations so published recipe pages and images load quickly for visitors worldwide, satisfying NFR-009.

**Related:** NFR-009

### ARCH-PATH-VIEW-RECIPE · approved · source: architecture:critical_path:view_recipe

Critical path: viewing a published recipe page, with photos served via CloudFront and a not-available response if unpublished.

An anonymous visitor opens a recipe URL; the SPA requests the recipe by slug/id; the API returns full details only if published, otherwise a 404-style not-available response. Photos are loaded from S3 via CloudFront.

**Related:** REQ-FEAT-VIEWING

### ARCH-PATH-ADMIN-SIGNIN · approved · source: architecture:critical_path:admin_signin

Critical path: admin sign-in creates a server-side session with an opaque token used as a Bearer token on subsequent calls.

The administrator submits email and password; the API verifies against the hashed credential, creates a server-side session with an opaque token, and returns the token in the response body. The SPA stores it and sends it as a Bearer token on subsequent admin calls.

**Related:** REQ-FEAT-ADMINSIGNIN, NFR-001, NFR-002, NFR-003, NFR-004

### ARCH-PATH-CREATE-RECIPE-PHOTO · approved · source: architecture:critical_path:create_recipe_with_photo

Critical path: a signed-in admin creates a recipe and uploads photos, stored in S3, saved unpublished by default.

A signed-in admin creates a recipe and uploads image files; the API validates the session token, validates file types, stores images in S3, persists the recipe with photo references, and keeps it unpublished until explicitly published.

**Related:** REQ-FEAT-MANAGERECIPES, NFR-007

### ARCH-PATH-KEYWORD-SEARCH · approved · source: architecture:critical_path:keyword_search

Critical path: keyword search runs PostgreSQL full-text search over published recipes only.

A visitor enters a keyword; the API runs PostgreSQL full-text search over titles and descriptions of published recipes only and returns matching results or a clear no-results response.

**Related:** REQ-FEAT-FINDING, NFR-005

### ARCH-ENTITIES · approved · source: architecture:entities

Data model: admin_user, session, category, recipe, recipe_ingredient, recipe_step, recipe_photo.

admin_user(id, email, password_hash, created_at); session(token, admin_user_id, created_at, expires_at, revoked_at); category(id, name, slug, created_at); recipe(id, title, slug, short_description, category_id, difficulty, prep_time_minutes, cook_time_minutes, servings, is_published, search_vector, created_at, updated_at); recipe_ingredient(id, recipe_id, position, text); recipe_step(id, recipe_id, position, instruction); recipe_photo(id, recipe_id, s3_key, position, content_type, created_at).

**Related:** REQ-FEAT-MANAGERECIPES, REQ-FEAT-MANAGECATEGORIES, REQ-FEAT-ADMINSIGNIN

### ARCH-ENDPOINTS · approved · source: architecture:endpoints

API surface: public read endpoints for recipes/categories/search, and protected admin endpoints for auth, CRUD, publish and photo management.

POST /auth/login - authenticate admin, return session token. POST /auth/logout - revoke session. GET /recipes - list published recipes with q/category/difficulty/time filters. GET /recipes/{slug} - get published recipe detail, 404 if unpublished/missing. GET /categories - list categories. GET /admin/recipes - list all recipes for admin. POST /admin/recipes - create recipe, saved unpublished, validates required fields. PUT /admin/recipes/{id} - edit recipe. DELETE /admin/recipes/{id} - delete recipe after confirmation. POST /admin/recipes/{id}/publish - publish/unpublish. POST /admin/recipes/{id}/photos - upload photos to S3, rejects unsupported types. DELETE /admin/recipes/{id}/photos/{photo_id} - remove a photo. POST /admin/categories - create category. PUT /admin/categories/{id} - rename category. DELETE /admin/categories/{id} - delete category, reports affected recipe count.

**Related:** REQ-FEAT-VIEWING, REQ-FEAT-FINDING, REQ-FEAT-ADMINSIGNIN, REQ-FEAT-MANAGERECIPES, REQ-FEAT-MANAGECATEGORIES

### ARCH-DEPLOY-NODES · approved · source: architecture:deployment_nodes

Deployment topology: static SPA hosting via S3+CloudFront, API on AWS container/app runtime, RDS PostgreSQL, S3 photo storage, CloudFront CDN.

SPA Static Hosting (Amazon S3 + CloudFront, React 19 static build). API Service (AWS container/app runtime, FastAPI 0.115 on Python 3.12/Uvicorn). Database (Amazon RDS for PostgreSQL 16). Photo Storage (Amazon S3 bucket). CDN (Amazon CloudFront, global edge network).

**Related:** REQ-TECHSTACK, REQ-SERVICES

### ARCH-TECH-DECISIONS · approved · source: architecture:technology_decisions

Technology decisions with alternatives considered: React 19, FastAPI 0.115, PostgreSQL 16, AWS.

Frontend: React 19 (alternatives considered: Vue, Svelte) - single SPA for both public reading experience and admin editing, built with Vite, served as static assets through CloudFront. Backend: FastAPI 0.115 (alternatives: Flask, Django REST Framework) - lean fit for modest API with typed validation. Database: PostgreSQL 16 (alternatives: MySQL, SQLite) - structured records plus native full-text search (tsvector + GIN), no separate search service needed. Cloud: AWS (alternatives: Google Cloud, Azure) - one home for app, RDS PostgreSQL, S3 images, and CloudFront CDN, low cost at small traffic.

**Related:** REQ-TECHSTACK
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_frontend | Public & Admin Web Frontend | React 19 | React SPA serving the public reading experience (recipe pages, category browse, keyword search, difficulty/time filters, print-friendly view, copy-link and social share) and the separate protected admin editing area. Reads the API base URL from VITE_API_BASE_URL and stores the admin session token. | api_backend |
| api_backend | Recipe API Backend | FastAPI 0.115 | FastAPI service exposing public read endpoints for published recipes, search, categories and filters, plus protected admin endpoints for authentication, recipe/category CRUD, publish/unpublish and photo upload management. Enforces that only published recipes are exposed publicly and that admin actions require a valid session token. | database, object_store |
| database | PostgreSQL Database | PostgreSQL 16 | Stores recipes, ingredients, steps, categories, photo references, the single admin account (hashed password) and server-side sessions. Provides native category/difficulty/time filtering and built-in full-text keyword search over recipe titles and descriptions. | — |
| object_store | Recipe Photo Storage | Amazon S3 | Durably stores admin-uploaded recipe image files and serves them to visitors. The database holds only object keys/URLs, keeping large files out of the database. | — |
| cdn | Global CDN | Amazon CloudFront | Serves the SPA static assets and caches recipe photos from S3 at edge locations so published recipe pages and images load quickly for visitors worldwide (NFR-009). | object_store, web_frontend |

```mermaid
graph TD
  c_web_frontend["Public & Admin Web Frontend"]
  c_api_backend["Recipe API Backend"]
  c_database["PostgreSQL Database"]
  c_object_store["Recipe Photo Storage"]
  c_cdn["Global CDN"]
  c_web_frontend --> c_api_backend
  c_api_backend --> c_database
  c_api_backend --> c_object_store
  c_cdn --> c_object_store
  c_cdn --> c_web_frontend
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### View a published recipe page

An anonymous visitor opens a recipe URL; the SPA requests the recipe by slug/id; the API returns full details only if the recipe is published, otherwise a 404-style not-available response. Photos are loaded from S3 via CloudFront.

- **Components:** web_frontend, api_backend, database, object_store, cdn
- **Modules:** recipes_router, recipe_repository, photo_url_builder
- **Key functions:** get_public_recipe(slug), fetch_published_recipe(db, slug), build_photo_urls(recipe_photos)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  participant C as CloudFront/S3
  V->>F: Open recipe URL
  F->>A: GET /recipes/{slug}
  A->>D: Select recipe where published is true
  D-->>A: Recipe or none
  alt Published recipe found
    A-->>F: 200 recipe details with photo keys
    F->>C: GET photo objects
    C-->>F: Image bytes
    F-->>V: Full recipe page
  else Not published or missing
    A-->>F: 404 not available
    F-->>V: Not-found message
  end
```

### Admin sign-in with session token

The administrator submits email and password; the API verifies against the hashed credential, creates a server-side session with an opaque token, and returns the token in the response body. The SPA stores it and sends it as a Bearer token on subsequent admin calls.

- **Components:** web_frontend, api_backend, database
- **Modules:** auth_router, password_hasher, session_store
- **Key functions:** login(email, password), verify_password(plain, hashed), create_session(admin_id), revoke_session(token)

```mermaid
sequenceDiagram
  participant Ad as Admin
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  Ad->>F: Enter email and password
  F->>A: POST /auth/login
  A->>D: Load admin by email
  D-->>A: Admin record with hash
  alt Credentials valid
    A->>D: Insert session with opaque token
    A-->>F: 200 token in body
    F-->>Ad: Enter admin area
  else Invalid
    A-->>F: 401 generic error
    F-->>Ad: Sign-in failed, field not revealed
  end
```

### Create recipe with photo upload

A signed-in admin creates a recipe and uploads image files; the API validates the session token, validates file types, stores images in S3, persists the recipe with photo references, and keeps it unpublished until explicitly published.

- **Components:** web_frontend, api_backend, database, object_store
- **Modules:** admin_recipes_router, auth_dependency, image_validator, s3_client, recipe_repository
- **Key functions:** require_admin(token), validate_image(upload), upload_to_s3(file, key), create_recipe(db, payload), attach_photos(db, recipe_id, keys)

```mermaid
sequenceDiagram
  participant Ad as Admin
  participant F as React SPA
  participant A as FastAPI
  participant S as S3
  participant D as PostgreSQL
  Ad->>F: Fill recipe form and choose photos
  F->>A: POST /admin/recipes with Bearer token and files
  A->>A: Validate session and image types
  alt Valid image files
    A->>S: Put image objects
    S-->>A: Object keys
    A->>D: Insert recipe published false and photo rows
    D-->>A: Recipe id
    A-->>F: 201 created
    F-->>Ad: Recipe in admin list, hidden from public
  else Unsupported file
    A-->>F: 400 explanatory message
    F-->>Ad: Upload rejected
  end
```

### Keyword search over published recipes

A visitor enters a keyword; the API runs PostgreSQL full-text search over titles and descriptions of published recipes only and returns matching results or a clear no-results response.

- **Components:** web_frontend, api_backend, database
- **Modules:** search_router, recipe_search_repository
- **Key functions:** search_recipes(keyword, filters), full_text_query(db, keyword, difficulty, max_time)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant F as React SPA
  participant A as FastAPI
  participant D as PostgreSQL
  V->>F: Enter keyword and optional filters
  F->>A: GET /recipes?q=keyword&difficulty=&maxTime=
  A->>D: Full-text search where published is true
  D-->>A: Matching rows
  alt Matches found
    A-->>F: 200 result list
    F-->>V: List linking to recipe pages
  else No matches
    A-->>F: 200 empty list
    F-->>V: No results message
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | Amazon S3 + CloudFront | React 19 static build | CDN edge-cached, serverless | dev |
| API Service | AWS (container/app runtime) | FastAPI 0.115 on Python 3.12 (Uvicorn) | Single small instance for dev, horizontally scalable | dev |
| Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | Single instance, vertical scaling | dev |
| Photo Storage | Amazon S3 | S3 bucket | Managed, durable object storage | dev |
| CDN | Amazon CloudFront | Global edge network | Managed edge caching | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Static Hosting | API Service | HTTPS |
| API Service | Database | TCP/TLS (5432) |
| API Service | Photo Storage | HTTPS (S3 API) |
| CDN | Photo Storage | HTTPS |
| CDN | SPA Static Hosting | HTTPS |

```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>Amazon S3 + CloudFront"]
  n_API_Service["API Service<br/>AWS (container/app runtime)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Storage["Photo Storage<br/>Amazon S3"]
  n_CDN["CDN<br/>Amazon CloudFront"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TCP/TLS (5432)"| n_Database
  n_API_Service -->|"HTTPS (S3 API)"| n_Photo_Storage
  n_CDN -->|"HTTPS"| n_Photo_Storage
  n_CDN -->|"HTTPS"| n_SPA_Static_Hosting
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
