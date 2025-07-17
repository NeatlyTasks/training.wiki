## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Task](#1-create-a-task)
  - [2. Update a Task](#2-update-a-task)
  - [3. Delete a Task](#3-delete-a-task)
  - [4. Search for Tasks](#4-search-for-tasks)
  - [5. Add an Assignee to a Task](#5-add-an-assignee-to-a-task)
  - [6. Remove an Assignee from a Task](#6-remove-an-assignee-from-a-task)
  - [7. Add a List to a Task](#7-add-a-list-to-a-task)
  - [8. Remove a List from a Task](#8-remove-a-list-from-a-task)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Tasks API and related schemas based on the last three commits that affected these components. Changes are presented in reverse chronological order, focusing on user impacts such as new features, modifications, or breaking changes.

- **July 16, 2025**:
  - **Breaking Change:** Made the `project_id` optional when creating or updating tasks; tasks can now be created without being associated with a project.
- **July 11, 2025**:
  - Minor documentation updates in the API and schemas; no functional changes or user impacts.
- **July 11, 2025**:
  - Minor documentation updates in the API; no functional changes or user impacts.

## Overview
The Tasks endpoint allows users to manage tasks within their household, including creating, updating, deleting, searching, and assigning tasks to members. This feature supports organization and collaboration by enabling task assignments, due dates, and categorization, which can improve productivity and accountability in group settings.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Tasks API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a Task
- **Description**: This endpoint creates a new task within the user's household. The task can include details like title, due date, and assignments.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**: The request body must include required fields and can include optional ones. Below is an example in JSON with comments aligned for readability.
  ```jsonc
  {
    "title":           "Finish report",          // Required: String, minimum length of 1 character
    "project_id":      123,                      // Optional: Positive integer, ID of the project; can be null
    "description":     "Complete the annual report", // Optional: String, minimum length of 1 character
    "due_datetime":    "2025-08-15T17:00:00",    // Optional: ISO 8601 datetime string
    "category":        "Work",                   // Optional: String, minimum length of 1 character
    "recurrence":      5,                        // Optional: Positive integer, number of recurrence intervals
    "duration":        "PT2H",                   // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
    "recurrence_unit": "WEEKLY",                 // Optional: Enum string (e.g., "NONE", "DAILY", "WEEKLY"); defaults to "NONE"
    "complexity":      "MEDIUM",                 // Optional: Enum string (e.g., "LOW", "MEDIUM", "HIGH"); defaults to "LOW"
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
  | 404  | Not Found     | Resource not found, e.g., invalid household. |

### 2. Update a Task
- **Description**: This endpoint updates an existing task's details, supporting partial updates where only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**: All fields are optional. Provide only the fields that need to be updated.
  ```jsonc
  {
    "title":           "Updated report title",   // Optional: String, minimum length of 1 character
    "description":     "Revised description",     // Optional: String, minimum length of 1 character
    "project_id":      124,                      // Optional: Positive integer, ID of the project; can be null
    "category":        "Urgent Work",            // Optional: String, minimum length of 1 character
    "recurrence":      3,                        // Optional: Positive integer, number of recurrence intervals
    "due_datetime":    "2025-08-20T18:00:00",    // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                   // Optional: ISO 8601 duration string
    "recurrence_unit": "MONTHLY",                // Optional: Enum string (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "HIGH",                   // Optional: Enum string (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean, indicates if the task is completed
    "active":          false,                    // Optional: Boolean, indicates if the task is active
    "assignees":       [2, 3],                   // Optional: Array of positive integers, member IDs (replaces existing assignees)
    "lists":           [103],                    // Optional: Array of positive integers, list IDs (replaces existing lists)
    "tags":            [203]                     // Optional: Array of positive integers, tag IDs (replaces existing tags)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as an invalid ID or field value. |
  | 403  | Forbidden     | User is not the task's author and cannot update it. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete a Task
- **Description**: This endpoint deletes an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task was successfully deleted. |
  | 403  | Forbidden     | User is not the task's author and cannot delete it. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search for Tasks
- **Description**: This endpoint searches for tasks within the user's household based on provided filters. If no filters are given, it returns all tasks in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example**: All fields are optional filters. Use any combination to narrow down results.
  ```jsonc
  {
    "id":         123,                          // Optional: Positive integer, specific task ID; if provided, returns a single task
    "author_id":  456,                          // Optional: Positive integer, ID of the task author
    "project_id": 124,                          // Optional: Positive integer, ID of the project
    "title":      "Report",                     // Optional: String, minimum length of 1 character; partial match may be supported
    "completed":  false                         // Optional: Boolean, filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks matching the search criteria were returned. |
  | 404  | Not Found     | No tasks found matching the criteria, e.g., specific ID not found. |
  | 400  | Bad Request   | Invalid input in the search criteria. |

### 5. Add an Assignee to a Task
- **Description**: This endpoint adds a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example**: The request body contains the member ID to add.
  ```jsonc
  {
    "member_id": 789                           // Required: Positive integer, ID of the member to assign
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added. |
  | 400  | Bad Request   | Invalid member ID or member is already an assignee. |
  | 403  | Forbidden     | User is not the task's author and cannot add assignees. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove an Assignee from a Task
- **Description**: This endpoint removes a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body Example**: No request body is needed, as the member ID is part of the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not the task's author and cannot remove assignees. |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add a List to a Task
- **Description**: This endpoint associates a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example**: The request body contains the list ID to add.
  ```jsonc
  {
    "list_id": 101                             // Required: Positive integer, ID of the list to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully added to the task. |
  | 400  | Bad Request   | Invalid list ID or list is already associated. |
  | 403  | Forbidden     | User is not the task's author and cannot add lists. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove a List from a Task
- **Description**: This endpoint disassociates a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body Example**: No request body is needed, as the list ID is part of the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully removed from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not the task's author and cannot remove lists. |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
When using the Tasks API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as non-existent IDs or incorrect formats. Ensure all IDs are valid positive integers and dates are in ISO 8601 format. Check the response detail for specific issues.
- **403 Forbidden**: Indicates the user lacks permission, typically because they are not the task's author. Verify that the authenticated user created the task or has appropriate access.
- **404 Not Found**: Occurs when a task, member, or list does not exist in the household. Confirm that the IDs are correct and belong to the current household.
- **General Troubleshooting**: Always include a household in your session before making requests. If errors persist, review the request body for optional fields and ensure they align with the schema constraints.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific tasks, reducing the need for multiple requests.
- When creating or updating tasks, leverage optional fields like `recurrence_unit` and `complexity` to add detailed information without overcomplicating the request.
- For managing assignees and lists, use the dedicated add/remove endpoints to avoid overwriting existing associations when possible.
- Always handle responses gracefully in your application, checking for success codes and parsing error details for user-friendly messages.
- Test with minimal required fields first to understand baseline behavior, then add optional attributes for more complex use cases.