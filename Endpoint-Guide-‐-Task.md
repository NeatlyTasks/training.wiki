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
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task to update.
- **Request Body**:
  ```json
  {
    "title": "string", // Optional
    "project_id": 1, // Optional
    "description": "string", // Optional
    "due_datetime": "2025-06-22T15:00:00Z", // Optional
    "category": "string", // Optional
    "recurrence_unit": "string", // Optional
    "recurrence": 1, // Optional
    "duration": 60, // Optional
    "complexity": "string", // Optional
    "assignees": [1, 2], // Optional
    "lists": [1, 2], // Optional
    "tags": [1, 2] // Optional
  }
  ```
- **Response**: Updated task details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Task updated successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tags`.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/task/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated grocery list", "assignees": [1, 3]}'
  ```

### 3. Delete a Task
- **Endpoint**: `DELETE /task/{task_id}`
- **Description**: Delete an existing task. Only the task's author can delete it.
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Task deleted successfully.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/task/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Tasks
- **Endpoint**: `POST /task/search/`
- **Description**: Search for tasks within the user's household. If an `id` is provided, returns a single task; otherwise, returns all matching tasks. If no filters are provided, returns all tasks in the household.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "title": "string", // Optional
    "project_id": 1, // Optional
    "author_id": 1, // Optional
    "household_id": 1, // Optional (must match user's household)
    "description": "string", // Optional
    "due_datetime": "2025-06-22T15:00:00Z", // Optional
    "category": "string", // Optional
    "recurrence_unit": "string", // Optional
    "recurrence": 1, // Optional
    "duration": 60, // Optional
    "complexity": "string", // Optional
    "completed": true // Optional
  }
  ```
- **Response**: List of matching tasks (same format as creation response).
- **Status Codes**:
  - `200 OK`: Tasks retrieved successfully.
  - `404 Not Found`: Task not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/task/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "groceries"}'
  ```

### 5. Add an Assignee to a Task
- **Endpoint**: `POST /task/{task_id}/assignees/`
- **Description**: Add a member as an assignee to a task. Only the task's author can add assignees, and the member must belong to the household.
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task.
- **Request Body**:
  ```json
  {
    "member_id": 1
  }
  ```
- **Response**:
  ```json
  {"message": "Assignee added"}
  ```
- **Status Codes**:
  - `201 Created`: Assignee added successfully.
  - `400 Bad Request`: Invalid `member_id` or member is already an assignee.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/task/1/assignees/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"member_id": 2}'
  ```

### 6. Remove an Assignee from a Task
- **Endpoint**: `DELETE /task/{task_id}/assignees/{member_id}`
- **Description**: Remove a member from a task's assignees. Only the task's author can remove assignees.
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task.
  - `member_id` (path, integer): The ID of the member to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Assignee removed successfully.
  - `400 Bad Request`: Member is not an assignee.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task or member not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/task/1/assignees/2" \
  -H "Authorization: Bearer <token>"
  ```

### 7. Add a List to a Task
- **Endpoint**: `POST /task/{task_id}/lists/`
- **Description**: Associate a list with a task. Only the task's author can add lists, and the list must belong to the household.
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task.
- **Request Body**:
  ```json
  {
    "list_id": 1
  }
  ```
- **Response**:
  ```json
  {"message": "List added"}
  ```
- **Status Codes**:
  - `201 Created`: List added successfully.
  - `400 Bad Request`: Invalid `list_id` or list is already associated with the task.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/task/1/lists/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"list_id": 1}'
  ```

### 8. Remove a List from a Task
- **Endpoint**: `DELETE /task/{task_id}/lists/{list_id}`
- **Description**: Disassociate a list from a task. Only the task's author can remove lists.
- **Request Parameters**:
  - `task_id` (path, integer): The ID of the task.
  - `list_id` (path, integer): The ID of the list to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: List removed successfully.
  - `400 Bad Request`: List is not associated with the task.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task or list not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/task/1/lists/1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., task updated or searched). |
| `201 Created` | Resource created successfully (e.g., new task, assignee, or list). |
| `204 No Content` | Resource deleted successfully (e.g., task, assignee, or list). |
| `400 Bad Request` | Invalid request (e.g., invalid `project_id`, `assignees`, `lists`, or `tags`). |
| `403 Forbidden` | User not authorized (e.g., not the task's author). |
| `404 Not Found` | Resource not found (e.g., task, member, list, or specific task ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `due_datetime` field uses UTC in ISO 8601 format (e.g., `2025-06-22T15:00:00Z`).
- Only the task's author can update, delete, or modify assignees and lists, ensuring controlled access.
- The `assignees`, `lists`, and `tags` fields in update requests overwrite existing relationships (e.g., providing a new list of `assignees` replaces the previous list).
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Event Endpoint Guide](Event_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).