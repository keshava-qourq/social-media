# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | varchar(320) unique, stored lower-cased | False | — | False |
| password_hash | varchar(255) bcrypt salted hash - plain password never stored or logged (NFR-001) | False | — | False |
| display_name | varchar(50) | False | — | False |
| bio | varchar(160) | False | — | True |
| avatar_url | text - reserved for the approved S3 profile-picture store, unused at this scope | False | — | True |
| terms_accepted_at | timestamptz - GDPR record of consent (NFR-013) | False | — | False |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | char(64) unique - SHA-256 of the opaque bearer token, raw token never stored | False | — | False |
| created_at | timestamptz | False | — | False |
| last_seen_at | timestamptz - session rejected after 30 days idle (NFR-004) | False | — | False |
| revoked_at | timestamptz - set on sign-out for this device only | False | — | True |
| user_agent | varchar(255) | False | — | True |

### posts

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| author_id | uuid ON DELETE CASCADE | False | users.id | False |
| body | varchar(500) - plain text, never editable | False | — | False |
| created_at | timestamptz - index on (created_at DESC, id DESC) for keyset feeds | False | — | False |

### comments

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| post_id | uuid ON DELETE CASCADE | False | posts.id | False |
| author_id | uuid ON DELETE CASCADE | False | users.id | False |
| body | varchar(300) - plain text, never editable | False | — | False |
| created_at | timestamptz - index on (post_id, created_at ASC) | False | — | False |

### likes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| post_id | uuid ON DELETE CASCADE | True | posts.id | False |
| user_id | uuid ON DELETE CASCADE | True | users.id | False |
| created_at | timestamptz | False | — | False |

### follows

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| follower_id | uuid ON DELETE CASCADE | True | users.id | False |
| followee_id | uuid ON DELETE CASCADE - CHECK follower_id <> followee_id | True | users.id | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | posts | one-to-many |
| users | comments | one-to-many |
| posts | comments | one-to-many |
| posts | likes | one-to-many |
| users | likes | one-to-many |
| users | follows | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    varchar_320__unique__stored_lower_cased email
    varchar_255__bcrypt_salted_hash___plain_password_never_stored_or_logged__NFR_001_ password_hash
    varchar_50_ display_name
    varchar_160_ bio
    text___reserved_for_the_approved_S3_profile_picture_store__unused_at_this_scope avatar_url
    timestamptz___GDPR_record_of_consent__NFR_013_ terms_accepted_at
    timestamptz created_at
    timestamptz updated_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    char_64__unique___SHA_256_of_the_opaque_bearer_token__raw_token_never_stored token_hash
    timestamptz created_at
    timestamptz___session_rejected_after_30_days_idle__NFR_004_ last_seen_at
    timestamptz___set_on_sign_out_for_this_device_only revoked_at
    varchar_255_ user_agent
  }
  posts {
    uuid id PK
    uuid_ON_DELETE_CASCADE author_id FK
    varchar_500____plain_text__never_editable body
    timestamptz___index_on__created_at_DESC__id_DESC__for_keyset_feeds created_at
  }
  comments {
    uuid id PK
    uuid_ON_DELETE_CASCADE post_id FK
    uuid_ON_DELETE_CASCADE author_id FK
    varchar_300____plain_text__never_editable body
    timestamptz___index_on__post_id__created_at_ASC_ created_at
  }
  likes {
    uuid_ON_DELETE_CASCADE post_id PK,FK
    uuid_ON_DELETE_CASCADE user_id PK,FK
    timestamptz created_at
  }
  follows {
    uuid_ON_DELETE_CASCADE follower_id PK,FK
    uuid_ON_DELETE_CASCADE___CHECK_follower_id____followee_id followee_id PK,FK
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ posts : "one-to-many"
  users ||--o{ comments : "one-to-many"
  posts ||--o{ comments : "one-to-many"
  posts ||--o{ likes : "one-to-many"
  users ||--o{ likes : "one-to-many"
  users ||--o{ follows : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
