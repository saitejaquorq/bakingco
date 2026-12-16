# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### PLAN-EPIC-001 · approved · source: planning:EPIC-001

Anonymous visitors can read full recipe pages (title, photos, description, ingredients, steps, category, difficulty, time, servings) with no account needed.

Assumption stated in planning: recipe fields are limited to those listed; no visitor accounts, comments, or ratings exist (comments/ratings explicitly out of scope).

**Related:** US-001, US-002

### PLAN-EPIC-002 · approved · source: planning:EPIC-002

Visitors find recipes via keyword search, category browsing, and difficulty/time filtering, with only published recipes appearing in results.

Discovery mechanisms (search, category browse, filters) all restricted to published recipes per the epic goal.

**Related:** US-003, US-004, US-005

### PLAN-EPIC-003 · approved · source: planning:EPIC-003

Visitors can open a print-friendly recipe view and share a recipe's public page via copy-link or social sharing.

Assumption stated in planning: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### PLAN-EPIC-004 · approved · source: planning:EPIC-004

A single administrator signs into a protected admin area to manage recipes and categories.

Assumption stated in planning: simple email/password login, single admin account sufficient initially, no additional admin users, no public visitor accounts. Sessions described as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### PLAN-EPIC-005 · approved · source: planning:EPIC-005

The administrator creates, edits, deletes, and publishes/unpublishes recipes, including uploading photos stored in Amazon S3.

Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time and servings. Assumption stated in planning: standard CRUD with no approval workflow; content entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### PLAN-EPIC-006 · approved · source: planning:EPIC-006

The administrator manages the categories used to classify and browse recipes.

No approval workflow or multiple admin roles, per the stated assumption.

**Related:** US-015

### PLAN-EPIC-007 · approved · source: planning:EPIC-007

The product is a responsive web app working on desktop and mobile browsers, free to use with no payments, collecting no visitor personal data.

Assumptions stated in planning: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017
<!-- sdlc:auto:end narrative -->
