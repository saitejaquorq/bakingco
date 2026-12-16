# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-004 Admin Authentication + EPIC-006 Category Management

Capacity: 30 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Admin sign-in | 8 | backend-agent | — |
| ↳ US-008-T1 | Task | Implement POST /auth/login endpoint verifying hashed password and issuing a session | — | backend-agent | — |
| ↳ US-008-T2 | Task | Add generic sign-in failure handling that does not reveal which field was wrong | — | backend-agent | — |
| ↳ US-008-T3 | Task | Build admin sign-in form | — | frontend-agent | — |
| US-009 | Story | Protect the admin area | 5 | backend-agent | US-008 |
| US-015 | Story | Manage categories | 5 | backend-agent | US-009 |

## Sprint 2: Sprint 2

EPIC-005 Recipe Management

Capacity: 30 points · Committed: 27

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | Create a recipe | 8 | frontend-agent | US-009, US-015 |
| ↳ US-010-T1 | Task | Implement POST /admin/recipes endpoint with required-field validation | — | backend-agent | — |
| ↳ US-010-T2 | Task | Build recipe creation form with dynamic ingredients/steps inputs and category select | — | frontend-agent | — |
| ↳ US-010-T3 | Task | Display newly created recipes in the admin recipe list | — | frontend-agent | — |
| US-011 | Story | Edit a recipe | 5 | frontend-agent | US-010 |
| US-013 | Story | Upload recipe photos | 8 | integration-agent | US-010 |
| ↳ US-013-T1 | Task | Implement photo upload endpoint storing files to S3 with image-type validation | — | backend-agent | — |
| ↳ US-013-T2 | Task | Implement photo removal endpoint deleting from S3 and the recipe record | — | backend-agent | — |
| ↳ US-013-T3 | Task | Build photo upload, preview and remove UI in the recipe form | — | frontend-agent | — |
| US-014 | Story | Publish and unpublish recipes | 3 | backend-agent | US-010 |
| US-012 | Story | Delete a recipe | 3 | frontend-agent | US-010 |

## Sprint 3: Sprint 3

EPIC-001 Public Recipe Viewing + EPIC-002 Recipe Discovery + EPIC-003 Print and Share Recipes

Capacity: 30 points · Committed: 26

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | View a full recipe page | 8 | frontend-agent | US-010, US-014 |
| ↳ US-001-T1 | Task | Implement GET /recipes/{id} endpoint returning full recipe details | — | backend-agent | — |
| ↳ US-001-T2 | Task | Build public recipe detail page with photo gallery, ingredients and steps | — | frontend-agent | — |
| ↳ US-001-T3 | Task | Handle unpublished and not-found recipe states on the public page | — | frontend-agent | — |
| US-003 | Story | Keyword search across recipes | 5 | backend-agent | US-001 |
| US-004 | Story | Browse recipes by category | 5 | frontend-agent | US-001, US-015 |
| US-005 | Story | Filter recipes by difficulty and time | 3 | frontend-agent | US-001 |
| US-006 | Story | Print-friendly recipe view | 3 | frontend-agent | US-001 |
| US-007 | Story | Share a link to a recipe | 2 | frontend-agent | US-001 |

## Sprint 4: Sprint 4

Non-functional requirements and validation

Capacity: 30 points · Committed: 7

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Browse without an account | 1 | qa-agent | US-001 |
| US-016 | Story | Responsive layout | 5 | frontend-agent | US-001 |
| US-017 | Story | Free access with no payments | 1 | qa-agent | — |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
