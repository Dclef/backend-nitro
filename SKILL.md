---
name: backend-nitro
description: "Generic Nitro/h3 backend engineering skill for REST-first server work. Use when Codex needs to design, implement, refactor, or review backend routes, services, data-access code, middleware, plugins, schemas, caching, auth, rate limiting, logging, background jobs, or API response mapping with a clean and maintainable architecture."
---

# Backend Nitro

## Quick Start

- Identify the layer first: route, service, data access, middleware, plugin, schema, or shared utility.
- Read existing code before changing structure. Prefer extending current patterns over introducing new abstractions.
- Keep the default flow simple: `route -> service -> data access`.
- Treat REST as the default shape unless the task explicitly requires another interface.

## Workflow

1. Confirm the API contract first.
   - Check request and response schemas, existing route output, and any shared types.
   - Keep field names aligned with the published API contract.
   - Treat validation schemas as runtime validators only, not as data transformers or business logic.

2. Choose the correct code location.
   - Route handlers own HTTP concerns: method, params, body, auth entrypoint, status code, and response envelope.
   - Services own orchestration, permissions, transactions, cache invalidation, mapping, and external integrations.
   - Data-access code owns queries and persistence details, and stays free of HTTP-specific logic.
   - Middleware owns cross-cutting request behavior such as auth context, logging, CORS, and error normalization.
   - Plugins own startup hooks, background jobs, schedulers, and lifecycle wiring.

3. Keep API and storage models separate.
   - Do not expose raw database rows directly from the API.
   - Map storage structures into API-facing shapes in the service layer or in dedicated mappers.
   - Avoid leaking persistence naming or internal-only fields into public responses.

4. Implement for clarity first.
   - Prefer narrow functions, explicit names, and predictable control flow.
   - Reuse existing response helpers, auth helpers, and validation utilities when they exist.
   - Add comments only for non-obvious behavior, edge-case reasoning, or protocol constraints.

5. Handle performance deliberately.
   - Select only required columns and push filtering, sorting, and pagination into the database.
   - Remove N+1 patterns with batching, joins, or grouped queries.
   - Cache only stable API-facing payloads, and invalidate cache entries after writes.

6. Finish with contract safety.
   - Ensure new or changed endpoints still match their schemas and response format.
   - Update API docs and examples when response shapes or request fields change.
   - Prefer targeted verification over full project builds when the task only touches one backend area.

## Code Style Rules

- Prefer composition over deep inheritance or framework-heavy abstraction.
- Keep route files thin and move business decisions out of handlers.
- Keep services focused on use cases, not generic utility dumping grounds.
- Keep data-access code close to the query language and avoid embedding domain policy there.
- Avoid over-defensive programming. Catch errors only when adding context, translating them, retrying, or recovering intentionally.
- Avoid silent fallbacks that hide real failures, such as returning empty arrays or empty objects by default.
- Preserve one clear source of truth for field names and response structure.

## Common Patterns

### Routes

- Parse input early.
- Validate input explicitly.
- Delegate business work to a service.
- Return a consistent success or error shape.

### Services

- Coordinate permission checks, transactions, mapping, and cache invalidation.
- Combine multiple repositories or models when a use case spans several entities.
- Isolate third-party integration logic behind service-level helpers.

### Data Access

- Keep queries explicit and readable.
- Prefer batch reads over per-item lookups inside loops.
- Keep persistence helpers small and purpose-built.

### Middleware And Plugins

- Put request-wide concerns in middleware rather than duplicating them in routes.
- Put startup tasks, schedulers, and background workers in plugins with clean shutdown hooks.
- Gate background behavior behind configuration when appropriate.

## Read As Needed

- Read `references/architecture-patterns.md` when deciding where code should live, how to separate API and storage models, or how to keep Nitro backend code maintainable as the codebase grows.
