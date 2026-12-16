# Data Model

<!-- sdlc:auto:start entities -->
### admin_user

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | False |
| created_at | timestamptz | False | — | False |

### admin_session

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| admin_user_id | uuid | False | admin_user.id | False |
| token_hash | text | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### category

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | text | False | — | False |
| slug | text | False | — | False |
| created_at | timestamptz | False | — | False |

### recipe

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| title | text | False | — | False |
| slug | text | False | — | False |
| short_description | text | False | — | False |
| category_id | uuid | False | category.id | True |
| difficulty | text | False | — | False |
| prep_time_minutes | integer | False | — | False |
| cook_time_minutes | integer | False | — | False |
| servings | integer | False | — | False |
| is_published | boolean | False | — | False |
| search_vector | tsvector | False | — | True |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### recipe_ingredient

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| recipe_id | uuid | False | recipe.id | False |
| position | integer | False | — | False |
| text | text | False | — | False |

### recipe_step

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| recipe_id | uuid | False | recipe.id | False |
| position | integer | False | — | False |
| instruction | text | False | — | False |

### recipe_photo

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| recipe_id | uuid | False | recipe.id | False |
| s3_key | text | False | — | False |
| content_type | text | False | — | False |
| position | integer | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| admin_user | admin_session | one-to-many |
| category | recipe | one-to-many |
| recipe | recipe_ingredient | one-to-many |
| recipe | recipe_step | one-to-many |
| recipe | recipe_photo | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  admin_user {
    uuid id PK
    citext email
    text password_hash
    timestamptz created_at
  }
  admin_session {
    uuid id PK
    uuid admin_user_id FK
    text token_hash
    timestamptz expires_at
    timestamptz revoked_at
    timestamptz created_at
  }
  category {
    uuid id PK
    text name
    text slug
    timestamptz created_at
  }
  recipe {
    uuid id PK
    text title
    text slug
    text short_description
    uuid category_id FK
    text difficulty
    integer prep_time_minutes
    integer cook_time_minutes
    integer servings
    boolean is_published
    tsvector search_vector
    timestamptz created_at
    timestamptz updated_at
  }
  recipe_ingredient {
    uuid id PK
    uuid recipe_id FK
    integer position
    text text
  }
  recipe_step {
    uuid id PK
    uuid recipe_id FK
    integer position
    text instruction
  }
  recipe_photo {
    uuid id PK
    uuid recipe_id FK
    text s3_key
    text content_type
    integer position
    timestamptz created_at
  }
  admin_user ||--o{ admin_session : "one-to-many"
  category ||--o{ recipe : "one-to-many"
  recipe ||--o{ recipe_ingredient : "one-to-many"
  recipe ||--o{ recipe_step : "one-to-many"
  recipe ||--o{ recipe_photo : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
