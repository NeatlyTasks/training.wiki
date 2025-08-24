## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Note](#1-create-a-note)
  - [2. Update a Note](#2-update-a-note)
  - [3. Delete a Note](#3-delete-a-note)
  - [4. Search for Notes](#4-search-for-notes)
  - [5. Add a Contributor to a Note](#5-add-a-contributor-to-a-note)
  - [6. Remove a Contributor from a Note](#6-remove-a-contributor-from-a-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Notes API based on the last three commits that modified the relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect how users interact with the API.

- **August 03, 2025**:
  - Modified endpoint paths to include trailing slashes for better URL consistency in update, delete, add contributor, and remove contributor operations. **Breaking Change:** Clients must update their API requests to use the new paths (e.g., `/notes/{note_id}/`) to avoid 404 errors.
  - No other functional changes in this commit.

- **July 11, 2025** (commit c260b70):
  - Corrected a docstring in the create note endpoint; no changes to functionality, request/response schemas, or behavior.

- **July 11, 2025** (commit d22a100):
  - Corrected a docstring in the create note endpoint; no changes to functionality, request/response schemas, or behavior.

## Overview
The Notes endpoint allows users to manage notes within their household, facilitating collaboration through features like adding contributors and tags. This helps in organizing information, tracking changes, and sharing details efficiently in a household context. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Notes API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create a Note
- **Description**: Creates a new note associated with the user's household. The note can include optional contributors and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: String, minimum length 1
    "visibility":   "PUBLIC",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default is PUBLIC
    "description":  "Notes from the team meeting", // Optional: String
    "content":      "Detailed content here",       // Optional: String
    "project_id":   123,                     // Optional: Positive integer, ID of the associated project
    "contributors": [1, 2],                  // Optional: List of member IDs (integers)
    "tags":         [3, 4]                   // Optional: List of tag IDs (integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid contributor/tag IDs. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Referenced contributors or tags do not exist. |

### 2. Update a Note
- **Description**: Updates an existing note. Only the author can make changes, and only provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}/
  ```
- **Request Body Example** (JSON format, using jsonc for comments; all fields optional for partial updates):
  ```jsonc
  {
    "title":        "Updated Meeting Notes", // Optional: String, minimum length 1
    "visibility":   "PRIVATE",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "description":  "Revised notes",         // Optional: String
    "content":      "Updated detailed content", // Optional: String
    "project_id":   456,                     // Optional: Positive integer, ID of the associated project
    "contributors": [2, 3],                  // Optional: List of member IDs (integers)
    "tags":         [4, 5]                   // Optional: List of tag IDs (integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid contributor/tag IDs. |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 3. Delete a Note
- **Description**: Deletes an existing note. Only the author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 4. Search for Notes
- **Description**: Searches for notes within the user's household based on provided filters. If no filters are given, all notes in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example** (JSON format, using jsonc for comments; all fields optional):
  ```jsonc
  {
    "id":         123,               // Optional: Positive integer, ID of a specific note
    "title":      "Meeting",         // Optional: String, filters by note title
    "visibility": "PUBLIC",          // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "project_id": 456,               // Optional: Positive integer, ID of the associated project
    "author_id":  789,               // Optional: Positive integer, ID of the author
    "active":     true               // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of notes matching the search criteria. |
  | 400  | Bad Request   | Invalid input data in the search criteria. |
  | 404  | Not Found     | Specific note ID searched for does not exist. |

### 5. Add a Contributor to a Note
- **Description**: Adds a member as a contributor to an existing note. Only the author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "member_id": 123                  // Required: Positive integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added. |
  | 400  | Bad Request   | Member is already a contributor or invalid input. |
  | 403  | Forbidden     | User is not authorized to add contributors. |
  | 404  | Not Found     | Note or member does not exist. |

### 6. Remove a Contributor from a Note
- **Description**: Removes a member from the contributors list of an existing note. Only the author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed. |
  | 400  | Bad Request   | Member is not a contributor. |
  | 403  | Forbidden     | User is not authorized to remove contributors. |
  | 404  | Not Found     | Note or member does not exist. |

## Error Handling
When using the Notes API, users may encounter various errors. Here are common issues and troubleshooting steps:
- **400 Bad Request**: Occurs when input data is invalid, such as missing required fields or incorrect IDs. Ensure all required fields are provided and IDs reference existing entities. Check the response detail for specific error messages.
- **403 Forbidden**: Indicates a lack of authorization, often because the user is not the note's author or does not have permission. Verify that the user is logged in with the correct household and has the necessary role.
- **404 Not Found**: Happens when the requested note, member, or other referenced entity does not exist. Confirm that IDs are correct and the entity belongs to the user's household.
- **Authentication Errors**: If authentication fails, ensure the user is logged in and has a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.
- General Tip: Always review the response body for detailed error messages, which provide clues for debugging.

## Tips and Tricks
- Use the search endpoint with various filters to efficiently retrieve specific notes without fetching all data.
- When creating or updating notes, validate contributor and tag IDs in advance to avoid common 400 errors.
- Leverage optional fields like visibility and project_id to organize notes effectively within your household.
- For bulk operations, consider using the search endpoint first to identify notes, then update or delete them individually.
- Test endpoints with minimal required fields before adding optional parameters to simplify debugging.