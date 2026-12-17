# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:epic:EPIC-001

Public Recipe Viewing: anonymous visitors can read full recipe pages without any account or login.

Each recipe presents title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: recipe fields limited to those listed; no visitor accounts, comments, or ratings exist (comments and ratings are explicitly out of scope).

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:epic:EPIC-002

Recipe Discovery: visitors find recipes via keyword search, category browsing, and difficulty/time filtering, limited to published recipes.

Only published recipes appear in discovery results (search, category browse, filters).

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:epic:EPIC-003

Print and Share Recipes: visitors can open a print-friendly view and share a recipe's public link via copy or social share.

Assumption: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:epic:EPIC-004

Admin Authentication: a single administrator signs into a protected admin area to manage recipes and categories.

Assumption: simple email/password login, single admin account sufficient initially, no additional admin users and no public visitor accounts. Sessions are stated as checkable outcomes without prescribing a cookie mechanism.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:epic:EPIC-005

Recipe Management: the administrator creates, edits, deletes, and publishes/unpublishes recipes, including photo uploads to S3.

Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: standard CRUD with no approval workflow; content entered fresh with no data import.

**Related:** US-010, US-011, US-012, US-013, US-014

### EPIC-006 · approved · source: planning:epic:EPIC-006

Category Management: the administrator manages categories used to classify and browse recipes.

No approval workflow or multiple admin roles.

**Related:** US-015

### EPIC-007 · approved · source: planning:epic:EPIC-007

Platform and Access: delivered as a responsive web app, free to use, collecting no personal data from visitors.

Assumptions: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

**Related:** US-016, US-017
<!-- sdlc:auto:end narrative -->
