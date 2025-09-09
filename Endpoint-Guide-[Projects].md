## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Project](#1-create-a-project)
  - [2. Update a Project](#2-update-a-project)
  - [3. Delete a Project](#3-delete-a-project)
  - [4. Search for Projects](#4-search-for-projects)
  - [5. Add a Participant to a Project](#5-add-a-participant-to-a-project)
  - [6. Remove a Participant from a Project](#6-remove-a-participant-from-a-project)
  - [7. Add a List to a Project](#7-add-a-list-to-a-project)
  - [8. Remove a List from a Project](#8-remove-a-list-from-a-project)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Projects API based on the last three commits that modified the relevant files. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **August 03, 2025**:
  - Added trailing slashes to endpoint paths for consistency (e.g., `/projects/` instead of `/projects`). **Breaking Change:** Clients must update requests to include trailing slashes to avoid 404 errors.
  - Minor updates to docstrings for clarity; no changes to functionality.

- **July 11, 2025** (commit c260b70):
  - Updated docstring for the create project endpoint; no impact on API behavior or usage.

- **July 11, 2025** (commit d22a100):
  - Minor adjustment to docstring; no functional changes or user impact.

## Overview
The Projects endpoint allows users to manage collaborative projects within a household, including creating, updating, searching, and associating related entities like participants and lists. This feature helps organize group activities, track progress, and enhance collaboration, making it easier to handle shared tasks in a household setting.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Projects API. Each endpoint requires proper authentication and is designed for CRUD operations and relationship management.

### 1. Create a Project
- **Description**: Creates a new project within the user's current household. The project can include optional details like description, dates, participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title":       "Team Vacation Planning", // Required: String with at least 1 character
    "description": "Organizing a group trip", // Optional: String with at least 1 character, or null
    "start_date":  "2025-10-01T00:00:00",     // Optional: ISO 8601 datetime string
    "end_date":    "2025-10-15T00:00:00",     // Optional: ISO 8601 datetime string
    "participants": [1, 2],                   // Optional: Array of integers representing member IDs
    "lists":       [101, 102],                // Optional: Array of integers representing list IDs
    "tags":        [201, 202]                 // Optional: Array of integers representing tag IDs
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

### 2. Update a Project
- **Description**: Updates an existing project. Only the provided fields are modified, allowing for partial updates. Only the project's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title":        "Updated Vacation Plan",  // Optional: String with at least 1 character
    "description":  "Revised group trip details", // Optional: String with at least 1 character, or null
    "start_date":   "2025-10-05T00:00:00",    // Optional: ISO 8601 datetime string
    "end_date":     "2025-10-20T00:00:00",    // Optional: ISO 8601 datetime string
    "active":       false,                    // Optional: Boolean indicating project status
    "participants": [1, 3],                   // Optional: Array of integers representing member IDs
    "lists":        [101],                    // Optional: Array of integers representing list IDs
    "tags":         [201]                     // Optional: Array of integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project successfully updated. |
  | 400  | Bad Request   | Invalid input, such as non-existent IDs. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User is not the project author or household mismatch. |
  | 404  | Not Found     | Project does not exist or not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 3. Delete a Project
- **Description**: Permanently deletes a project. Only the project's author can perform this action.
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
  | 403  | Forbidden     | User is not the project author or household mismatch. |
  | 404  | Not Found     | Project does not exist or not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 4. Search for Projects
- **Description**: Searches for projects within the user's household based on optional filters. If an ID is provided, it returns a single project; otherwise, it returns all matching projects.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "id":             123,                    // Optional: Integer ID of a specific project
    "title":          "Vacation",             // Optional: String with at least 1 character for title match
    "description":    "Trip details",         // Optional: String with at least 1 character for description match, or null
    "start_date":     "2025-10-01T00:00:00",  // Optional: ISO 8601 datetime string for start date filter
    "end_date":       "2025-10-15T00:00:00",  // Optional: ISO 8601 datetime string for end date filter
    "active":         true,                   // Optional: Boolean to filter active projects
    "author_id":      1,                      // Optional: Integer ID of the author
    "participant_id": 2,                      // Optional: Integer ID of a participant
    "list_id":        101,                    // Optional: Integer ID of an associated list
    "tag_id":         201                     // Optional: Integer ID of an associated tag
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid input in search criteria. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | User does not have a household selected. |
  | 404  | Not Found     | Specific project ID not found. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 5. Add a Participant to a Project
- **Description**: Adds a member as a participant to an existing project. The member must exist and not already be a participant.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "member_id": 2                           // Required: Integer ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant successfully added. |
  | 400  | Bad Request   | Member is already a participant or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | Household mismatch or insufficient permissions. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 6. Remove a Participant from a Project
- **Description**: Removes a member from a project's participants. The member must be currently associated with the project.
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
  | 403  | Forbidden     | Household mismatch or insufficient permissions. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 7. Add a List to a Project
- **Description**: Associates an existing list with a project. The list must exist and not already be associated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "list_id": 101                           // Required: Integer ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to project. |
  | 400  | Bad Request   | List is already associated or invalid ID. |
  | 401  | Unauthorized  | Authentication failed or missing. |
  | 403  | Forbidden     | Household mismatch or insufficient permissions. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 8. Remove a List from a Project
- **Description**: Disassociates a list from a project. The list must be currently associated.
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
  | 403  | Forbidden     | Household mismatch or insufficient permissions. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

## Error Handling
When using the Projects API, common errors may occur due to invalid input, authentication issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:

- **400 Bad Request**: Often results from invalid data, such as non-existent IDs for participants or lists. Ensure all provided IDs are valid and exist within the household by verifying them through search endpoints or other queries.
- **401 Unauthorized**: Indicates authentication failure. Confirm that the user is logged in and the session is active; refer to the Security Guide for authentication setup.
- **403 Forbidden**: Occurs if the user lacks permission, such as not being the project author or having no household selected. Check the user's role and ensure a household is active in the session.
- **404 Not Found**: Happens when a project, member, or list does not exist. Double-check IDs using search functionality and ensure the resource is within the correct household.
- **General Troubleshooting**: Always include error details in logs for debugging. For ID-related errors, use the search endpoint to validate entities before operations. If frequent errors occur, verify that the API client handles trailing slashes correctly in paths.

## Tips and Tricks
To make the most of the Projects API, consider the following best practices:

- Use the search endpoint with filters to efficiently retrieve specific projects, reducing the need for multiple requests.
- When creating or updating projects, validate associated IDs (e.g., participants, lists) beforehand to avoid 400 errors and improve user experience.
- Leverage optional fields like start_date and end_date for time-based filtering in searches, which can help in organizing and querying projects effectively.
- For collaborative features, add participants and lists incrementally using dedicated endpoints rather than bulk updates to handle errors more granularly.
- Monitor response codes closely; a 204 No Content response indicates success without a body, so check for it in delete operations to confirm actions.