# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with an email address and password | US-001, US-001-T1, US-001-T2, US-001-T3, US-001-T4 | 1 | POST /auth/signup, api, database, sessions, users, web_app | — | — | not started | not run | 0 | No tests | 0/6 tested · 0/6 passing | — |
| US-002 | EPIC-001 | Sign in to my account | US-002 | 1 | POST /auth/login, api, sessions, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Sign out and have idle sessions expire | US-003 | 1 | GET /auth/me, POST /auth/logout, api, sessions, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-004 | EPIC-001 | Read the terms and privacy policy | US-004 | 1 | users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | See a public landing page as an anonymous visitor | US-005 | 1 | GET /auth/me, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-006 | EPIC-002 | Keep all member content behind sign-in | US-006 | 2 | GET /auth/me, api, sessions, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-007 | EPIC-002 | Keep member content out of search engines | US-007 | 2 | api, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-003 | Edit my own name and bio | US-008 | 4 | PATCH /users/me, api, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-009 | EPIC-003 | View another member's profile and their posts | US-009 | 4 | GET /users/{user_id}, GET /users/{user_id}/posts, api, follows, posts, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-010 | EPIC-004 | Write a short text post | US-010, US-010-T1, US-010-T2, US-010-T3, US-010-T4 | 2 | POST /posts, api, database, posts, users, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-011 | EPIC-004 | Delete my own post | US-011 | 2 | DELETE /posts/{post_id}, GET /posts/{post_id}, api, comments, database, likes, posts, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-012 | EPIC-004 | Posts and comments cannot be edited | US-012 | 2 | api, comments, posts, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-005 | Like and unlike a post | US-013 | 3 | DELETE /posts/{post_id}/like, POST /posts/{post_id}/like, api, database, likes, posts, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-014 | EPIC-005 | Comment on a post | US-014 | 3 | GET /posts/{post_id}/comments, POST /posts/{post_id}/comments, api, comments, database, posts, users, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-015 | EPIC-005 | Delete my own comment | US-015 | 3 | DELETE /comments/{comment_id}, api, comments, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-006 | Follow another member | US-016 | 3 | POST /users/{user_id}/follow, api, database, follows, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-017 | EPIC-006 | Unfollow a member | US-017 | 3 | DELETE /users/{user_id}/follow, api, follows, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-006 | See follower and following counts | US-018 | 4 | GET /users/{user_id}, api, follows, users, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-019 | EPIC-007 | Read my Home feed of posts from people I follow | US-019 | 4 | GET /feed/home, api, comments, database, follows, likes, posts, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-020 | EPIC-007 | Be pointed to Discover when my Home feed is empty | US-020 | 5 | GET /feed/home, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-021 | EPIC-007 | Read the Discover feed of recent posts from everyone | US-021 | 4 | GET /feed/discover, api, comments, database, likes, posts, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-022 | EPIC-007 | Scroll a feed continuously to load older posts | US-022 | 5 | GET /feed/discover, GET /feed/home, api, posts, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-023 | EPIC-008 | Search for members by name | US-023 | 5 | GET /users/search, api, database, follows, users, web_app | — | — | not started | not run | 0 | No tests | 0/6 tested · 0/6 passing | — |
| US-024 | EPIC-009 | Use Circle comfortably on my phone | US-024 | 6 | web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-025 | EPIC-009 | Use Circle on a desktop browser | US-025 | 6 | web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-026 | EPIC-010 | Follow a setup guide to run and deploy Circle | US-026 | 6 | GET /healthz, api, database, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-027 | EPIC-010 | Read a short usage guide for members | US-027 | 6 | web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
