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

The Tasks endpoint in the Neatly backend API allows users to manage tasks within their household, including creating, updating, deleting, searching, and handling relationships such as assignees and lists. This functionality helps organize daily activities, assign responsibilities, and track progress efficiently. Note that all endpoints require authentication; refer to the [Authentication Guide] for details on how to authenticate requests.

## Endpoints

This section details the available endpoints for task management. Each endpoint is designed for users who are logged in and have a household selected.

### 1. Create a Task

- **Description**: This endpoint creates a new task within the user's household. The task is associated with a project, and optional details like assignees, lists, and tags can be included.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "title":           "Example Task",          // Required: String with at least 1 character
    "project_id":      123,                     // Required: Positive integer ID of the project
    "description":     "Task description",      // Optional: String
    "due_datetime":    "2023-10-01T12:00:00",   // Optional: ISO 8601 datetime string
    "category":        "Work",                  // Optional: String
    "recurrence":      5,                       // Optional: Positive integer, e.g., number of recurrences
    "duration":        "PT2H",                  // Optional: ISO 8601 duration string
    "recurrence_unit": "DAILY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"). Default is "NONE"
    "complexity":      "MEDIUM",                // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"). Default is "LOW"
    "assignees":       [1, 2],                  // Optional: List of positive integers (member IDs)
    "lists":           [3],                     // Optional: List of positive integers (list IDs)
    "tags":            [4, 5]                   // Optional: List of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Task was created successfully |
  | 400  | Bad Request  | Invalid input data, such as invalid project ID or assignee IDs |

### 2. Update a Task

- **Description**: This endpoint updates an existing task. Only the provided fields are modified, supporting partial updates. The user must be the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "title":           "Updated Task Title",    // Optional: String with at least 1 character
    "description":     "Updated description",   // Optional: String
    "project_id":      456,                     // Optional: Positive integer ID of the project
    "category":        "Personal",              // Optional: String
    "recurrence":      10,                      // Optional: Positive integer, e.g., number of recurrences
    "due_datetime":    "2023-10-15T15:00:00",   // Optional: ISO 8601 datetime string
    "duration":        "PT1H",                  // Optional: ISO 8601 duration string
    "recurrence_unit": "WEEKLY",                // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "HIGH",                  // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                    // Optional: Boolean indicating task completion status
    "active":          false,                   // Optional: Boolean indicating if the task is active
    "assignees":       [2, 3],                  // Optional: List of positive integers (member IDs) to set entirely
    "lists":           [4],                     // Optional: List of positive integers (list IDs) to set entirely
    "tags":            [5, 6]                   // Optional: List of positive integers (tag IDs) to set entirely
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | Task was updated successfully |
  | 400  | Bad Request  | Invalid input data, such as invalid project ID or relationship IDs |
  | 403  | Forbidden    | User is not authorized to update the task |
  | 404  | Not Found    | Task does not exist or is not in the user's household |

### 3. Delete a Task

- **Description**: This endpoint deletes an existing task. The user must be the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed as the task ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Task was deleted successfully |
  | 403  | Forbidden    | User is not authorized to delete the task |
  | 404  | Not Found    | Task does not exist or is not in the user's household |

### 4. Search for Tasks

- **Description**: This endpoint searches for tasks within the user's household based on provided filters. If no filters are given, all tasks in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id":          123,                     // Optional: Positive integer ID of a specific task
    "author_id":   456,                     // Optional: Positive integer ID of the author
    "project_id":  789,                     // Optional: Positive integer ID of the project
    "title":       "Task Title",            // Optional: String to match the task title
    "completed":   true                      // Optional: Boolean to filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | Tasks matching the search criteria were returned successfully |
  | 404  | Not Found    | Specified task ID was not found |

### 5. Add Assignee to Task

- **Description**: This endpoint adds a member as an assignee to an existing task. The user must be the task's author, and the member must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "member_id":  123                       // Required: Positive integer ID of the member to add as assignee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Assignee was added successfully |
  | 400  | Bad Request  | Invalid member ID or member is already an assignee |
  | 403  | Forbidden    | User is not authorized to add assignees to the task |
  | 404  | Not Found    | Task does not exist or is not in the user's household |

### 6. Remove Assignee from Task

- **Description**: This endpoint removes a member from the assignees of an existing task. The user must be the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed as the task ID and member ID are provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Assignee was removed successfully |
  | 400  | Bad Request  | Member is not an assignee of the task |
  | 403  | Forbidden    | User is not authorized to remove assignees from the task |
  | 404  | Not Found    | Task or member does not exist |

### 7. Add List to Task

- **Description**: This endpoint associates a list with an existing task. The user must be the task's author, and the list must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "list_id":   123                        // Required: Positive integer ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | List was added successfully |
  | 400  | Bad Request  | Invalid list ID or list is already associated with the task |
  | 403  | Forbidden    | User is not authorized to add lists to the task |
  | 404  | Not Found    | Task does not exist or is not in the user's household |

### 8. Remove List from Task

- **Description**: This endpoint disassociates a list from an existing task. The user must be the task's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed as the task ID and list ID are provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | List was removed successfully |
  | 400  | Bad Request  | List is not associated with the task |
  | 403  | Forbidden    | User is not authorized to remove lists from the task |
  | 404  | Not Found    | Task or list does not exist |

## Error Handling

Common errors when using the Tasks endpoints include authentication issues, invalid input, and resource not found scenarios. Here are some typical errors and troubleshooting steps:

- **400 Bad Request**: This occurs when the input data is invalid, such as missing required fields, invalid IDs, or constraints not met. To troubleshoot, verify that all required fields are provided in the request body, ensure IDs are positive integers and belong to the correct household, and check data formats (e.g., use ISO 8601 for dates and durations).
  
- **403 Forbidden**: This indicates a lack of permission, often because the user is not the author of the task. Ensure you are authenticated as the correct user and that you created the task or have the necessary rights.

- **404 Not Found**: This happens when the specified resource (e.g., task, project, member) does not exist or is not accessible within the user's household. Confirm that the IDs are correct and that the resources are part of your household by reviewing your household data or using search endpoints first.

Always check the response body for detailed error messages, which provide specific reasons for the failure. If errors persist, ensure your authentication token is valid and that you have selected a household.

## Tips and Tricks

- Use the search endpoint to efficiently filter tasks by criteria like title or completion status, which can help in retrieving specific subsets of tasks without fetching all data.
- When creating or updating tasks, provide dates and durations in ISO 8601 format to ensure compatibility and avoid parsing errors.
- For managing relationships like assignees and lists, consider using the dedicated add/remove endpoints for granular control, as the update endpoint may overwrite entire lists.
- To avoid 400 errors, validate your input data against the schema before sending requests, ensuring all IDs are valid and required fields are included.
- If working with multiple households, always confirm the correct household is selected in your authentication context to prevent 404 or 403 errors.