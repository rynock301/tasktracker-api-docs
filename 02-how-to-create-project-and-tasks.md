# How-To: Create a Project and Add Tasks

This guide walks through a complete TaskTracker integration flow: creating a
project, adding tasks to it, and confirming the task was created correctly.
By the end, you'll have made three API calls and verified the result.

**Time required:** ~10 minutes
**You'll need:** An API key (see [Authentication](./01-overview.md#authentication))
and a tool to send HTTP requests (examples below use `curl`).

## Step 1: Create a Project

Send a `POST` request to `/projects` with a name and description:

```bash
curl -X POST https://api.tasktracker.example.com/v1/projects \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Q3 Equipment Audit",
    "description": "Track instrumentation calibration tasks for Q3"
  }'
```

A successful response returns `201 Created` with the new project:

```json
{
  "id": "proj_8f3a1c",
  "name": "Q3 Equipment Audit",
  "description": "Track instrumentation calibration tasks for Q3",
  "status": "active",
  "created_at": "2026-06-30T14:02:11Z"
}
```

**Save the `id` value (`proj_8f3a1c`)** — you'll need it to add tasks to this
project in the next step.

> **Common mistake:** Sending `name` as anything other than a non-empty string
> returns `400` with `"code": "validation_error"`. `description` is optional
> and can be omitted.

## Step 2: Add a Task to the Project

Send a `POST` request to `/projects/{project_id}/tasks`, substituting the
project ID from Step 1:

```bash
curl -X POST https://api.tasktracker.example.com/v1/projects/proj_8f3a1c/tasks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Calibrate Crystallizer B limit switch",
    "due_date": "2026-07-15",
    "assignee_email": "tech@example.com"
  }'
```

A successful response returns `201 Created` with the new task:

```json
{
  "id": "task_2d91be",
  "project_id": "proj_8f3a1c",
  "title": "Calibrate Crystallizer B limit switch",
  "status": "open",
  "due_date": "2026-07-15",
  "assignee_email": "tech@example.com",
  "created_at": "2026-06-30T14:05:44Z"
}
```

> **Common mistake:** `due_date` must be in `YYYY-MM-DD` format. Sending a
> full timestamp (e.g., `2026-07-15T00:00:00Z`) returns `400`.

## Step 3: Confirm the Task Was Created

List tasks for the project to confirm it's there:

```bash
curl https://api.tasktracker.example.com/v1/projects/proj_8f3a1c/tasks \
  -H "Authorization: Bearer YOUR_API_KEY"
```

The response includes your new task in the `data` array:

```json
{
  "data": [
    {
      "id": "task_2d91be",
      "title": "Calibrate Crystallizer B limit switch",
      "status": "open",
      "due_date": "2026-07-15"
    }
  ],
  "next_cursor": null,
  "has_more": false
}
```

## Step 4 (Optional): Mark the Task Complete

Update the task status with a `PATCH` request:

```bash
curl -X PATCH https://api.tasktracker.example.com/v1/tasks/task_2d91be \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"status": "completed"}'
```

Valid `status` values are `open`, `in_progress`, `completed`, and `blocked`.
Sending any other value returns `400`.

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `401 Unauthorized` on every call | Missing or malformed `Authorization` header | Confirm the header is exactly `Bearer YOUR_API_KEY` with no extra quotes |
| `404` on task creation | Wrong or stale `project_id` | Re-check the `id` returned in Step 1 — it's not the same as the project name |
| `400 validation_error` on task creation | `due_date` format incorrect | Use `YYYY-MM-DD`, not a full ISO timestamp |
| Task created but not appearing in list | Listed wrong project's tasks | Confirm you're calling `/projects/{the same project_id}/tasks` |

## Next Steps

See the [API Reference](./03-api-reference.md) for the full set of endpoints,
including project/task updates, deletion, and listing projects across a
workspace.
