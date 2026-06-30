# TaskTracker API — Overview

> **Portfolio note:** TaskTracker is a fictitious product built to demonstrate API
> documentation skill: information architecture, docs-as-code structure, and the
> ability to write for a developer audience. The API is not live; example
> requests/responses are illustrative.

## What TaskTracker Does

TaskTracker is a project and task management service. The API lets you create
projects, add tasks to them, and track task status programmatically — the same
operations available in the TaskTracker web app, exposed as a REST API for
integrations, internal tools, and automation.

## Core Resources

| Resource | Description |
|---|---|
| `Project` | A container for related tasks. Has a name, description, and status. |
| `Task` | A unit of work that belongs to a project. Has a title, status, assignee, and due date. |

A `Project` can contain many `Tasks`. A `Task` always belongs to exactly one `Project`.

## Base URL

```
https://api.tasktracker.example.com/v1
```

All requests are made over HTTPS. Requests over plain HTTP are rejected.

## Authentication

TaskTracker uses API key authentication. Include your key in the `Authorization`
header on every request:

```
Authorization: Bearer YOUR_API_KEY
```

Generate a key from **Settings → API Keys** in the TaskTracker dashboard. Keys
are scoped to a single workspace and inherit that workspace's permissions.
Requests without a valid key return `401 Unauthorized`.

Keys should be treated as secrets. Do not commit them to source control or
expose them in client-side code — proxy requests through your backend if
calling TaskTracker from a browser or mobile app.

## Request and Response Format

All request and response bodies are JSON. Set the following header on requests
with a body:

```
Content-Type: application/json
```

## Rate Limits

Requests are limited to 120 per minute per API key. Responses include rate
limit headers:

| Header | Description |
|---|---|
| `X-RateLimit-Limit` | Requests allowed per window |
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | Unix timestamp when the window resets |

Exceeding the limit returns `429 Too Many Requests`. Back off and retry after
`X-RateLimit-Reset`.

## Pagination

List endpoints (e.g., `GET /projects`) return paginated results using cursor
pagination:

```json
{
  "data": [ ... ],
  "next_cursor": "eyJpZCI6MTIzfQ",
  "has_more": true
}
```

Pass `next_cursor` as the `cursor` query parameter to fetch the next page.
Omit `cursor` to fetch the first page. Default page size is 25; maximum is 100
(`?limit=100`).

## Errors

TaskTracker uses standard HTTP status codes. Error responses share a common
shape:

```json
{
  "error": {
    "code": "validation_error",
    "message": "title is required",
    "field": "title"
  }
}
```

| Status | Meaning |
|---|---|
| `400` | Malformed request or failed validation |
| `401` | Missing or invalid API key |
| `403` | Valid key, insufficient permission for this resource |
| `404` | Resource does not exist or is not visible to this key |
| `429` | Rate limit exceeded |
| `500` | Server error — safe to retry with backoff |

## What's Next

- **[How-To: Create a Project and Add Tasks](./02-how-to-create-project-and-tasks.md)**
  — a complete walkthrough from API key to your first task.
- **[API Reference](./03-api-reference.md)** — full endpoint list, parameters,
  and response schemas.
