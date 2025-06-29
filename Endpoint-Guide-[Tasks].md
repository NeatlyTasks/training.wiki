## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Task](#1-create-a-task)
  - [2. Update a Task](#2-update-a-task)
  - [3. Delete a Task](#3-delete-a-task)
  - [4. Search Tasks](#4-search-tasks)
  - [5. Add Assignee to Task](#5-add-assignee-to-task)
  - [6. Remove Assignee from Task](#6-remove-assignee-from-task)
  - [7. Add List to Task](#7-add-list-to-task)
  - [8. Remove List from Task](#8-remove-list-from-task)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Tasks endpoint provides functionality for managing tasks within a household in the Neatly backend API. It allows users to create, update, delete, search, and manage relationships for tasks, such as assigning members and associating lists. This helps organize tasks efficiently, improving collaboration and productivity in shared environments.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Task

- **Description**: This endpoint allows users to create a new task associated with a project in their household. The task can include optional details like assignees, lists, tags, and scheduling information.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/
  ```
- **Request Body Example**: The request body should follow the TaskCreate schema. Below is an example in JSON with comments indicating required and optional fields, along with constraints.

  ```jsonc
  {
    "title":           "Finish report",          // Required: String, minimum length 1
    "project_id":      123,                      // Optional: Positive integer, ID of the project
    "description":     "Complete the annual report", // Optional: String, minimum length 1
    "due_datetime":    "2023-12-31T23:59:59Z",   // Optional: ISO 8601 datetime string
    "category":        "Work",                   // Optional: String, minimum length 1
    "recurrence":      5,                        // Optional: Positive integer, recurrence count
    "duration":        "PT2H",                   // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
    "recurrence_unit": "DAILY",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "MEDIUM",                 // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "assignees":       [1, 2],                   // Optional: List of positive integers (member IDs)
    "lists":           [3],                      // Optional: List of positive integers (list IDs)
    "tags":            [4, 5]                    // Optional: List of positive integers (tag IDs)
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as an invalid project ID or assignee IDs. |

### 2. Update a Task

- **Description**: This endpoint enables users to update an existing task's details. Only the provided fields are modified, supporting partial updates. Relationships like assignees, lists, and tags can also be updated if specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**: The request body should follow the TaskUpdate schema. All fields are optional to allow for partial updates. Below is an example in JSON with comments.

  ```jsonc
  {
    "title":           "Updated report title",  // Optional: String, minimum length 1
    "description":     "Revised description",    // Optional: String, minimum length 1
    "project_id":      456,                      // Optional: Positive integer, ID of the project
    "category":        "Urgent Work",            // Optional: String, minimum length 1
    "recurrence":      3,                        // Optional: Positive integer, recurrence count
    "due_datetime":    "2024-01-15T12:00:00Z",   // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                   // Optional: ISO 8601 duration string (e.g., "PT3H" for 3 hours)
    "recurrence_unit": "WEEKLY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "HIGH",                   // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean, indicates if the task is completed
    "active":          false,                    // Optional: Boolean, indicates if the task is active
    "assignees":       [2, 3],                   // Optional: List of positive integers (member IDs), replaces existing assignees
    "lists":           [4],                      // Optional: List of positive integers (list IDs), replaces existing lists
    "tags":            [5, 6]                    // Optional: List of positive integers (tag IDs), replaces existing tags
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as an invalid project ID or relationship IDs. |
  | 403  | Forbidden     | User is not authorized to update the task (e.g., not the author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete a Task

- **Description**: This endpoint allows users to delete an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the task (e.g., not the author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search Tasks

- **Description**: This endpoint enables users to search for tasks within their household based on various filters. If no filters are provided, it returns all tasks in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search/
  ```
- **Request Body Example**: The request body should follow the TaskSearch schema. All fields are optional filters. Below is an example in JSON with comments.

  ```jsonc
  {
    "id":          123,                      // Optional: Positive integer, ID of a specific task
    "author_id":   456,                      // Optional: Positive integer, ID of the task author
    "project_id":  789,                      // Optional: Positive integer, ID of the project
    "title":       "Report",                 // Optional: String, minimum length 1, for title matching
    "completed":   true                       // Optional: Boolean, filter by completion status
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks matching the search criteria were successfully returned. |
  | 404  | Not Found     | Specified task ID was not found (if provided). |

### 5. Add Assignee to Task

- **Description**: This endpoint allows users to add a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees/
  ```
- **Request Body Example**: The request body should follow the AssigneeAdd schema. Below is an example in JSON with comments.

  ```jsonc
  {
    "member_id":  123                        // Required: Positive integer, ID of the member to add as assignee
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added to the task. |
  | 400  | Bad Request   | Invalid member ID or the member is already an assignee. |
  | 403  | Forbidden     | User is not authorized to add assignees (e.g., not the task author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove Assignee from Task

- **Description**: This endpoint allows users to remove a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed from the task. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not authorized to remove assignees (e.g., not the task author). |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add List to Task

- **Description**: This endpoint allows users to associate a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists/
  ```
- **Request Body Example**: The request body should follow the ListAdd schema. Below is an example in JSON with comments.

  ```jsonc
  {
    "list_id":   123                         // Required: Positive integer, ID of the list to add
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully added to the task. |
  | 400  | Bad Request   | Invalid list ID or the list is already associated with the task. |
  | 403  | Forbidden     | User is not authorized to add lists (e.g., not the task author). |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove List from Task

- **Description**: This endpoint allows users to disassociate a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the list ID is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully removed from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not authorized to remove lists (e.g., not the task author). |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling

Common errors when using the Tasks endpoint include authentication issues, invalid input, and resource not found scenarios. Here are some frequent HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This occurs when input data is invalid, such as providing an incorrect ID or violating constraints (e.g., invalid project ID). To troubleshoot, verify that all IDs are correct and meet the required formats (e.g., positive integers). Check the response detail for specific error messages and ensure data types match the schema.
  
- **403 Forbidden**: This indicates a lack of authorization, often because the user is not the task's author. Ensure the user is logged in with the correct household selected and has permission to perform the action. Review the authentication setup in the Security Guide.

- **404 Not Found**: This happens when a resource, such as a task or member, does not exist or is not accessible in the user's household. Confirm that the IDs provided are valid and belong to the current household. Use the search endpoint to verify resource existence before other operations.

Always handle errors gracefully in your application by checking response codes and details, and implement retry logic or user feedback based on the error type.

## Tips and Tricks

- **Use the Search Endpoint Efficiently**: Leverage the search functionality to filter tasks by criteria like ID, title, or completion status. This can reduce the need for multiple requests and help in retrieving specific data quickly.

- **Validate IDs Beforehand**: Before creating or updating tasks, use the search endpoint to confirm that IDs (e.g., project, member, list) exist and are valid for the household. This minimizes 400 or 404 errors.

- **Handle Partial Updates Carefully**: When using the update endpoint, remember that providing lists for assignees, lists, or tags will replace the existing ones. If you intend to add or remove individual items, use the dedicated add/remove endpoints instead.

- **Consider Date and Time Formats**: Ensure that datetime and duration fields are in ISO 8601 format to avoid parsing errors. This standardizes input and improves compatibility.

- **Batch Operations Where Possible**: For managing multiple assignees or lists, use the update endpoint if replacing all is acceptable; otherwise, use add/remove endpoints for granular control to avoid overwriting unintended data.