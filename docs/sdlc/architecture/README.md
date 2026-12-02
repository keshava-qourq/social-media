# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-000 · approved · source: architecture:summary

Circle is a responsive social web app built on a React 19 SPA, a FastAPI 0.115 JSON API and a single PostgreSQL 16 database, hosted on AWS in eu-west-1 for GDPR data residency. SPA and API run on two separate origins, so authentication uses server-side sessions with an opaque bearer token. All product features are plain relational queries over six tables. Architecture status: approved, version 1.

Approved architecture overview (version 1):
- Topology: React 19 single-page frontend + FastAPI 0.115 JSON API + one PostgreSQL 16 database, all in AWS eu-west-1 (EU region chosen for GDPR data residency).
- Two-origin setup: the SPA and the API are served from separate origins. Sign-in returns an opaque bearer token in the response body; the frontend stores it and sends `Authorization: Bearer <session-token>` on every call.
- Session lifetime: sign-out or idle expiry after 30 days revokes the token server-side, without affecting other devices.
- Feature surface, all implemented as plain relational queries: profiles; posts capped at 500 characters; flat comments capped at 300 characters; one-per-member toggleable likes; follows; Home and Discover feeds; member-name search.
- Feeds are read live with keyset (cursor) pagination at 20 posts per page, so no post is repeated or skipped while scrolling.
- Security posture: passwords stored only as bcrypt salted hashes; every content endpoint rejects requests without a valid session; delete is author-only and there is no edit path at all.
- Deferred-but-provisioned: the approved SendGrid and Amazon S3 services are provisioned and configured as approved, even though the stories that would use them (verification/reset email, profile pictures) are explicitly deferred at this lightweight scope.

**Related:** ARCH-TEC-001, ARCH-TEC-002, ARCH-TEC-003, ARCH-TEC-004, ARCH-CMP-001, ARCH-CMP-002, ARCH-CMP-003

### ARCH-TEC-001 · approved · source: architecture:technology_decision:Frontend

React 19 was chosen for the frontend over Vue 3, Svelte and plain server-rendered templates. The deciding factor is the amount of live client state: infinite-scrolling feed, instant like toggle, live character counter, in-place follow-button updates in search. The app ships as a static SPA bundle.

Decision: React 19.
Alternatives considered: Vue 3, Svelte, plain server-rendered templates.
Rationale as stated:
- Circle's screens are live and interactive — an infinite-scrolling feed, a like that toggles instantly, a composer with a live character counter, a search box that updates follow buttons in place. React 19 holds that client state naturally.
- Ships as a static SPA bundle to S3/CloudFront, with VITE_API_BASE_URL pointing at the API origin.
- Responsive layouts from 360px to 1280px are plain CSS inside the same component tree.
- React escapes member text by default, which backs the plain-text rendering rule (NFR-007).

**Related:** ARCH-CMP-001, ARCH-DEP-001

### ARCH-TEC-002 · approved · source: architecture:technology_decision:Backend

FastAPI 0.115 on Python 3.12 was chosen over Django REST Framework, Flask and Litestar. Every Circle operation is a small typed JSON endpoint, and Pydantic schemas enforce the exact field limits the stories name. A single dependency resolves the bearer session token for all protected routes.

Decision: FastAPI 0.115 (Python 3.12).
Alternatives considered: Django REST Framework, Flask, Litestar.
Rationale as stated:
- Every operation Circle needs is a small, typed JSON endpoint: signup, login, logout, posts, likes, comments, follows, feeds and search.
- Pydantic schemas enforce the exact limits the stories name: password >= 10 characters, display name 1-50, bio 0-160, post 1-500, comment 1-300.
- A single dependency resolves the bearer session token and attaches the member to every protected route.
- Built-in CORS middleware configures the two-origin setup in one place.
- The generated OpenAPI document feeds the setup guide.

**Related:** ARCH-CMP-002, ARCH-API-001, ARCH-DEP-002

### ARCH-TEC-003 · approved · source: architecture:technology_decision:Database

PostgreSQL 16 was chosen over MySQL 8, SQLite and DynamoDB because Circle is almost entirely relationships. Composite primary keys enforce one like per member per post and one follow per pair, ON DELETE CASCADE cleans up a deleted post, and ILIKE over a pg_trgm index removes the need for a separate search service.

Decision: PostgreSQL 16.
Alternatives considered: MySQL 8, SQLite, DynamoDB.
Rationale as stated:
- Circle is almost entirely relationships: who follows whom, who liked what, which comment belongs to which post.
- Composite primary keys enforce one like per member per post and one follow per pair.
- ON DELETE CASCADE removes a post's likes and comments with the post.
- Both feeds are answered with one indexed keyset query each.
- Case-insensitive name search is ILIKE over a pg_trgm index inside the same database — no separate search service is needed.
- RDS encryption at rest and EU-region hosting satisfy GDPR (NFR-013).

**Related:** ARCH-CMP-003, ARCH-ENT-001, ARCH-DEP-003

### ARCH-TEC-004 · approved · source: architecture:technology_decision:Cloud

AWS was chosen over Google Cloud, Azure and Fly.io. All of Circle lands in a single eu-west-1 account, giving EU data residency for GDPR plus the object storage named on the approved service list, with nothing custom to arrange.

Decision: AWS (single account, eu-west-1).
Alternatives considered: Google Cloud, Azure, Fly.io.
Rationale as stated:
- CloudFront + S3 for the SPA.
- App Runner for the FastAPI service.
- RDS PostgreSQL 16 for the data.
- A private S3 bucket for the approved profile-picture store.
- Secrets Manager for credentials.
- One region (eu-west-1) gives the EU residency GDPR requires and the object storage the approved service list names, side by side, with nothing custom to arrange.

**Related:** ARCH-DEP-001, ARCH-DEP-002, ARCH-DEP-003, ARCH-DEP-004, ARCH-DEP-005

### ARCH-CMP-001 · approved · source: architecture:component:web_app

Circle Web App (SPA), built with React 19. It is the full user-facing surface: landing, terms/privacy, signup, sign-in, Home and Discover feeds with infinite scroll, post composer, post detail with comments, profiles, profile editing and member search. It holds the opaque session token and attaches it to every API call.

Component: web_app — Circle Web App (SPA).
Technology: React 19.
Responsibilities as stated:
- Screens: landing, terms/privacy, signup, sign-in, Home feed, Discover feed (both with infinite scroll), post composer, post detail with comments, profiles, profile editing, member search.
- Stores the opaque session token and sends it as an Authorization bearer header on every API call.
- Renders all member text as plain text with line breaks preserved.
- Profiles render initial-based avatars drawn in the SPA (no uploaded images at this scope).
- Responsive layouts from 360px to 1280px.

**Related:** ARCH-TEC-001, ARCH-DEP-001, ARCH-PTH-002

### ARCH-CMP-002 · approved · source: architecture:component:api

Circle API, a FastAPI 0.115 (Python 3.12) JSON HTTP service. It covers authentication and sessions, profiles, posts, likes, comments, follows, feeds and member search, and owns every authorisation and validation rule in the product.

Component: api — Circle API.
Technology: FastAPI 0.115 (Python 3.12).
Responsibilities as stated:
- JSON HTTP API for authentication and sessions, profiles, posts, likes, comments, follows, feeds and member search.
- Owns all authorisation rules: author-only delete, no edit path, members-only content.
- Owns validation: password length, and the 500 (post) / 300 (comment) / 50 (display name) / 160 (bio) character caps.
- Owns CORS configuration for the SPA origin.
- Owns keyset pagination of feeds.

**Related:** ARCH-TEC-002, ARCH-DEP-002, ARCH-API-001, ARCH-API-002, ARCH-API-003, ARCH-API-004, ARCH-API-005

### ARCH-CMP-003 · approved · source: architecture:component:database

Circle Database, a single PostgreSQL 16 relational store holding members, sessions, posts, comments, likes and follows. It enforces uniqueness and referential integrity directly, cascades deletes from a post to its likes and comments, and is encrypted at rest for GDPR.

Component: database — Circle Database.
Technology: PostgreSQL 16.
Responsibilities as stated:
- Single relational store for members, sessions, posts, comments, likes and follows.
- Enforces uniqueness: one email per member, one like per member per post, one follow per pair.
- Enforces referential integrity and cascading delete of a post's likes and comments.
- Encrypted at rest for GDPR.

**Related:** ARCH-TEC-003, ARCH-DEP-003, ARCH-ENT-001, ARCH-ENT-005, ARCH-ENT-006

### ARCH-CMP-004 · approved · source: architecture:component:object_store

Profile Image Store: a private Amazon S3 bucket in eu-west-1, provisioned and wired as approved, reserved for member profile pictures. No upload path is built at this scope because profile pictures are deferred.

Component: object_store — Profile Image Store.
Technology: Amazon S3 (AWS, eu-west-1).
As stated:
- Private bucket reserved for member profile pictures; provisioned and wired as approved.
- No upload path is built at this scope — profile pictures are deferred.
- In the meantime, profiles render initial-based avatars drawn in the SPA.
Note: the users table still carries an avatar_url column (see ARCH-ENT-001).

**Related:** ARCH-DEP-004, ARCH-CMP-001

### ARCH-CMP-005 · approved · source: architecture:component:email_service

Transactional Email Provider (SendGrid), configured as approved as the outbound transactional email channel. No message is sent at this scope because email verification and password reset are deferred; an operator resets passwords manually per the runbook.

Component: email_service — Transactional Email Provider.
Technology: SendGrid.
As stated:
- Outbound transactional email channel, configured as approved.
- No message is sent at this scope — email verification and password reset are deferred.
- Interim process: an operator resets passwords manually per the runbook.
- Deployment node: SendGrid SaaS with an EU sending subuser, reached over its HTTPS API (configured but not called at this scope).

**Related:** ARCH-DEP-006

### ARCH-PTH-001 · approved · source: architecture:critical_path:Signup and session creation

Critical path for creating an account and starting a session. The API normalises the email, rejects duplicates with a sign-in hint, bcrypt-hashes the password, records terms acceptance, and stores only a SHA-256 hash of a random opaque token in a new session row. The raw token plus the profile are returned in the body and the SPA routes to the Home feed.

Signup and session creation:
1. Visitor submits email, password (>= 10 chars), display name and terms acceptance.
2. The API normalises the email.
3. A duplicate email is rejected with a sign-in hint.
4. The password is hashed with bcrypt (salted hash is the only password material stored).
5. terms_accepted_at is recorded on the member row.
6. A session row is created holding only a SHA-256 hash of a random opaque token.
7. The response body returns the raw token plus the profile.
8. The SPA stores the token and routes to the Home feed.
Sign-in variant:
- Follows the same session-creation step.
- A wrong password and an unknown address both return one identical generic message (no account enumeration).

**Related:** ARCH-API-001, ARCH-ENT-001, ARCH-ENT-002, ARCH-PTH-002

### ARCH-PTH-002 · approved · source: architecture:critical_path:Authenticated request and sign-out

Critical path for every members-only request. A bearer dependency hashes the presented token, loads a non-revoked session whose last_seen_at is within 30 days, slides last_seen_at forward and attaches the member. Missing, revoked or stale tokens return 401; sign-out revokes only the presented session.

Authenticated request:
- Every members-only route depends on a bearer dependency.
- The dependency hashes the presented token, loads a non-revoked session whose last_seen_at is within 30 days, slides last_seen_at forward, and attaches the member to the request.
- Missing, revoked or stale tokens return 401 with no member data and the header X-Robots-Tag: noindex.
- On 401 the SPA clears local state and routes to sign-in, remembering the requested path so it can return there after a successful sign-in.
Sign-out:
- Revokes only the presented session row, leaving other devices signed in.

**Related:** ARCH-API-001, ARCH-ENT-002, ARCH-CMP-002

### ARCH-PTH-003 · approved · source: architecture:critical_path:Home and Discover feeds with keyset infinite scroll

Critical path for both feeds. A feed page is one SQL read ordered by (created_at DESC, id DESC) and limited to 21 rows to detect whether more exist. The cursor is the (created_at, id) of the last row returned, so posts published mid-scroll never shift the window — no duplicates, no gaps.

Home and Discover feeds with keyset infinite scroll:
- A feed page is one SQL read.
- Home selects posts whose author is the member or is followed by the member.
- Discover selects all posts.
- Both order by (created_at DESC, id DESC) and limit to 21 rows to detect whether more exist (page size 20).
- The cursor is the (created_at, id) of the last row returned, so posts published while scrolling never shift the window — no duplicates and no gaps.
- Like and comment counts and the viewer's liked flag come from aggregate subqueries in the same statement.
- An empty first page returns an empty list with has_more false, so the SPA renders the correct empty state rather than a spinner.

**Related:** ARCH-API-003, ARCH-ENT-003, ARCH-ENT-005, ARCH-ENT-006

### ARCH-PTH-004 · approved · source: architecture:critical_path:Post lifecycle, like toggle and comments

Critical path for posts, likes and comments. Posts are trimmed and capped at 500 characters; delete is author-only and cascades to likes and comments; likes use INSERT ... ON CONFLICT DO NOTHING so repeated taps count once; comments are capped at 300 characters and returned oldest first. No route anywhere accepts a body update.

Post lifecycle:
- Creating a post trims the body, rejects empty or whitespace-only text and anything over 500 characters, and returns the stored row.
- Deleting is author-only: a non-author receives 403 and the row is untouched.
- The author's delete removes the post and, by ON DELETE CASCADE, its likes and comments.
- A link to a deleted post returns 404 so the SPA shows 'this post is no longer available'.
Like toggle:
- Liking inserts into likes with INSERT ... ON CONFLICT DO NOTHING against the (post_id, user_id) primary key, so repeated taps count once.
- Unliking deletes that row.
Comments:
- Capped at 300 characters.
- Returned oldest first as a flat list.
Edit policy:
- No route anywhere accepts a body update for a post or a comment.

**Related:** ARCH-API-004, ARCH-API-005, ARCH-ENT-003, ARCH-ENT-004, ARCH-ENT-005

### ARCH-PTH-005 · approved · source: architecture:critical_path:Member search and follow toggle

Critical path for finding members and following them. Search is a case-insensitive substring match on display_name only (ILIKE over a trigram index), capped at 20 results per page, returning the viewer's follow state. Follows use the pair as primary key so duplicates never double-count, and self-follow is refused by both a DB CHECK and an API guard.

Member search:
- Case-insensitive substring match on display_name only, using ILIKE with a trigram index.
- Never matches on bio, post text or email.
- Capped at 20 results per page.
- Returns name, bio snippet and the viewer's follow state so the button renders correctly.
Follow toggle:
- Following inserts into follows with the (follower_id, followee_id) pair as primary key, so duplicates never double-count.
- A database CHECK plus an API guard refuse self-follow.
- The SPA updates only the pressed row's button state, so search results are not lost.

**Related:** ARCH-API-002, ARCH-ENT-001, ARCH-ENT-006

### ARCH-ENT-001 · approved · source: architecture:entity:users

The users table is the member record: identity, credentials and profile. It stores the bcrypt password hash only, the display name and bio shown on profiles, terms acceptance time, and an avatar_url column reserved for the deferred profile-picture feature.

Entity: users
Columns: id, email, password_hash, display_name, bio, avatar_url, terms_accepted_at, created_at, updated_at
Rules as stated:
- One email per member (uniqueness enforced by the database); email is normalised by the API on signup.
- password_hash holds a bcrypt salted hash only.
- display_name 1-50 characters (required); bio 0-160 characters (optional).
- terms_accepted_at is written at signup.
- avatar_url relates to the deferred profile-picture store; no upload path exists at this scope.
- Email is never included in any profile response.

**Related:** ARCH-CMP-003, ARCH-PTH-001, ARCH-CMP-004

### ARCH-ENT-002 · approved · source: architecture:entity:sessions

The sessions table backs server-side authentication. Each row stores a SHA-256 hash of the opaque bearer token (never the raw token), the owning member, activity timestamps used for the 30-day idle window, a revocation timestamp and the user agent.

Entity: sessions
Columns: id, user_id, token_hash, created_at, last_seen_at, revoked_at, user_agent
Rules as stated:
- token_hash holds only a SHA-256 hash of a random opaque token; the raw token is returned once in the login/signup response body and kept by the SPA.
- last_seen_at is slid forward on every authenticated request; a session is valid only while last_seen_at is within 30 days and revoked_at is unset.
- Sign-out sets revocation on the presented session row only, leaving other devices signed in.

**Related:** ARCH-PTH-001, ARCH-PTH-002

### ARCH-ENT-003 · approved · source: architecture:entity:posts

The posts table holds short text posts. A post is immutable after creation — there is no edit path — and its body is trimmed and limited to 1-500 characters. Deleting a post cascades to its likes and comments.

Entity: posts
Columns: id, author_id, body, created_at
Rules as stated:
- body 1-500 characters after trimming; whitespace-only is refused.
- No update path exists for the body.
- Delete is author-only; delete cascades to the post's likes and comments.
- (created_at DESC, id DESC) is the ordering used by both feeds and by profile post lists, with keyset pagination.

**Related:** ARCH-PTH-003, ARCH-PTH-004

### ARCH-ENT-004 · approved · source: architecture:entity:comments

The comments table stores flat (non-threaded) comments attached to a post. Bodies are limited to 1-300 characters, comments are listed oldest first, and only the comment's own author may delete it at this scope.

Entity: comments
Columns: id, post_id, author_id, body, created_at
Rules as stated:
- Flat list, no threading; returned oldest first, paginated.
- body 1-300 characters.
- No update path exists for the body.
- Author-only delete; the post's author has no delete power over other members' comments at this scope.
- Removed automatically by ON DELETE CASCADE when the parent post is deleted.

**Related:** ARCH-PTH-004, ARCH-API-005

### ARCH-ENT-005 · approved · source: architecture:entity:likes

The likes table is a join table with (post_id, user_id) as its composite primary key, guaranteeing one like per member per post. Likes are inserted with ON CONFLICT DO NOTHING and removed on unlike, making both directions idempotent.

Entity: likes
Columns: post_id, user_id, created_at
Rules as stated:
- (post_id, user_id) composite primary key enforces one like per member per post.
- Like uses INSERT ... ON CONFLICT DO NOTHING so repeated taps count once; unlike deletes the row. Both are idempotent.
- A member may like their own post.
- Like counts and the viewer's liked flag are produced by aggregate subqueries inside the feed query.
- Removed by ON DELETE CASCADE when the parent post is deleted.

**Related:** ARCH-PTH-004, ARCH-PTH-003

### ARCH-ENT-006 · approved · source: architecture:entity:follows

The follows table records the follower/followee relationship with the pair as primary key, so a duplicate follow never double-counts. Self-follow is refused by a database CHECK and an API guard. This table drives Home feed selection and follower/following counts.

Entity: follows
Columns: follower_id, followee_id, created_at
Rules as stated:
- (follower_id, followee_id) pair is the primary key — one follow per pair, duplicates never double-count.
- A database CHECK plus an API guard refuse self-follow.
- Follow and unfollow endpoints are both idempotent.
- Drives Home feed selection (posts by the member or by members they follow) and the follower/following counts on a profile.

**Related:** ARCH-PTH-005, ARCH-PTH-003

### ARCH-API-001 · approved · source: architecture:endpoints:auth

Authentication and session endpoints: signup, login, logout and session rehydration. Signup validates email, password length, name and terms acceptance; login returns an identical generic failure for a wrong password and an unknown address; logout revokes only the presented token.

- POST /auth/signup — Create an account and start a session. Refuses a duplicate email with a sign-in hint and flags invalid email, password under 10 characters, missing name or missing terms acceptance.
- POST /auth/login — Start a session for an existing member. Wrong password and unknown address both return the same generic failure.
- POST /auth/logout — Revoke only the presented session token; other devices stay signed in.
- GET /auth/me — Return the signed-in member for session rehydration on page load.

**Related:** ARCH-PTH-001, ARCH-PTH-002, ARCH-ENT-002

### ARCH-API-002 · approved · source: architecture:endpoints:users

Profile, search and follow endpoints. Members can edit their own name and bio, search other members by display name, view a profile with counts and follow state, page through a member's posts, and follow or unfollow idempotently. Email is never returned in a profile.

- PATCH /users/me — Edit own display name (required, 1-50) and bio (optional, 0-160). Refusal names the offending field and leaves the profile unchanged.
- GET /users/search — Case-insensitive substring match on display name only, 20 per page. Empty q returns an empty list and a prompt flag.
- GET /users/{user_id} — Public-to-members profile: name, bio, follower and following counts, whether the viewer follows them, and whether it is the viewer's own profile. Email is never included.
- GET /users/{user_id}/posts — That member's posts newest first with keyset pagination. An empty list drives the empty-state message.
- POST /users/{user_id}/follow — Follow a member. Idempotent; a duplicate request never increases the count twice. Self-follow is refused.
- DELETE /users/{user_id}/follow — Unfollow a member. Idempotent.

**Related:** ARCH-PTH-005, ARCH-ENT-001, ARCH-ENT-006

### ARCH-API-003 · approved · source: architecture:endpoints:feed

Two feed endpoints that share one page shape: Home returns posts from followed members plus the viewer's own, Discover returns recent posts from all members. Both are strictly newest first, 20 per page, paged by keyset cursor.

- GET /feed/home — Posts from followed members plus the viewer's own, strictly newest first, 20 per page by keyset cursor.
- GET /feed/discover — Recent posts from all members, strictly newest first, same page shape as Home.
Shared behaviour (from the feed critical path): ordering by (created_at DESC, id DESC); 21 rows fetched to set has_more; cursor is the (created_at, id) of the last row; counts and the viewer's liked flag come from aggregate subqueries; an empty first page returns an empty list with has_more false.

**Related:** ARCH-PTH-003, ARCH-ENT-003

### ARCH-API-004 · approved · source: architecture:endpoints:posts

Post and like endpoints: publish a trimmed 1-500 character post, read a single post with counts and like state, author-only delete that cascades, and idempotent like/unlike. There is no update endpoint for a post body.

- POST /posts — Publish a text post of 1-500 characters after trimming. Whitespace-only is refused.
- GET /posts/{post_id} — Single post with counts and the viewer's like state. A deleted post returns 404 so the client shows 'this post is no longer available'.
- DELETE /posts/{post_id} — Author-only delete. Removes the post with its likes and comments. A non-author request is refused (403) and the post remains.
- POST /posts/{post_id}/like — Like a post, including your own. Idempotent — one like per member per post.
- DELETE /posts/{post_id}/like — Remove your like. Idempotent.
Note: no route accepts a body update for a post.

**Related:** ARCH-PTH-004, ARCH-ENT-003, ARCH-ENT-005

### ARCH-API-005 · approved · source: architecture:endpoints:comments

Comment endpoints: a flat paginated list oldest first, an add endpoint capped at 1-300 characters, and author-only delete. A post's author cannot delete other members' comments at this scope, and there is no comment edit endpoint.

- GET /posts/{post_id}/comments — Flat comment list for a post, oldest first, paginated.
- POST /posts/{post_id}/comments — Add a comment of 1-300 characters to the end of the list.
- DELETE /comments/{comment_id} — Author-only delete of a comment. The post's author has no delete power over other members' comments at this scope.
Note: no route accepts a body update for a comment.

**Related:** ARCH-PTH-004, ARCH-ENT-004

### ARCH-API-006 · approved · source: architecture:endpoints:GET /healthz

An operational endpoint for the hosting platform. GET /healthz reports liveness and database connectivity.

- GET /healthz — Liveness and database connectivity probe for the platform. It is the only endpoint in the list that is not part of the member-facing product surface.

**Related:** ARCH-DEP-002, ARCH-DEP-003

### ARCH-DEP-001 · approved · source: architecture:deployment_node:circle-web

circle-web hosts the static React 19 SPA build in an Amazon S3 static website bucket fronted by Amazon CloudFront, with an eu-west-1 origin. The API base URL is baked into the bundle at build time.

Node: circle-web
Platform: Amazon S3 static website bucket fronted by Amazon CloudFront (eu-west-1 origin).
Contents: static build of the React 19 SPA.
Configuration: VITE_API_BASE_URL is baked at build time and points at the API origin (the two-origin setup that makes bearer-token auth necessary).

**Related:** ARCH-CMP-001, ARCH-TEC-004

### ARCH-DEP-002 · approved · source: architecture:deployment_node:circle-api

circle-api runs the FastAPI 0.115 service as a container on AWS App Runner in eu-west-1, on Python 3.12 behind Uvicorn, HTTPS only. Credentials are injected from Secrets Manager as environment variables.

Node: circle-api
Platform: AWS App Runner (eu-west-1).
Contents: container running FastAPI 0.115 on Python 3.12 behind Uvicorn.
Configuration: HTTPS only; environment variables injected from circle-secrets (database password, SendGrid key, S3 credentials — all stored as secrets, e.g. <database-password>, <sendgrid-api-key>).
Health: exposes GET /healthz for the platform's liveness and database connectivity probe.

**Related:** ARCH-CMP-002, ARCH-DEP-005, ARCH-API-006

### ARCH-DEP-003 · approved · source: architecture:deployment_node:circle-db

circle-db is Amazon RDS for PostgreSQL 16 in eu-west-1, single-AZ for dev, deployed in a private subnet. Storage is encrypted with KMS and automated daily snapshots are taken.

Node: circle-db
Platform: Amazon RDS for PostgreSQL 16 (eu-west-1, single-AZ for dev).
Contents: PostgreSQL 16 — the six Circle tables.
Configuration:
- Storage encrypted with KMS (supports the GDPR encryption-at-rest requirement, NFR-013).
- Automated daily snapshots.
- Private subnet — not publicly reachable.
- Database credential held in AWS Secrets Manager as <database-password>.

**Related:** ARCH-CMP-003, ARCH-TEC-003

### ARCH-DEP-004 · approved · source: architecture:deployment_node:circle-media

circle-media is a private Amazon S3 bucket in eu-west-1 for profile pictures, with block-public-access enabled and SSE-S3 encryption. It is provisioned as approved but has no upload path at this scope.

Node: circle-media
Platform: Amazon S3 private bucket (eu-west-1).
Contents: object storage for profile pictures.
Configuration: block-public-access on; SSE-S3 encryption.
Scope note: provisioned and wired as approved, but no upload path is built because profile pictures are deferred.

**Related:** ARCH-CMP-004

### ARCH-DEP-005 · approved · source: architecture:deployment_node:circle-secrets

circle-secrets is AWS Secrets Manager in eu-west-1. It holds the database password, the SendGrid key and the S3 credentials, which are injected as environment variables into the circle-api service.

Node: circle-secrets
Platform: AWS Secrets Manager (eu-west-1).
Contents: <database-password>, <sendgrid-api-key>, <s3-access-credentials>.
Configuration: values are injected as environment variables into circle-api at runtime; no credential is stored in the SPA bundle or in source.

**Related:** ARCH-DEP-002, ARCH-DEP-003, ARCH-DEP-004, ARCH-DEP-006

### ARCH-DEP-006 · approved · source: architecture:deployment_node:sendgrid

sendgrid is the external SaaS transactional email node, using an EU sending subuser and reached over its HTTPS API. It is configured but not called at this scope.

Node: sendgrid
Platform: SendGrid transactional email (SaaS, EU sending subuser).
Integration: HTTPS API; API key stored in AWS Secrets Manager as <sendgrid-api-key>.
Scope note: configured but not called at this scope — email verification and password reset are deferred, and password resets are performed manually by an operator per the runbook.

**Related:** ARCH-CMP-005, ARCH-DEP-005
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_app | Circle Web App (SPA) | React 19 | Responsive single-page app for landing, terms/privacy, signup, sign-in, Home and Discover feeds with infinite scroll, post composer, post detail with comments, profiles, profile editing and member search. Stores the opaque session token and sends it as an Authorization bearer header on every API call. Renders all member text as plain text with line breaks preserved. | api |
| api | Circle API | FastAPI 0.115 (Python 3.12) | JSON HTTP API for authentication and sessions, profiles, posts, likes, comments, follows, feeds and member search. Owns all authorisation rules (author-only delete, no edit, members-only content), validation (password length, 500/300/50/160 character caps), CORS for the SPA origin and keyset pagination of feeds. | database, object_store, email_service |
| database | Circle Database | PostgreSQL 16 | Single relational store for members, sessions, posts, comments, likes and follows. Enforces uniqueness (one email per member, one like per member per post, one follow per pair), referential integrity and cascading delete of a post's likes and comments. Encrypted at rest for GDPR. | — |
| object_store | Profile Image Store | Amazon S3 (AWS, eu-west-1) | Private bucket reserved for member profile pictures, provisioned and wired as approved. No upload path is built at this scope because profile pictures are deferred - profiles render initial-based avatars drawn in the SPA. | — |
| email_service | Transactional Email Provider | SendGrid | Outbound transactional email channel, configured as approved. No message is sent at this scope because email verification and password reset are deferred - an operator resets passwords manually per the runbook. | — |

```mermaid
graph TD
  c_web_app["Circle Web App (SPA)"]
  c_api["Circle API"]
  c_database["Circle Database"]
  c_object_store["Profile Image Store"]
  c_email_service["Transactional Email Provider"]
  c_web_app --> c_api
  c_api --> c_database
  c_api --> c_object_store
  c_api --> c_email_service
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Signup and session creation

Visitor submits email, password (>=10 chars), display name and terms acceptance. The API normalises the email, rejects a duplicate with a sign-in hint, hashes the password with bcrypt, records terms_accepted_at, creates a session row holding only a SHA-256 hash of a random opaque token, and returns the raw token plus the profile in the body. The SPA stores the token and routes to the Home feed. Sign-in follows the same session-creation step but answers a wrong password and an unknown address with one identical generic message.

- **Components:** web_app, api, database
- **Modules:** routers/auth.py, services/auth_service.py, security/passwords.py, security/sessions.py, schemas/auth.py, src/pages/SignUp.tsx, src/lib/session.ts
- **Key functions:** signup(payload: SignupRequest) -> AuthResponse, login(payload: LoginRequest) -> AuthResponse, hash_password(plain: str) -> str, verify_password(plain: str, hashed: str) -> bool, issue_session(user_id: UUID) -> tuple[str, Session], resolve_session(bearer_token: str) -> User \| None

```mermaid
sequenceDiagram
  participant U as Visitor
  participant W as Web App
  participant A as Circle API
  participant D as PostgreSQL
  U->>W: Submit email, password, name, terms tick
  W->>A: POST /auth/signup
  A->>D: SELECT user by normalised email
  D-->>A: no row
  A->>A: Validate length and format, hash password with bcrypt
  A->>D: INSERT user with terms_accepted_at
  A->>D: INSERT session with token hash and expiry
  A-->>W: 201 token plus profile
  W->>W: Store token, set Authorization header
  W->>A: GET /feed/home with Bearer token
  A-->>W: 200 first page of posts
  W-->>U: Home feed
```

### Authenticated request and sign-out

Every members-only route depends on a bearer dependency that hashes the presented token, loads a non-revoked session whose last_seen_at is within 30 days, slides last_seen_at forward and attaches the member. Missing, revoked or stale tokens return 401 with no member data and X-Robots-Tag: noindex, and the SPA clears local state and routes to sign-in, remembering the requested path so it can return there after a successful sign-in. Sign-out revokes only the presented session row, leaving other devices signed in.

- **Components:** web_app, api, database
- **Modules:** dependencies/current_user.py, security/sessions.py, routers/auth.py, middleware/cors.py, src/lib/apiClient.ts, src/routes/RequireAuth.tsx
- **Key functions:** current_user(authorization: str = Header(...)) -> User, touch_session(session: Session) -> None, revoke_session(token_hash: str) -> None, apiFetch(path, options), RequireAuth({ children })

```mermaid
sequenceDiagram
  participant W as Web App
  participant A as Circle API
  participant D as PostgreSQL
  W->>A: GET /posts/{id} with Authorization Bearer token
  A->>D: SELECT session by token hash where revoked_at is null
  alt session valid and within 30 idle days
    A->>D: UPDATE last_seen_at
    A->>D: SELECT post with author, counts and liked flag
    A-->>W: 200 post payload
  else missing, revoked or stale
    A-->>W: 401 authentication required, no member data
    W->>W: Clear stored token, remember requested path
    W-->>W: Redirect to sign-in
  end
```

### Home and Discover feeds with keyset infinite scroll

A feed page is one SQL read. Home selects posts whose author is the member or is followed by the member, Discover selects all posts, both ordered by (created_at DESC, id DESC) and limited to 21 rows to detect whether more exist. The cursor is the (created_at, id) of the last row returned, so posts published while scrolling never shift the window - no duplicates and no gaps. Like and comment counts and the viewer's liked flag come from aggregate subqueries in the same statement. An empty first page returns an empty list with has_more false so the SPA renders the correct empty state rather than a spinner.

- **Components:** web_app, api, database
- **Modules:** routers/feeds.py, repositories/post_repository.py, schemas/feed.py, src/hooks/useFeed.ts, src/components/FeedList.tsx
- **Key functions:** get_home_feed(user: User, cursor: str \| None, limit: int = 20) -> FeedPage, get_discover_feed(user: User, cursor: str \| None, limit: int = 20) -> FeedPage, encode_cursor(created_at, post_id) -> str, decode_cursor(cursor: str) -> tuple[datetime, UUID], useFeed(kind)

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web App
  participant A as Circle API
  participant D as PostgreSQL
  M->>W: Open Home feed
  W->>A: GET /feed/home?limit=20
  A->>D: SELECT posts joined to follows ordered newest first limit 21
  D-->>A: rows plus counts
  A-->>W: 200 items, next_cursor, has_more
  M->>W: Scroll to bottom
  W->>A: GET /feed/home?cursor=<next_cursor>
  A->>D: SELECT posts older than cursor
  D-->>A: next rows
  A-->>W: 200 next page
  alt has_more is false
    W-->>M: End-of-feed indicator
  else request fails
    W-->>M: Error message with retry - loaded posts stay on screen
  end
```

### Post lifecycle, like toggle and comments

Creating a post trims the body, rejects empty or whitespace-only text and anything over 500 characters, and returns the stored row. Deleting is author-only: a non-author receives 403 and the row is untouched, while the author's delete removes the post and, by ON DELETE CASCADE, its likes and comments. A link to a deleted post returns 404 so the SPA shows 'this post is no longer available'. Liking inserts into likes with INSERT ... ON CONFLICT DO NOTHING against the (post_id, user_id) primary key so repeated taps count once, and unliking deletes that row. Comments are capped at 300 characters and returned oldest first as a flat list. No route anywhere accepts a body update for a post or a comment.

- **Components:** web_app, api, database
- **Modules:** routers/posts.py, routers/comments.py, services/post_service.py, services/engagement_service.py, src/components/Composer.tsx, src/components/PostCard.tsx
- **Key functions:** create_post(user: User, body: str) -> PostOut, delete_post(user: User, post_id: UUID) -> None, toggle_like(user: User, post_id: UUID, liked: bool) -> LikeState, add_comment(user: User, post_id: UUID, body: str) -> CommentOut, delete_comment(user: User, comment_id: UUID) -> None

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web App
  participant A as Circle API
  participant D as PostgreSQL
  M->>W: Tap Like
  W->>A: POST /posts/{id}/like
  A->>D: INSERT INTO likes ON CONFLICT DO NOTHING
  A->>D: SELECT COUNT of likes for post
  A-->>W: 200 liked true with total count
  M->>W: Delete my own post and confirm
  W->>A: DELETE /posts/{id}
  A->>D: SELECT post author
  alt author is the caller
    A->>D: DELETE post - likes and comments cascade
    A-->>W: 204 no content
  else author is someone else
    A-->>W: 403 not permitted - post unchanged
  end
```

### Member search and follow toggle

Search runs a case-insensitive substring match on display_name only (ILIKE with a trigram index), never on bio, post text or email, capped at 20 results per page, and returns name, bio snippet and the viewer's follow state so the button renders correctly. Following inserts into follows with the pair as primary key, so duplicates never double-count, and a database CHECK plus an API guard refuse self-follow. The SPA updates only the pressed row's button state so search results are not lost.

- **Components:** web_app, api, database
- **Modules:** routers/users.py, routers/follows.py, repositories/user_repository.py, src/pages/Search.tsx, src/components/FollowButton.tsx
- **Key functions:** search_members(viewer: User, q: str, cursor: str \| None, limit: int = 20) -> SearchPage, follow(viewer: User, target_id: UUID) -> FollowState, unfollow(viewer: User, target_id: UUID) -> FollowState, get_profile(viewer: User, user_id: UUID) -> ProfileOut

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web App
  participant A as Circle API
  participant D as PostgreSQL
  M->>W: Type part of a name
  W->>A: GET /users/search?q=ann
  A->>D: SELECT users where display_name ILIKE pattern limit 20
  D-->>A: matching members with follow state
  A-->>W: 200 results or empty list
  M->>W: Press Follow on a result
  W->>A: POST /users/{id}/follow
  A->>A: Reject when target equals caller
  A->>D: INSERT INTO follows ON CONFLICT DO NOTHING
  A-->>W: 200 following true with follower count
  W-->>M: Button flips to Unfollow - results stay on screen
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| circle-web | Amazon S3 static website bucket fronted by Amazon CloudFront (eu-west-1 origin) | Static build of the React 19 SPA, VITE_API_BASE_URL baked at build time | CDN-served, no instances to scale | dev |
| circle-api | AWS App Runner (eu-west-1) | Container running FastAPI 0.115 on Python 3.12 behind Uvicorn, HTTPS only | 1 instance in dev, auto-scales on concurrency | dev |
| circle-db | Amazon RDS for PostgreSQL 16 (eu-west-1, single-AZ for dev) | PostgreSQL 16, storage encrypted with KMS, automated daily snapshots, private subnet | db.t4g.micro in dev, vertical resize when members grow into the low thousands | dev |
| circle-media | Amazon S3 private bucket (eu-west-1) | Object storage for profile pictures, block-public-access on, SSE-S3 encryption | Managed | dev |
| circle-secrets | AWS Secrets Manager (eu-west-1) | Holds the database password, the SendGrid key and the S3 credentials, injected as environment variables into circle-api | Managed | dev |
| sendgrid | SendGrid transactional email (SaaS, EU sending subuser) | HTTPS API, configured but not called at this scope | Managed by provider | dev |

| Source | Target | Protocol |
|---|---|---|
| circle-web | circle-api | HTTPS (cross-origin JSON, Authorization: Bearer <token>) |
| circle-api | circle-db | PostgreSQL over TLS within the VPC |
| circle-api | circle-media | HTTPS (AWS SDK, presigned URLs) |
| circle-api | circle-secrets | HTTPS (IAM-scoped read at startup) |
| circle-api | sendgrid | HTTPS REST |

```mermaid
graph LR
  n_circle_web["circle-web<br/>Amazon S3 static website bucket fronted by Amazon CloudFront (eu-west-1 origin)"]
  n_circle_api["circle-api<br/>AWS App Runner (eu-west-1)"]
  n_circle_db["circle-db<br/>Amazon RDS for PostgreSQL 16 (eu-west-1, single-AZ for dev)"]
  n_circle_media["circle-media<br/>Amazon S3 private bucket (eu-west-1)"]
  n_circle_secrets["circle-secrets<br/>AWS Secrets Manager (eu-west-1)"]
  n_sendgrid["sendgrid<br/>SendGrid transactional email (SaaS, EU sending subuser)"]
  n_circle_web -->|"HTTPS (cross-origin JSON, Authorization: Bearer <token>)"| n_circle_api
  n_circle_api -->|"PostgreSQL over TLS within the VPC"| n_circle_db
  n_circle_api -->|"HTTPS (AWS SDK, presigned URLs)"| n_circle_media
  n_circle_api -->|"HTTPS (IAM-scoped read at startup)"| n_circle_secrets
  n_circle_api -->|"HTTPS REST"| n_sendgrid
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
