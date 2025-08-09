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
This section summarizes the most recent changes to the Tasks API and related schemas based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 03, 2025**:
  - Added trailing slashes to endpoint paths for update, delete, add assignee, and remove assignee operations. **Breaking Change:** Clients must update their API requests to include the trailing slash (e.g., PUT /task/{task_id}/) to avoid 404 errors.
- **July 11, 2025** (commit c260b70):
  - Updated documentation in the create task endpoint; no changes to functionality or schema.
- **July 11, 2025** (commit d22a100):
  - Minor update to documentation in the create task endpoint; no impact on API behavior or user experience.

## Overview
The Tasks endpoint enables users to manage tasks within their households, facilitating organization of daily activities, assignment of responsibilities, and tracking of progress. This includes creating, updating, deleting, and searching tasks with optional associations like assignees, lists, and tags.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Tasks API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Task
- **Description**: Creates a new task within the user's household, associating it with a project and optionally including assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**: The request body must conform to the TaskCreate schema. All attributes are provided with example values and comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "title":           "Finish report",          // Required: String, minimum length 1
    "project_id":      123,                      // Optional: Positive integer, ID of the project
    "description":     "Complete the annual report", // Optional: String, minimum length 1
    "due_datetime":    "2023-12-31T23:59:59Z",   // Optional: ISO 8601 datetime string
    "category":        "Work",                   // Optional: String
    "recurrence":      5,                        // Optional: Positive integer, number of recurrence intervals
    "duration":        "PT2H",                   // Optional: ISO 8601 duration string (e.g., ISO 8601 format)
    "recurrence_unit": "DAYS",                   // Optional: Enum value (e.g., "NONE", "DAYS", "WEEKS"), default is "NONE"
    "complexity":      "MEDIUM",                 // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "assignees":       [1, 2],                   // Optional: List of positive integers, member IDs
    "lists":           [3, 4],                   // Optional: List of positive integers, list IDs
    "tags":            [5, 6]                    // Optional: List of positive integers, tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Task successfully created. |
  | 400  | Bad Request       | Invalid input, such as an invalid project ID or assignee ID. |
  | 403  | Forbidden         | User not authorized to perform the action. |
  | 404  | Not Found         | Resource not found, e.g., project does not exist in household. |

### 2. Update Task
- **Description**: Updates an existing task's details, supporting partial updates for fields like title, description, or associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}/
  ```
- **Request Body Example**: The request body conforms to the TaskUpdate schema. All fields are optional, allowing partial updates. Attributes include example values and comments.
  ```jsonc
  {
    "title":           "Updated task title",     // Optional: String, minimum length 1
    "description":     "Updated description",    // Optional: String, minimum length 1
    "project_id":      456,                      // Optional: Positive integer, ID of the project
    "category":        "Updated category",       // Optional: String
    "recurrence":      10,                       // Optional: Positive integer, number of recurrence intervals
    "due_datetime":    "2024-01-31T23:59:59Z",   // Optional: ISO 8601 datetime string
    "duration":        "PT3H",                   // Optional: ISO 8601 duration string
    "recurrence_unit": "WEEKS",                  // Optional: Enum value (e.g., "NONE", "DAYS", "WEEKS")
    "complexity":      "HIGH",                   // Optional: Enum value (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean, indicates task completion status
    "active":          false,                    // Optional: Boolean, indicates if task is active
    "assignees":       [2, 3],                   // Optional: List of positive integers, member IDs (replaces existing assignees)
    "lists":           [4, 5],                   // Optional: List of positive integers, list IDs (replaces existing lists)
    "tags":            [6, 7]                    // Optional: List of positive integers, tag IDs (replaces existing tags)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Task successfully updated. |
  | 400  | Bad Request       | Invalid input, such as an invalid project ID or member ID. |
  | 403  | Forbidden         | User not authorized to update the task (must be the author). |
  | 404  | Not Found         | Task does not exist or is not in the user's household. |

### 3. Delete Task
- **Description**: Deletes an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Task successfully deleted. |
  | 403  | Forbidden         | User not authorized to delete the task (must be the author). |
  | 404  | Not Found         | Task does not exist or is not in the user's household. |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on provided filters, returning a list of matching tasks or a single task if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search/
  ```
- **Request Body Example**: The request body conforms to the TaskSearch schema. All fields are optional filters.
  ```jsonc
  {
    "id":         123,                   // Optional: Positive integer, specific task ID
    "author_id":  456,                   // Optional: Positive integer, ID of the author
    "project_id": 789,                   // Optional: Positive integer, ID of the project
    "title":      "Report",              // Optional: String, minimum length 1, for title matching
    "completed":  false                   // Optional: Boolean, filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of tasks matching the search criteria returned. |
  | 400  | Bad Request       | Invalid input in the search criteria. |
  | 404  | Not Found         | Specified task ID not found. |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees/
  ```
- **Request Body Example**: The request body conforms to the AssigneeAdd schema.
  ```jsonc
  {
    "member_id": 123                      // Required: Positive integer, ID of the member to add as assignee
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Assignee successfully added. |
  | 400  | Bad Request       | Invalid member ID or member is already an assignee. |
  | 403  | Forbidden         | User not authorized to add assignees (must be the task author). |
  | 404  | Not Found         | Task does not exist or is not in the user's household. |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}/
  ```
- **Request Body**: No request body is needed, as member ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Assignee successfully removed. |
  | 400  | Bad Request       | Member is not an assignee of the task. |
  | 403  | Forbidden         | User not authorized to remove assignees (must be the task author). |
  | 404  | Not Found         | Task or member does not exist. |

### 7. Add List
- **Description**: Associates a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists/
  ```
- **Request Body Example**: The request body conforms to the ListAdd schema.
  ```jsonc
  {
    "list_id": 123                       // Required: Positive integer, ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | List successfully added to task. |
  | 400  | Bad Request       | Invalid list ID or list is already associated with the task. |
  | 403  | Forbidden         | User not authorized to add lists (must be the task author). |
  | 404  | Not Found         | Task does not exist or is not in the user's household. |

### 8. Remove List
- **Description**: Disassociates a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}/
  ```
- **Request Body**: No request body is needed, as list ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | List successfully removed from task. |
  | 400  | Bad Request       | List is not associated with the task. |
  | 403  | Forbidden         | User not authorized to remove lists (must be the task author). |
  | 404  | Not Found         | Task or list does not exist. |

## Error Handling
Common errors when using the Tasks API include:
- **400 Bad Request**: Occurs when input data is invalid, such as incorrect ID formats or missing required fields. Troubleshooting: Verify that all IDs are positive integers and match existing resources in the household. Check the request body for constraints like minimum string lengths.
- **403 Forbidden**: Happens when the user lacks permission, typically if they are not the task author. Troubleshooting: Ensure the user is authenticated and has the correct household selected; only authors can modify or delete tasks.
- **404 Not Found**: Raised when a resource like a task, member, or list does not exist. Troubleshooting: Confirm that the task ID or related IDs are correct and belong to the user's household by using the search endpoint first.
- **General Network Errors**: If API calls fail due to connectivity issues, check the security guide for authentication setup and ensure the endpoint paths include any required trailing slashes based on recent changes.

## Tips and Tricks
- Use the search endpoint to efficiently filter tasks by criteria like title or completion status, reducing the need for multiple API calls.
- When creating or updating tasks, provide complete and valid IDs for assignees, lists, and tags to avoid common 400 errors; validate IDs against household members and resources beforehand.
- For partial updates, only include changed fields in the request body to minimize data transfer and potential errors.
- Handle potential breaking changes, such as path modifications, by testing API calls in a development environment before deploying updates.
- Leverage optional fields like recurrence and complexity to enhance task management, but ensure they align with your application's logic for better user experience.