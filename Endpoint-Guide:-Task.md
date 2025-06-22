This guide provides detailed instructions for using the **Task** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage tasks within their household, including creating, updating, deleting, searching, and managing assignees and lists. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all task-related endpoints is `/task`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Task
- **Endpoint**: `POST /task/`
- **Description**: Create a new task within the authenticated user's household. The user is set as the task's author, and the task must be associated with a valid project.
- **Request Body**:
  ```json
  {
    "title": "string",
    "project_id": 1,
    "description": "string", // Optional
    "due_datetime": "2025-06-22T15:00:00Z", // Optional
    "category": "string", // Optional
    "recurrence_unit": "string", // Optional (e.g., "daily", "weekly")
    "recurrence": 1, // Optional
    "duration": 60, // Optional (in minutes)
    "complexity": "string", // Optional (e.g., "low", "medium", "high")
    "assignees": [1, 2], // Optional (member IDs)
    "lists": [1, 2], // Optional (list IDs)
    "tags": [1, 2] // Optional (tag IDs)
  }
  ```
- **Response**: The created task's details, including related objects.
  ```json
  {
    "id": 1,
    "title": "string",
    "project_id": 1,
    "author_id": 1,
    "household_id": 1,
    "description": "string",
    "due_datetime": "2025-06-22T15:00:00Z",
    "category": "string",
    "recurrence_unit": "string",
    "recurrence": 1,
    "duration": 60,
    "complexity": "string",
    "assignees": [
      {"id": 1, "username": "john_doe", "email": "john@example.com", ...},
      {"id": 2, "username": "jane_doe", "email": "jane@example.com", ...}
    ],
    "lists": [
      {"id": 1, "title": "To-Do", ...},
      {"id": 2, "title": "Shopping", ...}
    ],
    "tags": [
      {"id": 1, "name": "urgent", ...},
      {"id": 2, "name": "work", ...}
    ]
  }
  ```
- **Status Codes**:
  - `201 Created`: Task created successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tags`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/task/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "project_id": 1, "assignees": [1, 2], "lists": [1], "tags": [1]}'
  ```

### 2. Update a Task
- **Endpoint**: `PUT /task/{task_id}`
- **Description**: Update an existing task. Only the task's author can modify it. Only provided fields are updated.
- **Request Parameters**