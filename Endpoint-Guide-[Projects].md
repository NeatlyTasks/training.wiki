## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Project](#1-create-project)
  - [2. Update Project](#2-update-project)
  - [3. Delete Project](#3-delete-project)
  - [4. Search Projects](#4-search-projects)
  - [5. Add Participant to Project](#5-add-participant-to-project)
  - [6. Remove Participant from Project](#6-remove-participant-from-project)
  - [7. Add List to Project](#7-add-list-to-project)
  - [8. Remove List from Project](#8-remove-list-from-project)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Projects API based on the last three commits that modified relevant API and schema files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 08, 2025**:
  - Updated CORS origins and secure cookie settings to use environment-specific configurations. This may affect how cross-origin requests are handled, potentially requiring frontend adjustments for authentication.
- **August 03, 2025**:
  - **Breaking Change:** Added trailing slashes to all project endpoint paths (e.g., `/projects/{project_id}/`). Clients must update API calls to include the trailing slash to avoid 404 errors.
  - Minor updates to endpoint documentation for clarity, with no functional changes.
- **July 11, 2025**:
  - Minor documentation updates in API endpoints and schemas, including docstring refinements. No changes to functionality or schemas that affect API usage.

## Overview
The Projects endpoint allows users to manage projects within their household, facilitating collaboration on tasks, events, and shared resources. This feature helps organize group activities, track progress, and assign responsibilities efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with projects. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Project
- **Description**: Creates a new project within the user's current household. The project can include initial details like title, description, dates, and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example**: A JSON object with required and optional fields. The example below uses `jsonc` formatting for clarity, with comments aligned for readability.
  ```jsonc
  {
    "title":        "Team Collaboration Project", // Required: String, minimum length of 1 character
    "description":  "A project for team planning", // Optional: String, can be null
    "start_date":   "2025-09-01T00:00:00",         // Optional: ISO 8601 datetime string
    "end_date":     "2025-12-31T23:59:59",         // Optional: ISO 8601 datetime string
    "participants": [1, 2],                        // Optional: List of integers, representing member IDs
    "lists":        [101, 102],                    // Optional: List of integers, representing list IDs
    "tags":         [201, 202]                     // Optional: List of integers, representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project successfully created. |
  | 400  | Bad Request   | Invalid input, such as non-existent IDs for participants, lists, or tags. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have a household selected. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 2. Update Project
- **Description**: Updates an existing project's details. Only the provided fields are modified, supporting partial updates. Only the project author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request Body Example**: A JSON object with optional fields for partial updates.
  ```jsonc
  {
    "title":        "Updated Project Title",       // Optional: String, minimum length of 1 character
    "description":  "Revised description",         // Optional: String, can be null
    "start_date":   "2025-09-15T00:00:00",         // Optional: ISO 8601 datetime string
    "end_date":     "2026-01-31T23:59:59",         // Optional: ISO 8601 datetime string
    "active":       true,                          // Optional: Boolean, indicates project status
    "participants": [1, 3],                        // Optional: List of integers, representing member IDs
    "lists":        [101],                         // Optional: List of integers, representing list IDs
    "tags":         [201]                          // Optional: List of integers, representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project successfully updated. |
  | 400  | Bad Request   | Invalid input, such as non-existent IDs. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User is not the project author or lacks household access. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 3. Delete Project
- **Description**: Permanently deletes a project. Only the project author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project successfully deleted. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User is not the project author or lacks household access. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 4. Search Projects
- **Description**: Searches for projects within the user's household based on provided criteria. If no filters are given, all projects in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search
  ```
- **Request Body Example**: A JSON object with optional search filters.
  ```jsonc
  {
    "id":             123,                         // Optional: Integer, exact project ID
    "title":          "Search Term",               // Optional: String, exact match for title
    "description":    "Keyword description",       // Optional: String, exact match for description
    "start_date":     "2025-01-01T00:00:00",       // Optional: ISO 8601 datetime, filters projects starting on or after this date
    "end_date":       "2025-12-31T23:59:59",       // Optional: ISO 8601 datetime, filters projects ending on or before this date
    "active":         true,                        // Optional: Boolean, filters by active status
    "author_id":      456,                         // Optional: Integer, filters by author ID
    "participant_id": 789,                         // Optional: Integer, filters by participant ID
    "list_id":        101,                         // Optional: Integer, filters by associated list ID
    "tag_id":         201                          // Optional: Integer, filters by associated tag ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid search parameters. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have a household selected. |
  | 404  | Not Found     | Specific project ID not found (if provided). |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 5. Add Participant to Project
- **Description**: Adds a member as a participant to an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants
  ```
- **Request Body Example**: A JSON object specifying the member ID to add.
  ```jsonc
  {
    "member_id": 123                           // Required: Integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant successfully added. |
  | 400  | Bad Request   | Member is already a participant or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User lacks household access. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 6. Remove Participant from Project
- **Description**: Removes a participant from a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant successfully removed. |
  | 400  | Bad Request   | Member is not a participant or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User lacks household access. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 7. Add List to Project
- **Description**: Associates an existing list with a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists
  ```
- **Request Body Example**: A JSON object specifying the list ID to add.
  ```jsonc
  {
    "list_id": 101                            // Required: Integer, ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to project. |
  | 400  | Bad Request   | List is already associated or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User lacks household access. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 8. Remove List from Project
- **Description**: Disassociates a list from a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from project. |
  | 400  | Bad Request   | List is not associated or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User lacks household access. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

## Error Handling
When using the Projects endpoints, common errors may occur. Here are some typical issues and troubleshooting steps:
- **400 Bad Request**: This often results from invalid input, such as non-existent IDs for participants, lists, or tags. Ensure all IDs are correct and exist in the system by first querying relevant endpoints (e.g., search for members or lists).
- **401 Unauthorized**: Indicates authentication failure. Verify that the user is logged in and the access token is valid. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication setup.
- **403 Forbidden**: Occurs if the user lacks permission, such as not being the project author or not having a household selected. Confirm the user's role and household context before making requests.
- **404 Not Found**: Happens when the specified project, member, list, or tag does not exist. Use search endpoints to verify entity existence prior to operations.
- **General Troubleshooting**: For persistent errors, inspect request payloads for formatting issues (e.g., correct date formats) and ensure the API path includes any required trailing slashes due to recent changes.

## Tips and Tricks
- Use the search endpoint efficiently by providing specific filters to reduce data transfer and improve performance.
- When creating or updating projects, validate associated IDs (e.g., participants, lists) beforehand using their respective search endpoints to avoid 400 errors.
- For bulk operations, consider using the create or update endpoints with multiple associations in a single request to minimize API calls.
- Always handle partial updates carefully by only including fields that need changing in the request body.
- Monitor for breaking changes in the Recent Changes section to keep API integrations up-to-date.