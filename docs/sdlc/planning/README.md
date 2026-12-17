# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Enables anonymous visitors to open and read full recipe pages with no account, showing title, photo(s), description, ingredients, instructions, category, difficulty, prep/cook time, and servings.

Assumption stated in input: recipe fields are limited to those listed; no visitor accounts, comments, or ratings exist (comments and ratings explicitly out of scope).

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Visitors discover recipes through keyword search, category browsing, and difficulty/time filtering.

Only published recipes appear in discovery results (search, category listings, and filters).

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Visitors can view a print-friendly version of a recipe and share its public link via copy-link or social-platform share actions.

Assumption stated in input: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

A single administrator signs into a protected admin area with email/password to manage recipes and categories.

Assumption stated in input: simple email/password authentication, a single admin account is sufficient initially, no additional admin users and no public visitor accounts. Sessions are described as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

The administrator performs full CRUD on recipes -- create, edit, delete, publish/unpublish -- including photo uploads stored in Amazon S3.

Assumption stated in input: standard CRUD with no approval workflow; content is entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

The administrator creates, renames, and deletes the categories used to classify and browse recipes.

No approval workflow or multiple admin roles, per input.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

The product is a responsive web application usable on desktop and mobile, free with no payments, and collects no personal data from visitors.

Assumptions stated in input: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 goal: deliver EPIC-001 Public Recipe Viewing and EPIC-002 Recipe Discovery. Capacity: 30 points.

Stories assigned per goal mapping: US-001 (8pts, backend-agent, with sub-tasks US-001-T1 schema design, US-001-T2 GET /recipes/{slug}, US-001-T3 recipe detail page with photo gallery, US-001-T4 not-found/unpublished state); US-002 (2pts, qa-agent); US-003 (5pts, backend-agent); US-004 (5pts, backend-agent); US-005 (3pts, backend-agent). Sum of assigned story points: 23 of 30 capacity. The plan input does not explicitly list items per sprint; this mapping is inferred from the sprint goal text naming EPIC-001 and EPIC-002.

**Related:** EPIC-001, EPIC-002, US-001, US-002, US-003, US-004, US-005

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 goal: deliver EPIC-003 Print and Share Recipes and EPIC-004 Admin Authentication. Capacity: 30 points.

Stories assigned per goal mapping: US-006 (3pts, frontend-agent); US-007 (2pts, frontend-agent); US-008 (8pts, backend-agent, with sub-tasks US-008-T1 admin_user/session schema with hashed passwords, US-008-T2 POST /auth/login and /auth/logout, US-008-T3 admin sign-in page, US-008-T4 seed initial administrator account on devops-agent); US-009 (5pts, backend-agent). Sum of assigned story points: 18 of 30 capacity. Mapping inferred from the sprint goal text naming EPIC-003 and EPIC-004, not stated explicitly per-item in the plan input.

**Related:** EPIC-003, EPIC-004, US-006, US-007, US-008, US-009

### SPRINT-3 · approved · source: planning:Sprint 3

Sprint 3 goal: deliver EPIC-005 Recipe Management and EPIC-006 Category Management. Capacity: 30 points.

Stories assigned per goal mapping: US-010 (8pts, backend-agent, with sub-tasks US-010-T1 POST/GET /admin/recipes, US-010-T2 persist ingredients/steps as ordered sub-records, US-010-T3 admin recipe create form, US-010-T4 admin recipe list view); US-011 (5pts, backend-agent); US-012 (3pts, backend-agent); US-013 (5pts, integration-agent, with sub-tasks US-013-T1 S3 photo upload endpoint, US-013-T2 photo removal endpoint on backend-agent, US-013-T3 upload/remove UI on frontend-agent); US-014 (3pts, backend-agent); US-015 (5pts, backend-agent). Sum of assigned story points: 29 of 30 capacity. Mapping inferred from the sprint goal text naming EPIC-005 and EPIC-006.

**Related:** EPIC-005, EPIC-006, US-010, US-011, US-012, US-013, US-014, US-015

### SPRINT-4 · approved · source: planning:Sprint 4

Sprint 4 goal: non-functional requirements and validation. Capacity: 30 points.

Stories assigned per goal mapping: US-016 Responsive layout (5pts, frontend-agent); US-017 Free access with no payments (1pt, qa-agent). Sum of assigned story points: 6 of 30 capacity -- the plan input does not specify further items (e.g. dedicated validation or NFR tasks) for this sprint beyond these two stories.

**Related:** EPIC-007, US-016, US-017
<!-- sdlc:auto:end narrative -->
