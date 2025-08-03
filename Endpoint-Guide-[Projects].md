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
This section summarizes key changes to the Projects API based on the last three commits that modified relevant files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **August 03, 2025**:
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., PUT /projects/{project_id}/ instead of PUT /projects/{project_id}). Clients must update their requests to avoid 404 errors.
  - Modified paths for update, delete, add participant, remove participant, add list, and remove list endpoints to ensure consistent URL formatting.

- **July 11, 2025**:
  - Minor update to the documentation of the create project endpoint; no changes to functionality or schema.

- **July 11, 2025**:
  - Minor update to the documentation of the create project endpoint; no changes to functionality or schema.

## Overview
The Projects endpoint allows users to manage collaborative projects within their household, including creating, updating, searching, and associating projects with participants, lists, and tags. This feature helps organize tasks, events, and resources efficiently, fostering better collaboration and tracking of progress.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with projects. All endpoints are part of the `/projects` path prefix.

### 1. Create a Project
- **Description**: Creates a new project within the user's current household. The project can include a title, description, dates, and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "title": "Team Collaboration Project", // Required; string with at least 1 character
    "description": "A project for team tasks", // Optional; string, can be omitted
    "start_date": "2025-09-01T00:00:00", // Optional; datetime string in ISO 8601 format
    "end_date": "2025-12-31T23:59:59", // Optional; datetime string in ISO 8601 format
    "participants": [1, 2], // Optional; array of integers representing member IDs
    "lists": [101, 102], // Optional; array of integers representing list IDs
    "tags": [201, 202] // Optional; array of integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as non-existent IDs. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found, e.g., invalid household. |

### 2. Update a Project
- **Description**: Updates an existing project's details. Only the provided fields are modified, supporting partial updates. Only the project's author can make changes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}/
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "title": "Updated Project Name", // Optional; string with at least 1 character
    "description": "Revised description", // Optional; string, can be omitted
    "start_date": "2025-09-15T00:00:00", // Optional; datetime string in ISO 8601 format
    "end_date": "2026-01-31T23:59:59", // Optional; datetime string in ISO 8601 format
    "active": false, // Optional; boolean indicating project status
    "participants": [1, 3], // Optional; array of integers representing member IDs
    "lists": [101], // Optional; array of integers representing list IDs
    "tags": [201] // Optional; array of integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as non-existent IDs. |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | Project does not exist or not in user's household. |

### 3. Delete a Project
- **Description**: Permanently deletes a project. Only the project's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/
  ```
- **Request Body**: No request body is needed, as the project ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project was successfully deleted. |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | Project does not exist or not in user's household. |

### 4. Search for Projects
- **Description**: Searches for projects within the user's household based on provided criteria. If an ID is specified, it returns a single project; otherwise, it returns matching projects.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search/
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "id": 123, // Optional; integer ID of a specific project
    "title": "Search Term", // Optional; string to match project title
    "description": "Keyword", // Optional; string to match project description
    "start_date": "2025-01-01T00:00:00", // Optional; datetime string for filtering start date or later
    "end_date": "2025-12-31T23:59:59", // Optional; datetime string for filtering end date or earlier
    "active": true, // Optional; boolean to filter active projects
    "author_id": 1, // Optional; integer ID of the project author
    "participant_id": 2, // Optional; integer ID of a participant
    "list_id": 101, // Optional; integer ID of an associated list
    "tag_id": 201 // Optional; integer ID of an associated tag
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid search parameters. |
  | 404  | Not Found     | Specified project ID not found. |

### 5. Add Participant to Project
- **Description**: Adds a member as a participant to an existing project. The member must not already be associated with the project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants/
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "member_id": 2 // Required; integer ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant was successfully added. |
  | 400  | Bad Request   | Member is already a participant or invalid ID. |
  | 404  | Not Found     | Project or member does not exist. |

### 6. Remove Participant from Project
- **Description**: Removes a member from a project's participants.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}/
  ```
- **Request Body**: No request body is needed, as IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant was successfully removed. |
  | 400  | Bad Request   | Member is not a participant or invalid ID. |
  | 404  | Not Found     | Project or member does not exist. |

### 7. Add List to Project
- **Description**: Associates an existing list with a project. The list must not already be linked to the project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists/
  ```
- **Request Body Example** (JSON with comments):
  ```jsonc
  {
    "list_id": 101 // Required; integer ID of the list to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully added to the project. |
  | 400  | Bad Request   | List is already associated or invalid ID. |
  | 404  | Not Found     | Project or list does not exist. |

### 8. Remove List from Project
- **Description**: Disassociates a list from a project.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}/
  ```
- **Request Body**: No request body is needed, as IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully removed from the project. |
  | 400  | Bad Request   | List is not associated or invalid ID. |
  | 404  | Not Found     | Project or list does not exist. |

## Error Handling
Common errors when using the Projects endpoints include:
- **400 Bad Request**: Occurs if invalid data is provided, such as non-existent IDs for participants, lists, or tags. Troubleshooting: Validate all IDs against the relevant endpoints (e.g., use search or list endpoints to confirm IDs) before making requests.
- **403 Forbidden**: Happens if the user is not authorized, such as attempting to update or delete a project they did not create. Troubleshooting: Ensure the user is logged in with the correct household selected and has the necessary permissions.
- **404 Not Found**: Triggered when a project, member, list, or tag does not exist or is not accessible in the user's household. Troubleshooting: Verify the resource exists using search endpoints and check that the household context is correct.
- General network errors: May occur due to authentication issues; refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting login and token problems.

## Tips and Tricks
- Use the search endpoint to efficiently query projects by various filters, reducing the need for multiple requests.
- When creating or updating projects, provide only the necessary fields to keep requests lightweight and avoid unnecessary data.
- Always validate associated IDs (e.g., for participants or lists) using their respective endpoints before including them in project operations to minimize 400 errors.
- For bulk operations, consider using the update endpoint with arrays for participants, lists, and tags to handle multiple changes in one request.
- Monitor response codes closely; a 200 or 201 status indicates success, while 4xx codes often point to client-side issues that can be fixed with input validation.