# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Anonymous visitors can read full recipe pages without any account or login.

Each recipe presents its title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: recipe fields are limited to those listed; no visitor accounts, comments, or ratings exist (comments and ratings are explicitly out of scope).

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Visitors find recipes via keyword search, category browsing, and difficulty/time filtering.

Visitors find recipes via keyword search, browsing by category (e.g. cakes, breads), and filtering by difficulty and time. Only published recipes appear in discovery results.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Visitors can print a clean recipe view and share the recipe's public link.

Visitors can open a print-friendly view of a recipe and share a link to its public page by copying the link or using social sharing. Assumption: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

A single administrator signs into a protected admin area to manage recipes and categories.

Assumption: authentication is a simple email/password login and a single admin account is sufficient initially; there are no additional admin users and no public visitor accounts. Sessions are stated as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

The administrator creates, edits, deletes, and publishes/unpublishes recipes, including photo uploads to S3.

Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: standard CRUD with no approval workflow; content is entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

The administrator manages the categories used to classify and browse recipes.

No approval workflow or multiple admin roles.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

The product is a responsive, free web application collecting no visitor personal data.

Assumptions: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017
<!-- sdlc:auto:end narrative -->
