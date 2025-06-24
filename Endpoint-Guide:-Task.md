This guide provides detailed instructions for using the **Task** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage tasks within their household, including creating, updating, deleting, searching, managing assignees, lists, and tags. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all task-related endpoints is `/tasks`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Task
- **Endpoint**: `POST /tasks/`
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
    "tag_ids": [1, 2] // Optional (array of tag IDs)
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
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: Task created successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tag_ids`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/tasks/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "project_id": 1, "assignees": [1, 2], "lists": [1], "tag_ids": [1]}'
  ```

### 2. Update a Task
- **Endpoint**: `PUT /tasks/{task_id}`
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
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated task details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Task updated successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tag_ids`.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/tasks/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated grocery list", "tag_ids": [1, 3]}'
  ```

### 3. Delete a Task
- **Endpoint**: `DELETE /tasks/{task_id}`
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
  curl -X DELETE "https://api.neatly.app/tasks/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Tasks
- **Endpoint**: `POST /tasks/search/`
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
    "completed": true, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: List of matching tasks (same format as creation response).
- **Status Codes**:
  - `200 OK`: Tasks retrieved successfully.
  - `404 Not Found`: Task not found (when searching by `id`).
- **Example**:
  ```-ty
  curl -X POST "https://api.neatly.app/tasks/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "groceries", "tag_ids": [1]}'
  ```

### 5. Add an Assignee to a Task
- **Endpoint**: `POST /tasks/{task_id}/assignees/`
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
  curl -X POST "https://api.neatly.app/tasks/1/assignees/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"member_id": 2}'
  ```

### 6. Remove an Assignee from a Task
- **Endpoint**: `DELETE /tasks/{task_id}/assignees/{member_id}`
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
  curl -X DELETE "https://api.neatly.app/tasks/1/assignees/2" \
  -H "Authorization: Bearer <token>"
  ```

### 7. Add a List to a Task
- **Endpoint**: `POST /tasks/{task_id}/lists/`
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
  curl -X POST "https://api.neatly.app/tasks/1/lists/" \
  -H "Authorization: Bearer <token>" \
  -H "Content}}^{(

System: <xaiArtifact artifact_id="0538d017-f2cf-458f-9156-994d1e152bbc" artifact_version_id="78bd1093-1fff-4245-8125-285c3230d3b3" title="Task_Endpoint_Guide.markdown" contentType="text/markdown">
# Neatly API: Task Endpoint Guide

This guide provides detailed instructions for using the **Task** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage tasks within their household, including creating, updating, deleting, searching, managing assignees, lists, and tags. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all task-related endpoints is `/tasks`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Task
- **Endpoint**: `POST /tasks/`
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
    "tag_ids": [1, 2] // Optional (array of tag IDs)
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
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: Task created successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tag_ids`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/tasks/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "project_id": 1, "assignees": [1, 2], "lists": [1], "tag_ids": [1]}'
  ```

### 2. Update a Task
- **Endpoint**: `PUT /tasks/{task_id}`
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
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated task details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Task updated successfully.
  - `400 Bad Request`: Invalid `project_id`, `assignees`, `lists`, or `tag_ids`.
  - `403 Forbidden`: User is not the task's author.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/tasks/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated grocery list", "tag_ids": [1, 3]}'
  ```

### 3. Delete a Task
- **Endpoint**: `DELETE /tasks/{task_id}`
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
  curl -X DELETE "https://api.neatly.app/tasks/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Tasks
- **Endpoint**: `POST /tasks/search/`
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
    "completed": true, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: List of matching tasks (same format as creation response).
- **Status Codes**:
  - `200 OK`: Tasks retrieved successfully.
  - `404 Not Found`: Task not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/tasks/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "groceries", "tag_ids": [1]}'
  ```

### 5. Add an Assignee to a Task
- **Endpoint**: `POST /tasks/{task_id}/assignees/`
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
  curl -X POST "https://api.neatly.app/tasks/1/assignees/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"member_id": 2}'
  ```

### 6. Remove an Assignee from a Task
- **Endpoint**: `DELETE /tasks/{task_id}/assignees/{member_id}`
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
  curl -X DELETE "https://api.neatly.app/tasks/1/assignees/2" \
  -H "Authorization: Bearer <token>"
  ```

### 7. Add a List to a Task
- **Endpoint**: `POST /tasks/{task_id}/lists/`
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
  curl -X POST "https://api.neatly.app/tasks/1/lists/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"list_id": 1}'
  ```

### 8. Remove a List from a Task
- **Endpoint**: `DELETE /tasks/{task_id}/lists/{list_id}`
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
  curl -X DELETE "https://api.neatly.app/tasks/1/lists/1" \
  -H "Authorization: Bearer <token>"
  ```

### 9. Add a Tag to a Task
- **Endpoint**: `POST /tasks/{task_id}/tags/`
- **Description**: Add a tag to an existing task within the user's household. If the tag does not exist, it is created.
- **Parameters**:
  - `task_id` (path, integer): The ID of the task to which the tag will be added.
- **Request Body**:
  ```json
  {
    "name": "string" // The name of the tag
  }
  ```
- **Response**: Details of the associated tag.
  ```json
  {
    "id": 1,
    "name": "string",
    "active": true
  }
  ```
- **Status Codes**:
  - `201 Created`: Tag added successfully.
  - `400 Bad Request`: Tag name is empty or already associated with the task.
  - `404 Not Found`: Task not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/tasks/1/tags/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Urgent"}'
  ```

### 10. Remove a Tag from a Task
- **Endpoint**: `DELETE /tasks/{task_id}/tags/{tag_id}`
- **Description**: Remove a tag from a task. If the tag has no other associations, it is deleted from the database.
- **Parameters**:
  - `task_id` (path, integer): The ID of the task from which the tag will be removed.
  - `tag_id` (path, integer): The ID of the tag to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: Task or tag not found, or tag not associated with the task.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/tasks/1/tags/1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., task updated or searched). |
| `201 Created` | Resource created successfully (e.g., new task, assignee, list, or tag association). |
| `204 No Content` | Resource deleted successfully (e.g., task, assignee, list, or tag association). |
| `400 Bad Request` | Invalid request (e.g., invalid `project_id`, `assignees`, `lists`, or `tag_ids`). |
| `403 Forbidden` | User not authorized (e.g., not the task's author). |
| `404 Not Found` | Resource not found (e.g., task, member, list, tag, or specific task ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `due_datetime` field uses UTC in ISO 8601 format (e.g., `2025-06-22T15:00:00Z`).
- Only the task's author can update, delete, or modify assignees, lists, and tags, ensuring controlled access.
- The `assignees`, `lists`, and `tag_ids` fields in update requests overwrite existing relationships (e.g., providing a new list of `assignees` replaces the previous list).
- Tags associated with tasks are managed dynamically; adding a tag creates it if it doesn't exist, and removing a tag deletes it if it has no other associations.
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Event Endpoint Guide](Event_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).