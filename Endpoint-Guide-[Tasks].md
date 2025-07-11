## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Task](#1-create-task)
  - [2. Update Task](#2-update-task)
  - [3. Delete Task](#3-delete-task)
  - [4. Search Tasks](#4-search-tasks)
  - [5. Add Assignee](#5-add-assignee)
  - [6. Remove Assignee](#6-remove-assignee)
  - [7. Add List](#7-add-list)
  - [8. Remove List](#8-remove-list)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Tasks API and related schemas based on the last 5 commits. Changes are presented in reverse chronological order by date, focusing on impacts to API usage. Only functional modifications are highlighted; minor documentation tweaks without user impact are omitted unless significant.

- **July 11, 2025**:
  - Minor updates to API documentation; no changes to endpoints, schemas, or behavior.
  - Minor schema documentation update; no functional changes.

- **June 29, 2025**:
  - Minor update to API documentation; no changes to endpoints or behavior.

- **June 27, 2025**:
  - Updated schema definitions to enforce stricter input validation using Pydantic features. **Breaking Change:** Clients must ensure all ID fields are positive integers and strings meet minimum length requirements, or requests may fail with validation errors.

- **June 24, 2025**:
  - Refactored API and schema imports for better organization; no changes to endpoints, request/response schemas, or behavior.

- **June 23, 2025**:
  - Changed API endpoint prefix from "/tasks" to "/task" and simplified endpoint paths (e.g., from "/create/" to "/"). **Breaking Change:** Update client requests to use the new "/task" prefix and path formats, as old paths are no longer valid.
  - Removed several endpoints (e.g., for adding/removing assignees, lists, and tags via payload-based methods) and introduced new path-based endpoints. **Breaking Change:** Clients must migrate to the new endpoint structures for managing task relationships.
  - Updated schemas to remove unnecessary fields and simplify structures; this may affect request/response payloads. **Breaking Change:** Review and update client code to match the revised schemas.

## Overview
The Tasks endpoint allows users to manage tasks within a household-based system, enabling creation, updating, deletion, and searching of tasks. This feature supports collaboration by associating tasks with projects, assignees, lists, and tags, helping users organize and track responsibilities efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Task
- **Description**: Creates a new task associated with a project in the user's household. The task can include optional details like assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example** (in JSON format, based on the TaskCreate schema):
  ```jsonc
  {
    "title":          "Finish report",      // Required: The title of the task (minimum length of 1 character)
    "project_id":     123,                  // Required: ID of the project the task belongs to (must be a positive integer)
    "description":    "Complete the report", // Optional: Detailed description of the task (string with minimum length of 1 if provided)
    "due_datetime":   "2023-12-31T23:59:59", // Optional: Due date and time in ISO 8601 format
    "category":       "Work",                // Optional: Category of the task (string with minimum length of 1 if provided)
    "recurrence":     7,                     // Optional: Recurrence interval (positive integer if provided)
    "duration":       "PT2H",                // Optional: Estimated duration in ISO 8601 duration format
    "recurrence_unit": "DAYS",               // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS", "MONTHS")
    "complexity":     "MEDIUM",              // Optional: Complexity level of the task (e.g., "LOW", "MEDIUM", "HIGH")
    "assignees":      [1, 2],                // Optional: List of member IDs assigned to the task (positive integers)
    "lists":          [3, 4],                // Optional: List of list IDs the task is associated with (positive integers)
    "tags":           [5, 6]                 // Optional: List of tag IDs associated with the task (positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Task was successfully created |
  | 400  | Bad Request       | Invalid input data, e.g., invalid project ID or assignee IDs |
  | 403  | Forbidden         | User not authorized, e.g., not logged in or no household selected |
  | 500  | Internal Server Error | Server error occurred |

### 2. Update Task
- **Description**: Updates an existing task's details, supporting partial updates for fields like title, description, or relationships such as assignees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example** (in JSON format, based on the TaskUpdate schema; all fields optional):
  ```jsonc
  {
    "title":          "Updated report title", // Optional: The title of the task (string with minimum length of 1 if provided)
    "description":    "Updated description",   // Optional: Detailed description of the task (string with minimum length of 1 if provided)
    "project_id":     456,                     // Optional: ID of the project to associate with (positive integer if provided)
    "category":       "Updated category",      // Optional: Category of the task (string with minimum length of 1 if provided)
    "recurrence":     14,                      // Optional: Recurrence interval (positive integer if provided)
    "due_datetime":   "2024-01-31T23:59:59",   // Optional: Due date and time in ISO 8601 format
    "duration":       "PT3H",                  // Optional: Estimated duration in ISO 8601 duration format
    "recurrence_unit": "WEEKS",                // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS", "MONTHS")
    "complexity":     "HIGH",                  // Optional: Complexity level of the task (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":      false,                   // Optional: Completion status of the task
    "active":         true,                    // Optional: Whether the task is active
    "assignees":      [2, 3],                  // Optional: List of member IDs to set (replaces existing assignees; positive integers)
    "lists":          [4, 5],                  // Optional: List of list IDs to set (replaces existing lists; positive integers)
    "tags":           [6, 7]                   // Optional: List of tag IDs to set (replaces existing tags; positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Task was successfully updated |
  | 400  | Bad Request       | Invalid input data, e.g., invalid project ID or member IDs |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task does not exist or not in user's household |
  | 500  | Internal Server Error | Server error occurred |

### 3. Delete Task
- **Description**: Deletes a task from the system, restricted to the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed, as the task ID is provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Task was successfully deleted |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task does not exist or not in user's household |
  | 500  | Internal Server Error | Server error occurred |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on provided filters, returning a list of matching tasks or a single task if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example** (in JSON format, based on the TaskSearch schema; all fields optional):
  ```jsonc
  {
    "id":         123,               // Optional: Specific task ID to retrieve (positive integer if provided)
    "author_id":  456,               // Optional: ID of the task author (positive integer if provided)
    "project_id": 789,               // Optional: ID of the project to filter by (positive integer if provided)
    "title":      "Report",          // Optional: Task title to filter by (string with minimum length of 1 if provided)
    "completed":  false              // Optional: Completion status to filter by
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Tasks matching the search criteria were returned |
  | 400  | Bad Request       | Invalid search criteria provided |
  | 403  | Forbidden         | User not authorized, e.g., not logged in or no household selected |
  | 404  | Not Found         | Specific task ID provided but not found |
  | 500  | Internal Server Error | Server error occurred |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task, restricted to the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example** (in JSON format, based on the AssigneeAdd schema):
  ```jsonc
  {
    "member_id": 123                // Required: ID of the member to add as assignee (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Assignee was successfully added |
  | 400  | Bad Request       | Invalid member ID or member already assigned |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task does not exist or not in user's household |
  | 500  | Internal Server Error | Server error occurred |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task, restricted to the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Assignee was successfully removed |
  | 400  | Bad Request       | Member is not an assignee of the task |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task or member does not exist |
  | 500  | Internal Server Error | Server error occurred |

### 7. Add List
- **Description**: Associates a list with an existing task, restricted to the task's author. The list must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example** (in JSON format, based on the ListAdd schema):
  ```jsonc
  {
    "list_id": 123                 // Required: ID of the list to associate (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | List was successfully associated with the task |
  | 400  | Bad Request       | Invalid list ID or list already associated |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task does not exist or not in user's household |
  | 500  | Internal Server Error | Server error occurred |

### 8. Remove List
- **Description**: Disassociates a list from an existing task, restricted to the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | List was successfully disassociated from the task |
  | 400  | Bad Request       | List is not associated with the task |
  | 403  | Forbidden         | User not authorized, e.g., not the task author |
  | 404  | Not Found         | Task or list does not exist |
  | 500  | Internal Server Error | Server error occurred |

## Error Handling
Common errors when using the Tasks endpoints include:
- **400 Bad Request**: Occurs when input data is invalid, such as non-existent IDs or missing required fields. Check request payloads for correct formatting and ensure all IDs reference valid entities in the household.
- **403 Forbidden**: Happens when the user lacks permission, e.g., not the task author or not logged in with a household. Verify user authentication and household selection before making requests.
- **404 Not Found**: Returned if the specified task, member, list, or other resource does not exist or is not accessible in the user's household. Confirm resource IDs are correct and belong to the current household.
- **500 Internal Server Error**: Indicates a server-side issue. Retry the request after a short delay or contact support if the error persists.
For task-specific errors, ensure that relationships (e.g., assignees, lists) are validated against the household to avoid conflicts.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve tasks without fetching all data.
- When updating tasks, provide only the fields that need to change to minimize data transfer and avoid overwriting unintended attributes.
- Handle ID-based relationships carefully; always validate IDs against the household to prevent errors.
- For recurring tasks, test recurrence settings in a non-production environment to ensure expected behavior.
- Monitor response codes to handle errors gracefully, such as prompting users to select a household if authentication fails.