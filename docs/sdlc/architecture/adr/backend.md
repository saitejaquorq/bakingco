<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Flask
- Express

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. FastAPI 0.115 is a lean fit for this small API: public read/search/filter endpoints over published recipes and authenticated admin CRUD, publish/unpublish, photo upload and category management, with Pydantic validation covering required-field checks.

## Consequences

Async framework adds minimal overhead for modest traffic; file uploads need the python-multipart dependency, and opaque Bearer sessions are implemented in-app rather than via a managed auth service.
<!-- sdlc:auto:end adr -->