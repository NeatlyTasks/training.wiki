## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Project](#1-create-a-project)
  - [2. Update a Project](#2-update-a-project)
  - [3. Delete a Project](#3-delete-a-project)
  - [4. Search for Projects](#4-search-for-projects)
  - [5. Add Participant to Project](#5-add-participant-to-project)
  - [6. Remove Participant from Project](#6-remove-participant-from-project)
  - [7. Add List to Project](#7-add-list-to-project)
  - [8. Remove List from Project](#8-remove-list-from-project)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Projects` API in the last 3 commits.

## Overview
The Projects endpoint enables users to manage projects within their household, facilitating organization of tasks, events, and collaborations. This includes creating, updating, deleting, and searching for projects to support efficient project management.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with projects. Each endpoint is designed for specific operations, and all require proper authentication.

### 1. Create a Project
- **Description**: This endpoint allows users to create a new project within their household. It supports specifying initial details and associations like participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /
  ```
- **Request Body Example**: A JSON payload is required. The example below shows all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "title":        "New Project Title",      // Required; string with at least 1 character
    "description":  "Project description",    // Optional; string, can be omitted
    "start_date":   "2023-10-01T00:00:00",    // Optional; datetime string in ISO 8601 format
    "end_date":     "2023-12-31T23:59:59",    // Optional; datetime string in ISO 8601 format
    "participants": [1, 2],                   // Optional; list of positive integers (member IDs)
    "lists":        [101, 102],               // Optional; list of positive integers (list IDs)
    "tags":         [201, 202]                // Optional; list of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project successfully created. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent IDs for participants, lists, or tags. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found, though less common for creation. |

### 2. Update a Project
- **Description**: This endpoint enables users to update an existing project's details. Only the provided fields are modified, allowing for partial updates, including changes to participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /{project_id}
  ```
- **Request Body Example**: A JSON payload is required. All fields are optional, allowing partial updates. The example includes all possible attributes with comments.
  ```jsonc
  {
    "title":        "Updated Title",          // Optional; string with at least 1 character if provided
    "description":  "Updated description",    // Optional; string, can be omitted
    "start_date":   "2023-11-01T00:00:00",    // Optional; datetime string in ISO 8601 format
    "end_date":     "2024-01-31T23:59:59",    // Optional; datetime string in ISO 8601 format
    "active":       true,                     // Optional; boolean indicating project status
    "participants": [3, 4],                   // Optional; list of positive integers (member IDs)
    "lists":        [103, 104],               // Optional; list of positive integers (list IDs)
    "tags":         [203, 204]                // Optional; list of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project successfully updated. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent IDs. |
  | 403  | Forbidden     | User is not the project's author or not authorized. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 3. Delete a Project
- **Description**: This endpoint allows users to permanently delete a project from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{project_id}
  ```
- **Request Body Example**: No request body is needed, as all data is provided via the path parameter.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project successfully deleted. |
  | 403  | Forbidden     | User is not the project's author or not authorized. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 4. Search for Projects
- **Description**: This endpoint allows users to search for projects within their household based on various criteria. If an ID is specified, it returns a single project; otherwise, it returns matching projects or all projects if no filters are provided.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /search/
  ```
- **Request Body Example**: A JSON payload is required. All fields are optional. The example shows all possible attributes with comments.
  ```jsonc
  {
    "id":             123,                    // Optional; positive integer for specific project ID
    "title":          "Search Title",         // Optional; string with at least 1 character for title match
    "description":    "Search description",   // Optional; string for description match
    "start_date":     "2023-10-01T00:00:00",  // Optional; datetime string; filters projects starting on or after this date
    "end_date":       "2023-12-31T23:59:59",  // Optional; datetime string; filters projects ending on or before this date
    "active":         true,                   // Optional; boolean for active status
    "author_id":      456,                    // Optional; positive integer for author ID
    "participant_id": 789,                    // Optional; positive integer for participant ID
    "list_id":        101,                    // Optional; positive integer for list ID
    "tag_id":         201                     // Optional; positive integer for tag ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | Specific project ID provided but not found. |

### 5. Add Participant to Project
- **Description**: This endpoint allows users to add a member as a participant to an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{project_id}/participants/
  ```
- **Request Body Example**: A JSON payload is required. The example includes the only attribute with comments.
  ```jsonc
  {
    "member_id": 123                         // Required; positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant successfully added to the project. |
  | 400  | Bad Request   | Member is already a participant or invalid data. |
  | 404  | Not Found     | Project or member does not exist. |

### 6. Remove Participant from Project
- **Description**: This endpoint allows users to remove a participant from an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{project_id}/participants/{participant_id}
  ```
- **Request Body Example**: No request body is needed, as all data is provided via path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant successfully removed from the project. |
  | 400  | Bad Request   | Member is not a participant or invalid data. |
  | 404  | Not Found     | Project or member does not exist. |

### 7. Add List to Project
- **Description**: This endpoint allows users to associate an existing list with a project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{project_id}/lists/
  ```
- **Request Body Example**: A JSON payload is required. The example includes the only attribute with comments.
  ```jsonc
  {
    "list_id": 101                           // Required; positive integer representing the list ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to the project. |
  | 400  | Bad Request   | List is already associated or invalid data. |
  | 404  | Not Found     | Project or list does not exist. |

### 8. Remove List from Project
- **Description**: This endpoint allows users to disassociate a list from an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{project_id}/lists/{list_id}
  ```
- **Request Body Example**: No request body is needed, as all data is provided via path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from the project. |
  | 400  | Bad Request   | List is not associated or invalid data. |
  | 404  | Not Found     | Project or list does not exist. |

## Error Handling
Common errors when using the Projects endpoints include:
- **404 Not Found**: Occurs if the specified project, member, list, or tag does not exist or is not accessible within the user's household. Troubleshooting: Verify the IDs are correct and the user has selected the right household.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the project's author. Troubleshooting: Ensure the user is authenticated and authorized for the action, and check household membership.
- **400 Bad Request**: Arises from invalid input, like non-existent IDs or duplicate associations. Troubleshooting: Validate all provided IDs and data against the system's entities before sending requests, and review error details for specific issues.
- **General Authentication Errors**: If authentication fails, refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting steps related to login and household selection.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve projects without fetching all data.
- When creating or updating projects, provide only the necessary fields to minimize errors and improve performance.
- Ensure all IDs (e.g., for participants, lists, tags) are valid and exist in the system to avoid common 400 or 404 errors.
- For bulk operations, consider using the create or update endpoints with lists of IDs, but test with small datasets first.
- Regularly check response codes to handle failures gracefully in your application logic.