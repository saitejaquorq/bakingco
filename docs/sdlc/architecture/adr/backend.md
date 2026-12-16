<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI for Backend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI
- Django REST Framework
- Express

## Decision Outcome

Chosen option: FastAPI, because Default reference backend providing the HTTP API and session management.

## Consequences

Async-first model requires care with blocking libraries.
<!-- sdlc:auto:end adr -->