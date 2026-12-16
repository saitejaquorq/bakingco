# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK-001 · approved · source: requirements:technology-stack

Product owner approved a lean, fixed technology stack sized to a small, admin-curated recipe catalogue.

Backend: FastAPI 0.115 - lean fit for serving published recipes, keyword search, difficulty/time filters and admin CRUD/upload actions. Cloud: AWS - single home for app, database and S3 photo storage plus a global CDN for fast recipe pages worldwide, low cost at small scale. Database: PostgreSQL 16 - structured recipe records and native category/difficulty/time filtering plus built-in full-text search, avoiding a separate search service. Frontend: React 19 - handles both the public reading experience (recipe pages, browsing, search, filters, print view) and the admin form-driven editing screens. Requirements version 1, status approved.

### REQ-SVC-001 · approved · source: requirements:services

Amazon S3 approved as the sole runtime service, used to durably and cheaply store admin-uploaded recipe photos outside the database.

Service: Amazon S3 (SaaS). Required environment variables: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET. Rationale: admin uploads one or more photos per recipe; S3 holds image files durably and serves them fast, keeping large files out of PostgreSQL. API keys needed by the app: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET (values not provided here; must be set as <aws-access-key-id>, <aws-secret-access-key>, <aws-region>, <s3-bucket-name> at deploy/configuration time, never hardcoded).

**Related:** REQ-FEAT-MANAGERECIPES

### REQ-SCOPE-001 · approved · source: requirements:scope

Delivery scope is a lightweight, free, responsive web app for public recipe browsing and single-admin content management; visitor comments/ratings are explicitly excluded.

In scope: public recipe pages with photos/ingredients/steps and details (difficulty, prep/cook time, servings); browse by category; keyword search; filter by difficulty and time; protected admin sign-in; create/edit/delete recipes; photo uploads to S3; publish/unpublish; category management; print-friendly view; copy-link and social share (no email sending); responsive desktop/mobile layout; single administrator account only, no additional admin users; free access with no payments or subscriptions; responsive web app only, no native app. Out of scope: visitor comments and ratings on recipes - not to be designed or built.

### REQ-FEAT-VIEWING · approved · source: requirements:functional:Viewing recipes

Covers how anonymous visitors view published recipes and how unpublished/missing recipes are hidden.

- View a full recipe: anyone can open a published recipe and see title, photo(s), short description, ingredients, step-by-step instructions, category, difficulty, prep/cook time and servings; multiple photos are each viewable.
- Hide unavailable recipes: unpublished or non-existent recipes show no content and return a clear not-available/not-found response.
- Read without an account: visitors read freely with no sign-up, login, or personal data requested.

**Related:** REQ-SCOPE-001

### REQ-FEAT-FINDING · approved · source: requirements:functional:Finding recipes

Covers keyword search, category browsing, and difficulty/time filtering across published recipes.

- Keyword search: search by title or description with matching published recipes linking to their pages; clear 'no results' message when nothing matches; unpublished recipes never appear.
- Browse by category: pick a category (e.g. cakes, breads) to see its published recipes; empty-state message when a category has none.
- Filter by difficulty and time: narrow a list or category by difficulty and prep/cook time, with an option to clear filters back to the full list.

**Related:** REQ-SCOPE-001

### REQ-FEAT-PRINTSHARE · approved · source: requirements:functional:Print & share

Covers the print-friendly recipe view and copy-link/social sharing of recipe pages.

- Print-friendly recipe view: prints title, ingredients, instructions, difficulty, prep/cook time and servings without site navigation or other non-essential elements.
- Copy link and social share: visitors can copy a recipe's public URL or share it to a chosen social platform; only these two sharing options are offered, no email sending.

**Related:** REQ-SCOPE-001

### REQ-FEAT-ADMINSIGNIN · approved · source: requirements:functional:Admin sign-in

Covers the single administrator's sign-in and protection of the admin area.

- Admin sign-in: single administrator signs in with email and password; an incorrect email or password keeps them signed out with an error that does not reveal which field was wrong.
- Protected admin access: admin area and all its actions are reachable only while signed in; otherwise access is denied and the person is sent to sign in; session expiry or sign-out ends access until re-authentication.

**Related:** REQ-SCOPE-001

### REQ-FEAT-MANAGERECIPES · approved · source: requirements:functional:Managing recipes

Covers admin creation, editing, deletion, photo management, and publish/unpublish control of recipes.

- Create a recipe: admin enters title, short description, ingredients, instructions, category, difficulty, prep/cook time and servings; required fields block save when empty and missing ones are shown; new recipes stay hidden from the public until published.
- Edit a recipe: any field can be changed and saved; published recipes reflect changes immediately on their public page.
- Delete a recipe: deletion requires confirmation, removes the recipe from admin list and public site; cancelling leaves it untouched.
- Upload and remove photos: one or more images stored in Amazon S3 and shown with the recipe; photos can be removed; unsupported file types are rejected with an explanatory message.
- Publish and unpublish recipes: publishing makes a recipe visible on the public site and in discovery (search, category, filters); unpublishing removes it from the public site and discovery while keeping it editable in admin.

**Related:** REQ-SCOPE-001, REQ-SVC-001

### REQ-FEAT-MANAGECATEGORIES · approved · source: requirements:functional:Managing categories

Covers admin management of the categories used to classify and browse recipes.

- Manage categories: admin can create, rename and delete categories used to classify and browse recipes. Deleting a category that has recipes assigned warns about the affected recipes and proceeds only after confirmation.

**Related:** REQ-SCOPE-001

### REQ-FEAT-PLATFORMACCESS · approved · source: requirements:functional:Platform & access

Covers responsive layout across devices and fully free access with no payments.

- Responsive layout: site adapts so recipes and browsing remain usable on mobile without horizontal scrolling, and uses wider desktop screens appropriately.
- Free access with no payments: visitors can browse, search, view, print and share recipes without ever being asked to pay, subscribe, or enter billing details.

**Related:** REQ-SCOPE-001

### NFR-001 · approved · source: requirements:NFR-001

Admin passwords must be stored only in hashed form, never in plain text.

[security] The administrator's password is stored only in hashed form and never in plain text.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-002 · approved · source: requirements:NFR-002

A failed sign-in must not reveal whether the email or password was incorrect.

[security] A failed sign-in keeps the administrator signed out and shows an error that does not reveal whether the email or the password was wrong.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-003 · approved · source: requirements:NFR-003

Every admin page and action requires an active sign-in session.

[security] Every admin page and admin action is accessible only while signed in; anyone not signed in is denied access and directed to sign in.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-004 · approved · source: requirements:NFR-004

Admin access must end on sign-out or session expiry, requiring re-authentication.

[security] When the administrator signs out or the session expires, admin access ends and they must sign in again to continue.

**Related:** REQ-FEAT-ADMINSIGNIN

### NFR-005 · approved · source: requirements:NFR-005

Unpublished recipes and admin-only content must never be visible on the public site or in discovery.

[privacy] Unpublished recipes and admin-only content are never shown on the public site or in search, category browsing or filter results; only published recipes are exposed to visitors.

**Related:** REQ-FEAT-VIEWING, REQ-FEAT-FINDING, REQ-FEAT-MANAGERECIPES

### NFR-006 · approved · source: requirements:NFR-006

The public site must collect no personal data and require no account to read recipes.

[privacy] The public site collects no personal data from visitors and requires no account, registration or login to read recipes.

**Related:** REQ-FEAT-VIEWING

### NFR-007 · approved · source: requirements:NFR-007

Photo uploads must accept only supported image files, rejecting others with an explanatory message.

[security] Photo uploads accept only supported image files; any other file type is rejected with an explanatory message.

**Related:** REQ-FEAT-MANAGERECIPES, REQ-SVC-001

### NFR-008 · approved · source: requirements:NFR-008

The site must remain usable on current desktop and mobile browsers without horizontal scrolling on mobile.

[compatibility] The responsive website works and remains usable on current desktop and mobile browsers, with mobile layouts avoiding horizontal scrolling.

**Related:** REQ-FEAT-PLATFORMACCESS

### NFR-009 · approved · source: requirements:NFR-009

Recipe pages and photos must load quickly worldwide via a global CDN.

[performance] Published recipe pages and their photos load quickly for visitors anywhere in the world, served through a global content delivery network.

**Related:** REQ-STACK-001, REQ-FEAT-VIEWING

### NFR-010 · approved · source: requirements:NFR-010

Uploaded recipe photos must be stored durably in Amazon S3.

[availability] Uploaded recipe photos are stored durably in Amazon S3 so they remain available to serve with their recipes.

**Related:** REQ-SVC-001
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
