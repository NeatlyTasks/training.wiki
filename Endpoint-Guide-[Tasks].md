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
This section summarizes changes to the Tasks API based on the last three commits that modified the API or schema files. Changes are presented in reverse chronological order, focusing on aspects that affect API usage.

- **July 11, 2025**
  - Updated documentation for the create task endpoint to improve clarity and readability.

No recent changes to the Tasks API in the last 3 commits beyond what is listed above.

## Overview
The Tasks endpoint enables users to manage tasks within their household, facilitating organization, assignment of responsibilities, and progress tracking. This feature supports collaborative workflows by allowing tasks to be created, updated, searched, and associated with projects, assignees, lists, and tags.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Tasks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create a Task
- **Description**: This endpoint allows users to create a new task within their household. The task can include details such as title, description, and associations with projects, assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "title":           "Finish report",          // Required: The title of the task (string, minimum length 1)
    "project_id":      123,                      // Optional: The ID of the project (positive integer)
    "description":     "Complete the annual report", // Optional: Description of the task (string, minimum length 1)
    "due_datetime":    "2023-12-31T23:59:59",    // Optional: Due date and time (ISO 8601 format)
    "category":        "Work",                   // Optional: Category of the task (string)
    "recurrence":      5,                        // Optional: Recurrence value (positive integer)
    "duration":        "PT2H",                   // Optional: Duration of the task (ISO 8601 duration format)
    "recurrence_unit": "DAYS",                   // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS", "MONTHS"), default is "NONE"
    "complexity":      "MEDIUM",                 // Optional: Complexity level (e.g., "LOW", "MEDIUM", "HIGH"), default is "LOW"
    "assignees":       [1, 2],                   // Optional: List of member IDs to assign the task to (array of positive integers)
    "lists":           [3, 4],                   // Optional: List of list IDs to associate with the task (array of positive integers)
    "tags":            [5, 6]                    // Optional: List of tag IDs to associate with the task (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Task was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as an invalid project ID or assignees. |

### 2. Update a Task
- **Description**: This endpoint allows users to update an existing task's details, supporting partial updates where only provided fields are modified. Updates can include changing attributes or relationships like assignees, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /task/{task_id}
  ```
- **Request Body Example** (JSON format, using jsonc for comments; all fields are optional):
  ```jsonc
  {
    "title":           "Updated task title",     // Optional: The title of the task (string, minimum length 1)
    "description":     "Updated description",    // Optional: Description of the task (string, minimum length 1)
    "project_id":      456,                      // Optional: The ID of the project (positive integer)
    "category":        "Updated category",       // Optional: Category of the task (string)
    "recurrence":      10,                       // Optional: Recurrence value (positive integer)
    "due_datetime":    "2024-01-31T23:59:59",    // Optional: Due date and time (ISO 8601 format)
    "duration":        "PT3H",                   // Optional: Duration of the task (ISO 8601 duration format)
    "recurrence_unit": "WEEKS",                  // Optional: Unit for recurrence (e.g., "DAYS", "WEEKS", "MONTHS")
    "complexity":      "HIGH",                   // Optional: Complexity level (e.g., "LOW", "MEDIUM", "HIGH")
    "completed":       true,                     // Optional: Completion status of the task (boolean)
    "active":          false,                    // Optional: Active status of the task (boolean)
    "assignees":       [2, 3],                   // Optional: List of member IDs to set as assignees (array of positive integers; replaces existing assignees)
    "lists":           [4, 5],                   // Optional: List of list IDs to set as associated lists (array of positive integers; replaces existing lists)
    "tags":            [6, 7]                    // Optional: List of tag IDs to set as associated tags (array of positive integers; replaces existing tags)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Task was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as an invalid project ID or relationship IDs. |
  | 403  | Forbidden     | User is not authorized to update the task. |
  | 404  | Not Found     | Task does not exist or is not accessible in the user's household. |

### 3. Delete a Task
- **Description**: This endpoint allows users to delete an existing task from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}
  ```
- **Request Body**: No request body is needed, as the task ID is provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Task was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the task. |
  | 404  | Not Found     | Task does not exist or is not accessible in the user's household. |

### 4. Search for Tasks
- **Description**: This endpoint enables users to search for tasks within their household based on various filters. If an ID is specified, it returns a single task; otherwise, it returns all matching tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/search
  ```
- **Request Body Example** (JSON format, using jsonc for comments; all fields are optional):
  ```jsonc
  {
    "id":          123,                         // Optional: The ID of a specific task (positive integer)
    "author_id":   456,                          // Optional: The ID of the task author (positive integer)
    "project_id":  789,                          // Optional: The ID of the project (positive integer)
    "title":       "Report",                     // Optional: The title of the task (string, minimum length 1)
    "completed":   true                          // Optional: Completion status of the task (boolean)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Tasks matching the search criteria were successfully returned. |
  | 404  | Not Found     | Specified task ID was not found. |

### 5. Add an Assignee to a Task
- **Description**: This endpoint allows users to add a member as an assignee to an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/assignees
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "member_id": 123                            // Required: The ID of the member to add as an assignee (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Assignee was successfully added to the task. |
  | 400  | Bad Request   | Invalid member ID or the member is already an assignee. |
  | 403  | Forbidden     | User is not authorized to modify the task. |
  | 404  | Not Found     | Task does not exist or is not accessible in the user's household. |

### 6. Remove an Assignee from a Task
- **Description**: This endpoint allows users to remove a member from the assignees of an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/assignees/{member_id}
  ```
- **Request Body**: No request body is needed, as the task ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Assignee was successfully removed from the task. |
  | 400  | Bad Request   | Member is not an assignee of the task. |
  | 403  | Forbidden     | User is not authorized to modify the task. |
  | 404  | Not Found     | Task or member does not exist. |

### 7. Add a List to a Task
- **Description**: This endpoint allows users to associate a list with an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /task/{task_id}/lists
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "list_id": 123                             // Required: The ID of the list to add (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully added to the task. |
  | 400  | Bad Request   | Invalid list ID or the list is already associated with the task. |
  | 403  | Forbidden     | User is not authorized to modify the task. |
  | 404  | Not Found     | Task does not exist or is not accessible in the user's household. |

### 8. Remove a List from a Task
- **Description**: This endpoint allows users to disassociate a list from an existing task within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /task/{task_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as the task ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully removed from the task. |
  | 400  | Bad Request   | List is not associated with the task. |
  | 403  | Forbidden     | User is not authorized to modify the task. |
  | 404  | Not Found     | Task or list does not exist. |

## Error Handling
When using the Tasks API, users may encounter common HTTP errors. Here are some typical issues and troubleshooting steps:
- **400 Bad Request**: This occurs due to invalid input, such as incorrect IDs or data formats. Ensure all provided IDs exist within the household and that data adheres to schema constraints (e.g., positive integers for IDs, valid strings). Check the response detail for specific error messages and verify the request body.
- **403 Forbidden**: This indicates a lack of authorization, often because the user is not the task's author. Confirm that the authenticated user created the task or has the necessary permissions. Review household membership and task ownership.
- **404 Not Found**: This happens when a task, member, list, or other resource does not exist or is not accessible. Double-check IDs in the request and ensure they belong to the user's current household. Use the search endpoint to verify resource existence before operations.
- **General Troubleshooting**: Always include authentication headers as per the Security Guide. If errors persist, test with minimal requests to isolate issues, and ensure the household is selected in the session.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve tasks, reducing the need for multiple requests.
- When updating tasks, provide only the fields that need to change to minimize data transfer and avoid overwriting unintended attributes.
- Leverage optional fields in task creation for flexibility, such as setting due dates or assignees, to build comprehensive task management workflows.
- For relationship management (e.g., assignees or lists), use dedicated add/remove endpoints for granular control instead of updating the entire task.
- Validate all IDs and data types client-side before sending requests to prevent common 400 errors and improve user experience.