# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets anonymous visitors read full recipe pages with all core fields, with no account or login required.

Goal: anonymous visitors can read full recipe pages without any account or login, viewing title, photo(s), short description, ingredients, instructions, category, difficulty, prep/cook time, and servings. Assumption noted: recipe fields limited to those listed; no visitor accounts, comments, or ratings (explicitly out of scope).

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Enables visitors to find recipes via keyword search, category browsing, and difficulty/time filters, limited to published recipes.

Goal: visitors find recipes via keyword search, browsing by category (e.g. cakes, breads), and filtering by difficulty and time. Only published recipes appear in discovery results.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Provides a print-friendly recipe view and link sharing (copy-link / social share) for visitors.

Goal: visitors can open a print-friendly view of a recipe and share a link to its public page by copying the link or using social sharing. Assumption noted: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Gives a single administrator email/password sign-in and protects the admin area for authenticated access only.

Goal: a single administrator signs into a protected admin area to manage recipes and categories. Assumption noted: authentication is a simple email/password login and a single admin account is sufficient initially; no additional admin users and no public visitor accounts. Sessions are stated as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Covers admin create/edit/delete/publish workflow for recipes, including photo uploads stored in Amazon S3.

Goal: the administrator creates, edits, deletes, and publishes/unpublishes recipes, including uploading photos stored in Amazon S3. Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption noted: standard CRUD with no approval workflow; content is entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Lets the administrator create, rename, and delete recipe categories used for classification and browsing.

Goal: the administrator manages the categories (e.g. cakes, breads) used to classify and browse recipes. No approval workflow or multiple admin roles.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

Delivers the product as a free, responsive web app that works on desktop and mobile and collects no visitor personal data.

Goal: the product is delivered as a responsive web application that works on desktop and mobile browsers, is free to use with no payments, and collects no personal data from visitors. Assumptions noted: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017

### SPRINT-1 · approved · source: plan:Sprint 1

First sprint delivers admin authentication and category management, capacity 30 points.

Goal: EPIC-004 Admin Authentication + EPIC-006 Category Management. Capacity: 30. Items: US-008 Admin sign-in (8 pts, backend-agent) with tasks US-008-T1 (login endpoint with hashed password + session), US-008-T2 (generic sign-in failure handling), US-008-T3 (admin sign-in form, frontend-agent); US-009 Protect the admin area (5 pts, backend-agent); US-015 Manage categories (5 pts, backend-agent). Assigned points sum to 18 excluding unpointed tasks.

**Related:** EPIC-004, EPIC-006, US-008, US-009, US-015

### SPRINT-2 · approved · source: plan:Sprint 2

Second sprint delivers full recipe management: create, edit, delete, photo upload, and publish/unpublish, capacity 30 points.

Goal: EPIC-005 Recipe Management. Capacity: 30. Items: US-010 Create a recipe (8 pts, frontend-agent) with tasks US-010-T1 (POST /admin/recipes endpoint with validation, backend-agent), US-010-T2 (recipe creation form, frontend-agent), US-010-T3 (show new recipes in admin list, frontend-agent); US-011 Edit a recipe (5 pts, frontend-agent); US-013 Upload recipe photos (8 pts, integration-agent) with tasks US-013-T1 (S3 upload endpoint with image validation, backend-agent), US-013-T2 (S3 photo removal endpoint, backend-agent), US-013-T3 (photo upload/preview/remove UI, frontend-agent); US-014 Publish and unpublish recipes (3 pts, backend-agent); US-012 Delete a recipe (3 pts, frontend-agent). Assigned points sum to 27 excluding unpointed tasks.

**Related:** EPIC-005, US-010, US-011, US-012, US-013, US-014

### SPRINT-3 · approved · source: plan:Sprint 3

Third sprint delivers public recipe viewing, discovery, and print/share features, capacity 30 points.

Goal: EPIC-001 Public Recipe Viewing + EPIC-002 Recipe Discovery + EPIC-003 Print and Share Recipes. Capacity: 30. Items: US-001 View a full recipe page (8 pts, frontend-agent) with tasks US-001-T1 (GET /recipes/{id} endpoint, backend-agent), US-001-T2 (public recipe detail page with gallery, frontend-agent), US-001-T3 (handle unpublished/not-found states, frontend-agent); US-003 Keyword search across recipes (5 pts, backend-agent); US-004 Browse recipes by category (5 pts, frontend-agent); US-005 Filter recipes by difficulty and time (3 pts, frontend-agent); US-006 Print-friendly recipe view (3 pts, frontend-agent); US-007 Share a link to a recipe (2 pts, frontend-agent); US-002 Browse without an account (1 pt, qa-agent). Assigned points sum to 27 excluding unpointed tasks.

**Related:** EPIC-001, EPIC-002, EPIC-003, US-001, US-002, US-003, US-004, US-005, US-006, US-007

### SPRINT-4 · approved · source: plan:Sprint 4

Fourth sprint focuses on non-functional requirements and validation, covering responsive layout and free access, capacity 30 points.

Goal: Non-functional requirements and validation. Capacity: 30. Items: US-016 Responsive layout (5 pts, frontend-agent); US-017 Free access with no payments (1 pt, qa-agent). Assigned points sum to 6; goal text does not explicitly name an epic but both items belong to EPIC-007 Platform and Access.

**Related:** EPIC-007, US-016, US-017
<!-- sdlc:auto:end narrative -->
