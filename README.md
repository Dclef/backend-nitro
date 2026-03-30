# backend-nitro

[简体中文](./README.zh-CN.md)

`backend-nitro` is a generic Codex skill for building and maintaining Nitro/h3 backends with a REST-first architecture.

It is designed for tasks such as:

- Implementing or refactoring route handlers
- Structuring service and data-access layers
- Separating API response models from storage models
- Adding middleware, plugins, schedulers, or background jobs
- Improving query performance, caching, auth, logging, or rate limiting

## Files

- `SKILL.md`: Trigger description and working instructions for the skill
- `agents/openai.yaml`: UI metadata and default prompt
- `references/architecture-patterns.md`: Reusable backend architecture guidance

## Design Goals

- Keep route handlers thin
- Keep business logic in services
- Keep persistence details out of HTTP layers
- Preserve stable API contracts
- Favor explicit, maintainable code over clever abstraction

## Example Prompt

```text
Use $backend-nitro to add a paginated Nitro endpoint with service-layer mapping, Redis caching, and consistent error handling.
```
