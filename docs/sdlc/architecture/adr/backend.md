<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask
- Litestar

## Decision Outcome

Chosen option: FastAPI 0.115, because Every operation Circle needs is a small, typed JSON endpoint: signup, login, logout, posts, likes, comments, follows, feeds and search. FastAPI 0.115 expresses those with Pydantic schemas that enforce the exact limits the stories name (password >=10, name 1-50, bio 0-160, post 1-500, comment 1-300) and a single dependency that resolves the bearer session token and attaches the member to every protected route. Its CORS middleware configures the two-origin setup in one place, and its generated OpenAPI doc feeds the setup guide.

## Consequences

FastAPI brings no admin UI or built-in auth, so password hashing, the sessions table and the author-only delete checks are code we write and test - a few hundred lines, and it keeps the opaque-token session model exactly as the two-origin deployment requires rather than fighting a framework's cookie defaults.
<!-- sdlc:auto:end adr -->