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
This section summarizes the key changes to the Tasks API based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on how they impact API usage.

- **September 5, 2025**:
  - Modified the create task endpoint to handle optional `project_id` and `assignees` fields more robustly, ensuring `project_id` is set to null if not provided and only validating `assignees` when included in the request. This improves error handling for incomplete inputs.
  
- **August 3, 2025**:
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., `/task/{task_id}/` instead of `/task/{task_id}`), which may require updates to client requests to avoid 404 errors.
  
- **July 11, 2025**:
  - Updated docstrings for endpoints to improve clarity in descriptions, with no changes to functionality or schemas.

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization of daily activities, assignments, and collaborations. It supports creating, updating, deleting, searching, and managing relationships for tasks, such as assignees and associated lists.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Tasks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Task
- **Description**: Creates a new task within the user's household. The task can include optional details like assignees, lists, tags, and project associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**: A JSON object based on the task creation schema. All possible attributes are shown with example values and comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "title":           "Finish report",       // Required: The title of the task, must be a non-empty string
    "project_id":      123,                   // Optional: ID of the project, must be a positive integer and belong to the household
    "description":     "Complete the annual report", // Optional: Description of the task, must be a non-empty string
    "due_datetime":    "2023-12-31T23:59:59", // Optional: Due date and time in ISO 8601 format
    "category":        "Work",                // Optional: Category of the task, must be a non-empty string
    "recurrence":      5,                     // Optional: Number of recurrence intervals, must be a positive integer
    "duration":        "PT2H",                // Optional: Estimated duration in ISO 8601 duration format (e.g., "PT1H" for 1 hour)
    "recurrence_unit": "DAILY",               // Optional: Unit for recurrence (e.g., "DAILY", "WEEKLY"), defaults to "NONE"
    "complexity":      "MEDIUM",              // Optional: Complexity level (e.g., "LOW", "MEDIUM", "HIGH"), defaults to "LOW"
    "assignees":       [1, 2],                // Optional: List of member IDs to assign the task to, each must be a positive integer
    "lists":           [3, 4],                // Optional: List of list IDs to associate with the task, each must be a positive integer
    "tags":            [5, 6]                 // Optional: List of tag IDs to associate with the task, each must be a positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task was successfully created |
  | 400  | Bad Request   | Invalid input data, such as invalid IDs |
  | 403  | Forbidden     | User not authorized to perform the action |
  | 404  | Not Found     | Resource not found, e.g., invalid project ID |

### 2. Update Task
- **Description**: Updates an existing task's details, supporting partial updates. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**: A JSON object based on the task update schema. All fields are optional, with example values and comments.
  ```jsonc
  {
    "title":           "Updated task title",  // Optional: The title of the task, must be a non-empty string
    "description":     "Updated description", // Optional: Description of the task, must be a non-empty string
    "project_id":      456,                   // Optional: ID of the project, must be a positive integer and belong to the household
    "category":        "Personal",            // Optional: Category of the task, must be a non-empty string
    "recurrence":      10,                    // Optional: Number of recurrence intervals, must be a positive integer
    "due_datetime":    "2024-01-01T00:00:00", // Optional: Due date and time in ISO 8601 format
    "duration":        "PT30M",               // Optional: Estimated duration in ISO 8601 duration format
    "recurrence_unit": "WEEKLY",              // Optional: Unit for recurrence
    "complexity":      "HIGH",                // Optional: Complexity level
    "completed":       true,                  // Optional: Indicates if the task is completed
    "active":          false,                 // Optional: Indicates if the task is active
    "assignees":       [2, 3],                // Optional: List of member IDs, replaces existing assignees
    "lists":           [4],                   // Optional: List of list IDs, replaces existing lists
    "tags":            [6, 7]                 // Optional: List of tag IDs, replaces existing tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated |
  | 400  | Bad Request   | Invalid input data, such as invalid IDs |
  | 403  | Forbidden     | User not authorized to update the task |
  | 404  | Not Found     | Task not found or not in the user's household |

### 3. Delete Task
- **Description**: Deletes an existing task from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task was successfully deleted |
  | 403  | Forbidden     | User not authorized to delete the task |
  | 404  | Not Found     | Task not found or not in the user's household |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on provided filters. Returns all tasks if no filters are specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional filters.
  ```jsonc
  {
    "id":         123,                // Optional: Specific task ID to retrieve a single task
    "author_id":  456,                // Optional: ID of the author, must be a positive integer
    "project_id": 789,                // Optional: ID of the project, must be a positive integer and belong to the household
    "title":      "Search term",      // Optional: Task title to match, must be a non-empty string
    "completed":  false               // Optional: Filter by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks matching the search criteria were returned |
  | 404  | Not Found     | No tasks found matching the criteria, especially if a specific ID is provided |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example**: A JSON object with the member ID to add.
  ```jsonc
  {
    "member_id": 123                   // Required: ID of the member to add as assignee, must be a positive integer and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added |
  | 400  | Bad Request   | Invalid member ID or member already assigned |
  | 403  | Forbidden     | User not authorized to add assignees |
  | 404  | Not Found     | Task not found or not in the user's household |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed |
  | 400  | Bad Request   | Member is not an assignee of the task |
  | 403  | Forbidden     | User not authorized to remove assignees |
  | 404  | Not Found     | Task or member not found |

### 7. Add List
- **Description**: Associates a list with an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example**: A JSON object with the list ID to add.
  ```jsonc
  {
    "list_id": 123                     // Required: ID of the list to associate, must be a positive integer and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully associated |
  | 400  | Bad Request   | Invalid list ID or list already associated |
  | 403  | Forbidden     | User not authorized to add lists |
  | 404  | Not Found     | Task not found or not in the user's household |

### 8. Remove List
- **Description**: Disassociates a list from an existing task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully disassociated |
  | 400  | Bad Request   | List is not associated with the task |
  | 403  | Forbidden     | User not authorized to remove lists |
  | 404  | Not Found     | Task or list not found |

## Error Handling
Common errors when using the Tasks API include authentication issues, invalid data, and authorization problems. Here are some examples with troubleshooting steps:
- **400 Bad Request**: Occurs when input data is invalid, such as non-existent IDs or incorrect formats. Ensure all IDs belong to the user's household and that required fields are provided. Check request body for correct data types and constraints.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the task author. Verify that the user is authenticated and has the correct role or ownership of the resource.
- **404 Not Found**: Triggered when a resource (e.g., task, member, or list) does not exist or is not accessible. Confirm that the IDs are correct and that the resource is part of the user's household.
- **General Authentication Errors**: If authentication fails, ensure the user is logged in and has selected a household. Refer to the Security Guide for proper authentication setup.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve tasks without fetching all data.
- When creating or updating tasks, validate IDs for assignees, lists, and tags beforehand to avoid common 400 errors.
- For tasks with recurring elements, specify recurrence units and intervals clearly to ensure accurate behavior.
- Leverage optional fields in update requests to make partial changes without affecting unrelated attributes.
- Always handle potential errors in client code, such as checking for 404 responses before proceeding with related operations.