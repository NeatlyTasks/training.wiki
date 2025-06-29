## Table of Contents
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

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization of activities, assignment of responsibilities, and progress tracking. This helps improve productivity and collaboration in shared environments.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Task
- **Description**: This endpoint allows users to create a new task associated with their household. The task includes details such as title, project, and optional attributes like assignees and due dates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example** (in JSON format, using JSONC for comments):
  ```jsonc
  {
    "title":           "Finish report",           // Required: String with minimum length of 1
    "recurrence_unit": "NONE",                    // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "LOW",                     // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "assignees":       [123, 456],                // Optional: List of positive integers representing member IDs
    "lists":           [789],                     // Optional: List of positive integers representing list IDs
    "tags":            [101, 102],                // Optional: List of positive integers representing tag IDs
    "project_id":      123,                       // Optional: Positive integer representing project ID
    "description":     "Complete the annual report", // Optional: String with minimum length of 1
    "due_datetime":    "2023-12-31T23:59:59",     // Optional: ISO 8601 datetime string
    "category":        "Work",                    // Optional: String with minimum length of 1
    "recurrence":      5,                         // Optional: Positive integer (e.g., number of recurrences)
    "duration":        "PT2H"                     // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task successfully created. |
  | 400  | Bad Request   | Invalid input, such as incorrect project ID or assignee IDs. |

### 2. Update a Task
- **Description**: This endpoint allows users to update an existing task's details, supporting partial updates for fields like title, description, or relationships such as assignees.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example** (in JSON format, using JSONC for comments; all fields are optional):
  ```jsonc
  {
    "title":           "Updated task title",      // Optional: String with minimum length of 1
    "description":     "Updated description",     // Optional: String with minimum length of 1
    "project_id":      456,                       // Optional: Positive integer representing project ID
    "category":        "Updated category",        // Optional: String with minimum length of 1
    "recurrence":      10,                        // Optional: Positive integer (e.g., number of recurrences)
    "due_datetime":    "2024-01-31T23:59:59",     // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                    // Optional: ISO 8601 duration string (e.g., "PT3H" for 3 hours)
    "recurrence_unit": "WEEKLY",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "MEDIUM",                  // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                      // Optional: Boolean indicating task completion status
    "active":          false,                     // Optional: Boolean indicating task active status
    "assignees":       [789],                     // Optional: List of positive integers representing member IDs (replaces existing assignees)
    "lists":           [101],                     // Optional: List of positive integers representing list IDs (replaces existing lists)
    "tags":            [102, 103]                 // Optional: List of positive integers representing tag IDs (replaces existing tags)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task successfully updated. |
  | 400  | Bad Request   | Invalid input, such as incorrect project ID or relationship IDs. |
  | 403  | Forbidden     | User is not authorized to update the task (e.g., not the author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete a Task
- **Description**: This endpoint allows users to delete an existing task from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the task (e.g., not the author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search for Tasks
- **Description**: This endpoint allows users to search for tasks within their household based on optional filters such as ID, title, or completion status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example** (in JSON format, using JSONC for comments; all fields are optional):
  ```jsonc
  {
    "id":         123,                          // Optional: Positive integer representing task ID
    "author_id":  456,                          // Optional: Positive integer representing author member ID
    "project_id": 789,                          // Optional: Positive integer representing project ID
    "title":      "Report",                     // Optional: String with minimum length of 1 for title search
    "completed":  false                          // Optional: Boolean indicating completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks successfully retrieved; returns a list of matching tasks. |
  | 404  | Not Found     | Specified task ID not found (if ID is provided). |

### 5. Add an Assignee to a Task
- **Description**: This endpoint allows users to add a member as an assignee to an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example** (in JSON format, using JSONC for comments):
  ```jsonc
  {
    "member_id": 123                           // Required: Positive integer representing member ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee successfully added to the task. |
  | 400  | Bad Request   | Invalid member ID or member is already an assignee. |
  | 403  | Forbidden     | User is not authorized to add assignees (e.g., not the task author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove an Assignee from a Task
- **Description**: This endpoint allows users to remove a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee successfully removed from the task. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not authorized to remove assignees (e.g., not the task author). |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add a List to a Task
- **Description**: This endpoint allows users to associate a list with an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example** (in JSON format, using JSONC for comments):
  ```jsonc
  {
    "list_id": 123                            // Required: Positive integer representing list ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to the task. |
  | 400  | Bad Request   | Invalid list ID or list is already associated with the task. |
  | 403  | Forbidden     | User is not authorized to add lists (e.g., not the task author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove a List from a Task
- **Description**: This endpoint allows users to disassociate a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the list ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not authorized to remove lists (e.g., not the task author). |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
Common errors when using the Tasks endpoint include authentication failures, invalid input, and resource not found issues. For example:
- **400 Bad Request**: Occurs when input data is invalid, such as incorrect IDs or missing required fields. Troubleshooting: Verify that all provided IDs exist within the household and that required fields are included in the request body.
- **403 Forbidden**: Happens when the user lacks permission, often because they are not the task author. Troubleshooting: Ensure the user is authenticated and has the correct role or ownership.
- **404 Not Found**: Indicates that a specified resource (e.g., task or member) does not exist. Troubleshooting: Confirm the IDs are correct and belong to the user's household.
Always check the response details for specific error messages and ensure proper authentication as described in the Security Guide.

## Tips and Tricks
- Use the search endpoint to efficiently filter tasks by common attributes like title or completion status, which can help in retrieving specific data without fetching all tasks.
- When creating or updating tasks, provide only the necessary fields to keep requests concise, as optional fields can be omitted.
- Ensure that all IDs (e.g., project, member, list) are valid and belong to the same household to avoid common errors.
- For bulk operations, consider using the search endpoint first to verify existing tasks before performing updates or deletions.
- Handle datetime and duration fields using standard ISO 8601 formats for compatibility and accuracy.