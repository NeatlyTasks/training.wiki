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
This section summarizes the most recent changes to the Tasks API based on the last three commits that modified the relevant API and schema files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 03, 2025**:
  - Added trailing slashes to endpoint paths for better URL consistency. **Breaking Change:** Update all API calls to include trailing slashes (e.g., use `/task/{task_id}/` instead of `/task/{task_id}`) to avoid 404 errors.
- **July 11, 2025**:
  - Minor documentation updates in the create task endpoint, with no changes to functionality or schema.
- **July 11, 2025**:
  - Minor documentation updates in the create task endpoint, with no changes to functionality or schema.

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization of daily activities, assignment of responsibilities, and progress tracking. This includes creating, updating, deleting, searching, and managing task relationships such as assignees and lists.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Tasks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Task
- **Description**: Creates a new task within the user's household. The task is associated with a project and can include optional details like assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title":           "Example Task",          // Required: String, minimum length 1
    "project_id":      123,                     // Optional: Integer, ID of the project; must belong to the household
    "description":     "Task description",      // Optional: String
    "due_datetime":    "2023-01-01T12:00:00Z",  // Optional: ISO 8601 datetime string
    "category":        "Work",                  // Optional: String
    "recurrence":      5,                       // Optional: Integer, number of recurrence intervals
    "duration":        "P2D",                   // Optional: ISO 8601 duration string (e.g., "P2D" for 2 days)
    "recurrence_unit": "DAILY",                 // Optional: String enum (e.g., "DAILY", "WEEKLY"), default "NONE"
    "complexity":      "MEDIUM",                // Optional: String enum (e.g., "LOW", "MEDIUM", "HIGH"), default "LOW"
    "assignees":       [1, 2],                  // Optional: Array of integers, member IDs; must belong to the household
    "lists":           [3, 4],                  // Optional: Array of integers, list IDs; must belong to the household
    "tags":            [5, 6]                   // Optional: Array of integers, tag IDs; must belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 201  | Created  | Task successfully created |
  | 400  | Bad Request | Invalid input, such as an invalid project ID or assignee not in household |
  | 403  | Forbidden | User not authorized to create tasks in the household |
  | 404  | Not Found | Resource not found, e.g., invalid household or project |

### 2. Update Task
- **Description**: Updates an existing task's details. Only the provided fields are modified, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title":           "Updated Task Title",    // Optional: String, minimum length 1
    "description":     "Updated description",   // Optional: String
    "project_id":      456,                     // Optional: Integer, ID of the project; must belong to the household
    "category":        "Personal",              // Optional: String
    "recurrence":      10,                      // Optional: Integer, number of recurrence intervals
    "due_datetime":    "2023-01-02T12:00:00Z",  // Optional: ISO 8601 datetime string
    "duration":        "PT2H",                  // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
    "recurrence_unit": "WEEKLY",                // Optional: String enum (e.g., "DAILY", "WEEKLY")
    "complexity":      "HIGH",                  // Optional: String enum (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                    // Optional: Boolean, indicates task completion status
    "active":          false,                   // Optional: Boolean, indicates if task is active
    "assignees":       [2, 3],                  // Optional: Array of integers, member IDs; replaces existing assignees
    "lists":           [4, 5],                  // Optional: Array of integers, list IDs; replaces existing lists
    "tags":            [6, 7]                   // Optional: Array of integers, tag IDs; replaces existing tags
  }
  ```
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 200  | OK       | Task successfully updated |
  | 400  | Bad Request | Invalid input, such as an invalid project ID or member not in household |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task not found or not in user's household |

### 3. Delete Task
- **Description**: Deletes an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 204  | No Content | Task successfully deleted |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task not found or not in user's household |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on provided filters. Returns a single task if an ID is specified, or a list of matching tasks otherwise.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "id":         123,                  // Optional: Integer, specific task ID to retrieve
    "author_id":  456,                  // Optional: Integer, ID of the task author
    "project_id": 789,                  // Optional: Integer, ID of the associated project
    "title":      "Search Term",        // Optional: String, partial match for task title
    "completed":  false                  // Optional: Boolean, filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 200  | OK       | Tasks successfully retrieved |
  | 400  | Bad Request | Invalid search criteria |
  | 404  | Not Found | Specified task ID not found |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "member_id": 123                     // Required: Integer, ID of the member to add; must belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 201  | Created  | Assignee successfully added |
  | 400  | Bad Request | Invalid member ID or member already assigned |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task not found or not in user's household |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 204  | No Content | Assignee successfully removed |
  | 400  | Bad Request | Member not assigned to the task |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task or member not found |

### 7. Add List
- **Description**: Associates a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "list_id": 123                       // Required: Integer, ID of the list to add; must belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 201  | Created  | List successfully added |
  | 400  | Bad Request | Invalid list ID or list already associated |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task or list not found |

### 8. Remove List
- **Description**: Disassociates a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name     | Description |
  |------|----------|-------------|
  | 204  | No Content | List successfully removed |
  | 400  | Bad Request | List not associated with the task |
  | 403  | Forbidden | User not the task author or not authorized |
  | 404  | Not Found | Task or list not found |

## Error Handling
When using the Tasks API, common errors may occur due to invalid input, authorization issues, or resource not found. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This indicates invalid data in the request, such as incorrect IDs or missing required fields. Check the request body for accuracy and ensure all IDs (e.g., project, member) belong to the user's household. Validate data types and formats, like using ISO 8601 for dates.
- **403 Forbidden**: This means the user lacks permission, often because they are not the task author. Ensure the user is authenticated and authorized to perform the action, and verify household selection.
- **404 Not Found**: This occurs when a resource (e.g., task, member) does not exist or is not accessible in the user's household. Confirm that the IDs provided are correct and that the resource is part of the current household.
- **General Troubleshooting**: Always include proper authentication headers. If errors persist, review API responses for detailed error messages and ensure the household context is set correctly in the session.

## Tips and Tricks
- Use the search endpoint for efficient filtering of tasks based on criteria like title or completion status to reduce the need for multiple requests.
- When creating or updating tasks, provide only the necessary fields to keep requests concise, as the API supports optional parameters.
- Validate all IDs (e.g., project, member, list) before sending requests to minimize 400 errors, by first retrieving available resources if needed.
- For bulk operations, consider using the update endpoint with arrays for assignees or lists to modify multiple relationships in one call.
- Monitor response codes closely; a 201 or 204 status confirms successful creation or deletion, helping to handle asynchronous workflows effectively.