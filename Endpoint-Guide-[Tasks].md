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
This section summarizes key changes to the Tasks API based on the last three commits affecting the API and schema files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 03, 2025**:
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., `/task/{task_id}/` instead of `/task/{task_id}`), requiring updates to client requests to avoid errors.
  - Minor documentation updates in endpoint descriptions; no changes to functionality.

- **July 11, 2025**:
  - Minor documentation updates in the create task endpoint; no changes to functionality or schema.

- **July 11, 2025**:
  - Minor documentation updates; no impact on API usage.

## Overview
The Tasks endpoint allows users to manage tasks within a household-based system, facilitating organization, assignment, and tracking of activities. This includes creating, updating, deleting, and searching tasks, as well as managing assignees and associations with lists. Benefits include improved collaboration, reminders for due dates, and flexible filtering options to enhance productivity.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with tasks. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Task
- **Description**: Creates a new task associated with a project in the user's household. The task can include optional details like assignees, lists, tags, and recurrence settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example** (JSON with comments; all attributes based on the schema):
  ```jsonc
  {
    "title":           "Finish report",          // Required: String, minimum length 1
    "project_id":      123,                      // Optional: Positive integer, ID of the project
    "description":     "Complete the annual report", // Optional: String, minimum length 1
    "due_datetime":    "2023-12-31T23:59:59",    // Optional: ISO 8601 datetime string
    "category":        "Work",                   // Optional: String, minimum length 1
    "recurrence":      7,                        // Optional: Positive integer, number of recurrence intervals
    "duration":        "P2D",                    // Optional: ISO 8601 duration string (e.g., "P2D" for 2 days)
    "recurrence_unit": "DAYS",                   // Optional: Enum value (e.g., "DAYS", "WEEKS"), defaults to "NONE"
    "complexity":      "MEDIUM",                 // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), defaults to "LOW"
    "assignees":       [1, 2],                   // Optional: Array of positive integers, member IDs
    "lists":           [101, 102],               // Optional: Array of positive integers, list IDs
    "tags":            [201, 202]                // Optional: Array of positive integers, tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task was successfully created. |
  | 400  | Bad Request   | Invalid input, such as an invalid project ID or assignee. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found (e.g., project does not exist). |

### 2. Update Task
- **Description**: Updates an existing task's details, supporting partial updates. Only the provided fields are modified, including relationships like assignees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example** (JSON with comments; all attributes optional for partial updates):
  ```jsonc
  {
    "title":           "Updated report title",   // Optional: String, minimum length 1
    "description":     "Revised description",     // Optional: String, minimum length 1
    "project_id":      124,                      // Optional: Positive integer, ID of the project
    "category":        "Urgent",                 // Optional: String, minimum length 1
    "recurrence":      14,                       // Optional: Positive integer, number of recurrence intervals
    "due_datetime":    "2024-01-15T12:00:00",    // Optional: ISO 8601 datetime string
    "duration":        "PT2H",                   // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
    "recurrence_unit": "WEEKS",                  // Optional: Enum value (e.g., "DAYS", "WEEKS")
    "complexity":      "HIGH",                   // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean, indicates task completion status
    "active":          false,                    // Optional: Boolean, indicates if the task is active
    "assignees":       [3],                      // Optional: Array of positive integers, member IDs to set (replaces existing)
    "lists":           [103],                    // Optional: Array of positive integers, list IDs to set (replaces existing)
    "tags":            [203]                     // Optional: Array of positive integers, tag IDs to set (replaces existing)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as an invalid ID or non-existent resource. |
  | 403  | Forbidden     | User is not the task's author and cannot update it. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete Task
- **Description**: Deletes an existing task from the system. Only the task's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed, as the task ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task was successfully deleted. |
  | 403  | Forbidden     | User is not the task's author and cannot delete it. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on optional filters. If an ID is provided, it returns a single task; otherwise, it returns all matching tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example** (JSON with comments; all attributes optional for filtering):
  ```jsonc
  {
    "id":         123,                   // Optional: Positive integer, specific task ID to retrieve
    "author_id":  456,                   // Optional: Positive integer, ID of the task author
    "project_id": 789,                   // Optional: Positive integer, ID of the project
    "title":      "Report",              // Optional: String, minimum length 1, for title matching
    "completed":  false                  // Optional: Boolean, filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of tasks matching the search criteria. |
  | 404  | Not Found     | Specified task ID not found. |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task. Only the task's author can perform this action, and the member must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "member_id": 123                      // Required: Positive integer, ID of the member to add as assignee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added. |
  | 400  | Bad Request   | Invalid member ID or member is already an assignee. |
  | 403  | Forbidden     | User is not the task's author and cannot add assignees. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task. Only the task's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not the task's author and cannot remove assignees. |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add List
- **Description**: Associates a list with an existing task. Only the task's author can perform this action, and the list must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "list_id": 101                       // Required: Positive integer, ID of the list to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully associated with the task. |
  | 400  | Bad Request   | Invalid list ID or list is already associated. |
  | 403  | Forbidden     | User is not the task's author and cannot add lists. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove List
- **Description**: Disassociates a list from an existing task. Only the task's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully disassociated from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not the task's author and cannot remove lists. |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
When using the Tasks endpoints, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: Often results from invalid IDs or data (e.g., non-existent project ID). Ensure all IDs are valid and belong to the user's household by verifying them through search or list endpoints before use.
- **403 Forbidden**: Indicates the user is not authorized, typically because they are not the task's author. Confirm the user is logged in with the correct household and has authorship rights.
- **404 Not Found**: Occurs when a task, member, or other resource does not exist. Use the search endpoint to confirm resource existence before performing actions.
- **General Troubleshooting**: Always check authentication status first. If errors persist, review request payloads for required fields and constraints, and ensure the household context is correctly set.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific tasks, reducing the need for multiple requests.
- When creating or updating tasks, include recurrence and due dates to leverage automated reminders, improving task management.
- For managing assignees and lists, use the dedicated add/remove endpoints to avoid overwriting existing relationships when updating tasks.
- Test endpoints with minimal required fields first to understand default behaviors, then add optional parameters for more complex use cases.
- Handle partial updates carefully by only including changed fields in the request body to prevent unintended modifications.