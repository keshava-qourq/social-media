# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| circle-web | Amazon S3 static website bucket fronted by Amazon CloudFront (eu-west-1 origin) | Static build of the React 19 SPA, VITE_API_BASE_URL baked at build time | CDN-served, no instances to scale | dev |
| circle-api | AWS App Runner (eu-west-1) | Container running FastAPI 0.115 on Python 3.12 behind Uvicorn, HTTPS only | 1 instance in dev, auto-scales on concurrency | dev |
| circle-db | Amazon RDS for PostgreSQL 16 (eu-west-1, single-AZ for dev) | PostgreSQL 16, storage encrypted with KMS, automated daily snapshots, private subnet | db.t4g.micro in dev, vertical resize when members grow into the low thousands | dev |
| circle-media | Amazon S3 private bucket (eu-west-1) | Object storage for profile pictures, block-public-access on, SSE-S3 encryption | Managed | dev |
| circle-secrets | AWS Secrets Manager (eu-west-1) | Holds the database password, the SendGrid key and the S3 credentials, injected as environment variables into circle-api | Managed | dev |
| sendgrid | SendGrid transactional email (SaaS, EU sending subuser) | HTTPS API, configured but not called at this scope | Managed by provider | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_circle_web["circle-web<br/>Amazon S3 static website bucket fronted by Amazon CloudFront (eu-west-1 origin)"]
  n_circle_api["circle-api<br/>AWS App Runner (eu-west-1)"]
  n_circle_db["circle-db<br/>Amazon RDS for PostgreSQL 16 (eu-west-1, single-AZ for dev)"]
  n_circle_media["circle-media<br/>Amazon S3 private bucket (eu-west-1)"]
  n_circle_secrets["circle-secrets<br/>AWS Secrets Manager (eu-west-1)"]
  n_sendgrid["sendgrid<br/>SendGrid transactional email (SaaS, EU sending subuser)"]
  n_circle_web -->|"HTTPS (cross-origin JSON, Authorization: Bearer <token>)"| n_circle_api
  n_circle_api -->|"PostgreSQL over TLS within the VPC"| n_circle_db
  n_circle_api -->|"HTTPS (AWS SDK, presigned URLs)"| n_circle_media
  n_circle_api -->|"HTTPS (IAM-scoped read at startup)"| n_circle_secrets
  n_circle_api -->|"HTTPS REST"| n_sendgrid
```
<!-- sdlc:auto:end topology -->
