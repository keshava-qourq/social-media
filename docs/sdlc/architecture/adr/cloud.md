<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure
- Fly.io

## Decision Outcome

Chosen option: AWS, because All of Circle lands in one eu-west-1 account: CloudFront plus S3 for the SPA, App Runner for the FastAPI service, RDS PostgreSQL 16 for the data, a private S3 bucket for the approved profile-picture store and Secrets Manager for credentials. That gives the EU residency GDPR requires and the object storage the approved service list names, side by side, with nothing custom to arrange.

## Consequences

App Runner and RDS cost more than a single small VM, and the two-origin layout means CORS must be configured correctly or the SPA silently fails - both are documented in the setup guide. Single-AZ RDS in dev means a restore from snapshot rather than instant failover, which is the right trade for a dev environment.
<!-- sdlc:auto:end adr -->