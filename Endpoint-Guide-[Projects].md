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
This section summarizes the key changes to the Projects API based on the last three commits that modified the relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 3, 2025**:
  - **Breaking Change:** Endpoint paths have been updated to include trailing slashes (e.g., `/projects/{project_id}/`). Clients must update their requests to use the new path format to avoid 404 errors.
- **July 11, 2025**:
  - No functional changes; minor updates to documentation for clarity.
- **July 11, 2025**:
  - No functional changes; minor updates to documentation for clarity.

## Overview
The Projects endpoint allows users to manage projects within their household, facilitating collaboration on tasks, events, and other shared activities. This feature helps organize group efforts, track progress, and associate related entities like participants, lists, and tags, making it easier to coordinate household projects.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with projects. All endpoints require proper authentication and are part of the `/projects` path prefix.

### 1. Create Project
- **Description**: Creates a new project within the user's current household. The project can include initial details such as title, description, dates, and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example** (JSON required for creating a project):
  ```jsonc
  {
    "title":        "Team Vacation",                  // Required: The title of the project (string, min length 1)
    "description":  "Planning our family trip",       // Optional: Description of the project (string)
    "start_date":   "2024-06-01T00:00:00",            // Optional: Start date in ISO 8601 format (datetime)
    "end_date":     "2024-06-15T00:00:00",            // Optional: End date in ISO 8601 format (datetime)
    "participants": [1, 2],                           // Optional: List of member IDs to associate as participants (array of integers)
    "lists":        [101, 102],                       // Optional: List of list IDs to associate with the project (array of integers)
    "tags":         [201, 202]                        // Optional: List of tag IDs to associate with the project (array of integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project successfully created. |
  | 400  | Bad Request   | Invalid input, such as non-existent IDs for participants, lists, or tags. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have a household selected. |

### 2. Update Project
- **Description**: Updates an existing project's details. Only the provided fields are modified, allowing for partial updates. Only the project author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request Body Example** (JSON optional; only include fields to update):
  ```jsonc
  {
    "title":        "Updated Vacation Plan",          // Optional: The title of the project (string, min length 1)
    "description":  "Revised trip details",           // Optional: Description of the project (string)
    "start_date":   "2024-06-05T00:00:00",            // Optional: Start date in ISO 8601 format (datetime)
    "end_date":     "2024-06-20T00:00:00",            // Optional: End date in ISO 8601 format (datetime)
    "active":       false,                            // Optional: Whether the project is active (boolean)
    "participants": [1, 3],                           // Optional: List of member IDs to update participants (array of integers)
    "lists":        [101],                            // Optional: List of list IDs to update associated lists (array of integers)
    "tags":         [201]                             // Optional: List of tag IDs to update associated tags (array of integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project successfully updated. |
  | 400  | Bad Request   | Invalid input, such as non-existent IDs for participants, lists, or tags. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User is not the project author or lacks permission. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 3. Delete Project
- **Description**: Permanently deletes a project. Only the project author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project successfully deleted. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User is not the project author or lacks permission. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 4. Search Projects
- **Description**: Searches for projects within the user's household based on provided criteria. If no filters are given, all projects in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search
  ```
- **Request Body Example** (JSON optional; include fields to filter by):
  ```jsonc
  {
    "id":             123,                            // Optional: Specific project ID to retrieve (integer)
    "title":          "Vacation",                     // Optional: Project title to match (string, min length 1)
    "description":    "Trip details",                 // Optional: Description to match (string)
    "start_date":     "2024-06-01T00:00:00",          // Optional: Start date filter (datetime, projects starting on or after this date)
    "end_date":       "2024-06-30T00:00:00",          // Optional: End date filter (datetime, projects ending on or before this date)
    "active":         true,                           // Optional: Filter by active status (boolean)
    "author_id":      1,                              // Optional: Filter by author ID (integer)
    "participant_id": 2,                              // Optional: Filter by participant ID (integer)
    "list_id":        101,                            // Optional: Filter by associated list ID (integer)
    "tag_id":         201                             // Optional: Filter by associated tag ID (integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid input in search criteria. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have a household selected. |
  | 404  | Not Found     | Specific project ID provided but not found. |

### 5. Add Participant to Project
- **Description**: Adds a member as a participant to an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants
  ```
- **Request Body Example** (JSON required to specify the member ID):
  ```jsonc
  {
    "member_id": 2                                   // Required: The ID of the member to add as a participant (integer, positive)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant successfully added to the project. |
  | 400  | Bad Request   | Member is already a participant or invalid input. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have permission or household not selected. |
  | 404  | Not Found     | Project or member does not exist. |

### 6. Remove Participant from Project
- **Description**: Removes a member from a project's participants within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}
  ```
- **Request Body**: No request body is needed, as participant ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant successfully removed from the project. |
  | 400  | Bad Request   | Member is not a participant in the project. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have permission or household not selected. |
  | 404  | Not Found     | Project or member does not exist. |

### 7. Add List to Project
- **Description**: Associates an existing list with a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists
  ```
- **Request Body Example** (JSON required to specify the list ID):
  ```jsonc
  {
    "list_id": 101                                  // Required: The ID of the list to associate with the project (integer, positive)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to the project. |
  | 400  | Bad Request   | List is already associated or invalid input. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have permission or household not selected. |
  | 404  | Not Found     | Project or list does not exist. |

### 8. Remove List from Project
- **Description**: Disassociates a list from a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as list ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from the project. |
  | 400  | Bad Request   | List is not associated with the project. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have permission or household not selected. |
  | 404  | Not Found     | Project or list does not exist. |

## Error Handling
Common errors when using the Projects endpoints include:
- **404 Not Found**: Occurs if the specified project, member, list, or tag does not exist or is not accessible within the user's household. Ensure all IDs are valid and belong to the correct household by verifying them through search endpoints or other queries.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the project author for updates or deletions. Confirm the user is authenticated and has the necessary role or ownership.
- **400 Bad Request**: Results from invalid input, like non-existent IDs or duplicate associations. Validate all request data against the schema and check for constraints before sending requests.
- **401 Unauthorized**: Indicates authentication issues, such as missing or expired tokens. Refer to the Security Guide for troubleshooting authentication.
For household-specific errors, ensure a household is selected in the user's session, as all operations are scoped to the current household.

## Tips and Tricks
- Use the search endpoint to efficiently filter projects by various criteria, such as date ranges or associated entities, to avoid retrieving unnecessary data.
- When creating or updating projects, provide only the required fields initially and use partial updates for incremental changes to minimize errors.
- Validate all IDs (e.g., for participants, lists, tags) against the relevant endpoints before use to prevent 400 errors.
- Leverage the household scoping to manage projects collaboratively; ensure users have selected the correct household context.
- For bulk operations, consider using the create or update endpoints with arrays for participants, lists, and tags to reduce the number of API calls.