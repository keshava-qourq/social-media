# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK · approved · source: requirements:technology_stack

The product owner approved an exact technology stack for Circle: FastAPI backend, React frontend, PostgreSQL database, hosted on AWS. The stack is fixed — no substitutions. One conflicting assumption about the backend language exists in the planning input.

Approved stack (design against exactly these; do not substitute):
- Backend: FastAPI 0.115 — a small, fast API serving signup/login, posts, likes, comments, follows, and (as stated in the stack rationale) blocks, reports and an admin moderation queue. Chosen to reach a working launch quickly.
- Frontend: React 19 — one responsive web app for phone and desktop, with infinite-scrolling feed, instantly toggling likes and a notifications list; matches the recorded technical assumption and is easy to hand over.
- Database: PostgreSQL 16 — Circle is relationships between records (follows, likes, comments, blocks); Home feed, Discover feed, block filtering and name search are plain queries on one database. A single instance suits tens to a few hundred members, growing to low thousands.
- Cloud: AWS — EU data residency for GDPR plus object storage for profile pictures in one place; run in an EU region such as eu-west-1 with database, API and picture storage side by side. Platform default, nothing custom to arrange.

CONFLICT TO RESOLVE (both versions recorded):
- Requirements input: backend is FastAPI 0.115; an earlier assumption named Node/TypeScript, which this platform cannot build, so it was changed.
- Planning input (EPIC-010 assumptions): states the stack is a React/TypeScript front end, a Node/TypeScript API and PostgreSQL on a managed cloud host.

Also noted: the stack rationale references blocks, reports, a moderation queue and a notifications list, while the approved scope and planning assumptions defer all of those.

**Related:** REQ-SERVICES, REQ-SCOPE

### REQ-SERVICES · approved · source: requirements:services

Two external SaaS services were approved for runtime: SendGrid for transactional email and Amazon S3 for profile-picture storage, each with named environment variables. The planning input contradicts both, stating neither is needed at this scope.

Approved services (include exactly these in runtime_needs):
- Email — SendGrid (saas). Environment: SENDGRID_API_KEY. Purpose stated: email every new member a verification link and send password-reset links, delivered from a verified sending domain so they do not land in spam. Key value: <your-sendgrid-api-key>.
- File storage — Amazon S3 (saas). Environment: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET. Purpose stated: profile pictures are the only uploads; keeping them in S3 rather than the database keeps the database small and serves images quickly to phones. Values: <your-aws-access-key-id>, <your-aws-secret-access-key>, <your-aws-region>, <your-s3-bucket-name>.

Full API-key list from the requirements input: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET, SENDGRID_API_KEY. All must appear in documentation as angle-bracket placeholders only.

CONFLICT TO RESOLVE (both versions recorded):
- Requirements input: SendGrid and S3 are approved runtime services.
- Planning input (EPIC-001, EPIC-003, EPIC-010 assumptions): email verification and password reset are deferred, so no transactional email provider, API key or verified sending domain is required; profile pictures are deferred in favour of initial-based avatars, so no S3-compatible object storage is required at this scope.

**Related:** REQ-STACK, REQ-SCOPE, NFR-009

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is 'lightweight', requirements version 1, status approved. In scope is a members-only text social network with feeds, likes, comments, follows and name search. Recommendations, media attachments, native apps, messaging and several social extras are explicitly out of scope.

IN SCOPE (capabilities):
- Member signup and login with email and password
- Members-only wall with a public landing and signup page
- Member profile with name and short bio; editing your own name and bio
- Short text posts; deleting your own posts
- Likes on posts — one per member, toggleable
- Comments under a post; deleting your own comments
- Following and unfollowing other members
- Home feed of posts from people you follow, newest first
- Discover feed of recent posts from everyone, newest first
- Member search by name; viewing another member's profile and their posts
- Responsive phone and desktop layouts
- Setup and usage documentation for running Circle

SCOPE RULES:
- Posts capped at about 500 characters, comments at about 300
- Posts and comments deletable by their author but never editable
- Comments shown as a flat list, not threaded replies
- Feeds built live from the database with infinite scroll
- No private or locked accounts and no per-post privacy
- Circle is free forever — no payments, subscriptions or ads

OUT OF SCOPE (do not design or build):
- Suggested people / "people you may know" recommendations
- Images, video or audio attached to posts and comments
- Native iOS/Android apps
- Direct/private messaging
- Reposts or sharing
- Hashtags and trending topics
- Group or community pages
- Push notifications

**Related:** REQ-STACK, REQ-SERVICES

### REQ-FEAT-001 · approved · source: requirements:functional:Welcome & sign-in

Covers everything a visitor meets before and at the members-only boundary: the public landing page, terms and privacy pages, account creation, sign-in, sign-out, gated access to member content, and search-engine exclusion.

Requirements in this feature group:
- Public landing page: an unauthenticated visitor sees a page explaining Circle with clear Sign up and Sign in actions and links to terms and privacy. A signed-in visitor opening the same address goes straight to the Home feed.
- Terms and privacy pages: full text readable without signing in, including from the signup form links. The privacy policy states where data is stored, what is collected, and how a member asks for their data to be deleted.
- Create an account: email address, password of at least 10 characters, display name, and a tick accepting terms and privacy. On success the account is created, the member is signed in and lands on the Home feed. An already-registered address is refused with a link to sign in; invalid fields or a missing acceptance tick are flagged with a message explaining what is needed.
- Sign in: email address and password start a session and lead to the Home feed. A wrong password and an unknown address give the same generic failure message.
- Sign out: ends the session on that device and returns to the landing page; sessions on other devices keep running.
- Members-only access: a direct link to a feed, profile, post or search page without a session shows no content and sends the visitor to sign in; after signing in they are taken to the page they first asked for.
- Search engine exclusion: crawler instructions allow the landing, terms and privacy pages and disallow every members-only path; members-only pages returned to a crawler carry an instruction not to index them.

**Related:** REQ-SCOPE, NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-010, NFR-012, NFR-013

### REQ-FEAT-002 · approved · source: requirements:functional:Home & Discover feeds

Two reverse-chronological feeds. Home shows posts from followed members plus the reader's own; Discover shows recent posts from everyone. Both paginate 20 at a time with infinite scroll and have defined empty, end-of-feed and error states.

Requirements in this feature group:
- Home feed of people you follow: lists posts from followed members plus the member's own posts, strictly newest first. Each post shows author name, text, time posted, like count and comment count. Posts from members not followed never appear.
- Home feed empty state: a member who follows nobody, or whose followed members have not posted, sees a message explaining the feed fills up as they follow people, with links to the Discover feed and to member search.
- Discover feed of everyone: recent posts from all members, newest first, regardless of follow relationship. Tapping an author's name opens their profile. If nobody has posted yet, an invitation to write the first post is shown.
- Infinite scrolling of feeds: both feeds load 20 posts at a time; a loading indicator appears as the reader reaches the bottom while the next 20 are fetched. No post is repeated or skipped even when new posts are published during scrolling. At the oldest post an end-of-feed indicator is shown. If a page fails to load, an error message with a retry action appears and posts already on screen stay put.

**Related:** REQ-SCOPE, NFR-014, NFR-018

### REQ-FEAT-003 · approved · source: requirements:functional:Posts, likes & comments

Covers writing and deleting short text posts, the no-editing rule, toggleable likes, flat comment lists and comment deletion. Character caps are 500 for posts and 300 for comments.

Requirements in this feature group:
- Write a short post: up to 500 characters in the composer; the post is saved with author name and current time, appears at the top of Home and Discover, and the composer clears. A live counter shows characters remaining; the Post action is disabled when the box is empty or only spaces; there is no attachment or link-preview control.
- Delete your own post: the author deletes after confirming, removing the post from their profile and every feed along with its likes and comments. Cancelling leaves the post unchanged. Opening a link to a deleted post shows a clear "this post is no longer available" message.
- No editing after publishing: posts and comments cannot be changed once published; only a delete action is offered anywhere in the interface and no edit action exists.
- Like and unlike a post: tap to like, tap again to take the like back; control state and total like count update and the like persists after reload. Each member counts once per post; members may like their own posts.
- Comment on a post: up to 300 characters, appended to a flat list under the post, oldest first, with author name and timestamp; the comment count increases. A counter shows characters remaining; empty or whitespace-only comments cannot be submitted; there is no reply or comment-like control.
- Delete your own comment: the author deletes after confirming, removing it from the list and reducing the post's comment count. No delete control is offered on other members' comments, including on your own post.

**Related:** REQ-SCOPE, NFR-006, NFR-007, NFR-008

### REQ-FEAT-004 · approved · source: requirements:functional:Profiles & following

Covers viewing another member's profile, your own profile, editing name and bio, initial-based avatars, and following/unfollowing with accurate counts. Following is immediate and needs no approval.

Requirements in this feature group:
- View a member's profile: opened from a feed, comment or search result; shows display name, bio, follower and following counts, a Follow or Unfollow button, and their posts newest first, which can be liked and commented on. A member who has never posted shows an empty-state message.
- Your own profile: shows name, bio, counts and posts, with an Edit profile action and delete controls on own posts, and no follow control for oneself.
- Edit your name and bio: display name required, up to 50 characters; short bio optional, up to 160 characters. Saved changes show immediately on the profile and alongside posts and comments. A blank or over-long entry is refused with a message naming the offending field, and the existing profile is left unchanged.
- Initial-based avatars: every profile shows an avatar generated from the member's initials; no picture upload control is offered.
- Follow a member: pressing Follow on a profile or search result takes effect immediately with no request or approval step; the button changes to Unfollow, the follower count rises by one, and the member's existing and future posts appear in the follower's Home feed.
- Unfollow a member: removes the follow, returns the button to Follow and lowers the follower count; the member's posts leave the Home feed but stay on their profile and in Discover.
- Follower and following counts: every profile shows accurate counts that reflect changes when the page is reloaded.

**Related:** REQ-SCOPE, NFR-006, NFR-008, NFR-011

### REQ-FEAT-005 · approved · source: requirements:functional:Finding members

Member search matches display names only, case-insensitively and partially, with a Follow/Unfollow button on each result. Defined empty states cover no matches and an untouched search box; no suggested members are shown.

Requirements in this feature group:
- Search members by name: typing part of a name lists members whose display name contains that text, ignoring letter case; each result shows the name, a bio snippet and a Follow or Unfollow button. Search matches display names only — not bios, post text or email addresses.
- Follow from search results: Follow can be pressed directly on a result, or the profile can be opened and the follow made there; the button state updates without losing the search results.
- Search empty states: a search with no matching names shows a "no members found" message; an empty search shows no results and prompts the reader to type a name. No suggested or recommended members are shown before typing.

**Related:** REQ-SCOPE, NFR-011, NFR-018

### REQ-FEAT-006 · approved · source: requirements:functional:Guides & documentation

Two written deliverables: a setup and deployment guide taking a developer from a clean machine to a deployed Circle, and a short member usage guide that also states plainly what is not available in this version.

Requirements in this feature group:
- Setup and deployment guide: step-by-step from a clean machine to a running and deployed Circle — prerequisites, creating and migrating the database, starting the API and web front end, and signing up a first account. Lists every setting with its purpose and a placeholder value, explains the two web addresses and the cross-origin setup, and covers backup and restore, migrations, and how an operator resets a member's password.
- Member usage guide: explains signing up, writing and deleting a post, liking and commenting, following people, the difference between Home and Discover, and searching for members. States plainly that posts and comments cannot be edited, that there are no private accounts, that Circle is free with no ads, and that blocking, reporting, notifications, profile pictures, email verification, password reset and self-service account deletion are not available in this version.

**Related:** REQ-SCOPE, NFR-009, NFR-016, NFR-020

### NFR-001 · approved · source: requirements:NFR-001

Security. Member passwords are stored only as a salted hash with no way to recover the original value.

- Category: security.
- The plain password must never appear in any log, database column or error message.
- No reversible storage of passwords is permitted.

**Related:** REQ-FEAT-001

### NFR-002 · approved · source: requirements:NFR-002

Security. New accounts require a password of at least ten characters, with no further complexity rules.

- Category: security.
- Target: at least 10 characters.
- No additional complexity rules (case, digits, symbols) are imposed.

**Related:** REQ-FEAT-001

### NFR-003 · approved · source: requirements:NFR-003

Security. Sign-in failures must not reveal whether an account exists.

- Category: security.
- A wrong password and an unknown email address both produce the same generic "email address or password is incorrect" message.
- No session starts in either case.

**Related:** REQ-FEAT-001

### NFR-004 · approved · source: requirements:NFR-004

Security. Sign-out ends the session on that device immediately, other devices keep their sessions, and any session idle for 30 days is no longer accepted.

- Category: security.
- Target: 30 days of inactivity before a session is rejected.
- Signing out leaves sessions on other devices running.
- After signing out, member pages cannot be seen again, including via the browser back button.

**Related:** REQ-FEAT-001

### NFR-005 · approved · source: requirements:NFR-005

Security. No member content is returned without a valid session, in the web app or directly from the API.

- Category: security.
- Every feed, profile, post, comment and search page returns no member data without a valid session.
- Every content request made directly to the Circle API behaves the same way.
- The person is sent to sign in and, after signing in, is taken to the page they originally asked for.

**Related:** REQ-FEAT-001, REQ-FEAT-002

### NFR-006 · approved · source: requirements:NFR-006

Security. Only the author can delete their own content, and no post or comment text can be edited by anyone.

- Category: security.
- Delete controls appear only on a member's own posts, comments and profile.
- A direct request to delete or change someone else's post, comment or profile is refused with an authorisation error and leaves the content unchanged.
- Requests to edit any post or comment text are always refused.

**Related:** REQ-FEAT-003, REQ-FEAT-004

### NFR-007 · approved · source: requirements:NFR-007

Security. Member-authored text is rendered as plain text with line breaks preserved; markup is never executed.

- Category: security.
- Posts and comments display as plain text, preserving line breaks.
- Anything a member types that could be read as markup is never executed.

**Related:** REQ-FEAT-003

### NFR-008 · approved · source: requirements:NFR-008

Security. The server enforces one like per member per post and one follow per pair of members; self-following is refused.

- Category: security.
- Repeated taps or duplicate requests never change the like or follower counts more than once.
- A member cannot follow themselves.

**Related:** REQ-FEAT-003, REQ-FEAT-004

### NFR-009 · approved · source: requirements:NFR-009

Security. Setup documentation shows secrets only as angle-bracket placeholders.

- Category: security.
- Every setting is listed with its purpose and a placeholder value such as <database-password>.
- No real or realistic-looking credential appears anywhere in the documentation.

**Related:** REQ-FEAT-006, REQ-SERVICES

### NFR-010 · approved · source: requirements:NFR-010

Privacy. Member content is kept out of search engines; only the landing, terms and privacy pages are open to crawlers.

- Category: privacy.
- Crawler instructions disallow all members-only paths.
- Members-only pages returned to a crawler contain no member content and carry an instruction not to index them.

**Related:** REQ-FEAT-001

### NFR-011 · approved · source: requirements:NFR-011

Privacy. Email addresses are never exposed to other members.

- Category: privacy.
- An email address is never shown on a profile, in a feed or in a comment.
- Member search never matches on email addresses.

**Related:** REQ-FEAT-004, REQ-FEAT-005

### NFR-012 · approved · source: requirements:NFR-012

Privacy. The public landing page shows nothing about members.

- Category: privacy.
- No member names, profile details, posts or comments appear anywhere on the landing page.
- A signed-in visitor opening the home address goes straight to their Home feed.

**Related:** REQ-FEAT-001

### NFR-013 · approved · source: requirements:NFR-013

Compliance. Member data is hosted in the EU and handled to GDPR standards, with terms acceptance timestamped per account.

- Category: compliance.
- GDPR: data residency — member data hosted in the EU (stack rationale names an EU region such as eu-west-1).
- GDPR: transparency — the privacy policy states where data is stored, what is collected, and how a member requests deletion of their data.
- GDPR: record of consent — the date and time each member accepted the terms and privacy policy is recorded against their account.
- Note: no industry domain skill was named in the input, so this tracing is taken from the requirement text itself and is for a human to confirm, not legal advice.

**Related:** REQ-FEAT-001, REQ-STACK

### NFR-014 · approved · source: requirements:NFR-014

Scalability. Feeds are built live from the database on each read in pages of 20 posts, with no precomputed timeline or ranking.

- Category: scalability.
- Target: 20 posts per page; tens to a few hundred members, growing to low thousands without rework.
- No precomputed timeline, ranking or promoted content.

**Related:** REQ-FEAT-002, REQ-STACK

### NFR-015 · approved · source: requirements:NFR-015

Compatibility. Every screen works in current major browsers from 360px wide upward, reflowing cleanly up to desktop.

- Category: compatibility.
- Target: 360px wide and upward; desktop checked at 1280px.
- No horizontal scrolling or overlapping elements on a phone.
- Readable column width and visible navigation at 1280px.
- Clean reflow between the two as the window is resized.

**Related:** REQ-SCOPE

### NFR-016 · approved · source: requirements:NFR-016

Compatibility. The web front end and the API are served from two different web addresses, both held as configuration.

- Category: compatibility.
- Both addresses are configuration values, not hard-coded.
- The cross-origin setup is described in the deployment documentation.

**Related:** REQ-FEAT-006, REQ-STACK

### NFR-017 · approved · source: requirements:NFR-017

Accessibility. Core forms are completable with the keyboard alone, and phone navigation is reachable with one thumb.

- Category: accessibility.
- Signup, sign-in, post composer and comment forms can be completed and submitted with the keyboard alone.
- Focus order follows the visual order and the focused control is clearly indicated.
- On a phone: navigation reachable with one thumb; every control large enough to tap accurately.
- The text box and submit action stay visible when the on-screen keyboard opens.

**Related:** REQ-FEAT-001, REQ-FEAT-003

### NFR-018 · approved · source: requirements:NFR-018

Usability. Every place with nothing to show gets a clear explanatory message instead of a blank page, an error or an endless spinner.

- Category: usability.
- Applies to: an empty Home feed, an empty Discover feed, a member who has never posted, a search with no matches, an untouched search box, and a deleted post.

**Related:** REQ-FEAT-002, REQ-FEAT-005

### NFR-019 · approved · source: requirements:NFR-019

Usability. Circle is free forever; no pricing or advertising element appears anywhere in the product.

- Category: usability.
- The landing page states that Circle is free to use.
- No pricing, plan, checkout, billing or advertising element appears anywhere in the product.

**Related:** REQ-SCOPE, REQ-FEAT-001

### NFR-020 · approved · source: requirements:NFR-020

Maintainability. An operator runbook covers backups, restore, migrations and manual password resets.

- Category: maintainability.
- Documentation lets a developer start from a clean machine and get Circle running and deployed.
- Covers database backup and restore, and applying migrations.
- Covers how an operator resets a member's password on request while self-service password reset is unavailable.

**Related:** REQ-FEAT-006

### NFR-021 · approved · source: requirements:NFR-021

Privacy — accepted risk. Sign-in is the only privacy control: there are no private accounts and no per-post privacy.

- Category: privacy. Marked as an accepted risk in the requirements input.
- Any signed-in member can see any profile and any post in full.
- Any member can follow anyone without approval.

**Related:** REQ-FEAT-001, REQ-FEAT-004

### NFR-022 · approved · source: requirements:NFR-022

Security — accepted risk. Email verification at signup is deferred, so email addresses are unproven.

- Category: security. Marked as an accepted risk.
- An account is usable immediately after signup, with no verification email and no confirmation step.
- Noted against REQ-SERVICES: the approved SendGrid service was justified partly by verification emails, which this accepted risk defers.

**Related:** REQ-FEAT-001, REQ-SERVICES

### NFR-023 · approved · source: requirements:NFR-023

Usability — accepted risk. There is no self-service password reset; an operator resets passwords manually on request.

- Category: usability. Marked as an accepted risk.
- No "forgot password" link is offered.
- A member who forgets their password must ask an operator to reset it manually, as stated in the documentation.

**Related:** REQ-FEAT-001, REQ-FEAT-006, NFR-020

### NFR-024 · approved · source: requirements:NFR-024

Compliance — accepted risk. Blocking, reporting, content removal, suspension and an admin moderation queue are deferred and handled manually outside the product.

- Category: compliance. Marked as an accepted risk.
- There is no in-product way to block or report.
- An operator must handle moderation manually against the database.
- A post author cannot remove other members' comments on their own post.
- Conflict noted: the approved backend stack rationale (REQ-STACK) lists blocks, reports and an admin moderation queue as operations the API serves.

**Related:** REQ-FEAT-003, REQ-STACK

### NFR-025 · approved · source: requirements:NFR-025

Privacy — accepted risk. Self-service account deletion is deferred; deletion is handled by an operator on request.

- Category: privacy. Marked as an accepted risk.
- A member who wants their profile and content removed must ask an operator.
- This route must be stated in the privacy policy.

**Related:** NFR-013, REQ-FEAT-001

### NFR-026 · approved · source: requirements:NFR-026

Usability — accepted risk. No notifications of any kind are sent or shown.

- Category: usability. Marked as an accepted risk.
- In-app notifications are deferred; no email, SMS or push notification is sent.
- Members discover likes, comments and new followers by visiting their own posts and profile.
- Conflict noted: the approved frontend stack rationale (REQ-STACK) refers to a notifications list.

**Related:** REQ-FEAT-003, REQ-FEAT-004, REQ-STACK
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-02

**Capabilities in scope:** Member signup and login with email and password, Members-only wall with a public landing and signup page, Member profile with name and short bio, Short text posts, Deleting your own posts, Likes on posts, one per member and toggleable, Comments under a post, Deleting your own comments, Following and unfollowing other members, Home feed of posts from people you follow, newest first, Discover feed of recent posts from everyone, newest first, Member search by name, Viewing another member's profile and their posts, Editing your own name and bio, Responsive phone and desktop layouts, Setup and usage documentation for running Circle, Posts capped at about 500 characters, comments at about 300, Posts and comments deletable by their author but never editable, Comments shown as a flat list, not threaded replies, Feeds built live from the database with infinite scroll, No private or locked accounts and no per-post privacy, Circle is free forever — no payments, subscriptions or ads

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The earlier assumption named Node/TypeScript; that is not something this platform can build, so I have changed it to FastAPI, the closest equivalent available — a small, fast API that serves exactly the operations Circle needs: signup and login, posts, likes, comments, follows, blocks, reports and the admin moderation queue. It gets you to a working launch quickly, which you said is the priority. |
| cloud | AWS | You need EU data residency for GDPR and object storage for profile pictures; AWS gives you both in one place — run everything in an EU region such as eu-west-1, with the database, the API and the picture storage side by side. It is also the platform default here, so there is nothing custom to arrange and you can be live quickly. |
| database | PostgreSQL | Everything in Circle is relationships between records — who follows whom, who liked what, which comment belongs to which post, who blocked whom. PostgreSQL expresses that directly, so the Home feed, Discover feed, block filtering and member-name search are all plain queries against one database. At tens to a few hundred members, and on to low thousands, a single Postgres instance answers those live with room to spare. |
| frontend | React | Circle is one responsive web app that has to feel right on a phone and on a desktop, with an infinite-scrolling feed, likes that toggle instantly and a notifications list. React handles that kind of live, interactive screen well and is the most common choice for it, so the work is quick to start and easy to hand to another developer later. It also matches the technical assumption already recorded for the project. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Account signup and sign-in

Anyone can create a Circle account with an email address and a password, sign in, and sign out. Passwords are never stored in a readable form, and sessions end on sign-out or expiry.

Assumptions surfaced here:
- Email and password only. No social login (Google/Apple) and no two-factor authentication in this version.
- SCOPE ASSUMPTION: email verification at signup and the "forgot password" reset email were part of the confirmed understanding but fall outside the Lightweight MVP capability list, so they are deferred to a later version. Until then a member who forgets their password cannot self-serve a reset, and no transactional email provider, API key or verified sending domain is required to run Circle. If the human wants either flow in this version, it must be added back explicitly.
- SCOPE ASSUMPTION: self-service account deletion, blocking, reporting, admin moderation and in-app notifications are likewise deferred beyond this scope (see the relevant epics).
- Terms and privacy pages are accepted at signup; data is assumed to be hosted in the EU and handled to GDPR standards, as no target region was given.
- There is no minimum age gate or age verification beyond accepting the terms.
- Minimum password length is assumed to be 10 characters; no complexity rules are imposed.
- Session lifetime is assumed to be 30 days of inactivity.

### US-001: Sign up with an email address and password

**Priority:** critical

> As a visitor, I want to create a Circle account with my email address and a password, so that I can get inside the members-only network and start posting.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am an anonymous visitor on the signup page | I enter an email address not already registered, a password of at least 10 characters, a display name, and tick acceptance of the terms and privacy policy, then submit | my account is created, I am signed in, and I land on the Home feed |
| AC-002 | an account already exists for the email address I enter | I submit the signup form | signup is refused with a message telling me that address is already registered and offering a link to sign in, and no second account is created |
| AC-003 | I am on the signup page | I enter a password shorter than 10 characters, or an address that is not a valid email format | the form is not submitted and the specific field is flagged with a message explaining what is required |
| AC-004 | I am on the signup page and have not ticked acceptance of the terms and privacy policy | I try to submit | the account is not created and I am told I must accept the terms and privacy policy to continue |
| AC-005 | I have just completed signup | an administrator inspects the stored account record | the password appears only as a salted hash with no way to recover the original value, and the plain password appears in no log, database column or error message |
| AC-006 | ASSUMPTION - email verification is deferred beyond this scope | I finish signing up | my account is usable immediately with no verification email sent or confirmation step required |

### US-002: Sign in to my account

**Priority:** critical

> As a member, I want to sign in with my email address and password, so that I can get back to my feed and my profile.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I have a Circle account and am signed out | I enter my email address and correct password on the sign-in page | a session starts and I am taken to the Home feed |
| AC-008 | I am on the sign-in page | I enter a correct email address with the wrong password, or an email address with no account | I see the same generic "email address or password is incorrect" message in both cases, no session starts, and the response does not reveal whether the account exists |
| AC-009 | ASSUMPTION - password reset by email is deferred beyond this scope | I view the sign-in page | there is no "forgot password" link, and the usage documentation states that a forgotten password currently requires an operator to reset it manually |

### US-003: Sign out and have idle sessions expire

**Priority:** critical

> As a member, I want my session to end when I sign out and to expire on its own after a long idle period, so that nobody can use my account from a device I have walked away from.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am signed in on a device | I choose Sign out | my session ends, I am returned to the landing page, and requesting any members-only page or data afterwards sends me to sign in |
| AC-011 | I have signed out | I press the browser back button to a members-only page I had open | no member content is shown and I am asked to sign in |
| AC-012 | ASSUMPTION - a 30-day inactivity lifetime; I have not used Circle for longer than that | I return and open a members-only page | my previous session is no longer accepted and I must sign in again |
| AC-013 | I am signed in on my phone and on my laptop | I sign out on the phone | the phone session ends while the laptop session continues until it is signed out or expires |

### US-004: Read the terms and privacy policy

**Priority:** medium

> As a visitor or member, I want to read the terms of use and privacy policy, so that I know what I am agreeing to and how my data is handled.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | I am an anonymous visitor | I open the terms page or the privacy policy page, including from the links on the signup form | the full text is readable without signing in |
| AC-015 | ASSUMPTION - data is hosted in the EU and handled to GDPR standards, as no target region was specified | I read the privacy policy | it states where data is stored, what is collected, and how a member can request deletion of their data |
| AC-016 | I complete signup | the account record is inspected | the date and time of my acceptance of the terms and privacy policy is recorded against my account |

## EPIC-002: Members-only wall and public landing page

Circle has exactly one public surface: a landing/signup page, plus the terms and privacy pages. Everything else — profiles, posts, comments, feeds and search — requires a signed-in account.

Assumptions surfaced here:
- The members-only boundary is the only privacy control. There are no private or locked accounts and no per-post privacy settings; any signed-in member can see any profile and any post.
- SCOPE ASSUMPTION: blocking another member, reporting posts/comments/members, and the admin moderation queue were part of the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred. In this version there is no in-product way to block, report, remove another member's content or suspend an account; moderation must be handled manually by an operator against the database. No admin role flag or seeded first admin is required at this scope.
- Circle is free forever: no payments, subscriptions, plans, billing or advertising anywhere in the product.

### US-005: See a public landing page as an anonymous visitor

**Priority:** critical

> As a anonymous visitor, I want a landing page that explains Circle and invites me to sign up, so that I can decide whether to join.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am not signed in | I open the Circle home address | I see a landing page describing what Circle is, with clear "Sign up" and "Sign in" actions and links to the terms and privacy policy |
| AC-018 | I am an anonymous visitor on the landing page | I look at the page content | no member names, profile details, posts or comments are shown anywhere on it |
| AC-019 | ASSUMPTION - Circle is free forever with no payments, subscriptions or ads | I browse the landing page and every page inside the app | the landing page states that Circle is free to use, and no pricing, plan, checkout, billing or advertising element appears anywhere in the product |
| AC-020 | I am already signed in | I open the Circle home address | I am taken straight to my Home feed instead of the landing page |

### US-006: Keep all member content behind sign-in

**Priority:** critical

> As a member, I want profiles, posts, comments and feeds to be unreachable by anyone who is not signed in, so that what I share stays inside the community.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I am not signed in | I open a direct link to a feed, a member profile, a post or a search page | no content is shown and I am sent to the sign-in page |
| AC-022 | I was sent to sign-in from a direct link to a member profile or post | I sign in successfully | I am taken to the page I originally asked for |
| AC-023 | I am not signed in | a request is made directly to a content endpoint of the Circle API without a valid session | the response is an authentication error containing no member data |
| AC-024 | ASSUMPTION - there are no private or locked accounts and no per-post privacy | I am signed in and open any other member's profile or post | I can see it in full, with no request-to-follow step and no per-post visibility control offered anywhere |

### US-007: Keep member content out of search engines

**Priority:** high

> As a member, I want search engines to index only the landing, terms and privacy pages, so that my name and posts do not turn up in a web search.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | the site's crawler instructions are fetched | a search engine reads them | the landing, terms and privacy pages are allowed and all members-only paths are disallowed |
| AC-026 | a crawler requests a members-only page without a session | the response is returned | it contains no member content and carries an instruction not to index the page |

## EPIC-003: Member profiles

Every member has a profile with a display name and a short bio, and can view other members' profiles together with their posts.

Assumptions surfaced here:
- Display name is assumed to be up to 50 characters and is required; the bio is optional and capped at 160 characters. Names are not required to be unique.
- SCOPE ASSUMPTION: profile pictures were part of the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred; profiles show a generated initial-based avatar instead, and no S3-compatible object storage is required at this scope.
- SCOPE ASSUMPTION: self-service account deletion (removing the member's profile and content) is also deferred beyond this scope and must be handled by an operator on request, as noted in the privacy policy.
- Profiles are not editable by anyone other than their owner, and email addresses are never shown on a profile.

### US-008: Edit my own name and bio

**Priority:** high

> As a member, I want to change my display name and short bio, so that other members know who I am.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | I am signed in and on my own profile | I open Edit profile, change my display name and bio, and save | the changes are stored and shown immediately on my profile and alongside my posts and comments |
| AC-028 | ASSUMPTION - name up to 50 characters, bio optional up to 160 | I enter a name longer than 50 characters, a bio longer than 160 characters, or leave the name blank | the save is refused with a message naming the offending field, and my existing profile is unchanged |
| AC-029 | I am signed in | I open another member's profile | no edit controls are offered, and a direct request to change that member's profile is refused |
| AC-030 | ASSUMPTION - profile pictures are deferred beyond this scope | I view any profile | an avatar generated from the member's initials is shown and no upload control is present |

### US-009: View another member's profile and their posts

**Priority:** high

> As a member, I want to open another member's profile and read their posts, so that I can decide whether to follow them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I am signed in | I open another member's profile from a feed, a comment or a search result | I see their display name, bio, follower and following counts, a Follow or Unfollow button, and their posts newest first |
| AC-032 | I am viewing a member who has never posted | the profile loads | an empty-state message is shown in place of the post list instead of an error |
| AC-033 | I am viewing another member's profile | I look at their posts | I can like and comment on them but no delete control is offered on posts that are not mine |
| AC-034 | I am signed in | I open my own profile | I see my own name, bio, counts and posts, with an Edit profile action and delete controls on my own posts |

## EPIC-004: Short text posts

Members write short, text-only posts and can delete their own. Posts are never editable.

Assumptions surfaced here:
- Posts are capped at 500 characters.
- Posts and comments can be deleted by their author but not edited; there is no edit control anywhere.
- Posts are text only: no image, video or audio attachments in this version. Links typed into a post are plain text with no preview card.

### US-010: Write a short text post

**Priority:** critical

> As a member, I want to publish a short text post, so that the people who follow me can read what I have to say.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I am signed in with the post composer open | I type up to 500 characters of text and press Post | the post is saved with my authorship and the current timestamp, appears at the top of my Home feed and the Discover feed, and the composer clears |
| AC-036 | ASSUMPTION - posts are capped at 500 characters | I type in the composer | a live counter shows characters remaining, and once I reach 500 the Post action is disabled and further typing is not accepted |
| AC-037 | the composer is empty or contains only spaces and line breaks | I look at the Post action | it is disabled and no empty post can be created |
| AC-038 | ASSUMPTION - posts are text only in this version | I use the composer | there is no control to attach an image, video, audio file or link preview |
| AC-039 | I write a post containing line breaks and characters that could be read as markup | the post is displayed in a feed | line breaks are preserved and the text is rendered as plain text with no markup executed |

### US-011: Delete my own post

**Priority:** high

> As a member, I want to delete a post I wrote, so that I can take back something I no longer want to share.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | I am viewing one of my own posts | I choose Delete and confirm | the post disappears from my profile and from every feed, and its likes and comments are removed with it |
| AC-041 | I have chosen Delete on my own post | I cancel the confirmation | the post remains unchanged |
| AC-042 | a post was written by another member | I view it | no delete control is offered, and a direct request to delete that post is refused with an authorisation error and the post remains |
| AC-043 | a post has been deleted | someone opens a link to it | a clear "this post is no longer available" message is shown |

### US-012: Posts and comments cannot be edited

**Priority:** medium

> As a member, I want it to be clear that posts and comments cannot be changed after publishing, so that nobody can alter what was said after other people have responded to it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | ASSUMPTION - posts and comments are deletable by their author but never editable | I view any of my own posts or comments | only a delete action is offered and no edit action exists anywhere in the interface |
| AC-045 | a post or comment already exists | a direct request is made to modify its text | the request is refused and the stored text is unchanged |

## EPIC-005: Likes and comments

Members react to posts with a single toggleable like and discuss them in a flat comment list.

Assumptions surfaced here:
- One like per member per post, toggleable on and off. A member is assumed to be allowed to like their own post, as no rule against it was discussed.
- Comments are capped at 300 characters and shown as a flat list under the post, oldest first — not threaded replies, with no reply-to-comment or comment-liking.
- SCOPE ASSUMPTION: in-app notifications for likes, comments and new followers were part of the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred; members discover activity by visiting their posts and profile. No email, SMS or push notification of any kind is sent.

### US-013: Like and unlike a post

**Priority:** high

> As a member, I want to like a post and take the like back, so that I can show appreciation without writing a comment.

| ID | Given | When | Then |
|---|---|---|---|
| AC-046 | I am viewing a post I have not liked | I tap Like | the control shows as liked, the like count increases by one, and the like persists after I reload the page |
| AC-047 | I have already liked a post | I tap Like again | my like is removed, the count decreases by one, and the control returns to its unliked state |
| AC-048 | ASSUMPTION - one like per member per post | I tap Like repeatedly or a duplicate like request is submitted | the count never counts me more than once |
| AC-049 | a post has been liked by several members | I view it | the total like count is shown and reflects every member's likes, not just mine |
| AC-050 | ASSUMPTION - liking your own post is permitted, as no rule against it was discussed | I tap Like on a post I wrote | the like is recorded like any other |

### US-014: Comment on a post

**Priority:** high

> As a member, I want to add a short comment under a post, so that I can join the conversation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-051 | I am viewing a post | I type up to 300 characters into the comment box and submit | my comment is saved and appears at the end of the comment list with my name and a timestamp, and the comment count increases by one |
| AC-052 | ASSUMPTION - comments are capped at 300 characters | I type in the comment box | a counter shows characters remaining and submission is blocked beyond 300 characters |
| AC-053 | the comment box is empty or contains only whitespace | I try to submit | no comment is created and the submit action is disabled |
| AC-054 | ASSUMPTION - comments are a flat list, not threaded | I view a post with several comments | they are listed oldest first at one level, with no reply-to-comment control, no nesting and no like control on comments |
| AC-055 | a post's author has deleted the post | I try to open it | its comments are gone along with it |

### US-015: Delete my own comment

**Priority:** medium

> As a member, I want to delete a comment I wrote, so that I can withdraw something I regret saying.

| ID | Given | When | Then |
|---|---|---|---|
| AC-056 | I am viewing a comment I wrote | I choose Delete and confirm | the comment is removed from the list and the post's comment count decreases by one |
| AC-057 | a comment was written by another member | I view it | no delete control is offered, and a direct request to delete it is refused and the comment remains |
| AC-058 | ASSUMPTION - a post author cannot moderate comments on their own post in this version | I view a comment someone else left on my post | no delete control is offered to me |

## EPIC-006: Following other members

Members follow and unfollow each other freely; following is what fills the Home feed.

Assumptions surfaced here:
- No approval is needed to follow anyone, because there are no private or locked accounts.
- Following is one-directional; a follow back is a separate action.
- SCOPE ASSUMPTION: a notification when someone follows you is deferred along with the rest of in-app notifications. Follower counts and lists are how a member notices new followers.

### US-016: Follow another member

**Priority:** critical

> As a member, I want to follow another member, so that their posts appear in my Home feed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-059 | ASSUMPTION - following needs no approval | I press Follow on another member's profile or search result | the follow takes effect immediately with no request or approval step, the button changes to Unfollow, and their follower count increases by one |
| AC-060 | I have just followed someone | I open my Home feed | their existing and future posts appear in it |
| AC-061 | I am viewing my own profile | I look for a follow control | none is offered, and a direct request to follow myself is refused |
| AC-062 | I already follow a member | a duplicate follow request is submitted | their follower count still counts me only once |

### US-017: Unfollow a member

**Priority:** high

> As a member, I want to stop following someone, so that their posts leave my Home feed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-063 | I follow a member | I press Unfollow on their profile | the follow is removed, the button returns to Follow, and their follower count decreases by one |
| AC-064 | I have just unfollowed a member | I reload my Home feed | their posts no longer appear in it, while their posts remain visible on their profile and in Discover |

### US-018: See follower and following counts

**Priority:** low

> As a member, I want to see how many people a member follows and is followed by, so that I can get a sense of who is active in the community.

| ID | Given | When | Then |
|---|---|---|---|
| AC-065 | I am signed in and viewing any profile | the profile loads | accurate follower and following counts are shown |
| AC-066 | I am viewing a profile | someone new follows that member and I reload the page | the follower count reflects the change |

## EPIC-007: Home and Discover feeds

Two reverse-chronological feeds: Home shows posts from the people a member follows, Discover shows recent posts from everyone so a brand-new member always has something to read.

Assumptions surfaced here:
- Feeds are built live by querying the database on each read with pagination/infinite scroll, not precomputed timelines. This suits tens to a few hundred members and grows to low thousands without rework.
- The Home feed is assumed to include the member's own posts alongside those of the people they follow.
- Page size is assumed to be 20 posts per load.
- There is no ranking, algorithm or promoted content: strictly newest first.

### US-019: Read my Home feed of posts from people I follow

**Priority:** critical

> As a member, I want a feed of posts from the people I follow, newest first, so that I can catch up on the people I care about.

| ID | Given | When | Then |
|---|---|---|---|
| AC-067 | I follow several members who have posted | I open my Home feed | I see their posts ordered newest first, each showing the author's name, the text, the time posted, and the like and comment counts |
| AC-068 | ASSUMPTION - my own posts appear in my Home feed | I publish a post and open my Home feed | my post is at the top alongside posts from the people I follow |
| AC-069 | a member I do not follow publishes a post | I open my Home feed | that post does not appear in it |
| AC-070 | ASSUMPTION - strictly newest first, with no ranking | I compare consecutive posts in the feed | each post is no newer than the one above it, and no promoted, sponsored or algorithmically boosted item appears |

### US-020: Be pointed to Discover when my Home feed is empty

**Priority:** high

> As a new member who follows nobody yet, I want a helpful empty state instead of a blank page, so that I know how to find people to follow.

| ID | Given | When | Then |
|---|---|---|---|
| AC-071 | I have just signed up and follow nobody | I open my Home feed | I see a message explaining that my feed fills up as I follow people, with links to the Discover feed and to member search |
| AC-072 | I follow people but none of them has posted yet | I open my Home feed | the same kind of empty-state message is shown rather than an error or an endless loading state |

### US-021: Read the Discover feed of recent posts from everyone

**Priority:** critical

> As a member, I want a feed of recent posts from all members, newest first, so that I can find people worth following even before I follow anyone.

| ID | Given | When | Then |
|---|---|---|---|
| AC-073 | I am signed in | I open the Discover tab | I see recent posts from all members ordered newest first, regardless of whether I follow their authors |
| AC-074 | I am reading the Discover feed | I tap a post author's name | I am taken to their profile where I can follow them |
| AC-075 | I am reading the Discover feed | I like or comment on a post there | it behaves exactly as it does in the Home feed |
| AC-076 | no member has posted anything yet | I open Discover | an empty-state message inviting me to write the first post is shown |

### US-022: Scroll a feed continuously to load older posts

**Priority:** high

> As a member, I want older posts to load as I scroll, so that I can keep reading without clicking through pages.

| ID | Given | When | Then |
|---|---|---|---|
| AC-077 | ASSUMPTION - 20 posts per load, queried live from the database | I open Home or Discover | the first 20 posts load and a loading indicator appears as I reach the bottom while the next 20 are fetched |
| AC-078 | I keep scrolling through a feed | successive pages load | no post appears twice and no post is skipped, even when new posts are published while I am scrolling |
| AC-079 | I have scrolled to the oldest post available | I reach the bottom | loading stops and an end-of-feed indicator is shown rather than an endless spinner |
| AC-080 | a feed page fails to load because of a network problem | the failure occurs | an error message with a retry action is shown and the posts already loaded remain on screen |

## EPIC-008: Finding members by name

Members find each other through a search box that matches member display names.

Assumptions surfaced here:
- Search matches the display name only — not bios, post text or email addresses.
- Matching is assumed to be case-insensitive and partial (a substring match), with results capped at 20 per page.
- There are no algorithmic "people you may know" suggestions in this version.

### US-023: Search for members by name

**Priority:** high

> As a member, I want to search for other members by name, so that I can find and follow people I know.

| ID | Given | When | Then |
|---|---|---|---|
| AC-081 | ASSUMPTION - case-insensitive partial match on display name | I type part of a member's name into the search box | members whose display name contains that text are listed regardless of letter case, each with their name, bio snippet and a Follow or Unfollow button |
| AC-082 | I am looking at search results | I press Follow on a result, or tap the result to open the profile and follow from there | the follow takes effect and the button state updates without losing my search results |
| AC-083 | no member's name matches what I typed | the search completes | a "no members found" message is shown instead of a blank or erroring page |
| AC-084 | ASSUMPTION - search covers display names only | I search for text that appears only in a member's bio, in a post, or in an email address | no member is returned on that basis |
| AC-085 | I submit an empty search | the page responds | no results are listed and I am prompted to type a name |
| AC-086 | ASSUMPTION - no "people you may know" suggestions in this version | I open the search page before typing anything | no recommended or suggested members are shown |

## EPIC-009: Responsive phone and desktop experience

Circle is one responsive web application that works on a phone browser and on a desktop browser. There are no native iOS or Android apps in this version.

Assumptions surfaced here:
- Supported viewport range is assumed to run from 360px wide upward, on current versions of the major browsers.
- SCOPE ASSUMPTION: no push notifications and no offline or installable-app behaviour at this scope.

### US-024: Use Circle comfortably on my phone

**Priority:** high

> As a member on a phone, I want every screen to fit and work on a small touchscreen, so that I can read and post while away from my desk.

| ID | Given | When | Then |
|---|---|---|---|
| AC-087 | ASSUMPTION - viewports from 360px wide upward are supported | I open the landing, signup, sign-in, Home feed, Discover feed, search, profile, edit-profile and post pages on a 360px-wide screen | all content and controls fit the width with no horizontal scrolling and no overlapping elements |
| AC-088 | I am on a phone | I navigate between Home, Discover, search and my profile | the navigation is reachable with one thumb and every interactive control is large enough to tap accurately |
| AC-089 | I am composing a post or comment on a phone | the on-screen keyboard opens | the text box and the submit action stay visible and usable |

### US-025: Use Circle on a desktop browser

**Priority:** medium

> As a member on a laptop or desktop, I want the layout to use the extra width sensibly, so that the app feels native to a big screen rather than a stretched phone page.

| ID | Given | When | Then |
|---|---|---|---|
| AC-090 | I open Circle on a desktop browser at 1280px wide | I view a feed | content is laid out within a readable column width with navigation always visible, and no text line runs the full width of the screen |
| AC-091 | I am on a desktop browser | I resize the window gradually from wide to narrow | the layout reflows between desktop and phone presentations without content being clipped or becoming unreachable |
| AC-092 | I use the keyboard only | I tab through the signup, sign-in, post composer and comment forms | focus order follows the visual order, the focused control is clearly indicated, and I can submit each form without a mouse |

## EPIC-010: Setup and usage documentation

Written documentation covering how to run, configure and deploy Circle, and how to use it as a member.

Assumptions surfaced here:
- The stack is assumed to be a React/TypeScript front end, a Node/TypeScript API and a PostgreSQL database on a managed cloud host, with the web pages and the API served from two different web addresses.
- No transactional email provider, API key or verified sending domain is needed at this scope, because email verification and password reset are deferred.
- All credentials and secrets appear in the documentation only as angle-bracket placeholders such as <database-password>; no real or example-looking values are published.

### US-026: Follow a setup guide to run and deploy Circle

**Priority:** medium

> As a developer or operator, I want step-by-step setup instructions, so that I can get Circle running locally and deployed without guesswork.

| ID | Given | When | Then |
|---|---|---|---|
| AC-093 | I have a clean machine and the setup guide | I follow it end to end | I can install prerequisites, create and migrate the PostgreSQL database, start the API and the web front end, and sign up a first account |
| AC-094 | ASSUMPTION - secrets are shown only as placeholders | I read the configuration section | every required setting is listed with its purpose and a placeholder value such as <database-password> or <session-signing-secret>, and no real or example-looking credential appears anywhere |
| AC-095 | the web front end and the API are served from two different web addresses | I read the deployment section | it states both addresses as configuration, explains how the front end is pointed at the API, and describes the cross-origin configuration needed |
| AC-096 | I am preparing a deployment | I read the operations section | it covers database backup and restore, how to apply migrations, and — because password reset is deferred at this scope — how an operator resets a member's password on request |

### US-027: Read a short usage guide for members

**Priority:** low

> As a new member, I want a short guide to what Circle does, so that I can get going without being shown around by someone else.

| ID | Given | When | Then |
|---|---|---|---|
| AC-097 | I am a new member | I read the usage guide | it explains signing up, writing and deleting a post, liking and commenting, following people, the difference between Home and Discover, and searching for members by name |
| AC-098 | ASSUMPTION - deferred features must not be implied as available | I read the usage guide | it states plainly that posts and comments cannot be edited, that there are no private accounts, that Circle is free with no ads, and that blocking, reporting, notifications, profile pictures, email verification, password reset and self-service account deletion are not available in this version |
<!-- sdlc:auto:end epics -->
