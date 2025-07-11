## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Note](#1-create-a-note)
  - [2. Update a Note](#2-update-a-note)
  - [3. Delete a Note](#3-delete-a-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Remove Contributor from Note](#6-remove-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
Based on an analysis of the last 5 commits affecting the Notes API and schema files, the following changes have been summarized in reverse chronological order. Changes are user-focused, highlighting impacts on API usage.

- **July 11, 2025**:
  - Minor updates to documentation in API and schema files; no functional changes or updates required for users.
- **July 11, 2025**:
  - Minor updates to documentation in API files; no functional changes or updates required for users.
- **July 11, 2025**:
  - Minor updates to documentation in API files; no functional changes or updates required for users.
- **June 29, 2025**:
  - Introduced note schemas, defining the structure for request and response bodies. **Breaking Change:** Frontends must use the new schema definitions to ensure compatibility with Notes endpoints.
  - Updated API import paths, with no change to endpoint behavior.
- **June 27, 2025**:
  - Added Notes API endpoints for creating, updating, deleting, searching notes, and managing contributors. **Breaking Change:** Frontends need to update to utilize these new endpoints.

## Overview
The Notes endpoint allows users to manage notes within their household, facilitating collaboration and organization of information. Notes can be created, updated, deleted, searched, and shared with contributors, making it easier to track ideas, tasks, and details in a shared environment.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Notes API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and possible HTTP responses.

### 1. Create a Note
- **Description**: This endpoint enables users to create a new note associated with their household. It supports specifying contributors and tags for collaboration.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: The request body must include required fields and can optionally include others. Below is an example in JSON with comments indicating requirements and constraints.
  ```jsonc
  {
    "title": "Meeting Notes",            // Required: String with minimum length of 1
    "visibility": "PUBLIC",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description": "Notes from team meeting", // Optional: String with minimum length of 1
    "content": "Discussed project updates.",  // Optional: String with minimum length of 1
    "project_id": 123,                   // Optional: Positive integer representing a project ID
    "contributors": [1, 2],              // Optional: List of positive integers representing member IDs
    "tags": [101, 102]                   // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User lacks permission to perform the action. |
  | 404  | Not Found     | Resource not found, though less common for creation. |

### 2. Update a Note
- **Description**: This endpoint allows users to update an existing note's details, supporting partial updates where only specified fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: All fields are optional for partial updates. The example includes possible attributes with comments on requirements and constraints.
  ```jsonc
  {
    "title": "Updated Meeting Notes",    // Optional: String with minimum length of 1
    "visibility": "PRIVATE",             // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "description": "Revised notes",      // Optional: String with minimum length of 1
    "content": "Additional details added.", // Optional: String with minimum length of 1
    "project_id": 456,                   // Optional: Positive integer representing a project ID
    "contributors": [2, 3],              // Optional: List of positive integers representing member IDs
    "tags": [102, 103]                   // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User is not authorized to update the note (e.g., not the author). |
  | 404  | Not Found     | The specified note does not exist or is not accessible. |

### 3. Delete a Note
- **Description**: This endpoint allows users to delete an existing note from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the note (e.g., not the author). |
  | 404  | Not Found     | The specified note does not exist or is not accessible. |

### 4. Search Notes
- **Description**: This endpoint allows users to search and filter notes within their household based on various criteria. An empty request returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search
  ```
- **Request Body Example**: All fields are optional. The example shows possible filters with comments on requirements and constraints.
  ```jsonc
  {
    "id": 123,                       // Optional: Positive integer for specific note ID
    "title": "Meeting",              // Optional: String with minimum length of 1 for title filter
    "visibility": "PUBLIC",          // Optional: Enum value (e.g., "PUBLIC", "PRIVATE") for visibility filter
    "project_id": 456,               // Optional: Positive integer for project ID filter
    "author_id": 789,                // Optional: Positive integer for author ID filter
    "active": true                   // Optional: Boolean to filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of notes matching the search criteria returned. |
  | 400  | Bad Request   | Invalid search parameters provided. |
  | 403  | Forbidden     | User lacks permission to access the notes. |
  | 404  | Not Found     | No notes found matching the criteria, especially if a specific ID is queried. |

### 5. Add Contributor to Note
- **Description**: This endpoint allows users to add a contributor to an existing note, enabling collaboration within the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors
  ```
- **Request Body Example**: The request body must include the member ID to add. The example includes comments on requirements.
  ```jsonc
  {
    "member_id": 123                  // Required: Positive integer representing the member ID to add as contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note. |
  | 400  | Bad Request   | The member is already a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to add contributors (e.g., not the author or the member themselves). |
  | 404  | Not Found     | The note or member does not exist. |

### 6. Remove Contributor from Note
- **Description**: This endpoint allows users to remove a contributor from an existing note.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed from the note. |
  | 400  | Bad Request   | The member is not a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to remove contributors (e.g., not the author or the member themselves). |
  | 404  | Not Found     | The note or member does not exist. |

## Error Handling
When using the Notes API, common errors may occur due to invalid input, authorization issues, or resource not found. Here are some typical errors and troubleshooting steps:
- **400 Bad Request**: Occurs when invalid data is sent, such as non-existent IDs for contributors or tags. Ensure all IDs are valid and exist in the system by verifying them through a search endpoint first.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update or delete a note not owned by them. Confirm the user is the note's author or has appropriate rights before proceeding.
- **404 Not Found**: Triggered when the specified note or related resource (e.g., member) does not exist. Check that the note ID or member ID is correct and belongs to the user's household.
- **General Troubleshooting**: Always include proper authentication headers. If errors persist, review the request body for missing required fields or incorrect data types, and use the search endpoint to validate resource existence.

## Tips and Tricks
- Use the search endpoint with an empty body to retrieve all notes in the household for a quick overview.
- For updates, leverage partial updates by omitting unchanged fields to minimize data transfer and reduce error risks.
- When adding or removing contributors, ensure member IDs are accurate by first fetching a list of household members if available through other endpoints.
- Handle responses efficiently by checking status codes before processing data, especially for operations that return no content (e.g., DELETE requests).
- To avoid common errors, validate all optional fields and IDs client-side before sending requests to the API.