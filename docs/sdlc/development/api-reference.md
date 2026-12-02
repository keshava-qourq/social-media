# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /comments/{comment_id}
- DELETE /posts/{post_id}
- DELETE /posts/{post_id}/like
- DELETE /users/{user_id}/follow
- GET /feed/discover
- GET /feed/home
- GET /healthz
- GET /posts/{post_id}
- GET /posts/{post_id}/comments
- GET /users/search
- GET /users/{user_id}
- GET /users/{user_id}/posts
- PATCH /users/me
- POST /auth/logout
- POST /auth/signup
- POST /posts
- POST /posts/{post_id}/comments
- POST /posts/{post_id}/like
- POST /users/{user_id}/follow
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `0d0c4d1`
<!-- sdlc:auto:end source -->
