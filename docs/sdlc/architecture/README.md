# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

bakingCo is approved as a lightweight public recipe site with a single admin, built on React 19 + FastAPI 0.115 + PostgreSQL 16 on AWS (S3 + CloudFront).

Approved v1 architecture. Anonymous visitors read published recipes, search by keyword, browse by category, filter by difficulty/time, print, and share links. A single admin authenticates to create/edit/delete/publish/unpublish recipes, upload photos to S3, and manage categories. Stack is fixed exactly as: React 19 SPA on its own origin, FastAPI 0.115 API on a separate origin with opaque Bearer server-side sessions, PostgreSQL 16 for records and native full-text search, AWS (S3 + CloudFront) for photo hosting/delivery.

### ARCH-002 · approved · source: architecture:components.web_spa

React 19 SPA serves both the public reading experience and the protected admin editing area from its own origin.

Public side: recipe pages, category browsing, keyword search, difficulty/time filters, print-friendly view, copy-link and social share. Admin side: protected editing area. Reads API base URL from VITE_API_BASE_URL env var and sends Authorization: Bearer <token> on admin calls.

### ARCH-003 · approved · source: architecture:components.api

FastAPI 0.115 backend serves published recipes and search/filter queries publicly, and provides authenticated admin CRUD for recipes, photos and categories.

Authenticates the single admin via opaque server-side session tokens. Public endpoints: list/search/filter published recipes, get single recipe, list categories. Admin endpoints: login/logout, full recipe CRUD, publish/unpublish, photo upload/removal to S3, category CRUD.

### ARCH-004 · approved · source: architecture:components.db

PostgreSQL 16 stores all structured data -- recipes, categories, photo references, admin account, and sessions -- and powers native full-text search and filtering.

Provides keyword search via full-text search vector on recipes, and category/difficulty/time filtering. Admin password is stored hashed; session tokens are stored hashed (token_hash), not in plaintext.

### ARCH-005 · approved · source: architecture:components.photo_storage

Amazon S3 durably stores admin-uploaded recipe image files, keeping large binaries out of the database.

Admin-uploaded images are stored in S3; the database holds only references (s3_key, content_type, position) via the recipe_photos entity.

### ARCH-006 · approved · source: architecture:components.cdn

Amazon CloudFront caches and serves recipe photos from S3 for fast global delivery to visitors.

Sits in front of the S3 photo bucket as a CDN distribution to speed up photo loading worldwide on recipe pages.

### ARCH-007 · approved · source: architecture:critical_paths.view_recipe

Viewing a published recipe page returns full details only if published; unpublished/missing recipes return not-found.

Anonymous visitor opens a recipe by slug. API returns full details only for published recipes, otherwise a not-found response. Photos are served via CloudFront over S3, not directly from the API/DB.

### ARCH-008 · approved · source: architecture:critical_paths.keyword_search

Keyword search with optional difficulty/time filters matches only published recipes using PostgreSQL full-text search.

Visitor searches by keyword and optionally filters by difficulty and time. Only published recipes are matched. A clear empty result is returned when nothing matches.

### ARCH-009 · approved · source: architecture:critical_paths.admin_login

The single admin signs in with email/password; on success an opaque session token is created, stored hashed server-side, and returned in the response body.

The SPA stores the returned opaque token and sends it as a Bearer token on subsequent admin calls. Session tokens are stored as token_hash in the sessions table, with expires_at and revoked_at for lifecycle management.

### ARCH-010 · approved · source: architecture:critical_paths.create_recipe_upload_photos

A signed-in admin creates a recipe (hidden until published) and can then upload one or more photos, which are validated and stored in S3.

API validates image file type on upload, stores files in S3, and records references (recipe_photos); unsupported file types are rejected. New recipes are saved unpublished by default and only appear publicly after an explicit publish action.

### ARCH-011 · approved · source: architecture:entities

Five core entities model the domain: admin_users, sessions, categories, recipes, and recipe_photos.

admin_users(id, email, password_hash, created_at); sessions(id, admin_user_id, token_hash, created_at, expires_at, revoked_at); categories(id, name, slug, created_at); recipes(id, title, slug, description, ingredients, steps, category_id, difficulty, prep_time_minutes, cook_time_minutes, servings, search_vector, is_published, published_at, created_at, updated_at); recipe_photos(id, recipe_id, s3_key, content_type, position, created_at). Passwords and session tokens are stored hashed, never in plaintext.

### ARCH-012 · approved · source: architecture:endpoints

Seventeen REST endpoints split between public read/search endpoints and admin-authenticated CRUD for recipes, photos, and categories.

Public: GET /recipes (search/filter by q, category, difficulty, max time), GET /recipes/{slug}, GET /categories. Admin (Bearer-authenticated): POST /admin/login, POST /admin/logout, GET /admin/recipes, POST /admin/recipes, GET /admin/recipes/{id}, PUT /admin/recipes/{id}, DELETE /admin/recipes/{id}, POST /admin/recipes/{id}/publish, POST /admin/recipes/{id}/unpublish, POST /admin/recipes/{id}/photos (rejects unsupported file types), DELETE /admin/photos/{photo_id}, POST /admin/categories, PUT /admin/categories/{id}, DELETE /admin/categories/{id} (requires confirm flag when recipes are assigned to the category).

### ARCH-013 · approved · source: architecture:deployment_nodes

Deployment topology is fully AWS-based: static SPA on S3+CloudFront, API on App Runner, database on RDS PostgreSQL, and a separate S3+CloudFront pairing for photo delivery.

Nodes: Web SPA Origin (S3 static website + CloudFront, React 19 static build); API Service (AWS App Runner, FastAPI 0.115 on Python container); Database (Amazon RDS for PostgreSQL 16); Photo Bucket (Amazon S3 object storage); Photo CDN (Amazon CloudFront distribution over the photo S3 bucket). Web SPA and API are on separate origins per the approved stack.

### ARCH-014 · approved · source: architecture:technology_decisions

Four technology decisions were approved: React 19, FastAPI 0.115, PostgreSQL 16, and AWS, each with alternatives considered.

Frontend: React 19 (alternatives considered: Vue, Svelte) -- builds public reading pages and admin forms, holds the Bearer session token. Backend: FastAPI 0.115 (alternatives: Django REST Framework, Flask) -- lean fit for recipe serving, search/filter, single-admin CRUD, S3 uploads, opaque session auth. Database: PostgreSQL 16 (alternatives: MySQL, SQLite) -- native full-text search and filtering cover discovery without a separate search service; JSONB holds ordered ingredients/steps. Cloud: AWS (alternatives: Google Cloud, Azure) -- single home for API, RDS, S3 and CloudFront, keeping global delivery fast and cost low at small traffic.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_spa | React Web SPA | React 19 | Responsive single-page app serving the public reading experience (recipe pages, category browsing, keyword search, difficulty/time filters, print-friendly view, copy-link and social share) and the protected admin editing area; reads API base URL from VITE_API_BASE_URL and sends Authorization: Bearer on admin calls. | api |
| api | FastAPI Backend | FastAPI 0.115 | Serves published recipes, runs keyword search and difficulty/time filters, authenticates the single admin with opaque server-side session tokens, and provides admin CRUD for recipes, photos and categories including publish/unpublish and S3 photo upload/removal. | db, photo_storage |
| db | PostgreSQL Database | PostgreSQL 16 | Stores recipes, categories, photo references, the admin account (hashed password) and session tokens; provides native full-text keyword search and category/difficulty/time filtering. | — |
| photo_storage | Recipe Photo Storage | Amazon S3 | Durably stores admin-uploaded recipe image files and serves them to visitors; large binaries are kept out of the database. | — |
| cdn | Photo CDN | Amazon CloudFront | Global content delivery network that caches and serves recipe photos from S3 quickly to visitors worldwide. | photo_storage |

```mermaid
graph TD
  c_web_spa["React Web SPA"]
  c_api["FastAPI Backend"]
  c_db["PostgreSQL Database"]
  c_photo_storage["Recipe Photo Storage"]
  c_cdn["Photo CDN"]
  c_web_spa --> c_api
  c_api --> c_db
  c_api --> c_photo_storage
  c_cdn --> c_photo_storage
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### View a published recipe page

Anonymous visitor opens a recipe by slug; the API returns full details only for published recipes and a not-found response otherwise. Photos are served via the CDN over S3.

- **Components:** web_spa, api, db, cdn, photo_storage
- **Modules:** recipes_router, recipe_service, recipe_repository, photo_url_builder
- **Key functions:** get_recipe_by_slug(slug), serialize_public_recipe(recipe), build_photo_urls(recipe_id)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant S as Web SPA
  participant A as API
  participant D as PostgreSQL
  participant C as CDN
  V->>S: Open /recipes/{slug}
  S->>A: GET /recipes/{slug}
  A->>D: Select published recipe by slug
  D-->>A: Recipe row or none
  alt Published recipe found
    A-->>S: 200 recipe with photo URLs
    S->>C: GET photo objects
    C-->>S: Image bytes
    S-->>V: Rendered recipe page
  else Unpublished or missing
    A-->>S: 404 not available
    S-->>V: Not-found view
  end
```

### Keyword search with filters

Visitor searches by keyword and optionally filters by difficulty and time; only published recipes are matched using PostgreSQL full-text search, returning a clear empty result when nothing matches.

- **Components:** web_spa, api, db
- **Modules:** recipes_router, search_service, recipe_repository
- **Key functions:** search_recipes(query, category, difficulty, max_total_time), apply_filters(stmt, filters)

```mermaid
sequenceDiagram
  participant V as Visitor
  participant S as Web SPA
  participant A as API
  participant D as PostgreSQL
  V->>S: Enter keyword and filters
  S->>A: GET /recipes?q=&difficulty=&max_time=
  A->>D: Full-text query on published recipes with filters
  D-->>A: Matching rows
  alt Matches found
    A-->>S: 200 list of recipes
    S-->>V: Results list
  else No matches
    A-->>S: 200 empty list
    S-->>V: No results message
  end
```

### Admin sign-in with opaque session token

Single admin submits email and password; on success an opaque session token is created, stored hashed, and returned in the body. The SPA stores it and sends it as Bearer on admin calls.

- **Components:** web_spa, api, db
- **Modules:** auth_router, auth_service, session_repository, admin_repository
- **Key functions:** login(email, password), verify_password(password, hash), create_session(admin_id), require_admin(token)

```mermaid
sequenceDiagram
  participant Adm as Admin
  participant S as Web SPA
  participant A as API
  participant D as PostgreSQL
  Adm->>S: Submit email and password
  S->>A: POST /admin/login
  A->>D: Load admin by email
  D-->>A: Admin row with password hash
  alt Credentials valid
    A->>D: Insert session with token hash and expiry
    A-->>S: 200 opaque token in body
    S-->>Adm: Admin area unlocked
  else Invalid
    A-->>S: 401 generic error
    S-->>Adm: Sign-in failed message
  end
```

### Create recipe and upload photos to S3

Signed-in admin creates a recipe (hidden until published) then uploads one or more images; the API validates image type, stores files in S3 and records references, rejecting unsupported files.

- **Components:** web_spa, api, db, photo_storage
- **Modules:** admin_recipes_router, recipe_service, photo_service, s3_client
- **Key functions:** create_recipe(payload), validate_image(file), upload_photo_to_s3(recipe_id, file), remove_photo(photo_id)

```mermaid
sequenceDiagram
  participant Adm as Admin
  participant S as Web SPA
  participant A as API
  participant D as PostgreSQL
  participant B as S3
  Adm->>S: Fill recipe form and choose photos
  S->>A: POST /admin/recipes (Bearer token)
  A->>D: Insert unpublished recipe
  D-->>A: Recipe id
  S->>A: POST /admin/recipes/{id}/photos
  A->>A: Validate image type
  alt Supported image
    A->>B: Put object
    B-->>A: Object key
    A->>D: Insert photo reference
    A-->>S: 201 recipe with photos
  else Unsupported file
    A-->>S: 400 explanatory error
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Origin | S3 static website + CloudFront | React 19 static build | CDN edge caching, serverless | dev |
| API Service | AWS App Runner | FastAPI 0.115 on Python container | 1 instance in dev, auto-scale on request volume | dev |
| Database | Amazon RDS for PostgreSQL | PostgreSQL 16 | single small instance in dev | dev |
| Photo Bucket | Amazon S3 | Object storage | managed, durable | dev |
| Photo CDN | Amazon CloudFront | CDN distribution over S3 | global edge locations | dev |

| Source | Target | Protocol |
|---|---|---|
| Web SPA Origin | API Service | HTTPS |
| Web SPA Origin | Photo CDN | HTTPS |
| API Service | Database | PostgreSQL/TLS |
| API Service | Photo Bucket | HTTPS |
| Photo CDN | Photo Bucket | HTTPS |

```mermaid
graph LR
  n_Web_SPA_Origin["Web SPA Origin<br/>S3 static website + CloudFront"]
  n_API_Service["API Service<br/>AWS App Runner"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL"]
  n_Photo_Bucket["Photo Bucket<br/>Amazon S3"]
  n_Photo_CDN["Photo CDN<br/>Amazon CloudFront"]
  n_Web_SPA_Origin -->|"HTTPS"| n_API_Service
  n_Web_SPA_Origin -->|"HTTPS"| n_Photo_CDN
  n_API_Service -->|"PostgreSQL/TLS"| n_Database
  n_API_Service -->|"HTTPS"| n_Photo_Bucket
  n_Photo_CDN -->|"HTTPS"| n_Photo_Bucket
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
