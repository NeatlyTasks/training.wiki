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
Based on the last 3 commits that modified the Projects API and schema files, the following changes have been made. These summaries focus on user-facing impacts.

- **August 03, 2025**:
  - **Breaking Change:** Endpoint paths for update, delete, remove participant, and remove list operations now include trailing slashes (e.g., changed from `/projects/{project_id}` to `/projects/{project_id}/`). Update client requests to avoid errors.
  - Minor updates to documentation for better clarity; no functional changes.

- **July 11, 2025** (commit c260b70):
  - Minor updates to documentation in the create project endpoint; no changes to functionality or schemas.

- **July 11, 2025** (commit d22a100):
  - Minor updates to documentation in the create project endpoint; no changes to functionality or schemas.

## Overview
The Projects endpoint allows users to manage collaborative projects within their household, including creating, updating, searching, and associating related entities like participants, lists, and tags. This feature supports organizing tasks, events, and other activities, promoting better collaboration and productivity.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Project
- **Description**: This endpoint creates a new project in the user's current household. It supports specifying initial details and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example** (JSON format with all possible attributes):
  ```jsonc
  {
    "title":       "New Project",          // Required: String, minimum length 1
    "description": "Optional description", // Optional: String
    "start_date":  "2023-01-01T00:00:00",  // Optional: ISO 8601 datetime string
    "end_date":    "2023-12-31T23:59:59",  // Optional: ISO 8601 datetime string
    "participants": [1, 2],                // Optional: List of integers, representing member IDs
    "lists":       [3, 4],                 // Optional: List of integers, representing list IDs
    "tags":        [5, 6]                  // Optional: List of integers, representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Project was successfully created. |
  | 400  | Bad Request | Invalid input data, such as non-existent IDs for participants, lists, or tags. |

### 2. Update a Project
- **Description**: This endpoint updates an existing project. Only the provided fields are modified, allowing for partial updates. It can change details and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}/
  ```
- **Request Body Example** (JSON format with all possible attributes):
  ```jsonc
  {
    "title":        "Updated Title",       // Optional: String, minimum length 1
    "description":  "Updated description", // Optional: String
    "start_date":   "2023-01-01T00:00:00", // Optional: ISO 8601 datetime string
    "end_date":     "2023-12-31T23:59:59", // Optional: ISO 8601 datetime string
    "active":       true,                  // Optional: Boolean, indicates if the project is active
    "participants": [1, 2],                // Optional: List of integers, representing member IDs
    "lists":        [3, 4],                // Optional: List of integers, representing list IDs
    "tags":         [5, 6]                 // Optional: List of integers, representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Project was successfully updated. |
  | 400  | Bad Request | Invalid input data, such as non-existent IDs for participants, lists, or tags. |
  | 403  | Forbidden  | User is not authorized to update the project (e.g., not the author). |
  | 404  | Not Found  | Project does not exist or is not in the user's household. |

### 3. Delete a Project
- **Description**: This endpoint permanently deletes a project from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/
  ```
- **Request Body**: No request body is needed, as the project ID is provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Project was successfully deleted. |
  | 403  | Forbidden  | User is not authorized to delete the project (e.g., not the author). |
  | 404  | Not Found  | Project does not exist or is not in the user's household. |

### 4. Search for Projects
- **Description**: This endpoint searches for projects within the user's household based on provided criteria. If no filters are given, it returns all projects in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search/
  ```
- **Request Body Example** (JSON format with all possible attributes):
  ```jsonc
  {
    "id":             1,                   // Optional: Integer, specific project ID to retrieve
    "title":          "Project Title",     // Optional: String, exact match for title
    "description":    "Search description", // Optional: String, exact match for description
    "start_date":     "2023-01-01T00:00:00", // Optional: ISO 8601 datetime string, filters projects starting on or after this date
    "end_date":       "2023-12-31T23:59:59", // Optional: ISO 8601 datetime string, filters projects ending on or before this date
    "active":         true,                // Optional: Boolean, filters by active status
    "author_id":      1,                   // Optional: Integer, filters by author ID
    "participant_id": 2,                   // Optional: Integer, filters by participant ID
    "list_id":        3,                   // Optional: Integer, filters by associated list ID
    "tag_id":         4                    // Optional: Integer, filters by associated tag ID
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | List of projects matching the search criteria. |
  | 400  | Bad Request | Invalid input data in the search criteria. |
  | 404  | Not Found  | Specified project ID not found. |

### 5. Add Participant to Project
- **Description**: This endpoint adds a member as a participant to an existing project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants/
  ```
- **Request Body Example** (JSON format):
  ```jsonc
  {
    "member_id": 1 // Required: Integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Participant was successfully added. |
  | 400  | Bad Request | Member is already a participant or invalid member ID. |
  | 404  | Not Found  | Project or member does not exist. |

### 6. Remove Participant from Project
- **Description**: This endpoint removes a participant from a project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}/
  ```
- **Request Body**: No request body is needed, as the project ID and participant ID are provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Participant was successfully removed. |
  | 400  | Bad Request | Member is not a participant in the project. |
  | 404  | Not Found  | Project or member does not exist. |

### 7. Add List to Project
- **Description**: This endpoint associates an existing list with a project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists/
  ```
- **Request Body Example** (JSON format):
  ```jsonc
  {
    "list_id": 1 // Required: Integer, ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | List was successfully added to the project. |
  | 400  | Bad Request | List is already associated with the project or invalid list ID. |
  | 404  | Not Found  | Project or list does not exist. |

### 8. Remove List from Project
- **Description**: This endpoint disassociates a list from a project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}/
  ```
- **Request Body**: No request body is needed, as the project ID and list ID are provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | List was successfully removed from the project. |
  | 400  | Bad Request | List is not associated with the project. |
  | 404  | Not Found  | Project or list does not exist. |

## Error Handling
Common errors when using the Projects endpoints include:
- **Authentication Errors (401 or 403)**: Ensure you are logged in and have a household selected. Check your session or token validity and verify household selection in your application settings.
- **Not Found Errors (404)**: Verify that the project ID, member ID, list ID, or tag ID exists and belongs to your household. Use the search endpoint to confirm IDs before other operations.
- **Bad Request Errors (400)**: This often occurs due to invalid input, such as non-existent IDs or attempting to add duplicates. Validate all IDs and data formats (e.g., use ISO 8601 for dates) before sending requests.
- **Forbidden Errors (403)**: Confirm you have permission to perform the action, such as being the project author for updates or deletions. Review user roles and household memberships.

## Tips and Tricks
- Use the search endpoint with various filters to efficiently retrieve specific projects without fetching all data.
- Validate entity IDs (e.g., members, lists, tags) using the search or other relevant endpoints before creating or updating projects to avoid common 400 errors.
- For partial updates, only include the fields you want to change in the request body to minimize data transfer and potential errors.
- When adding or removing associations, handle responses carefully to confirm changes, as some endpoints return simple confirmation messages or no content.
- Consider caching search results if querying frequently, but always refresh data when modifications are made to ensure accuracy.