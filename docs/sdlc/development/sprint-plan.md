# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

A visitor can reach a public landing page, read the terms and privacy policy, create an account with a hashed password, sign in and sign out.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with an email address and password | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Add users and sessions migration | — | backend-agent | — |
| ↳ US-001-T2 | Task | Implement POST /auth/signup | — | backend-agent | — |
| ↳ US-001-T3 | Task | Build the signup screen | — | frontend-agent | — |
| ↳ US-001-T4 | Task | Add a credential-handling test suite | — | qa-agent | — |
| US-002 | Story | Sign in to my account | 3 | backend-agent | US-001 |
| US-003 | Story | Sign out and have idle sessions expire | 3 | backend-agent | US-002 |
| US-004 | Story | Read the terms and privacy policy | 2 | frontend-agent | US-001 |
| US-005 | Story | See a public landing page as an anonymous visitor | 2 | frontend-agent | US-002 |

## Sprint 2: Sprint 2

All member content sits behind sign-in and out of search engines, and members can publish, read and delete short text posts with no edit path anywhere.

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | Keep all member content behind sign-in | 3 | security-agent | US-002, US-003 |
| US-007 | Story | Keep member content out of search engines | 1 | devops-agent | US-005 |
| US-010 | Story | Write a short text post | 8 | backend-agent | US-006 |
| ↳ US-010-T1 | Task | Add posts migration | — | backend-agent | — |
| ↳ US-010-T2 | Task | Implement POST /posts | — | backend-agent | — |
| ↳ US-010-T3 | Task | Build the post composer | — | frontend-agent | — |
| ↳ US-010-T4 | Task | Add plain-text rendering for post bodies | — | frontend-agent | — |
| US-011 | Story | Delete my own post | 3 | backend-agent | US-010 |
| US-012 | Story | Posts and comments cannot be edited | 1 | qa-agent | US-010 |

## Sprint 3: Sprint 3

Members can like and unlike posts, comment and delete their own comments, and follow or unfollow each other.

Capacity: 20 points · Committed: 15

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-013 | Story | Like and unlike a post | 3 | backend-agent | US-010 |
| US-014 | Story | Comment on a post | 5 | backend-agent | US-010 |
| US-015 | Story | Delete my own comment | 2 | backend-agent | US-014 |
| US-016 | Story | Follow another member | 3 | backend-agent | US-006 |
| US-017 | Story | Unfollow a member | 2 | backend-agent | US-016 |

## Sprint 4: Sprint 4

Profiles are viewable and editable with accurate counts, and the Home and Discover feeds return posts newest first.

Capacity: 20 points · Committed: 17

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Edit my own name and bio | 3 | frontend-agent | US-001 |
| US-009 | Story | View another member's profile and their posts | 5 | frontend-agent | US-010, US-013, US-014, US-016 |
| US-018 | Story | See follower and following counts | 1 | backend-agent | US-016 |
| US-019 | Story | Read my Home feed of posts from people I follow | 5 | backend-agent | US-010, US-016 |
| US-021 | Story | Read the Discover feed of recent posts from everyone | 3 | backend-agent | US-010, US-019 |

## Sprint 5: Sprint 5

Feeds scroll continuously with clear empty and end-of-feed states, and members can find each other by name.

Capacity: 20 points · Committed: 10

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-020 | Story | Be pointed to Discover when my Home feed is empty | 2 | frontend-agent | US-019 |
| US-022 | Story | Scroll a feed continuously to load older posts | 5 | frontend-agent | US-019, US-021 |
| US-023 | Story | Search for members by name | 3 | backend-agent | US-016 |

## Sprint 6: Sprint 6

Circle works comfortably from 360px upward and on desktop, and ships with setup, operations and member usage documentation.

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-024 | Story | Use Circle comfortably on my phone | 5 | frontend-agent | US-009, US-019, US-021, US-023 |
| US-025 | Story | Use Circle on a desktop browser | 3 | frontend-agent | US-024 |
| US-026 | Story | Follow a setup guide to run and deploy Circle | 3 | devops-agent | US-001, US-019 |
| US-027 | Story | Read a short usage guide for members | 2 | devops-agent | US-022, US-023 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
