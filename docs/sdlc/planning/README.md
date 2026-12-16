# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Anonymous visitors can read full recipe pages without any account or login, including multiple photos per recipe.

Assumption: recipe fields limited to the listed set; no visitor accounts, comments, or ratings exist (comments/ratings explicitly out of scope).

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Visitors find recipes via keyword search, category browsing, and difficulty/time filters, with only published recipes appearing in results.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Visitors can open a print-friendly recipe view and share a recipe's public page via copy-link or social sharing.

Assumption: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

A single administrator signs into a protected admin area to manage recipes and categories.

Assumption: simple email/password login, a single admin account is sufficient initially; no additional admin users and no public visitor accounts. Sessions are stated as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

The administrator creates, edits, deletes, and publishes/unpublishes recipes, including uploading photos stored in Amazon S3.

Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: standard CRUD with no approval workflow; content entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

The administrator manages categories used to classify and browse recipes.

No approval workflow or multiple admin roles.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

The product is a responsive web app, free to use, collecting no personal data from visitors.

Assumptions: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017
<!-- sdlc:auto:end narrative -->
