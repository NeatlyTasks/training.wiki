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
No recent changes to the `Tasks` API in the last 3 commits.

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization and tracking of activities. It supports creating, updating, deleting, searching, and managing relationships for tasks.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Task
- **Description**: This endpoint allows users to create a new task associated with a project in their household. It supports optional details like assignees, lists, tags, and scheduling information.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**: A JSON object based on the task creation schema. All attributes are shown with example values and comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "title":          "Finish report",          // Required: String, minimum length 1
    "recurrence_unit": "NONE",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "complexity":     "LOW",                    // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "assignees":      [1, 2],                   // Optional: List of positive integers representing member IDs
    "lists":          [3],                      // Optional: List of positive integers representing list IDs
    "tags":           [4, 5],                   // Optional: List of positive integers representing tag IDs
    "project_id":     10,                       // Optional: Positive integer representing the project ID
    "description":    "Complete the annual report", // Optional: String, minimum length 1
    "due_datetime":   "2023-12-31T23:59:59Z",   // Optional: ISO 8601 datetime string
    "category":       "Work",                   // Optional: String, minimum length 1
    "recurrence":     5,                        // Optional: Positive integer
    "duration":       "PT2H"                    // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task successfully created. |
  | 400  | Bad Request   | Invalid input, such as incorrect project ID or assignee IDs. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User lacks permission, such as not having a household selected. |

### 2. Update Task
- **Description**: This endpoint allows users to update an existing task's details, supporting partial updates where only provided fields are modified. It can change attributes like title, description, or relationships such as assignees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**: A JSON object based on the task update schema. All fields are optional, so only include those that need updating. Example shows all possible attributes.
  ```jsonc
  {
    "title":           "Updated report title",  // Optional: String, minimum length 1
    "description":     "Revised description",    // Optional: String, minimum length 1
    "project_id":      11,                       // Optional: Positive integer representing the project ID
    "category":        "Updated category",       // Optional: String, minimum length 1
    "recurrence":      6,                        // Optional: Positive integer
    "due_datetime":    "2024-01-31T23:59:59Z",   // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                   // Optional: ISO 8601 duration string
    "recurrence_unit": "WEEKLY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "MEDIUM",                 // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean indicating task completion status
    "active":          false,                    // Optional: Boolean indicating task activity status
    "assignees":       [2, 3],                   // Optional: List of positive integers representing member IDs (replaces existing assignees)
    "lists":           [4],                      // Optional: List of positive integers representing list IDs (replaces existing lists)
    "tags":            [5, 6]                    // Optional: List of positive integers representing tag IDs (replaces existing tags)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task successfully updated. |
  | 400  | Bad Request   | Invalid input, such as incorrect project ID or relationship IDs. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete Task
- **Description**: This endpoint allows users to delete an existing task from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed, as the task ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task successfully deleted. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search Tasks
- **Description**: This endpoint allows users to search for tasks within their household based on optional filters. If no filters are provided, it returns all tasks in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example**: A JSON object based on the task search schema. All fields are optional filters.
  ```jsonc
  {
    "id":         1,                           // Optional: Positive integer representing the task ID (returns a single task if provided)
    "author_id":  2,                           // Optional: Positive integer representing the author member ID
    "project_id": 10,                          // Optional: Positive integer representing the project ID
    "title":      "Report",                    // Optional: String, minimum length 1 (partial match may be supported)
    "completed":  false                         // Optional: Boolean indicating completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks successfully retrieved, returned as a list. |
  | 400  | Bad Request   | Invalid input in search criteria. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User lacks permission, such as not having a household selected. |
  | 404  | Not Found     | Specified task ID not found (if ID filter is used). |

### 5. Add Assignee
- **Description**: This endpoint allows users to add a member as an assignee to an existing task. The member must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example**: A JSON object based on the assignee add schema.
  ```jsonc
  {
    "member_id": 3                             // Required: Positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee successfully added. |
  | 400  | Bad Request   | Invalid member ID or member is already an assignee. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove Assignee
- **Description**: This endpoint allows users to remove a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee successfully removed. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add List
- **Description**: This endpoint allows users to associate a list with an existing task. The list must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example**: A JSON object based on the list add schema.
  ```jsonc
  {
    "list_id": 4                               // Required: Positive integer representing the list ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to the task. |
  | 400  | Bad Request   | Invalid list ID or list is already associated with the task. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove List
- **Description**: This endpoint allows users to disassociate a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 401  | Unauthorized  | Authentication failed, user not logged in. |
  | 403  | Forbidden     | User is not the task's author or lacks permission. |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid, such as incorrect IDs or missing required fields. Troubleshooting: Verify that all provided IDs (e.g., project, member, list) belong to the user's household and meet the specified constraints.
- **401 Unauthorized**: Indicates authentication failure, often due to not being logged in. Troubleshooting: Ensure the user is authenticated and has a valid session; refer to the Security Guide for authentication steps.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the task's author. Troubleshooting: Confirm the user has the necessary role or ownership; only the task creator can modify or delete tasks.
- **404 Not Found**: Returned when a resource (e.g., task, member, or list) does not exist. Troubleshooting: Check that the ID is correct and the resource is part of the user's household.
- **General Advice**: Always include error details in the response for debugging. If errors persist, ensure the household is selected and review input data for accuracy.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific tasks, reducing the need for multiple requests.
- When updating tasks, only include changed fields in the request body to minimize data transfer and avoid unintended overwrites.
- Leverage optional fields like due dates and categories to better organize tasks, improving household collaboration.
- For managing assignees or lists, use the dedicated add/remove endpoints for granular control rather than updating the entire task.
- Test endpoints with valid and invalid data to understand constraints, such as ensuring IDs are positive integers and strings meet minimum length requirements.