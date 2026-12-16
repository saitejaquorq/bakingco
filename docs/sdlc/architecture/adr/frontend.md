<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-16

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Builds both the polished public reading pages and the admin form screens as a responsive SPA served from its own origin; stores the admin session token and sends it as Authorization: Bearer.

## Consequences

A SPA needs a separate print-friendly stylesheet and client-side routing, handled with a lightweight router and CSS print rules rather than server-rendered pages.
<!-- sdlc:auto:end adr -->