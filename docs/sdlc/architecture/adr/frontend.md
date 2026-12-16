<!-- sdlc:auto:start adr -->
# ADR-0001: Use React for Frontend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React
- Vue
- Svelte

## Decision Outcome

Chosen option: React, because Default reference frontend serving the SPA from its own origin and sending Authorization Bearer tokens.

## Consequences

Requires separate CORS configuration against the API origin.
<!-- sdlc:auto:end adr -->