<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-17

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because AWS provides one home for the app, the database (RDS PostgreSQL 16), the recipe images (S3) and a global CDN (CloudFront) to keep recipe pages and photos fast for visitors worldwide while costs stay low at small traffic.

## Consequences

A single-cloud choice ties the deployment to AWS services; for this project that trade-off is favourable given S3 is the approved photo store and CloudFront meets the global-performance requirement.
<!-- sdlc:auto:end adr -->