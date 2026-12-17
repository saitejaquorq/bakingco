# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | View a full recipe page | US-001, US-001-T1, US-001-T2, US-001-T3, US-001-T4 | 1 | GET /recipes/{slug}, api_backend, category, cdn, database, recipe, recipe_ingredient, recipe_photo, recipe_step, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Browse without an account | US-002 | 4 | web_frontend | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-003 | EPIC-002 | Keyword search across recipes | US-003 | 1 | GET /recipes, api_backend, database, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-004 | EPIC-002 | Browse recipes by category | US-004 | 1 | GET /categories, GET /recipes, api_backend, category, database, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-002 | Filter recipes by difficulty and time | US-005 | 1 | GET /recipes, api_backend, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-003 | Print-friendly recipe view | US-006 | 2 | GET /recipes/{slug}, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-007 | EPIC-003 | Share a link to a recipe | US-007 | 2 | GET /recipes/{slug}, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-004 | Admin sign-in | US-008, US-008-T1, US-008-T2, US-008-T3, US-008-T4 | 2 | POST /auth/login, POST /auth/logout, admin_user, api_backend, database, session, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-009 | EPIC-004 | Protect the admin area | US-009 | 2 | api_backend, session, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-005 | Create a recipe | US-010, US-010-T1, US-010-T2, US-010-T3, US-010-T4 | 3 | GET /admin/recipes, POST /admin/recipes, api_backend, category, database, recipe, recipe_ingredient, recipe_step, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-005 | Edit a recipe | US-011 | 3 | PUT /admin/recipes/{id}, api_backend, database, recipe, recipe_ingredient, recipe_step, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-005 | Delete a recipe | US-012 | 3 | DELETE /admin/recipes/{id}, api_backend, database, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-005 | Upload recipe photos | US-013, US-013-T1, US-013-T2, US-013-T3 | 3 | DELETE /admin/recipes/{id}/photos/{photo_id}, POST /admin/recipes/{id}/photos, api_backend, database, object_store, recipe_photo, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-005 | Publish and unpublish recipes | US-014 | 3 | POST /admin/recipes/{id}/publish, api_backend, database, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-006 | Manage categories | US-015 | 3 | DELETE /admin/categories/{id}, POST /admin/categories, PUT /admin/categories/{id}, api_backend, category, database, recipe, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-007 | Responsive layout | US-016 | 4 | web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-007 | Free access with no payments | US-017 | 4 | web_frontend | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
<!-- sdlc:auto:end matrix -->
