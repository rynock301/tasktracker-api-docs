# API Reference

Base URL: `https://api.tasktracker.example.com/v1`

All endpoints require the `Authorization: Bearer YOUR_API_KEY` header. See
[Authentication](./01-overview.md#authentication) for details. Response
formats and error shapes are defined in the [Overview](./01-overview.md).

---

## Projects

### List Projects

```
GET /projects
```

**Query parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | No | Filter by `active` or `archived`. Omit to return both. |
| `limit` | integer | No | Page size, 1–100. Default 25. |
| `cursor` | string | No | Pagination cursor from a previous response. |

**Response `200`**

```json
{
  "data": [
    {
      "id": "proj_8f3a1c",
      "name": "Q3 Equipment Audit",
      "description": "Track instrumentation calibration tasks for Q3",
      "status": "active",
      "created_at": "2026-06-30T14:02:11Z"
    }
  ],
  "next_cursor": null,
  "has_more": false
}
```

---

### Create a Project

```
POST /projects
```

**Body parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | 1–120 characters. |
| `description` | string | No | Up to 1,000 characters. |

**Response `201`** — returns the created project (see schema above).

**Errors:** `400` if `name` is missing or empty.

---

### Get a Project

```
GET /projects/{project_id}
```

**Response `200`** — the project object.
**Errors:** `404` if the project doesn't exist or isn't visible to this key.

---

### Update a Project

```
PATCH /projects/{project_id}
```

**Body parameters** (all optional; send only fields to change)

| Parameter | Type | Description |
|---|---|---|
| `name` | string | New name, 1–120 characters. |
| `description` | string | New description. |
| `status` | string | `active` or `archived`. |

**Response `200`** — the updated project.
**Errors:** `400` on invalid `status` value; `404` if not found.

---

### Delete a Project

```
DELETE /projects/{project_id}
```

Deletes the project and all tasks within it. This cannot be undone.

**Response `204`** — no body.
**Errors:** `404` if not found.

---

## Tasks

### List Tasks in a Project

```
GET /projects/{project_id}/tasks
```

**Query parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | No | Filter by `open`, `in_progress`, `completed`, or `blocked`. |
| `limit` | integer | No | Page size, 1–100. Default 25. |
| `cursor` | string | No | Pagination cursor. |

**Response `200`** — paginated list of task objects.

---

### Create a Task

```
POST /projects/{project_id}/tasks
```

**Body parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | 1–200 characters. |
| `due_date` | string | No | Format `YYYY-MM-DD`. |
| `assignee_email` | string | No | Must be a valid email format. |

**Response `201`** — the created task.

**Errors:** `400` if `title` is missing, or `due_date`/`assignee_email` fail
format validation. `404` if `project_id` doesn't exist.

---

### Get a Task

```
GET /tasks/{task_id}
```

**Response `200`** — the task object.
**Errors:** `404` if not found.

---

### Update a Task

```
PATCH /tasks/{task_id}
```

**Body parameters** (all optional)

| Parameter | Type | Description |
|---|---|---|
| `title` | string | New title. |
| `status` | string | `open`, `in_progress`, `completed`, or `blocked`. |
| `due_date` | string | Format `YYYY-MM-DD`. |
| `assignee_email` | string | New assignee. |

**Response `200`** — the updated task.
**Errors:** `400` on invalid `status` or date format; `404` if not found.

---

### Delete a Task

```
DELETE /tasks/{task_id}
```

**Response `204`** — no body.
**Errors:** `404` if not found.

---

## Object Schemas

### Project

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique project identifier, prefixed `proj_`. |
| `name` | string | Project name. |
| `description` | string \| null | Optional description. |
| `status` | string | `active` or `archived`. |
| `created_at` | string | ISO 8601 timestamp. |

### Task

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique task identifier, prefixed `task_`. |
| `project_id` | string | Parent project ID. |
| `title` | string | Task title. |
| `status` | string | `open`, `in_progress`, `completed`, or `blocked`. |
| `due_date` | string \| null | Format `YYYY-MM-DD`. |
| `assignee_email` | string \| null | Assignee, if set. |
| `created_at` | string | ISO 8601 timestamp. |
