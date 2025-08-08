## Table of Contents

- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Task](#1-create-task)
  - [2. Search Tasks](#2-search-tasks)
  - [3. Update Task](#3-update-task)
  - [4. Delete Task](#4-delete-task)
  - [5. Add Assignee to Task](#5-add-assignee-to-task)
  - [6. Remove Assignee from Task](#6-remove-assignee-from-task)
  - [7. Add List to Task](#7-add-list-to-task)
  - [8. Remove List from Task](#8-remove-list-from-task)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes

- **August 08, 2025**
  - Updated CORS origins and cookie security settings in the API configuration. **Breaking Change:** Clients may need to update their origin URLs or handle authentication differently if frontend URL settings have changed.
- **August 03, 2025**
  - Minor update to the task model's documentation, with no changes to API behavior or schemas.
  - Added trailing slashes to task endpoint paths (e.g., `/task/{task_id}/`). **Breaking Change:** Update API calls to include trailing slashes to avoid errors.
- **August 03, 2025**
  - Minor update to the create task endpoint's documentation, with no functional changes.

## Overview

The Tasks endpoint allows users to manage tasks within their household, enabling efficient organization of activities such as creating, updating, deleting, searching, and associating tasks with assignees and lists. This feature helps track responsibilities and deadlines effectively.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Task

Description: Create a new task associated with a project in the user's household. The task can include optional details like assignees, lists, and tags.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task
```

Request body example:
```jsonc
{
  "title":          "Finish report",          // Required: The title of the task (string)
  "project_id":     123,                      // Optional: ID of the project the task belongs to (integer)
  "description":    "Complete the annual report", // Optional: Detailed description of the task (string)
  "due_datetime":   "2023-12-31T23:59:59Z",   // Optional: Due date and time in ISO 8601 format (string)
  "category":       "Work",                   // Optional: Category of the task (string)
  "recurrence":     7,                        // Optional: Number of recurrence intervals (integer)
  "duration":       "PT2H",                   // Optional: Estimated duration in ISO 8601 duration format (string)
  "recurrence_unit": "DAYS",                  // Optional: Unit for recurrence (string, e.g., "DAYS", "WEEKS", "MONTHS")
  "complexity":     "MEDIUM",                 // Optional: Complexity level (string, e.g., "LOW", "MEDIUM", "HIGH")
  "assignees":      [1, 2],                   // Optional: List of member IDs to assign the task to (array of integers)
  "lists":          [3, 4],                   // Optional: List of list IDs to associate with the task (array of integers)
  "tags":           [5, 6]                    // Optional: List of tag IDs to associate with the task (array of integers)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Task was successfully created |
| 400  | Bad Request   | Invalid input data, such as invalid project ID or assignee IDs |
| 403  | Forbidden     | User is not authorized to create tasks |
| 404  | Not Found     | Related resource (e.g., project) not found |

### 2. Search Tasks

Description: Search for tasks within the user's household using optional filters. If an ID is provided, it returns a single task; otherwise, it returns all matching tasks.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/search
```

Request body example:
```jsonc
{
  "id":         123,                         // Optional: Specific task ID to retrieve (integer)
  "author_id":  1,                           // Optional: ID of the task author (integer)
  "project_id": 456,                         // Optional: ID of the project (integer)
  "title":      "Report",                    // Optional: Task title filter (string)
  "completed":  false                         // Optional: Filter by completion status (boolean)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | List of tasks matching the search criteria |
| 400  | Bad Request   | Invalid filter data provided |
| 404  | Not Found     | If a specific ID is provided and the task is not found |

### 3. Update Task

Description: Update an existing task's details, supporting partial updates. Only the provided fields are changed.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
PUT /task/{task_id}/
```

Request body example:
```jsonc
{
  "title":          "Updated report title",   // Optional: The title of the task (string)
  "description":    "Revised description",    // Optional: Detailed description of the task (string)
  "project_id":     123,                      // Optional: ID of the project the task belongs to (integer)
  "category":       "Updated Category",       // Optional: Category of the task (string)
  "recurrence":     14,                       // Optional: Number of recurrence intervals (integer)
  "due_datetime":   "2024-01-31T23:59:59Z",   // Optional: Due date and time in ISO 8601 format (string)
  "duration":       "PT3H",                   // Optional: Estimated duration in ISO 8601 duration format (string)
  "recurrence_unit": "WEEKS",                 // Optional: Unit for recurrence (string, e.g., "DAYS", "WEEKS")
  "complexity":     "HIGH",                   // Optional: Complexity level (string, e.g., "LOW", "MEDIUM", "HIGH")
  "completed":      true,                     // Optional: Completion status (boolean)
  "active":         false,                    // Optional: Whether the task is active (boolean)
  "assignees":      [2, 3],                   // Optional: List of member IDs to set as assignees (array of integers, replaces existing)
  "lists":          [4],                      // Optional: List of list IDs to associate with the task (array of integers, replaces existing)
  "tags":           [6]                       // Optional: List of tag IDs to associate with the task (array of integers, replaces existing)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Task was successfully updated |
| 400  | Bad Request   | Invalid input data or invalid IDs |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task not found or not in the user's household |

### 4. Delete Task

Description: Delete an existing task from the household.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}/
```

Request body: No request body is needed for this endpoint.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Task was successfully deleted |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task not found or not in the user's household |

### 5. Add Assignee to Task

Description: Add a member as an assignee to an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/{task_id}/assignees/
```

Request body example:
```jsonc
{
  "member_id": 2                          // Required: ID of the member to add as assignee (integer)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Assignee was successfully added |
| 400  | Bad Request   | Invalid member ID or member already assigned |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task not found or not in the user's household |

### 6. Remove Assignee from Task

Description: Remove a member from the assignees of an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}/assignees/{member_id}/
```

Request body: No request body is needed for this endpoint.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Assignee was successfully removed |
| 400  | Bad Request   | Member is not an assignee of the task |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task or member not found |

### 7. Add List to Task

Description: Associate a list with an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /task/{task_id}/lists/
```

Request body example:
```jsonc
{
  "list_id": 4                           // Required: ID of the list to associate with the task (integer)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | List was successfully associated |
| 400  | Bad Request   | Invalid list ID or list already associated |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task or list not found |

### 8. Remove List from Task

Description: Disassociate a list from an existing task.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /task/{task_id}/lists/{list_id}/
```

Request body: No request body is needed for this endpoint.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | List was successfully disassociated |
| 400  | Bad Request   | List is not associated with the task |
| 403  | Forbidden     | User is not the task author and not authorized |
| 404  | Not Found     | Task or list not found |

## Error Handling

Common errors when using the Tasks endpoints include:

- 400 Bad Request: Indicates invalid input, such as incorrect ID formats or non-existent resources. Troubleshoot by verifying all provided IDs and data types match the expected formats, and ensure resources belong to the user's household.
- 403 Forbidden: Occurs when the user lacks permission, often because they are not the task author. Check that the user is authenticated as the correct member and has the necessary household context.
- 404 Not Found: Returned when a task or related resource (e.g., project, member) does not exist. Confirm the IDs are correct and the resources are part of the user's household before making requests.

Always review the error response details for specific messages to guide troubleshooting.

## Tips and Tricks

- Use the search endpoint to validate IDs of projects, members, lists, and tags before creating or updating tasks to minimize errors.
- For tasks with recurrence, carefully set the recurrence unit and number to ensure the desired repetition pattern.
- Leverage the dedicated add and remove endpoints for assignees and lists to make incremental changes without modifying the entire task object.
- When handling dates and times, use ISO 8601 format to avoid parsing issues across different systems.