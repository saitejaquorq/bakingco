# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-001 Public Recipe Viewing + EPIC-002 Recipe Discovery

Capacity: 30 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | View a full recipe page | 5 | frontend-agent | — |
| US-002 | Story | Browse without an account | 2 | frontend-agent | US-001 |
| US-003 | Story | Keyword search across recipes | 5 | backend-agent | US-001 |
| US-004 | Story | Browse recipes by category | 3 | frontend-agent | US-001 |
| US-005 | Story | Filter recipes by difficulty and time | 3 | frontend-agent | US-003, US-004 |

## Sprint 2: Sprint 2

EPIC-003 Print and Share Recipes + EPIC-004 Admin Authentication + EPIC-006 Category Management

Capacity: 30 points · Committed: 23

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Admin sign-in | 8 | backend-agent | — |
| ↳ US-008-T1 | Task | Add admin_users and sessions schema with hashed password storage | — | backend-agent | — |
| ↳ US-008-T2 | Task | Implement POST /admin/login and POST /admin/logout endpoints with session issuance | — | backend-agent | — |
| ↳ US-008-T3 | Task | Build admin sign-in frontend page | — | frontend-agent | — |
| US-009 | Story | Protect the admin area | 5 | backend-agent | US-008 |
| US-006 | Story | Print-friendly recipe view | 3 | frontend-agent | US-001 |
| US-015 | Story | Manage categories | 5 | backend-agent | US-008, US-009 |
| US-007 | Story | Share a link to a recipe | 2 | frontend-agent | US-001 |

## Sprint 3: Sprint 3

EPIC-005 Recipe Management

Capacity: 30 points · Committed: 27

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | Create a recipe | 8 | backend-agent | US-008, US-009, US-015 |
| ↳ US-010-T1 | Task | Add recipes table and schema for core recipe fields | — | backend-agent | — |
| ↳ US-010-T2 | Task | Implement POST /admin/recipes and GET /admin/recipes endpoints with validation | — | backend-agent | — |
| ↳ US-010-T3 | Task | Build admin recipe creation form with required-field validation | — | frontend-agent | — |
| US-011 | Story | Edit a recipe | 5 | backend-agent | US-010 |
| US-013 | Story | Upload recipe photos | 8 | integration-agent | US-010 |
| ↳ US-013-T1 | Task | Implement S3 upload integration for recipe photos | — | integration-agent | — |
| ↳ US-013-T2 | Task | Add image type validation and photo removal endpoint | — | backend-agent | — |
| ↳ US-013-T3 | Task | Build photo upload/remove UI in admin recipe form | — | frontend-agent | — |
| US-014 | Story | Publish and unpublish recipes | 3 | backend-agent | US-010 |
| US-012 | Story | Delete a recipe | 3 | frontend-agent | US-010 |

## Sprint 4: Sprint 4

Non-functional requirements and validation

Capacity: 30 points · Committed: 7

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-016 | Story | Responsive layout | 5 | frontend-agent | — |
| US-017 | Story | Free access with no payments | 2 | qa-agent | — |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
