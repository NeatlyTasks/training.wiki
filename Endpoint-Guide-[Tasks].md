## Table of Contents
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

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization of daily activities, assignment of responsibilities, and progress tracking. This helps improve productivity and collaboration by providing structured ways to create, update, search, and delete tasks, along with managing relationships like assignees and lists.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Task
- **Description**: This endpoint allows users to create a new task associated with a project in their household. The task can include optional details such as assignees, lists, tags, and scheduling information.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":           "Finish report",          // Required: string, minimum length 1
    "recurrence_unit": "NONE",                   // Optional: string enum (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "complexity":      "LOW",                    // Optional: string enum (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "assignees":       [1, 2],                   // Optional: array of positive integers representing member IDs
    "lists":           [101, 102],               // Optional: array of positive integers representing list IDs
    "tags":            [201, 202],               // Optional: array of positive integers representing tag IDs
    "project_id":      123,                      // Optional: positive integer representing the project ID
    "description":     "Complete the annual report", // Optional: string, minimum length 1
    "due_datetime":    "2023-12-31T23:59:59",    // Optional: ISO 8601 datetime string
    "category":        "Work",                   // Optional: string, minimum length 1
    "recurrence":      5,                        // Optional: positive integer representing recurrence count
    "duration":        "PT2H"                    // Optional: ISO 8601 duration string (e.g., "PT2H" for 2 hours)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Task was successfully created. |
  | 400  | Bad Request  | Invalid input data, such as an invalid project ID or assignee IDs. |

### 2. Update Task
- **Description**: This endpoint allows users to update an existing task's details, supporting partial updates where only provided fields are modified. It can change attributes like title, description, or relationships such as assignees and lists.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":           "Updated report task",    // Optional: string, minimum length 1
    "description":     "Revised description",     // Optional: string, minimum length 1
    "project_id":      124,                      // Optional: positive integer representing the project ID
    "category":        "Urgent Work",            // Optional: string, minimum length 1
    "recurrence":      10,                       // Optional: positive integer representing recurrence count
    "due_datetime":    "2024-01-15T23:59:59",    // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                   // Optional: ISO 8601 duration string
    "recurrence_unit": "WEEKLY",                 // Optional: string enum (e.g., "NONE", "DAILY", "WEEKLY")
    "complexity":      "MEDIUM",                 // Optional: string enum (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: boolean indicating task completion status
    "active":          false,                    // Optional: boolean indicating if the task is active
    "assignees":       [3],                      // Optional: array of positive integers representing member IDs
    "lists":           [103],                    // Optional: array of positive integers representing list IDs
    "tags":            [203]                     // Optional: array of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | Task was successfully updated. |
  | 400  | Bad Request  | Invalid input data, such as an invalid project ID or relationship IDs. |
  | 403  | Forbidden    | User is not authorized to update the task (e.g., not the author). |
  | 404  | Not Found    | Task does not exist or is not in the user's household. |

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
  |------|--------------|-------------|
  | 204  | No Content   | Task was successfully deleted. |
  | 403  | Forbidden    | User is not authorized to delete the task (e.g., not the author). |
  | 404  | Not Found    | Task does not exist or is not in the user's household. |

### 4. Search Tasks
- **Description**: This endpoint allows users to search for tasks within their household based on optional filters. If an ID is provided, it returns a single task; otherwise, it returns all matching tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":         123,                           // Optional: positive integer representing the task ID
    "author_id":  456,                           // Optional: positive integer representing the author member ID
    "project_id": 124,                           // Optional: positive integer representing the project ID
    "title":      "Report",                      // Optional: string, minimum length 1, for title matching
    "completed":  false                          // Optional: boolean indicating completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | Tasks matching the search criteria were successfully returned. |
  | 404  | Not Found    | Specified task ID was not found in the household. |

### 5. Add Assignee
- **Description**: This endpoint allows users to add a member as an assignee to an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example**:
  ```jsonc
  {
    "member_id": 789                            // Required: positive integer representing the member ID to add as assignee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Assignee was successfully added to the task. |
  | 400  | Bad Request  | Invalid member ID or the member is already an assignee. |
  | 403  | Forbidden    | User is not authorized to add assignees (e.g., not the task author). |
  | 404  | Not Found    | Task does not exist or is not in the user's household. |

### 6. Remove Assignee
- **Description**: This endpoint allows users to remove a member from the assignees of an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Assignee was successfully removed from the task. |
  | 400  | Bad Request  | Member is not an assignee of the task. |
  | 403  | Forbidden    | User is not authorized to remove assignees (e.g., not the task author). |
  | 404  | Not Found    | Task or member does not exist. |

### 7. Add List
- **Description**: This endpoint allows users to associate a list with an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example**:
  ```jsonc
  {
    "list_id": 101                              // Required: positive integer representing the list ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | List was successfully added to the task. |
  | 400  | Bad Request  | Invalid list ID or the list is already associated with the task. |
  | 403  | Forbidden    | User is not authorized to add lists (e.g., not the task author). |
  | 404  | Not Found    | Task does not exist or is not in the user's household. |

### 8. Remove List
- **Description**: This endpoint allows users to disassociate a list from an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | List was successfully removed from the task. |
  | 400  | Bad Request  | List is not associated with the task. |
  | 403  | Forbidden    | User is not authorized to remove lists (e.g., not the task author). |
  | 404  | Not Found    | Task or list does not exist. |

## Error Handling
Common errors when using the Tasks endpoints include authentication failures, invalid input, and resource not found issues. For example:
- **400 Bad Request**: Occurs when input data is invalid, such as providing an incorrect ID format or referencing non-existent resources. Troubleshooting steps include verifying that all IDs (e.g., project_id, member_id) belong to the user's household and that required fields meet constraints like minimum length.
- **403 Forbidden**: Happens when the user lacks permission, typically if they are not the task author. Ensure the user is authenticated and has the correct role or ownership.
- **404 Not Found**: Raised when a specified resource (e.g., task, member) does not exist in the household. Check that the IDs are correct and the resource is part of the current household.
Always review the response details for specific error messages, and ensure household selection is active before making requests.

## Tips and Tricks
- Use the search endpoint effectively by combining filters (e.g., title and completed status) to narrow down results and avoid retrieving unnecessary data.
- When creating or updating tasks, provide only the necessary fields to keep requests concise, as the API supports optional parameters.
- For managing relationships like assignees and lists, use the dedicated add/remove endpoints to avoid overwriting existing associations when updating a task.
- Validate IDs and data types in your client application before sending requests to reduce error rates.
- If frequently updating tasks, consider batching operations or using the search endpoint to fetch current data first for accuracy.