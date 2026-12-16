<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue 3
- SvelteKit

## Decision Outcome

Chosen option: React 19, because Approved stack. React 19 builds both the polished public reading experience (recipe pages, category browsing, search, filters, print-friendly view) and the admin form screens as a single responsive SPA served from its own origin; it reads the API base URL from VITE_API_BASE_URL and stores the admin Bearer token.

## Consequences

A SPA needs a separate static-hosting origin plus CDN, but that fits the cross-origin SPA/API deployment and keeps public pages fast; print-friendly output is handled with print CSS rather than a library.
<!-- sdlc:auto:end adr -->