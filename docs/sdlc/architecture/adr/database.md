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

Chosen option: PostgreSQL 16, because Approved stack. Recipes are structured records that map cleanly to tables, and PostgreSQL 16 native full-text search (tsvector + GIN index) covers keyword search while plain columns cover category, difficulty and time filtering — no separate search service required.

## Consequences

Full-text search is good enough for a small English admin-curated catalogue but lacks typo-tolerant ranking of a dedicated engine; acceptable at this scope and avoids extra infrastructure.
<!-- sdlc:auto:end adr -->