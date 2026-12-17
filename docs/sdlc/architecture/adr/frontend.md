<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-17

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because React 19 delivers both the polished, fast-loading public reading experience (recipe pages, category browse, search, filters, print-friendly view, share) and the form-driven admin editing area as a single SPA, built with Vite and served as static assets through CloudFront.

## Consequences

A SPA means client-side rendering of recipe pages; for a small English catalogue this is acceptable, and CDN caching of assets keeps first paint fast. The SPA reads VITE_API_BASE_URL and sends a Bearer token for admin calls since it shares no origin with the API.
<!-- sdlc:auto:end adr -->