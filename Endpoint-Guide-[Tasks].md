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

- **September 9, 2025**:
  - Added field validation to convert empty strings to null in description and category fields for task creation and update schemas, improving data handling.
  - **Breaking Change:** Updated schemas to forbid extra fields in requests, requiring frontend updates to ensure only defined fields are sent.
  - Added optional model configurations to enforce strict schema adherence, potentially affecting how partial updates are handled.

- **September 5, 2025**:
  - Modified the create task endpoint to handle project ID as optional and validate assignees only if provided, reducing unnecessary errors for incomplete requests.
  - Improved validation logic for optional fields, making the API more robust for users submitting partial data.

- **August 24, 2025**:
  - Corrected documentation in the task model for relationship definitions; no direct impact on API behavior or responses.

## Overview
The Tasks endpoint enables users to manage tasks within their households, facilitating organization, assignment, and tracking of activities. It supports creating, updating, deleting, and searching tasks, with features for associating tasks with projects, members, lists, and tags. This helps users coordinate responsibilities efficiently and improve productivity.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Tasks API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Task
- **Description**: Creates a new task within the user's household, automatically setting the author and household based on the authenticated user. Supports optional associations with projects, assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example**: The request body must conform to the TaskCreate schema. Below is an example with all possible attributes, including required and optional fields with constraints.
  ```jsonc
  {
    "title":           "Buy groceries",          // Required: The title of the task, must be a non-empty string
    "project_id":      123,                      // Optional: ID of the project, must be a positive integer and belong to the household
    "description":     "Purchase milk and eggs",  // Optional: Description of the task, can be null or a non-empty string
    "due_datetime":    "2025-10-01T12:00:00",    // Optional: Due date and time in ISO 8601 format
    "category":        "Shopping",               // Optional: Category of the task, can be null or a non-empty string
    "recurrence":      7,                        // Optional: Number of recurrence intervals, must be a positive integer
    "duration":        "PT2H",                   // Optional: Estimated duration in ISO 8601 duration format (e.g., "PT2H" for 2 hours)
    "recurrence_unit": "DAYS",                   // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS"), defaults to "NONE"
    "complexity":      "MEDIUM",                 // Optional: Complexity level (e.g., "LOW", "MEDIUM", "HIGH"), defaults to "LOW"
    "assignees":       [1, 2],                   // Optional: List of member IDs to assign, must be positive integers and belong to the household
    "lists":           [101, 102],               // Optional: List of list IDs to associate, must be positive integers and belong to the household
    "tags":            [201, 202]                // Optional: List of tag IDs to associate, must be positive integers and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task was successfully created. |
  | 400  | Bad Request   | Invalid input, such as incorrect IDs or missing required fields. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found, e.g., invalid project ID. |

### 2. Update Task
- **Description**: Updates an existing task, allowing partial changes to fields and relationships. Only the task author can make updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example**: The request body uses the TaskUpdate schema, with all fields optional for partial updates. Example includes possible attributes with constraints.
  ```jsonc
  {
    "title":           "Updated task title",     // Optional: The title of the task, must be a non-empty string if provided
    "description":     "Updated description",    // Optional: Description of the task, can be null or a non-empty string
    "project_id":      123,                      // Optional: ID of the project, must be a positive integer and belong to the household
    "category":        "Updated category",       // Optional: Category of the task, can be null or a non-empty string
    "recurrence":      14,                       // Optional: Number of recurrence intervals, must be a positive integer
    "due_datetime":    "2025-10-15T12:00:00",    // Optional: Due date and time in ISO 8601 format
    "duration":        "PT3H",                   // Optional: Estimated duration in ISO 8601 duration format
    "recurrence_unit": "WEEKS",                  // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS")
    "complexity":      "HIGH",                   // Optional: Complexity level (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Boolean indicating if the task is completed
    "active":          false,                    // Optional: Boolean indicating if the task is active
    "assignees":       [1, 3],                   // Optional: List of member IDs, must be positive integers and belong to the household
    "lists":           [101],                    // Optional: List of list IDs, must be positive integers and belong to the household
    "tags":            [201]                     // Optional: List of tag IDs, must be positive integers and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as incorrect IDs. |
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 3. Delete Task
- **Description**: Deletes an existing task. Only the task author can perform this action.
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
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 4. Search Tasks
- **Description**: Searches for tasks within the user's household based on provided filters. If an ID is specified, returns a single task; otherwise, returns all matching tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example**: The request body uses the TaskSearch schema, with all fields optional. Example includes possible filters with constraints.
  ```jsonc
  {
    "id":         123,                   // Optional: Specific task ID, must be a positive integer
    "author_id":  1,                     // Optional: ID of the author, must be a positive integer
    "project_id": 456,                   // Optional: ID of the project, must be a positive integer
    "title":      "Groceries",           // Optional: Task title filter, must be a non-empty string
    "completed":  false                   // Optional: Boolean filter for completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks matching the search criteria were returned. |
  | 400  | Bad Request   | Invalid input in search criteria. |
  | 404  | Not Found     | No tasks found matching the criteria, especially if a specific ID is provided. |

### 5. Add Assignee
- **Description**: Adds a member as an assignee to an existing task. Only the task author can perform this action, and the member must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example**: The request body uses the AssigneeAdd schema, requiring the member ID.
  ```jsonc
  {
    "member_id": 1  // Required: ID of the member to add, must be a positive integer and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added. |
  | 400  | Bad Request   | Invalid member ID or member is already an assignee. |
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 6. Remove Assignee
- **Description**: Removes a member from the assignees of an existing task. Only the task author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add List
- **Description**: Associates a list with an existing task. Only the task author can perform this action, and the list must belong to the same household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example**: The request body uses the ListAdd schema, requiring the list ID.
  ```jsonc
  {
    "list_id": 101  // Required: ID of the list to add, must be a positive integer and belong to the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully associated with the task. |
  | 400  | Bad Request   | Invalid list ID or list is already associated. |
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task does not exist or is not in the user's household. |

### 8. Remove List
- **Description**: Disassociates a list from an existing task. Only the task author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully disassociated from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not the task author or not authorized. |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
When using the Tasks API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical errors and troubleshooting steps:

- **400 Bad Request**: Often results from invalid data, such as non-existent IDs or missing required fields. Ensure all provided IDs (e.g., project_id, member_id) belong to the user's household and that required fields like task title are included. Check request bodies for correct formatting and constraints.
- **403 Forbidden**: Indicates the user lacks permission, typically because they are not the task author. Verify that the authenticated user is the creator of the task for update, delete, or relationship modification endpoints.
- **404 Not Found**: Occurs when a resource (e.g., task, member, or list) does not exist or is not accessible in the user's household. Confirm that the task ID or related IDs are correct and that the user has an active household selected.
- **General Troubleshooting**: Always include authentication headers and ensure the household context is set. For repeated errors, review API responses for detailed error messages and adjust requests accordingly. If issues persist, refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication verification.

## Tips and Tricks
To effectively use the Tasks API, consider the following best practices:

- Use the search endpoint with filters to efficiently retrieve specific tasks, reducing the need for multiple calls.
- When creating or updating tasks, leverage optional fields like assignees and tags to build comprehensive task structures, but validate IDs beforehand to avoid 400 errors.
- For tasks involving relationships (e.g., adding assignees), handle operations sequentially if needed, ensuring the task exists before modifying associations.
- Monitor response codes closely; a 201 or 204 status confirms successful creation or deletion, while errors provide clues for debugging.
- Batch updates where possible by using the update endpoint with partial data, but be cautious with relationship fields as they overwrite existing associations.