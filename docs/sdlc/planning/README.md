# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### PLAN-EPIC-001 · approved · source: planning:EPIC-001

Account signup and sign-in. Anyone can create a Circle account with an email address and password, sign in and sign out, with passwords never stored readably and sessions ending on sign-out or expiry.

Assumptions surfaced on this epic:
- Email and password only — no social login (Google/Apple) and no two-factor authentication in this version.
- SCOPE ASSUMPTION: email verification at signup and the forgot-password reset email were in the confirmed understanding but fall outside the Lightweight MVP capability list, so they are deferred. Until then a member who forgets their password cannot self-serve a reset, and no transactional email provider, API key or verified sending domain is required to run Circle. Re-adding either flow must be requested explicitly. (Conflicts with the approved SendGrid service in REQ-SERVICES — both recorded.)
- SCOPE ASSUMPTION: self-service account deletion, blocking, reporting, admin moderation and in-app notifications are likewise deferred.
- Terms and privacy pages are accepted at signup; data assumed hosted in the EU and handled to GDPR standards, as no target region was given.
- No minimum age gate or age verification beyond accepting the terms.
- Minimum password length assumed 10 characters, no complexity rules.
- Session lifetime assumed 30 days of inactivity.

**Related:** US-001, US-002, US-003, US-004, REQ-FEAT-001

### PLAN-EPIC-002 · approved · source: planning:EPIC-002

Members-only wall and public landing page. Circle has exactly one public surface — the landing/signup page plus terms and privacy; profiles, posts, comments, feeds and search all require a signed-in account.

Assumptions surfaced on this epic:
- The members-only boundary is the only privacy control: no private or locked accounts, no per-post privacy; any signed-in member can see any profile and any post.
- SCOPE ASSUMPTION: blocking, reporting posts/comments/members, and the admin moderation queue were in the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred. No in-product way to block, report, remove another member's content or suspend an account; moderation is manual by an operator against the database. No admin role flag or seeded first admin is required at this scope.
- Circle is free forever: no payments, subscriptions, plans, billing or advertising anywhere in the product.

**Related:** US-005, US-006, US-007, REQ-FEAT-001

### PLAN-EPIC-003 · approved · source: planning:EPIC-003

Member profiles. Every member has a profile with a display name and short bio, and can view other members' profiles together with their posts.

Assumptions surfaced on this epic:
- Display name assumed up to 50 characters and required; bio optional and capped at 160 characters. Names need not be unique.
- SCOPE ASSUMPTION: profile pictures were in the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred; profiles show a generated initial-based avatar and no S3-compatible object storage is required at this scope. (Conflicts with the approved Amazon S3 service in REQ-SERVICES — both recorded.)
- SCOPE ASSUMPTION: self-service account deletion is deferred and must be handled by an operator on request, as noted in the privacy policy.
- Profiles are not editable by anyone other than their owner, and email addresses are never shown on a profile.

**Related:** US-008, US-009, REQ-FEAT-004

### PLAN-EPIC-004 · approved · source: planning:EPIC-004

Short text posts. Members write short text-only posts and can delete their own; posts are never editable.

Assumptions surfaced on this epic:
- Posts are capped at 500 characters.
- Posts and comments can be deleted by their author but not edited; there is no edit control anywhere.
- Posts are text only — no image, video or audio attachments in this version. Links typed into a post are plain text with no preview card.

**Related:** US-010, US-011, US-012, REQ-FEAT-003

### PLAN-EPIC-005 · approved · source: planning:EPIC-005

Likes and comments. Members react to posts with a single toggleable like and discuss them in a flat comment list.

Assumptions surfaced on this epic:
- One like per member per post, toggleable on and off. A member may like their own post, as no rule against it was discussed.
- Comments capped at 300 characters and shown as a flat list under the post, oldest first — not threaded, with no reply-to-comment and no comment liking.
- SCOPE ASSUMPTION: in-app notifications for likes, comments and new followers were in the confirmed understanding but are outside the Lightweight MVP capability list, so they are deferred; members discover activity by visiting their posts and profile. No email, SMS or push notification of any kind is sent.

**Related:** US-013, US-014, US-015, REQ-FEAT-003

### PLAN-EPIC-006 · approved · source: planning:EPIC-006

Following other members. Members follow and unfollow each other freely; following is what fills the Home feed.

Assumptions surfaced on this epic:
- No approval is needed to follow anyone, because there are no private or locked accounts.
- Following is one-directional; a follow back is a separate action.
- SCOPE ASSUMPTION: a notification when someone follows you is deferred along with the rest of in-app notifications. Follower counts and lists are how a member notices new followers.

**Related:** US-016, US-017, US-018, REQ-FEAT-004

### PLAN-EPIC-007 · approved · source: planning:EPIC-007

Home and Discover feeds. Two reverse-chronological feeds: Home shows posts from the people a member follows, Discover shows recent posts from everyone so a brand-new member always has something to read.

Assumptions surfaced on this epic:
- Feeds are built live by querying the database on each read with pagination/infinite scroll, not precomputed timelines. Suits tens to a few hundred members and grows to low thousands without rework.
- The Home feed includes the member's own posts alongside those of the people they follow.
- Page size assumed 20 posts per load.
- No ranking, algorithm or promoted content: strictly newest first.

**Related:** US-019, US-020, US-021, US-022, REQ-FEAT-002

### PLAN-EPIC-008 · approved · source: planning:EPIC-008

Finding members by name. Members find each other through a search box that matches member display names.

Assumptions surfaced on this epic:
- Search matches the display name only — not bios, post text or email addresses.
- Matching assumed case-insensitive and partial (substring), with results capped at 20 per page.
- No algorithmic "people you may know" suggestions in this version.

**Related:** US-023, REQ-FEAT-005

### PLAN-EPIC-009 · approved · source: planning:EPIC-009

Responsive phone and desktop experience. Circle is one responsive web application that works in a phone browser and a desktop browser; there are no native iOS or Android apps in this version.

Assumptions surfaced on this epic:
- Supported viewport range assumed from 360px wide upward, on current versions of the major browsers.
- SCOPE ASSUMPTION: no push notifications and no offline or installable-app behaviour at this scope.

**Related:** US-024, US-025, NFR-015, NFR-017

### PLAN-EPIC-010 · approved · source: planning:EPIC-010

Setup and usage documentation. Written documentation covering how to run, configure and deploy Circle, and how to use it as a member.

Assumptions surfaced on this epic:
- Stack assumed to be a React/TypeScript front end, a Node/TypeScript API and a PostgreSQL database on a managed cloud host, with web pages and API served from two different web addresses. (Conflicts with the approved stack in REQ-STACK, which specifies FastAPI 0.115 on AWS — both recorded.)
- No transactional email provider, API key or verified sending domain is needed at this scope, because email verification and password reset are deferred. (Conflicts with the approved SendGrid service in REQ-SERVICES.)
- All credentials and secrets appear in documentation only as angle-bracket placeholders such as <database-password>; no real or example-looking values are published.

**Related:** US-026, US-027, REQ-FEAT-006, REQ-STACK
<!-- sdlc:auto:end narrative -->
