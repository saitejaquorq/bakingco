<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Lean, fast-to-build API that exactly fits serving published recipes, keyword/filter queries and single-admin CRUD with S3 uploads and opaque session auth.

## Consequences

Minimal framework means auth sessions, file validation and S3 wiring are assembled explicitly, which is appropriate for this small scope.
<!-- sdlc:auto:end adr -->