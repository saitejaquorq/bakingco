<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because One home for the API, RDS PostgreSQL, S3 photo storage and CloudFront CDN, keeping global recipe pages fast and costs low at small traffic.

## Consequences

Serving the SPA and API from two origins requires CORS configuration on the API, which the Bearer-token design accommodates without cookies.
<!-- sdlc:auto:end adr -->