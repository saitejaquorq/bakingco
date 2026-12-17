<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-17

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Recipes are structured records that map cleanly to tables, and PostgreSQL 16 covers discovery natively: category and difficulty/time filtering plus built-in full-text search (tsvector + GIN) over titles and descriptions, so no separate search service is needed.

## Consequences

Built-in full-text search is simpler than a dedicated engine but is more than adequate for a small, English, admin-curated catalogue; it avoids the cost and operational overhead of an extra service.
<!-- sdlc:auto:end adr -->