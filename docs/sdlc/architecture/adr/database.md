<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL 8
- SQLite
- DynamoDB

## Decision Outcome

Chosen option: PostgreSQL 16, because Circle is almost entirely relationships: who follows whom, who liked what, which comment belongs to which post. PostgreSQL 16 enforces one like per member per post and one follow per pair with composite primary keys, removes a post's likes and comments with ON DELETE CASCADE, and answers both feeds with one indexed keyset query each. Case-insensitive name search is ILIKE over a pg_trgm index inside the same database - no separate search service is needed. RDS encryption at rest and EU-region hosting satisfy GDPR (NFR-013).

## Consequences

Feeds are computed live on every read rather than from a precomputed timeline, so the Home feed query costs more as a member's following list grows. At tens to low thousands of members with the (created_at DESC, id DESC) index this is milliseconds, and fan-out can be added later without changing the data model (NFR-014).
<!-- sdlc:auto:end adr -->