<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-17

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Flask
- Django REST Framework

## Decision Outcome

Chosen option: FastAPI 0.115, because FastAPI 0.115 is a lean, quick-to-build fit for this modest API: serve published recipes, run keyword search and filters, and give the single admin secure CRUD, publish/unpublish and photo upload endpoints with typed request/response validation.

## Consequences

FastAPI is async-first; file uploads require python-multipart, and S3 access uses boto3. These are small, well-supported additions that keep the service lightweight.
<!-- sdlc:auto:end adr -->