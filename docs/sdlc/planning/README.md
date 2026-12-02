# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Account signup and sign-in. Anyone can create a Circle account with an email address and password, sign in and sign out. Passwords are never stored in readable form and sessions end on sign-out or expiry.

Scope decisions and assumptions recorded against this epic:
- Email and password only: no social login (Google/Apple), no two-factor authentication in this version.
- SCOPE ASSUMPTION (deferred): email verification at signup and "forgot password" reset email were in the confirmed understanding but fall outside the Lightweight MVP capability list. Consequence: a member who forgets their password cannot self-serve a reset, and no transactional email provider, API key or verified sending domain is required to run Circle. Re-adding either flow requires an explicit human decision.
- SCOPE ASSUMPTION (deferred): self-service account deletion, blocking, reporting, admin moderation and in-app notifications are deferred (see EPIC-002, EPIC-003, EPIC-005).
- Terms and privacy pages are accepted at signup; data assumed hosted in the EU and handled to GDPR standards, as no target region was given.
- No minimum age gate or age verification beyond accepting the terms.
- Minimum password length assumed at 10 characters, no complexity rules.
- Session lifetime assumed at 30 days of inactivity.

Plan backlog: 4 stories, 16 points total (US-001 8 / backend-agent, US-002 3 / backend-agent, US-003 3 / backend-agent, US-004 2 / frontend-agent). US-001 is broken into four tasks: users and sessions migration (backend-agent), POST /auth/signup (backend-agent), signup screen (frontend-agent), credential-handling test suite (qa-agent).

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Members-only wall and public landing page. Circle exposes exactly one public surface — the landing/signup page plus terms and privacy pages — and everything else requires a signed-in account.

Scope decisions and assumptions recorded against this epic:
- The members-only boundary is the only privacy control: no private or locked accounts, no per-post privacy settings; any signed-in member can see any profile and any post.
- SCOPE ASSUMPTION (deferred): blocking, reporting posts/comments/members, and the admin moderation queue were in the confirmed understanding but are outside the Lightweight MVP capability list. Consequence: no in-product way to block, report, remove another member's content or suspend an account; moderation is handled manually by an operator against the database. No admin role flag or seeded first admin is required at this scope.
- Circle is free forever: no payments, subscriptions, plans, billing or advertising anywhere in the product.

Plan backlog: 3 stories, 6 points total (US-005 2 / frontend-agent, US-006 3 / security-agent, US-007 1 / devops-agent).

**Related:** US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Member profiles. Every member has a profile with a display name and short bio, and can view other members' profiles together with their posts.

Scope decisions and assumptions recorded against this epic:
- Display name assumed up to 50 characters and required; bio optional and capped at 160 characters. Names are not required to be unique.
- SCOPE ASSUMPTION (deferred): profile pictures were in the confirmed understanding but are outside the Lightweight MVP capability list. Profiles instead show a generated initial-based avatar, and no S3-compatible object storage is required at this scope.
- SCOPE ASSUMPTION (deferred): self-service account deletion (removing profile and content) is handled by an operator on request, as noted in the privacy policy.
- Profiles are editable only by their owner; email addresses are never shown on a profile.

Plan backlog: 2 stories, 8 points total (US-008 3 / frontend-agent, US-009 5 / frontend-agent).

**Related:** US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

Short text posts. Members publish short, text-only posts and can delete their own; posts are never editable.

Scope decisions and assumptions recorded against this epic:
- Posts capped at 500 characters.
- Posts and comments are deletable by their author but not editable; no edit control exists anywhere in the product.
- Posts are text only: no image, video or audio attachments in this version. Links typed into a post stay plain text with no preview card.

Plan backlog: 3 stories, 12 points total (US-010 8 / backend-agent, US-011 3 / backend-agent, US-012 1 / qa-agent). US-010 is broken into four tasks: posts migration (backend-agent), POST /posts (backend-agent), post composer (frontend-agent), plain-text rendering for post bodies (frontend-agent).

**Related:** US-010, US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Likes and comments. Members react to posts with a single toggleable like and discuss them in a flat comment list.

Scope decisions and assumptions recorded against this epic:
- One like per member per post, toggleable on and off. Liking your own post is assumed permitted, as no rule against it was discussed.
- Comments capped at 300 characters and shown as a flat list under the post, oldest first. No threaded replies, no reply-to-comment, no comment liking.
- SCOPE ASSUMPTION (deferred): in-app notifications for likes, comments and new followers were in the confirmed understanding but are outside the Lightweight MVP capability list. Members discover activity by visiting their posts and profile. No email, SMS or push notification of any kind is sent.

Plan backlog: 3 stories, 10 points total (US-013 3 / backend-agent, US-014 5 / backend-agent, US-015 2 / backend-agent).

**Related:** US-013, US-014, US-015

### EPIC-006 · approved · source: planning:EPIC-006

Following other members. Members follow and unfollow each other freely, and following is what fills the Home feed.

Scope decisions and assumptions recorded against this epic:
- No approval is needed to follow anyone, because there are no private or locked accounts.
- Following is one-directional; a follow back is a separate action.
- SCOPE ASSUMPTION (deferred): a notification when someone follows you is deferred along with the rest of in-app notifications (see EPIC-005). Follower counts and lists are how a member notices new followers.

Plan backlog: 3 stories, 6 points total (US-016 3 / backend-agent, US-017 2 / backend-agent, US-018 1 / backend-agent).

**Related:** US-016, US-017, US-018

### EPIC-007 · approved · source: planning:EPIC-007

Home and Discover feeds. Two reverse-chronological feeds: Home shows posts from the people a member follows, Discover shows recent posts from everyone so a brand-new member always has something to read.

Scope decisions and assumptions recorded against this epic:
- Feeds are built live by querying the database on each read, with pagination/infinite scroll, rather than precomputed timelines. Suits tens to a few hundred members and grows to low thousands without rework.
- The Home feed is assumed to include the member's own posts alongside those of the people they follow.
- Page size assumed at 20 posts per load.
- No ranking, algorithm or promoted content: strictly newest first.

Plan backlog: 4 stories, 15 points total (US-019 5 / backend-agent, US-020 2 / frontend-agent, US-021 3 / backend-agent, US-022 5 / frontend-agent).

**Related:** US-019, US-020, US-021, US-022

### EPIC-008 · approved · source: planning:EPIC-008

Finding members by name. Members find each other through a search box that matches member display names.

Scope decisions and assumptions recorded against this epic:
- Search matches the display name only — not bios, post text or email addresses.
- Matching assumed case-insensitive and partial (substring match), results capped at 20 per page.
- No algorithmic "people you may know" suggestions in this version.

Plan backlog: 1 story, 3 points (US-023 3 / backend-agent).

**Related:** US-023

### EPIC-009 · approved · source: planning:EPIC-009

Responsive phone and desktop experience. Circle is one responsive web application that works in a phone browser and a desktop browser, with no native iOS or Android apps in this version.

Scope decisions and assumptions recorded against this epic:
- Supported viewport range assumed from 360px wide upward, on current versions of the major browsers.
- SCOPE ASSUMPTION (deferred): no push notifications and no offline or installable-app behaviour at this scope.

Plan backlog: 2 stories, 8 points total (US-024 5 / frontend-agent, US-025 3 / frontend-agent).

**Related:** US-024, US-025

### EPIC-010 · approved · source: planning:EPIC-010

Setup and usage documentation. Written documentation covering how to run, configure and deploy Circle, and how to use it as a member.

Scope decisions and assumptions recorded against this epic:
- Stack assumed to be a React/TypeScript front end, a Node/TypeScript API and a PostgreSQL database on a managed cloud host, with web pages and API served from two different web addresses.
- No transactional email provider, API key or verified sending domain is needed at this scope, because email verification and password reset are deferred (see EPIC-001).
- All credentials and secrets appear in documentation only as angle-bracket placeholders such as <database-password>; no real or example-looking values are published.

Plan backlog: 2 stories, 5 points total (US-026 3 / devops-agent, US-027 2 / devops-agent).

**Related:** US-026, US-027

### SPRINT-1 · approved · source: plan:SPRINT-1

Sprint 1 delivers the public entry point and the account lifecycle. Goal: a visitor can reach a public landing page, read the terms and privacy policy, create an account with a hashed password, sign in and sign out. Capacity 20 points.

Stated goal: "A visitor can reach a public landing page, read the terms and privacy policy, create an account with a hashed password, sign in and sign out."
Capacity: 20 points.
Note on traceability: the approved plan (version 1) lists sprint goals and a single flat backlog of epics, stories and tasks; it does not state which backlog items are assigned to which sprint. The related_ids above are inferred from the goal wording only (landing page, terms/privacy, signup with hashed password, sign-in, sign-out) and should be confirmed by a human before being treated as the sprint commitment.

**Related:** US-001, US-002, US-003, US-004, US-005

### SPRINT-2 · approved · source: plan:SPRINT-2

Sprint 2 closes the members-only boundary and delivers posting. Goal: all member content sits behind sign-in and out of search engines, and members can publish, read and delete short text posts with no edit path anywhere. Capacity 20 points.

Stated goal: "All member content sits behind sign-in and out of search engines, and members can publish, read and delete short text posts with no edit path anywhere."
Capacity: 20 points.
Note on traceability: the plan does not assign backlog items to sprints. The related_ids above are inferred from the goal wording (sign-in wall, crawler exclusion, publish/delete posts, no edit path) and need human confirmation.

**Related:** US-006, US-007, US-010, US-011, US-012

### SPRINT-3 · approved · source: plan:SPRINT-3

Sprint 3 delivers social interaction. Goal: members can like and unlike posts, comment and delete their own comments, and follow or unfollow each other. Capacity 20 points.

Stated goal: "Members can like and unlike posts, comment and delete their own comments, and follow or unfollow each other."
Capacity: 20 points.
Note on traceability: the plan does not assign backlog items to sprints. The related_ids above are inferred from the goal wording (likes, comments, comment deletion, follow/unfollow) and need human confirmation.

**Related:** US-013, US-014, US-015, US-016, US-017

### SPRINT-4 · approved · source: plan:SPRINT-4

Sprint 4 delivers profiles and the two feeds. Goal: profiles are viewable and editable with accurate counts, and the Home and Discover feeds return posts newest first. Capacity 20 points.

Stated goal: "Profiles are viewable and editable with accurate counts, and the Home and Discover feeds return posts newest first."
Capacity: 20 points.
Note on traceability: the plan does not assign backlog items to sprints. The related_ids above are inferred from the goal wording (profile view/edit, follower and following counts, Home feed, Discover feed) and need human confirmation.

**Related:** US-008, US-009, US-018, US-019, US-021

### SPRINT-5 · approved · source: plan:SPRINT-5

Sprint 5 completes feed browsing and member discovery. Goal: feeds scroll continuously with clear empty and end-of-feed states, and members can find each other by name. Capacity 20 points.

Stated goal: "Feeds scroll continuously with clear empty and end-of-feed states, and members can find each other by name."
Capacity: 20 points.
Note on traceability: the plan does not assign backlog items to sprints. The related_ids above are inferred from the goal wording (continuous scroll with end-of-feed state, empty-state guidance, member search by name) and need human confirmation.

**Related:** US-020, US-022, US-023

### SPRINT-6 · approved · source: plan:SPRINT-6

Sprint 6 finishes responsiveness and ships documentation. Goal: Circle works comfortably from 360px upward and on desktop, and ships with setup, operations and member usage documentation. Capacity 20 points.

Stated goal: "Circle works comfortably from 360px upward and on desktop, and ships with setup, operations and member usage documentation."
Capacity: 20 points.
Note on traceability: the plan does not assign backlog items to sprints. The related_ids above are inferred from the goal wording (phone layout from 360px, desktop layout, setup/operations guide, member usage guide) and need human confirmation.

**Related:** US-024, US-025, US-026, US-027
<!-- sdlc:auto:end narrative -->
