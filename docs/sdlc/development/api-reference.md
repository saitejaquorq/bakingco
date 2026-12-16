# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /admin/categories/{id}
- DELETE /admin/photos/{photo_id}
- DELETE /admin/recipes/{id}
- GET /admin/recipes
- GET /admin/recipes/{id}
- GET /categories
- GET /recipes
- GET /recipes/{slug}
- POST /admin/categories
- POST /admin/login
- POST /admin/logout
- POST /admin/recipes
- POST /admin/recipes/{id}/photos
- POST /admin/recipes/{id}/publish
- POST /admin/recipes/{id}/unpublish
- PUT /admin/categories/{id}
- PUT /admin/recipes/{id}

**Code only:**

- GET /auth/me
- POST /auth/login
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `fa534c1`
<!-- sdlc:auto:end source -->
