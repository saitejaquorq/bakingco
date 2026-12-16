# Data Model

<!-- sdlc:auto:start entities -->
### admin_users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | varchar | False | — | False |
| password_hash | varchar | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| admin_user_id | uuid | False | admin_users.id | False |
| token_hash | varchar | False | — | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### categories

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |
| slug | varchar | False | — | False |
| created_at | timestamptz | False | — | False |

### recipes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| title | varchar | False | — | False |
| slug | varchar | False | — | False |
| description | text | False | — | False |
| ingredients | jsonb | False | — | False |
| steps | jsonb | False | — | False |
| category_id | uuid | False | categories.id | True |
| difficulty | varchar | False | — | False |
| prep_time_minutes | integer | False | — | False |
| cook_time_minutes | integer | False | — | False |
| servings | integer | False | — | False |
| search_vector | tsvector | False | — | True |
| is_published | boolean | False | — | False |
| published_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### recipe_photos

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| recipe_id | uuid | False | recipes.id | False |
| s3_key | varchar | False | — | False |
| content_type | varchar | False | — | False |
| position | integer | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| categories | recipes | one-to-many |
| recipes | recipe_photos | one-to-many |
| admin_users | sessions | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  admin_users {
    uuid id PK
    varchar email
    varchar password_hash
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid admin_user_id FK
    varchar token_hash
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  categories {
    uuid id PK
    varchar name
    varchar slug
    timestamptz created_at
  }
  recipes {
    uuid id PK
    varchar title
    varchar slug
    text description
    jsonb ingredients
    jsonb steps
    uuid category_id FK
    varchar difficulty
    integer prep_time_minutes
    integer cook_time_minutes
    integer servings
    tsvector search_vector
    boolean is_published
    timestamptz published_at
    timestamptz created_at
    timestamptz updated_at
  }
  recipe_photos {
    uuid id PK
    uuid recipe_id FK
    varchar s3_key
    varchar content_type
    integer position
    timestamptz created_at
  }
  categories ||--o{ recipes : "one-to-many"
  recipes ||--o{ recipe_photos : "one-to-many"
  admin_users ||--o{ sessions : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
