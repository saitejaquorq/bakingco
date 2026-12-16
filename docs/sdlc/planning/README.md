# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Anonymous visitors can read full recipe pages with no account or login, seeing all core recipe fields.

Goal: public, login-free recipe viewing showing title, photo(s), short description, ingredients, instructions, category, difficulty, prep/cook time, and servings. Assumption stated: recipe fields are limited to those listed; comments and ratings are explicitly out of scope; no visitor accounts exist.

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Visitors discover recipes via keyword search, category browsing, and difficulty/time filters.

Goal: enable recipe discovery through search, category grouping (e.g. cakes, breads), and filtering by difficulty and time. Only published recipes are included in discovery results.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Visitors can print a clean recipe view and share a recipe's public link.

Goal: provide a print-friendly recipe view and copy-link/social-share actions. Assumption stated: sharing is limited to copy-link and social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

A single administrator authenticates to reach a protected admin area for content management.

Goal: email/password sign-in and session-gated access to admin functions. Assumption stated: simple email/password auth, a single admin account is sufficient initially, no additional admin users and no public visitor accounts; sessions are described as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

The administrator performs full recipe CRUD plus photo upload (to Amazon S3) and publish/unpublish control.

Goal: create, edit, delete, and publish/unpublish recipes, including photo management stored in S3, with each recipe capturing title, photo(s), short description, ingredients, instructions, category, difficulty, prep/cook time, and servings. Assumption stated: standard CRUD with no approval workflow; content is entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

The administrator manages the category list used to classify and browse recipes.

Goal: create, rename, and delete categories. No approval workflow or multiple admin roles are in scope.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

The product is a free, responsive web app usable on desktop and mobile with no payments and no visitor personal data collected.

Goal: responsive layout across devices, free access with no payments/subscriptions. Assumptions stated: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017

### SPRINT-1 · approved · source: plan:Sprint 1

Sprint 1 (capacity 30) targets EPIC-001 Public Recipe Viewing and EPIC-002 Recipe Discovery.

Plan v1, approved. Items: EPIC-001 (epic), EPIC-002 (epic), US-001 View a full recipe page (5 pts, frontend-agent), US-002 Browse without an account (2 pts, frontend-agent), US-003 Keyword search across recipes (5 pts, backend-agent), US-004 Browse recipes by category (3 pts, frontend-agent), US-005 Filter recipes by difficulty and time (3 pts, frontend-agent). Sum of assigned points: 18 of 30 capacity.

**Related:** EPIC-001, EPIC-002, US-001, US-002, US-003, US-004, US-005

### SPRINT-2 · approved · source: plan:Sprint 2

Sprint 2 (capacity 30) targets EPIC-003 Print and Share Recipes, EPIC-004 Admin Authentication, and EPIC-006 Category Management.

Plan v1, approved. Items: EPIC-003, EPIC-004, EPIC-006 (epics); US-006 Print-friendly recipe view (3 pts, frontend-agent), US-007 Share a link to a recipe (2 pts, frontend-agent), US-008 Admin sign-in (8 pts, backend-agent) with subtasks US-008-T1 Add admin_users and sessions schema with hashed password storage (backend-agent), US-008-T2 Implement POST /admin/login and POST /admin/logout endpoints with session issuance (backend-agent), US-008-T3 Build admin sign-in frontend page (frontend-agent); US-009 Protect the admin area (5 pts, backend-agent); US-015 Manage categories (5 pts, backend-agent). Sum of assigned story points: 23 of 30 capacity.

**Related:** EPIC-003, EPIC-004, EPIC-006, US-006, US-007, US-008, US-008-T1, US-008-T2, US-008-T3, US-009, US-015

### SPRINT-3 · approved · source: plan:Sprint 3

Sprint 3 (capacity 30) targets EPIC-005 Recipe Management in full.

Plan v1, approved. Items: EPIC-005 (epic); US-010 Create a recipe (8 pts, backend-agent) with subtasks US-010-T1 Add recipes table and schema for core recipe fields (backend-agent), US-010-T2 Implement POST/GET /admin/recipes endpoints with validation (backend-agent), US-010-T3 Build admin recipe creation form with required-field validation (frontend-agent); US-011 Edit a recipe (5 pts, backend-agent); US-012 Delete a recipe (3 pts, frontend-agent); US-013 Upload recipe photos (8 pts, integration-agent) with subtasks US-013-T1 Implement S3 upload integration for recipe photos (integration-agent), US-013-T2 Add image type validation and photo removal endpoint (backend-agent), US-013-T3 Build photo upload/remove UI in admin recipe form (frontend-agent); US-014 Publish and unpublish recipes (3 pts, backend-agent). Sum of assigned story points: 27 of 30 capacity.

**Related:** EPIC-005, US-010, US-010-T1, US-010-T2, US-010-T3, US-011, US-012, US-013, US-013-T1, US-013-T2, US-013-T3, US-014

### SPRINT-4 · approved · source: plan:Sprint 4

Sprint 4 (capacity 30) is scoped as 'Non-functional requirements and validation' and carries EPIC-007's stories.

Plan v1, approved. Items: EPIC-007 (epic); US-016 Responsive layout (5 pts, frontend-agent); US-017 Free access with no payments (2 pts, qa-agent). Sum of assigned story points: 7 of 30 capacity. Note: the sprint goal label names non-functional requirements/validation, while the two items attached (US-016, US-017) are the functional stories under EPIC-007 Platform and Access; no separate non-functional-requirement tickets were provided in this input.

**Related:** EPIC-007, US-016, US-017
<!-- sdlc:auto:end narrative -->
