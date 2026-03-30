# Backend Nitro Reference

## Layer Responsibilities

### Route Layer

- Handle HTTP method, path params, query params, request body, headers, and response status.
- Call services instead of embedding business policy inline.
- Keep route handlers small enough to scan quickly.

### Service Layer

- Own use-case orchestration, permission checks, transactions, mapping, and side effects.
- Translate storage results into stable API response objects.
- Invalidate caches and coordinate external systems after writes.

### Data-Access Layer

- Own database queries, persistence operations, and query-level performance decisions.
- Stay independent from HTTP details and response envelopes.
- Keep query helpers explicit rather than over-generalized.

### Middleware Layer

- Centralize cross-cutting behavior such as request context, auth extraction, request logging, and error formatting.
- Avoid repeating the same guards in every route when a middleware or wrapper can enforce them once.

### Plugin Layer

- Register startup logic, background jobs, scheduler loops, and teardown hooks.
- Keep lifecycle setup separate from business logic so it remains testable and reusable.

## API Contract Discipline

- Keep published request and response fields stable unless the task explicitly changes the contract.
- Prefer dedicated mappers when database shape and API shape differ materially.
- Treat runtime schemas as validation contracts, not data-cleaning pipelines.
- Update documentation when public request or response payloads change.

## Query And Performance Discipline

- Prefer exact column selection over broad row loading.
- Push pagination, sorting, and filtering into the database.
- Replace looped lookups with batched queries, joins, or aggregated reads.
- Add cache only around repeated, stable reads with a clear invalidation path.

## Error Handling Discipline

- Let unexpected errors propagate to a shared error formatter unless there is a concrete recovery path.
- Catch errors close to the boundary where context can be added or external failures can be translated.
- Do not hide failures behind generic success payloads or silent empty defaults.

## Review Checklist

- Is the handler thin and focused on HTTP concerns?
- Is business logic in a service instead of the route?
- Is persistence logic isolated from API formatting?
- Is API output mapped instead of exposing raw storage objects?
- Are validation, auth, and error handling consistent with the surrounding code?
- Are performance-sensitive reads free from obvious N+1 behavior?
