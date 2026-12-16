# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets anonymous visitors read full recipe pages with no account or login required.

Scope limited to listed recipe fields (title, photo(s), description, ingredients, instructions, category, difficulty, prep/cook time, servings). Assumption: no visitor accounts, comments, or ratings exist; comments and ratings are explicitly out of scope.

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Lets visitors find recipes via keyword search, category browsing, and difficulty/time filters.

Only published recipes appear in any discovery surface (search, category listings, filters).

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Lets visitors open a print-friendly recipe view and share a link to a recipe's public page.

Assumption: sharing is limited to copy-link and social share to the recipe's public URL; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Gives the single administrator a protected sign-in to manage recipes and categories.

Assumption: simple email/password login, single admin account sufficient initially, no additional admin users and no public visitor accounts. Sessions are described as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Gives the administrator full CRUD and publish control over recipes, including S3-hosted photo uploads.

Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: standard CRUD with no approval workflow; content is entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Gives the administrator management of the categories used to classify and browse recipes.

No approval workflow or multiple admin roles involved in category management.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

Delivers the product as a free, responsive web app with no payments and no visitor personal data collected.

Assumptions: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017

### SPRINT-1 · approved · source: planning:SPRINT-1

Sprint 1 goal: deliver Admin Authentication (EPIC-004) and Category Management (EPIC-006).

Capacity: 30 points. Items: US-008 Admin sign-in (5pts, backend-agent), US-009 Protect the admin area (3pts, security-agent), US-015 Manage categories (5pts, backend-agent).

**Related:** EPIC-004, EPIC-006, US-008, US-009, US-015

### SPRINT-2 · approved · source: planning:SPRINT-2

Sprint 2 goal: deliver Recipe Management (EPIC-005).

Capacity: 30 points. Items: US-010 Create a recipe (8pts, backend-agent) with tasks US-010-T1 Design recipe schema and migration (backend-agent), US-010-T2 Implement create-recipe endpoint (backend-agent), US-010-T3 Build admin recipe creation form (frontend-agent); US-011 Edit a recipe (3pts, backend-agent); US-013 Upload recipe photos (5pts, integration-agent); US-014 Publish and unpublish recipes (3pts, backend-agent); US-012 Delete a recipe (2pts, backend-agent).

**Related:** EPIC-005, US-010, US-010-T1, US-010-T2, US-010-T3, US-011, US-012, US-013, US-014

### SPRINT-3 · approved · source: planning:SPRINT-3

Sprint 3 goal: deliver Public Recipe Viewing (EPIC-001), Recipe Discovery (EPIC-002), and Print and Share Recipes (EPIC-003).

Capacity: 30 points. Items: US-001 View a full recipe page (5pts, frontend-agent), US-003 Keyword search across recipes (5pts, backend-agent), US-004 Browse recipes by category (3pts, backend-agent), US-005 Filter recipes by difficulty and time (3pts, backend-agent), US-006 Print-friendly recipe view (2pts, frontend-agent), US-007 Share a link to a recipe (2pts, frontend-agent), US-002 Browse without an account (1pt, qa-agent).

**Related:** EPIC-001, EPIC-002, EPIC-003, US-001, US-002, US-003, US-004, US-005, US-006, US-007

### SPRINT-4 · approved · source: planning:SPRINT-4

Sprint 4 goal: non-functional requirements and validation.

Capacity: 30 points. Items: US-016 Responsive layout (3pts, frontend-agent), US-017 Free access with no payments (1pt, qa-agent).

**Related:** EPIC-007, US-016, US-017
<!-- sdlc:auto:end narrative -->
