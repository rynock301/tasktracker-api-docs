# TaskTracker API Documentation — Portfolio Sample

This is a documentation portfolio piece demonstrating API/developer
documentation skill: information architecture, docs-as-code structure, and
writing for a developer audience.

**TaskTracker is a fictitious product.** The API is not live. This sample
exists to show how I'd structure and write documentation for a real SaaS/API
product, including the supporting OpenAPI spec.

## Contents

| File | Purpose |
|---|---|
| [`01-overview.md`](./01-overview.md) | Concept guide — what the API does, auth, errors, pagination, rate limits |
| [`02-how-to-create-project-and-tasks.md`](./02-how-to-create-project-and-tasks.md) | Step-by-step integration tutorial with copy-pasteable `curl` examples |
| [`03-api-reference.md`](./03-api-reference.md) | Full endpoint reference — parameters, responses, schemas |
| [`openapi.yaml`](./openapi.yaml) | OpenAPI 3.0 spec covering all endpoints, ready to render in Swagger UI / Redocly |

## Why structured this way

This mirrors a standard SaaS documentation set: a **concept doc** so a new
developer understands the mental model before touching code, a **task-based
how-to** that gets them to a working integration fast, and a **reference**
for once they're building for real. The OpenAPI spec is the source of truth
that a docs-as-code pipeline (Swagger UI, Redocly, ReadMe, etc.) would build
the interactive reference from — pairing it with hand-written prose shows I
can operate that pipeline, not just write Markdown in isolation.

## About the author

Ryan Kelley — Technical Documentation Specialist. Background combining
hands-on industrial instrumentation work, 7+ years in documentation, and a
background in education. Full portfolio:
[instrumentationfieldmanual.netlify.app](https://instrumentationfieldmanual.netlify.app)
