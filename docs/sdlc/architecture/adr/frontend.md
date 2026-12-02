<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue 3
- Svelte
- Plain server-rendered templates

## Decision Outcome

Chosen option: React 19, because Circle's screens are live and interactive - an infinite-scrolling feed, a like that toggles instantly, a composer with a live character counter, a search box that updates follow buttons in place. React 19 holds that client state naturally, and the app ships as a static SPA bundle to S3/CloudFront with VITE_API_BASE_URL pointing at the API origin. Responsive layouts from 360px to 1280px are plain CSS inside the same component tree, and React escapes member text by default, which backs the plain-text rendering rule (NFR-007).

## Consequences

A client-rendered SPA means the landing, terms and privacy pages are not server-rendered, so first paint depends on the bundle - acceptable because those three pages are small and members-only content must stay out of search engines anyway. Deep links to a post require the static host to rewrite unknown paths to index.html, which the CloudFront configuration handles.
<!-- sdlc:auto:end adr -->