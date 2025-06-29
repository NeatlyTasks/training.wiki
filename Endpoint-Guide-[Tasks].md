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
The Tasks endpoint enables users to manage tasks within their household in the Neatly backend API. This includes creating, updating, deleting, and searching tasks, as well as handling assignees and lists. Using this endpoint helps organize activities, assign responsibilities, and track progress effectively.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Task
- **Description**: Create a new task associated with a project, optionally including assignees, lists, tags, and other details.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /task
  ```
- **Request body**: Provide a JSON object with task details. All attributes are based on the schema, with required and optional fields indicated. Example:
  ```jsonc
  {
    "title":           "Finish report",          // Required: String, minimum length 1
    "project_id":      123,                      // Optional: Positive integer, ID of the project
    "description":     "Complete the annual report", // Optional: String, minimum length 1
    "due_datetime":    "2023-12-31T23:59:59",    // Optional: ISO 8601 datetime string
    "assignees":       [1, 2],                   // Optional: List of positive integers, member IDs
    "lists":           [101, 102],               // Optional: List of positive integers, list IDs
    "tags":            [201, 202],               // Optional: List of positive integers, tag IDs
    "recurrence_unit": "DAILY",                  // Optional: String enum (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "complexity":      "MEDIUM",                 // Optional: String enum (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "category":        "Work",                   // Optional: String, minimum length 1
    "recurrence":      5,                        // Optional: Positive integer, recurrence count
    "duration":        "PT2H"                    // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Task created successfully |
  | 400  | Bad Request | Invalid input data, e.g., invalid project ID or assignees |
  | 403  | Forbidden | Not authorized to create the task |
  | 404  | Not Found | Resource not found |

### 2. Update a Task
- **Description**: Update an existing task's details. Only the provided fields are changed, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request body**: Provide a JSON object with optional fields to update. Example:
  ```jsonc
  {
    "title":           "Updated report title",  // Optional: String, minimum length 1
    "description":     "Updated description",   // Optional: String, minimum length 1
    "project_id":      124,                     // Optional: Positive integer, ID of the project
    "category":        "Updated category",      // Optional: String, minimum length 1
    "recurrence":      10,                      // Optional: Positive integer, recurrence count
    "due_datetime":    "2024-01-01T00:00:00",   // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                  // Optional: ISO 8601 duration string
    "recurrence_unit": "WEEKLY",                // Optional: String enum (e.g., "NONE", "DAILY")
    "complexity":      "HIGH",                  // Optional: String enum (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                    // Optional: Boolean, completion status
    "active":          false,                   // Optional: Boolean, active status
    "assignees":       [3],                     // Optional: List of positive integers, replaces existing assignees
    "lists":           [103],                   // Optional: List of positive integers, replaces existing lists
    "tags":            [203]                    // Optional: List of positive integers, replaces existing tags
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Task updated successfully |
  | 400  | Bad Request | Invalid input data, e.g., invalid IDs |
  | 403  | Forbidden | Not authorized to update the task |
  | 404  | Not Found | Task not found |

### 3. Delete a Task
- **Description**: Delete an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request body**: No request body is needed as the task ID is provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Task deleted successfully |
  | 403  | Forbidden | Not authorized to delete the task |
  | 404  | Not Found | Task not found |

### 4. Search for Tasks
- **Description**: Search for tasks within the user's household using optional filters. If an ID is provided, it returns a single task; otherwise, it returns matching tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /task/search/
  ```
- **Request body**: Provide a JSON object with optional search criteria. Example:
  ```jsonc
  {
    "id":         123,                       // Optional: Positive integer, specific task ID
    "author_id":  1,                         // Optional: Positive integer, author member ID
    "project_id": 124,                       // Optional: Positive integer, project ID
    "title":      "Report",                  // Optional: String, for filtering tasks
    "completed":  true                        // Optional: Boolean, filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | List of tasks matching the criteria |
  | 400  | Bad Request | Invalid input data |
  | 403  | Forbidden | Not authorized to search tasks |
  | 404  | Not Found | If a specific ID is provided and not found |

### 5. Add Assignee to Task
- **Description**: Add a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /task/{task_id}/assignees/
  ```
- **Request body**: Provide a JSON object with the member ID. Example:
  ```jsonc
  {
    "member_id": 3                          // Required: Positive integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Assignee added successfully |
  | 400  | Bad Request | Invalid member ID or already an assignee |
  | 403  | Forbidden | Not authorized to add assignees |
  | 404  | Not Found | Task not found |

### 6. Remove Assignee from Task
- **Description**: Remove a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request body**: No request body is needed as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Assignee removed successfully |
  | 400  | Bad Request | Member is not an assignee |
  | 403  | Forbidden | Not authorized to remove assignees |
  | 404  | Not Found | Task or member not found |

### 7. Add List to Task
- **Description**: Associate a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /task/{task_id}/lists/
  ```
- **Request body**: Provide a JSON object with the list ID. Example:
  ```jsonc
  {
    "list_id": 103                         // Required: Positive integer, ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | List added successfully |
  | 400  | Bad Request | Invalid list ID or already associated |
  | 403  | Forbidden | Not authorized to add lists |
  | 404  | Not Found | Task not found |

### 8. Remove List from Task
- **Description**: Disassociate a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request body**: No request body is needed as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | List removed successfully |
  | 400  | Bad Request | List is not associated with the task |
  | 403  | Forbidden | Not authorized to remove lists |
  | 404  | Not Found | Task or list not found |

## Error Handling
Common errors when using the Tasks endpoints include authentication issues, invalid input, and resource not found. Here are some explanations and troubleshooting steps:

- **400 Bad Request**: This error indicates invalid input data, such as missing required fields, invalid IDs, or constraint violations. Troubleshooting: Review the request body for accuracy, ensure all required fields are included, and verify that IDs correspond to existing resources in your household.
  
- **403 Forbidden**: This occurs when the user lacks permission, often because they are not the task's author. Troubleshooting: Confirm you are logged in with the correct account and that you have the necessary permissions for the action.

- **404 Not Found**: This error means the specified resource (e.g., task, member, or list) does not exist or is not accessible. Troubleshooting: Check that the IDs in your request are correct and belong to your current household.

Always examine the response details for specific error messages, which provide clues for resolution. Ensuring proper authentication and valid data can prevent many issues.

## Tips and Tricks
- Provide detailed information when creating or updating tasks to improve clarity and usability for all household members.
- Use the search endpoint with specific filters to efficiently retrieve relevant tasks, minimizing unnecessary data.
- For managing relationships like assignees and lists, utilize the dedicated add and remove endpoints to avoid unintended overwrites when updating tasks.
- Always use valid IDs and ensure they are associated with your household to avoid common errors.
- Format dates and times in ISO 8601 standard for consistency and compatibility across requests.