# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-004 Admin Authentication + EPIC-006 Category Management

Capacity: 30 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Admin sign-in | 5 | backend-agent | — |
| US-009 | Story | Protect the admin area | 3 | security-agent | US-008 |
| US-015 | Story | Manage categories | 5 | backend-agent | US-009 |

## Sprint 2: Sprint 2

EPIC-005 Recipe Management

Capacity: 30 points · Committed: 21

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | Create a recipe | 8 | backend-agent | US-009, US-015 |
| ↳ US-010-T1 | Task | Design recipe schema and migration | — | backend-agent | — |
| ↳ US-010-T2 | Task | Implement create-recipe endpoint | — | backend-agent | — |
| ↳ US-010-T3 | Task | Build admin recipe creation form | — | frontend-agent | — |
| US-011 | Story | Edit a recipe | 3 | backend-agent | US-010 |
| US-013 | Story | Upload recipe photos | 5 | integration-agent | US-010 |
| US-014 | Story | Publish and unpublish recipes | 3 | backend-agent | US-010 |
| US-012 | Story | Delete a recipe | 2 | backend-agent | US-010 |

## Sprint 3: Sprint 3

EPIC-001 Public Recipe Viewing + EPIC-002 Recipe Discovery + EPIC-003 Print and Share Recipes

Capacity: 30 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | View a full recipe page | 5 | frontend-agent | US-010, US-013, US-014 |
| US-003 | Story | Keyword search across recipes | 5 | backend-agent | US-010, US-014 |
| US-004 | Story | Browse recipes by category | 3 | backend-agent | US-010, US-014, US-015 |
| US-005 | Story | Filter recipes by difficulty and time | 3 | backend-agent | US-004 |
| US-006 | Story | Print-friendly recipe view | 2 | frontend-agent | US-001 |
| US-007 | Story | Share a link to a recipe | 2 | frontend-agent | US-001 |

## Sprint 4: Sprint 4

Non-functional requirements and validation

Capacity: 30 points · Committed: 5

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Browse without an account | 1 | qa-agent | US-001 |
| US-016 | Story | Responsive layout | 3 | frontend-agent | US-001 |
| US-017 | Story | Free access with no payments | 1 | qa-agent | US-001 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
