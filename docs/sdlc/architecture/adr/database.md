<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Structured recipe records map cleanly to tables, and native full-text search plus category/difficulty/time filtering cover discovery without a separate search service; JSONB holds ordered ingredients and steps.

## Consequences

Full-text search is good enough for a small English admin-curated catalogue but lacks typo tolerance or ranking tuning of a dedicated engine, which is acceptable here.
<!-- sdlc:auto:end adr -->