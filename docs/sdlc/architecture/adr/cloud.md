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

Chosen option: AWS, because Approved stack. AWS hosts the app, RDS PostgreSQL and S3 photo storage in one place, with CloudFront as the global CDN keeping recipe pages and images fast worldwide at low cost for a modest audience.

## Consequences

Single-cloud coupling, but it matches the approved S3 storage and keeps operations simple and inexpensive at small traffic.
<!-- sdlc:auto:end adr -->