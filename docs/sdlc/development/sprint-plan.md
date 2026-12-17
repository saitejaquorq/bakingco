# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-001 Public Recipe Viewing + EPIC-002 Recipe Discovery

Capacity: 30 points · Committed: 21

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | View a full recipe page | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Design recipe data schema | — | backend-agent | — |
| ↳ US-001-T2 | Task | Implement GET /recipes/{slug} endpoint | — | backend-agent | — |
| ↳ US-001-T3 | Task | Build recipe detail page with photo gallery | — | frontend-agent | — |
| ↳ US-001-T4 | Task | Implement not-found/unpublished page state | — | frontend-agent | — |
| US-003 | Story | Keyword search across recipes | 5 | backend-agent | US-001 |
| US-004 | Story | Browse recipes by category | 5 | backend-agent | US-001 |
| US-005 | Story | Filter recipes by difficulty and time | 3 | backend-agent | US-003 |

## Sprint 2: Sprint 2

EPIC-003 Print and Share Recipes + EPIC-004 Admin Authentication

Capacity: 30 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Admin sign-in | 8 | backend-agent | — |
| ↳ US-008-T1 | Task | Implement admin_user and session schema with hashed passwords | — | backend-agent | — |
| ↳ US-008-T2 | Task | Implement POST /auth/login and POST /auth/logout endpoints | — | backend-agent | — |
| ↳ US-008-T3 | Task | Build admin sign-in page | — | frontend-agent | — |
| ↳ US-008-T4 | Task | Seed the initial administrator account | — | devops-agent | — |
| US-009 | Story | Protect the admin area | 5 | backend-agent | US-008 |
| US-006 | Story | Print-friendly recipe view | 3 | frontend-agent | US-001 |
| US-007 | Story | Share a link to a recipe | 2 | frontend-agent | US-001 |

## Sprint 3: Sprint 3

EPIC-005 Recipe Management + EPIC-006 Category Management

Capacity: 30 points · Committed: 29

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | Create a recipe | 8 | backend-agent | US-001, US-009 |
| ↳ US-010-T1 | Task | Implement POST /admin/recipes and GET /admin/recipes | — | backend-agent | — |
| ↳ US-010-T2 | Task | Persist ingredients and steps as ordered sub-records | — | backend-agent | — |
| ↳ US-010-T3 | Task | Build admin recipe create form | — | frontend-agent | — |
| ↳ US-010-T4 | Task | Build admin recipe list view | — | frontend-agent | — |
| US-011 | Story | Edit a recipe | 5 | backend-agent | US-010 |
| US-013 | Story | Upload recipe photos | 5 | integration-agent | US-010 |
| ↳ US-013-T1 | Task | Implement photo upload endpoint with S3 storage | — | integration-agent | — |
| ↳ US-013-T2 | Task | Implement photo removal endpoint | — | backend-agent | — |
| ↳ US-013-T3 | Task | Build photo upload/remove UI on the recipe form | — | frontend-agent | — |
| US-014 | Story | Publish and unpublish recipes | 3 | backend-agent | US-010 |
| US-012 | Story | Delete a recipe | 3 | backend-agent | US-010 |
| US-015 | Story | Manage categories | 5 | backend-agent | US-009 |

## Sprint 4: Sprint 4

Non-functional requirements and validation

Capacity: 30 points · Committed: 8

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Browse without an account | 2 | qa-agent | US-001 |
| US-016 | Story | Responsive layout | 5 | frontend-agent | US-001 |
| US-017 | Story | Free access with no payments | 1 | qa-agent | US-001 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
