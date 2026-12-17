# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECHSTACK · approved · source: requirements:technology_stack

Product owner approved an exact technology stack: FastAPI backend, AWS cloud, PostgreSQL database, React frontend.

Backend: FastAPI 0.115 - lean fit for serving published recipes, search/filters, and admin CRUD/publish/photo-upload actions. Cloud: AWS - single home for app, database and recipe images (S3) plus a global CDN, low cost at small scale. Database: PostgreSQL 16 - structured recipe records map to tables; native category/difficulty/time filtering and built-in full-text search cover discovery without a separate search service. Frontend: React 19 - handles both the public reading experience (recipe pages, browsing, search, filters, print view) and a separate admin editing area. Design must use exactly these, no substitutions.

### REQ-SERVICES · approved · source: requirements:services

One external service approved: Amazon S3 for storing admin-uploaded recipe photos.

File storage: Amazon S3 (SaaS), env vars AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET. Rationale: admin uploads one or more photos per recipe; S3 stores files durably and cheaply, serves them fast, and keeps large files out of the database. API keys needed by the app: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET (values must never be stored as real secrets in documentation, e.g. use <aws-access-key-id> placeholders).

### REQ-SCOPE · approved · source: requirements:scope

Lightweight delivery scope: public recipe browsing/search/print/share plus single-admin recipe and category management; no comments/ratings, no payments, no native apps.

In scope: public recipe pages with photos/ingredients/steps; recipe details (difficulty, prep/cook time, servings); browse by category; keyword search; filter by difficulty/time; protected admin sign-in; create/edit/delete recipes; photo uploads to S3; publish/unpublish; category management; print-friendly view; copy-link and social share (no email sending); responsive layout for desktop/mobile; single administrator account only; free access, no payments/subscriptions; responsive web app only, no native mobile/desktop app. Out of scope: visitor comments and ratings on recipes - explicitly not to be designed or built.

### REQ-FEAT-VIEWING · approved · source: requirements:functional:Viewing recipes

Anonymous visitors can view full published recipe pages with no account; unpublished or missing recipes show a clear not-available response.

View a full recipe: anyone can open a published recipe and see title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, servings; multiple photos are each viewable. Hide unavailable recipes: unpublished or non-existent recipes show no content and return a clear not-available/not-found response. Read without an account: visitors read freely with no sign-up, login, or personal-data request.

**Related:** NFR-005, NFR-006

### REQ-FEAT-FINDING · approved · source: requirements:functional:Finding recipes

Visitors can find recipes via keyword search, category browsing, and difficulty/time filters, all restricted to published recipes.

Keyword search: search by title or description among published recipes, linking to their pages; shows a clear 'no results' message instead of an error when nothing matches; unpublished recipes never appear. Browse by category: pick a category (e.g. cakes, breads) to see its published recipes; empty category shows an empty-state message instead of an error. Filter by difficulty and time: narrow a list or category by difficulty and prep/cook time, with a clear-filters option to return to the full list.

**Related:** NFR-005

### REQ-FEAT-PRINTSHARE · approved · source: requirements:functional:Print & share

Visitors can print a clean recipe view and share its public URL via copy-link or social platforms.

Print-friendly recipe view: prints title, ingredients, instructions, difficulty, prep/cook time, servings without site navigation or non-essential elements. Copy link and social share: copy the recipe's public URL or share to a chosen social platform; only copy-link and social share options are offered, no email sending.

### REQ-FEAT-ADMINSIGNIN · approved · source: requirements:functional:Admin sign-in

The single administrator signs in with email/password to reach a fully protected admin area; sessions end on sign-out or expiry.

Admin sign-in: administrator signs in with email and password; an incorrect email or password keeps them signed out and shows an error that does not reveal which field was wrong. Protected admin access: admin area and all actions reachable only while signed in, otherwise access is denied and the person is sent to sign in; session expiry or sign-out ends access until re-authentication.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004

### REQ-FEAT-MANAGERECIPES · approved · source: requirements:functional:Managing recipes

The administrator can create, edit, delete, photo-manage, and publish/unpublish recipes.

Create a recipe: enter title, short description, ingredients, instructions, category, difficulty, prep/cook time, servings; appears in admin list; required-field validation blocks save and shows missing fields; stays hidden from public until published. Edit a recipe: change any field and save; published recipes reflect changes immediately. Delete a recipe: delete after confirmation, removing it from admin list and public site; cancelling leaves it untouched. Upload and remove photos: upload one or more images stored in Amazon S3 and shown with the recipe; remove a photo to stop showing it; unsupported file types are rejected with an explanatory message. Publish and unpublish recipes: publishing makes a recipe visible on the public site and in search/category/filter results; unpublishing removes it from public view/discovery while remaining editable.

**Related:** NFR-007, NFR-005

### REQ-FEAT-MANAGECATEGORIES · approved · source: requirements:functional:Managing categories

The administrator can create, rename, and delete recipe categories, with a confirmation warning when deleting a category that has recipes.

Manage categories: create, rename and delete categories used to classify and browse recipes. Deleting a category that has recipes assigned warns about the affected recipes and proceeds only after confirmation.

### REQ-FEAT-PLATFORM · approved · source: requirements:functional:Platform & access

The site is a responsive, free-to-use web app with no payments or billing anywhere.

Responsive layout: adapts to device so recipes and browsing remain usable on mobile without horizontal scrolling, and make appropriate use of wider desktop screens. Free access with no payments: visitors can browse, search, view, print and share recipes without ever being asked to pay, subscribe, or enter billing details.

**Related:** NFR-008, NFR-009, NFR-010, NFR-006

### NFR-001 · approved · source: requirements:nfr:NFR-001

Security: the administrator's password must be stored only in hashed form, never in plain text.

[security] Admin passwords stored hashed.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-002 · approved · source: requirements:nfr:NFR-002

Security: a failed sign-in must not reveal whether the email or password was wrong.

[security] Sign-in error reveals nothing: a failed sign-in keeps the administrator signed out and shows a generic error.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-003 · approved · source: requirements:nfr:NFR-003

Security: every admin page and action requires sign-in; otherwise access is denied and redirected to sign in.

[security] Admin area requires sign-in for every admin page and admin action.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-004 · approved · source: requirements:nfr:NFR-004

Security: admin access ends on sign-out or session expiry, requiring re-sign-in.

[security] Sessions end on sign-out or expiry; the administrator must sign in again to continue.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-005 · approved · source: requirements:nfr:NFR-005

Privacy: unpublished recipes and admin-only content must never appear on the public site or in discovery.

[privacy] Only published recipes exposed publicly - not shown in public site, search, category browsing or filter results.

**Related:** REQ-FEAT-VIEWING, REQ-FEAT-FINDING, REQ-FEAT-MANAGERECIPES

### NFR-006 · approved · source: requirements:nfr:NFR-006

Privacy: the public site collects no personal data and requires no account to read recipes.

[privacy] No visitor personal data collected; no account, registration or login required to read recipes.

**Related:** REQ-FEAT-VIEWING, REQ-FEAT-PLATFORM

### NFR-007 · approved · source: requirements:nfr:NFR-007

Security: photo uploads accept only supported image types; anything else is rejected with an explanatory message.

[security] Uploads limited to supported images.

**Related:** REQ-FEAT-MANAGERECIPES

### NFR-008 · approved · source: requirements:nfr:NFR-008

Compatibility: the responsive site must work and remain usable on current desktop and mobile browsers.

[compatibility] Works on desktop and mobile browsers; mobile layouts avoid horizontal scrolling.

**Related:** REQ-FEAT-PLATFORM

### NFR-009 · approved · source: requirements:nfr:NFR-009

Performance: published recipe pages and photos must load quickly for visitors worldwide via a global CDN.

[performance] Fast recipe pages worldwide, served through a global content delivery network.

**Related:** REQ-FEAT-PLATFORM

### NFR-010 · approved · source: requirements:nfr:NFR-010

Availability: uploaded recipe photos must be stored durably in Amazon S3 so they remain available to serve.

[availability] Recipe photos stored durably in Amazon S3.

**Related:** REQ-FEAT-PLATFORM, REQ-SERVICES
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-16

**Capabilities in scope:** Public recipe pages with photos, ingredients and steps, Recipe details: difficulty, prep/cook time and servings, Browse recipes by category (cakes, breads, etc.), Keyword search across recipes, Filter recipes by difficulty and time, Protected admin area sign-in, Create, edit and delete recipes, Recipe photo uploads, Publish and unpublish recipes, Category management, Print-friendly recipe view, Share links to recipe pages (copy link and social share), Responsive layout for desktop and mobile browsers, Single administrator account, no additional admin users initially, Amazon S3 storage for uploaded recipe photos, Copy-link and social sharing to public recipe URLs, no email sending, Free access with no payments or subscriptions, Responsive web app only, no native mobile or desktop app

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The work behind your site is modest and well understood: serve published recipes to visitors, run keyword search and difficulty/time filters, and give the single admin secure create/edit/delete/publish actions plus photo uploads. FastAPI is a lean, quick-to-build fit for exactly this size of API, with no features you'd be paying to carry. |
| cloud | AWS | The site is served globally in English to a modest audience and stores admin-uploaded photos. AWS gives you one home for the app, the database and the recipe images (S3), and a global CDN to keep recipe pages fast for visitors wherever they are, while costs stay low at small traffic and grow only if the audience does. |
| database | PostgreSQL | Recipes are structured records (title, description, ingredients, steps, category, difficulty, times, servings) that fit neatly in tables, and your discovery features map directly onto what PostgreSQL does natively: category and difficulty/time filtering, plus built-in full-text keyword search good enough for a small, English, admin-curated catalogue. It covers search without adding a separate search service. |
| frontend | React | Your site is a responsive website for desktop and mobile browsers with a public reading experience (recipe pages, category browsing, search, filters, print-friendly view) and a separate admin editing area. React handles both well: polished, fast-loading recipe pages for visitors and a comfortable form-driven screen for the admin to enter titles, photos, ingredients and steps. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Public Recipe Viewing

Anonymous visitors can read full recipe pages without any account or login. Each recipe presents its title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: recipe fields are limited to those listed; no visitor accounts, comments, or ratings exist (comments and ratings are explicitly out of scope).

### US-001: View a full recipe page

**Priority:** critical

> As a anonymous visitor, I want to open a recipe and see its full details, so that I can follow the recipe to bake it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | a published recipe exists | I open the recipe page without signing in | I see the recipe title, photo(s), short description, ingredient list, step-by-step instructions, category, difficulty, prep/cook time, and servings |
| AC-002 | a recipe has more than one photo | I open the recipe page | I can view each of the recipe's photos |
| AC-003 | a recipe is unpublished or does not exist | I try to open its public page | the recipe content is not shown and I see a not-available/not-found response |

### US-002: Browse without an account

**Priority:** high

> As a anonymous visitor, I want to read any published recipe with no sign-up or login, so that I can use the site freely.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have never created an account and none is offered | I visit any published recipe page | the full recipe is readable without being prompted to register, log in, or provide personal data |

## EPIC-002: Recipe Discovery

Visitors find recipes via keyword search, browsing by category (e.g. cakes, breads), and filtering by difficulty and time. Only published recipes appear in discovery results.

### US-003: Keyword search across recipes

**Priority:** high

> As a anonymous visitor, I want to search recipes by keyword, so that I can quickly find a recipe I have in mind.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | published recipes exist whose title or description contains my keyword | I enter the keyword and run a search | I see a list of matching published recipes linking to their pages |
| AC-006 | no published recipe matches my keyword | I run the search | I see a clear 'no results' message rather than an error |
| AC-007 | a recipe is unpublished | I search for a keyword it would match | it does not appear in the search results |

### US-004: Browse recipes by category

**Priority:** high

> As a anonymous visitor, I want to browse recipes grouped by category such as cakes and breads, so that I can explore recipes of a type I'm interested in.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | categories with published recipes exist | I select a category | I see the published recipes that belong to that category |
| AC-009 | a category has no published recipes | I open that category | I see an empty-state message instead of an error |

### US-005: Filter recipes by difficulty and time

**Priority:** medium

> As a anonymous visitor, I want to filter recipes by difficulty and by prep/cook time, so that I can find recipes that match my skill level and available time.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a list or category of published recipes is shown | I apply a difficulty filter and/or a time filter | the list updates to show only published recipes matching the selected criteria |
| AC-011 | I have filters applied | I clear the filters | the full unfiltered list of published recipes is shown again |

## EPIC-003: Print and Share Recipes

Visitors can open a print-friendly view of a recipe and share a link to its public page by copying the link or using social sharing. Assumption: sharing is copy-link / social share to the recipe's public URL only; no email-sending service is provided.

### US-006: Print-friendly recipe view

**Priority:** medium

> As a anonymous visitor, I want a print-friendly view of a recipe, so that I can print or save a clean copy to use while baking.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I am viewing a published recipe | I choose the print-friendly view and print | the printed output shows the title, ingredients, instructions, difficulty, prep/cook time and servings without site navigation and other non-essential page elements |

### US-007: Share a link to a recipe

**Priority:** low

> As a anonymous visitor, I want to copy a recipe's link or share it to social platforms, so that I can send the recipe to others.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am viewing a published recipe | I use the copy-link action | the recipe's public URL is copied so I can paste it elsewhere |
| AC-014 | I am viewing a published recipe | I use a social share action | I am taken to share the recipe's public URL on the chosen social platform |
| AC-015 | the site offers no email-sending feature | I look for sharing options | only copy-link and social share options are presented |

## EPIC-004: Admin Authentication

A single administrator signs into a protected admin area to manage recipes and categories. Assumption: authentication is a simple email/password login and a single admin account is sufficient initially; there are no additional admin users and no public visitor accounts. Sessions are stated as checkable outcomes without prescribing a cookie mechanism.

### US-008: Admin sign-in

**Priority:** critical

> As a administrator, I want to sign in with my email and password, so that I can access the admin area to manage content.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | I am the registered administrator | I submit my correct email and password | I am signed in and can reach the admin area |
| AC-017 | I submit an incorrect email or password | I attempt to sign in | I am not signed in and I see an error that does not reveal which field was wrong |
| AC-018 | the system stores admin credentials | a password is saved | it is stored only in hashed form and never in plain text |

### US-009: Protect the admin area

**Priority:** critical

> As a administrator, I want the admin area and its actions to be accessible only when signed in, so that unauthorised people cannot change recipes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I am not signed in | I try to open an admin page or perform an admin action | I am denied access and directed to sign in |
| AC-020 | I am signed in | my session expires or I sign out | my admin access ends and I must sign in again to continue |

## EPIC-005: Recipe Management

The administrator creates, edits, deletes, and publishes/unpublishes recipes, including uploading photos stored in Amazon S3. Each recipe captures title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings. Assumption: standard CRUD with no approval workflow; content is entered fresh with no data import.

### US-010: Create a recipe

**Priority:** critical

> As a administrator, I want to create a new recipe with all its details, so that visitors can read it once published.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I am signed into the admin area | I enter a title, short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time, and servings and save | the recipe is saved and appears in the admin recipe list |
| AC-022 | I leave a required field empty | I try to save the recipe | the recipe is not saved and I see which required fields are missing |
| AC-023 | I have just created a recipe | I save it | it is not visible to the public until I publish it |

### US-011: Edit a recipe

**Priority:** high

> As a administrator, I want to edit an existing recipe, so that I can correct or update its details.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | an existing recipe | I change any of its fields and save | the updated details are stored and shown on the recipe |
| AC-025 | an edited recipe is already published | I save my changes | the public recipe page reflects the updated details |

### US-012: Delete a recipe

**Priority:** medium

> As a administrator, I want to delete a recipe, so that I can remove content that is no longer wanted.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | an existing recipe | I confirm deletion | the recipe is removed and no longer appears in the admin list or on the public site |
| AC-027 | I start deleting a recipe | I am asked to confirm and I cancel | the recipe is not deleted |

### US-013: Upload recipe photos

**Priority:** high

> As a administrator, I want to upload one or more photos for a recipe, so that visitors can see what the recipe looks like.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I am creating or editing a recipe | I upload one or more image files | the images are stored in Amazon S3 and displayed with the recipe |
| AC-029 | a recipe has an uploaded photo I no longer want | I remove it | it is no longer shown with the recipe |
| AC-030 | I try to upload a file that is not a supported image | I submit the upload | the upload is rejected and I see an explanatory message |

### US-014: Publish and unpublish recipes

**Priority:** high

> As a administrator, I want to publish and unpublish recipes, so that I control which recipes are visible to the public.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | an unpublished recipe | I publish it | it becomes visible on the public site and appears in search, category browsing, and filters |
| AC-032 | a published recipe | I unpublish it | it is removed from the public site and from discovery results while remaining editable in the admin area |

## EPIC-006: Category Management

The administrator manages the categories (e.g. cakes, breads) used to classify and browse recipes. No approval workflow or multiple admin roles.

### US-015: Manage categories

**Priority:** medium

> As a administrator, I want to create, rename, and delete recipe categories, so that recipes are organised for browsing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | I am signed into the admin area | I create a new category with a name | the category becomes available to assign to recipes and to browse |
| AC-034 | an existing category | I rename it | the new name is shown wherever the category appears |
| AC-035 | a category has recipes assigned to it | I try to delete it | I am warned about the affected recipes and the deletion only proceeds after I confirm |

## EPIC-007: Platform and Access

The product is delivered as a responsive web application that works on desktop and mobile browsers, is free to use with no payments, and collects no personal data from visitors. Assumptions: responsive web app only (no native app); free with no payments or subscriptions; served globally in English with minimal data-protection requirements since no visitor personal data is collected.

### US-016: Responsive layout

**Priority:** high

> As a anonymous visitor, I want the site to adapt to my device, so that I can read recipes comfortably on desktop or mobile.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | I open the site on a mobile phone | I view a recipe or browse | the layout adapts to the small screen and remains usable without horizontal scrolling |
| AC-037 | I open the site on a desktop browser | I view a recipe or browse | the layout uses the wider screen appropriately and remains usable |

### US-017: Free access with no payments

**Priority:** medium

> As a anonymous visitor, I want to use the entire site for free, so that I can access recipes without paying.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | I am using any part of the public site | I browse, search, view, print, or share recipes | I am never asked to pay, subscribe, or enter billing details |
<!-- sdlc:auto:end epics -->
