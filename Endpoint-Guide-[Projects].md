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
This section summarizes the key changes to the Projects API and related schemas based on the last 5 commits. Changes are presented in reverse chronological order by commit date, focusing on user-facing impacts such as endpoint modifications, schema changes, and behaviors. Breaking changes that require frontend updates are marked explicitly.

- **July 11, 2025**
  - Minor documentation updates in the create project endpoint and schema; no functional changes or impact to API usage.
  - Minor documentation adjustments in the create project endpoint; no changes to behavior or responses.

- **June 30, 2025**
  - **Breaking Change:** Renamed fields in request schemas (e.g., from 'participant_ids' to 'participants') and added support for tags in project creation and updates; frontends must update request bodies to match the new schema.
  - Enhanced validation for participants, lists, and tags in create and update endpoints, improving error messages for invalid IDs.

- **June 27, 2025**
  - Updated validation logic in create and update endpoints, including more precise error handling for invalid inputs; may require adjustments to how errors are parsed in client applications.
  - Refined schema definitions for better type enforcement, potentially affecting how optional fields are handled in requests.

## Overview
The Projects endpoint allows users to manage projects within the Neatly backend API, facilitating organization of tasks, participants, and related entities in a household context. This feature supports creating, updating, searching, and managing associations for projects, which can include participants, lists, and tags, making it easier to coordinate group activities.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with projects. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a Project
- **Description**: Creates a new project associated with the user's household, allowing specification of details like title, description, dates, and initial associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "title": "Team Collaboration Project", // Required: String with minimum length of 1
    "description": "A project for team tasks", // Optional: String, can be null
    "start_date": "2025-07-15T00:00:00", // Optional: ISO 8601 datetime string
    "end_date": "2025-07-30T00:00:00", // Optional: ISO 8601 datetime string
    "participants": [1, 2], // Optional: List of integers representing member IDs
    "lists": [101, 102], // Optional: List of integers representing list IDs
    "tags": [201, 202] // Optional: List of integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project successfully created. |
  | 400  | Bad Request   | Invalid input data, such as non-existent IDs. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks permission, e.g., no household selected. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 2. Update a Project
- **Description**: Updates an existing project's details, supporting partial updates for fields like title, description, dates, and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "title": "Updated Project Name", // Optional: String with minimum length of 1
    "description": "Revised description", // Optional: String, can be null
    "start_date": "2025-07-16T00:00:00", // Optional: ISO 8601 datetime string
    "end_date": "2025-07-31T00:00:00", // Optional: ISO 8601 datetime string
    "active": true, // Optional: Boolean indicating project status
    "participants": [1, 3], // Optional: List of integers representing member IDs
    "lists": [101], // Optional: List of integers representing list IDs
    "tags": [201] // Optional: List of integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project successfully updated. |
  | 400  | Bad Request   | Invalid input data or IDs. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not the project author or lacks access. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 3. Delete a Project
- **Description**: Permanently deletes a project from the system, restricted to the project's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}
  ```
- **Request Body**: No request body is needed, as all data is provided via path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project successfully deleted. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not the project author. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 4. Search for Projects
- **Description**: Searches for projects within the user's household based on optional criteria such as ID, title, or associated entities. Returns all projects if no filters are provided.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id": 123, // Optional: Integer for specific project ID
    "title": "Search Term", // Optional: String to match project title
    "description": "Keyword", // Optional: String to match description
    "start_date": "2025-07-01T00:00:00", // Optional: ISO 8601 datetime for start date filter
    "end_date": "2025-07-31T00:00:00", // Optional: ISO 8601 datetime for end date filter
    "active": true, // Optional: Boolean for active status
    "author_id": 456, // Optional: Integer for author ID
    "participant_id": 789, // Optional: Integer for participant ID
    "list_id": 101, // Optional: Integer for list ID
    "tag_id": 201 // Optional: Integer for tag ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid search parameters. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks access to the household. |
  | 404  | Not Found     | Specific project ID not found (if provided). |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 5. Add Participant to Project
- **Description**: Adds a member as a participant to an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "member_id": 123 // Required: Integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant successfully added. |
  | 400  | Bad Request   | Member is already a participant or invalid ID. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks permission to modify the project. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 6. Remove Participant from Project
- **Description**: Removes a member from a project's participants within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}
  ```
- **Request Body**: No request body is needed, as all data is provided via path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant successfully removed. |
  | 400  | Bad Request   | Member is not a participant. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks permission to modify the project. |
  | 404  | Not Found     | Project or member does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 7. Add List to Project
- **Description**: Associates an existing list with a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "list_id": 101 // Required: Integer representing the list ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List successfully added to project. |
  | 400  | Bad Request   | List is already associated or invalid ID. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks permission to modify the project. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

### 8. Remove List from Project
- **Description**: Disassociates a list from a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as all data is provided via path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List successfully removed from project. |
  | 400  | Bad Request   | List is not associated with the project. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User lacks permission to modify the project. |
  | 404  | Not Found     | Project or list does not exist. |
  | 500  | Internal Server Error | Unexpected server error occurred. |

## Error Handling
When using the Projects endpoints, common errors may occur due to invalid inputs, authentication issues, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **400 Bad Request**: Often results from invalid data, such as non-existent IDs or missing required fields. Ensure all provided IDs are correct and belong to the user's household, and verify that request bodies match the schema.
- **401 Unauthorized**: Indicates authentication failure. Confirm that the user is logged in and providing valid credentials; refer to the Security Guide for authentication setup.
- **403 Forbidden**: Suggests a permission issue, like attempting to modify a project without being the author. Check user roles and ensure the household is selected in the session.
- **404 Not Found**: Occurs when a project, member, or list does not exist. Double-check IDs and ensure they are valid within the current household context.
- **General Troubleshooting**: Always validate request data before sending; use the search endpoint to verify existing resources. If errors persist, review response details for specific messages and consider testing with minimal payloads.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific projects, reducing the need for multiple requests.
- When creating or updating projects, provide only the necessary fields to keep requests lightweight and avoid unnecessary validations.
- Leverage the household context to ensure all operations are scoped correctly; always select a household before interacting with projects.
- For bulk operations, consider using the update endpoint with arrays for participants, lists, and tags to manage associations in a single call.
- Monitor for breaking changes in the Recent Changes section to keep your integration up-to-date with schema or endpoint modifications.