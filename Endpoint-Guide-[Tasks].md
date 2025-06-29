## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Task](#1-create-a-task)
  - [2. Update a Task](#2-update-a-task)
  - [3. Delete a Task](#3-delete-a-task)
  - [4. Search for Tasks](#4-search-for-tasks)
  - [5. Add Assignee to Task](#5-add-assignee-to-task)
  - [6. Remove Assignee from Task](#6-remove-assignee-from-task)
  - [7. Add List to Task](#7-add-list-to-task)
  - [8. Remove List from Task](#8-remove-list-from-task)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Tasks endpoint provides functionality for managing tasks within the Neatly backend API. It allows users to create, update, delete, search, and manage relationships for tasks, which are essential for organizing projects and collaborations in a household context. This helps users track responsibilities, deadlines, and assignments efficiently, improving productivity and coordination.

Authentication is required for all endpoints. For details on how to authenticate, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with tasks. Each endpoint requires authentication and operates within the context of a user's household.

### 1. Create a Task

Description: This endpoint allows users to create a new task associated with a project in their household. The task can include optional details such as assignees, lists, tags, and scheduling information.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task
```

Request body example (JSON):
```jsonc
{
  "title":           "Finish report",          // Required: String, minimum length 1
  "recurrence_unit": "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY"), default is "NONE"
  "complexity":      "LOW",                    // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
  "assignees":       [1, 2],                   // Optional: List of integers (member IDs), default is empty array
  "lists":           [101, 102],               // Optional: List of integers (list IDs), default is empty array
  "tags":            [201, 202],               // Optional: List of integers (tag IDs), default is empty array
  "project_id":      5,                        // Optional: Integer (project ID), must be valid and belong to the household
  "description":     "Complete the annual report", // Optional: String, minimum length 1
  "due_datetime":    "2023-12-31T23:59:59",    // Optional: ISO 8601 datetime string
  "category":        "Work",                   // Optional: String, minimum length 1
  "recurrence":      7,                        // Optional: Integer (recurrence count, e.g., number of days)
  "duration":        "PT2H"                    // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Task was successfully created. |
| 400  | Bad Request   | Invalid input, such as an invalid project ID or assignee ID. |
| 403  | Forbidden     | User is not authorized to perform the action. |
| 404  | Not Found     | Resource not found, though typically not applicable here. |

### 2. Update a Task

Description: This endpoint enables users to update an existing task's details, supporting partial updates. Only the fields provided in the request are modified.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
PUT /task/{task_id}
```

Request body example (JSON):
```jsonc
{
  "title":           "Updated report title",   // Optional: String, minimum length 1
  "description":     "Revised description",     // Optional: String, minimum length 1
  "project_id":      6,                         // Optional: Integer (project ID), must be valid and belong to the household
  "category":        "Urgent",                  // Optional: String, minimum length 1
  "recurrence":      14,                        // Optional: Integer (recurrence count, e.g., number of days)
  "due_datetime":    "2024-01-15T12:00:00",     // Optional: ISO 8601 datetime string
  "duration":        "PT3H",                    // Optional: ISO 8601 duration string (e.g., "PT3H" for 3 hours)
  "recurrence_unit": "WEEKLY",                  // Optional: Enum value (e.g., "NONE", "DAILY"), no default
  "complexity":      "MEDIUM",                  // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), no default
  "completed":       true,                      // Optional: Boolean (task completion status)
  "active":          false,                     // Optional: Boolean (task active status)
  "assignees":       [3],                       // Optional: List of integers (member IDs), replaces existing assignees if provided
  "lists":           [103],                     // Optional: List of integers (list IDs), replaces existing lists if provided
  "tags":            [203]                      // Optional: List of integers (tag IDs), replaces existing tags if provided
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK           | Task was successfully updated. |
| 400  | Bad Request  | Invalid input, such as an invalid project ID or relationship ID. |
| 403  | Forbidden    | User is not authorized to update the task (e.g., not the author). |
| 404  | Not Found    | Task does not exist or is not in the user's household. |

### 3. Delete a Task

Description: This endpoint allows users to delete an existing task from the system.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}
```

Request body: No request body is needed, as all necessary information is provided in the path parameters.

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content   | Task was successfully deleted. |
| 403  | Forbidden    | User is not authorized to delete the task (e.g., not the author). |
| 404  | Not Found    | Task does not exist or is not in the user's household. |

### 4. Search for Tasks

Description: This endpoint enables users to search for tasks within their household based on various filters. If an ID is specified, it returns a single task; otherwise, it returns all matching tasks.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/search
```

Request body example (JSON):
```jsonc
{
  "id":         10,                            // Optional: Integer (task ID), returns a single task if provided
  "author_id":  5,                             // Optional: Integer (author member ID)
  "project_id": 7,                             // Optional: Integer (project ID)
  "title":      "Report",                      // Optional: String, minimum length 1 (partial match may be supported)
  "completed":  false                           // Optional: Boolean (task completion status)
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK           | Tasks matching the search criteria were successfully returned. |
| 400  | Bad Request  | Invalid input in the search criteria. |
| 404  | Not Found    | Specified task ID was not found. |

### 5. Add Assignee to Task

Description: This endpoint allows users to add a member as an assignee to an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/{task_id}/assignees
```

Request body example (JSON):
```jsonc
{
  "member_id": 4                              // Required: Integer (member ID), must be valid and belong to the household
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Assignee was successfully added to the task. |
| 400  | Bad Request   | Invalid member ID or the member is already an assignee. |
| 403  | Forbidden     | User is not authorized to add assignees (e.g., not the task author). |
| 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove Assignee from Task

Description: This endpoint allows users to remove a member from the assignees of an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}/assignees/{member_id}
```

Request body: No request body is needed, as all necessary information is provided in the path parameters.

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content   | Assignee was successfully removed from the task. |
| 400  | Bad Request  | Member is not an assignee of the task. |
| 403  | Forbidden    | User is not authorized to remove assignees (e.g., not the task author). |
| 404  | Not Found    | Task or member does not exist. |

### 7. Add List to Task

Description: This endpoint allows users to associate a list with an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/{task_id}/lists
```

Request body example (JSON):
```jsonc
{
  "list_id": 105                             // Required: Integer (list ID), must be valid and belong to the household
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | List was successfully added to the task. |
| 400  | Bad Request   | Invalid list ID or the list is already associated with the task. |
| 403  | Forbidden     | User is not authorized to add lists (e.g., not the task author). |
| 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove List from Task

Description: This endpoint allows users to disassociate a list from an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}/lists/{list_id}
```

Request body: No request body is needed, as all necessary information is provided in the path parameters.

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content   | List was successfully removed from the task. |
| 400  | Bad Request  | List is not associated with the task. |
| 403  | Forbidden    | User is not authorized to remove lists (e.g., not the task author). |
| 404  | Not Found    | Task or list does not exist. |

## Error Handling

Common errors when using the Tasks endpoints include authentication failures, invalid input, and authorization issues. For example:

- **400 Bad Request**: This occurs if required fields are missing or invalid (e.g., non-existent IDs). To troubleshoot, verify that all input data matches the schema constraints and belongs to the correct household.
- **403 Forbidden**: This indicates the user lacks permission, such as not being the task author. Ensure the user is authenticated and has the appropriate role or ownership.
- **404 Not Found**: This happens when a resource (e.g., task or member) does not exist. Check that IDs are correct and the resource is part of the user's household.
- **401 Unauthorized**: May occur if authentication fails; refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

Always inspect the response body for detailed error messages, which provide specific reasons for failures. Testing endpoints with valid data first can help identify issues.

## Tips and Tricks

- When creating or updating tasks, use the optional fields strategically to add context, such as setting due dates for time-sensitive tasks or assigning complexity levels for prioritization.
- Leverage the search endpoint for efficient querying; provide specific filters to reduce results and improve performance.
- Ensure all IDs (e.g., project, member, list) are valid and belong to the same household to avoid common errors. Use the search endpoint to verify IDs before other operations.
- For endpoints that support partial updates (e.g., updating a task), only include the fields that need to change to minimize data transfer and reduce error risks.
- When managing relationships like assignees or lists, consider using add/remove endpoints for granular control instead of updating the entire list in one request.