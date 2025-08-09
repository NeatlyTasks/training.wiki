## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Note](#1-create-a-note)
  - [2. Update a Note](#2-update-a-note)
  - [3. Delete a Note](#3-delete-a-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to a Note](#5-add-contributor-to-a-note)
  - [6. Remove Contributor from a Note](#6-remove-contributor-from-a-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Notes API based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 03, 2025**:
  - Updated endpoint paths to include trailing slashes for better URL consistency. **Breaking Change:** Clients must update requests to use paths with trailing slashes, such as PUT /notes/{note_id}/ instead of PUT /notes/{note_id}, to avoid 404 errors.
  - No other functional changes in this commit.

- **July 11, 2025** (commit c260b70):
  - Corrected minor documentation issues in endpoint descriptions; no changes to API behavior or schemas.

- **July 11, 2025** (commit d22a100):
  - Fixed formatting in endpoint documentation; no impact on API functionality.

## Overview
The Notes API allows users to create, manage, and collaborate on notes within a household context. This feature supports organization by enabling the storage of text-based information, assignment of contributors, and tagging for easy retrieval. Benefits include improved collaboration, searchable content, and integration with other household features for a streamlined experience.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Notes API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and possible HTTP responses.

### 1. Create a Note
- **Description**: This endpoint creates a new note associated with the user's household. It supports specifying contributors and tags for collaboration and categorization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: A JSON object based on the create note schema. The `title` is required, while other fields are optional.
  ```jsonc
  {
    "title":        "Meeting Notes",          // Required: String, minimum length of 1 character
    "visibility":   "PUBLIC",                 // Optional: Enum (PUBLIC, PRIVATE), defaults to PUBLIC
    "description":  "Notes from team meeting", // Optional: String, minimum length of 1 character
    "content":      "Discussed project updates.", // Optional: String, minimum length of 1 character
    "project_id":   123,                      // Optional: Positive integer, ID of an associated project
    "contributors": [1, 2],                   // Optional: List of positive integers, IDs of household members
    "tags":         [101, 102]                // Optional: List of positive integers, IDs of tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid input, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User lacks permission to perform the action. |
  | 404  | Not Found     | Resource not found, e.g., invalid household. |

### 2. Update a Note
- **Description**: This endpoint updates an existing note. Only the fields provided in the request are modified, allowing for partial updates. Only the note's author can make changes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}/
  ```
- **Request Body Example**: A JSON object based on the update note schema. All fields are optional for partial updates.
  ```jsonc
  {
    "title":        "Updated Meeting Notes",  // Optional: String, minimum length of 1 character
    "visibility":   "PRIVATE",                // Optional: Enum (PUBLIC, PRIVATE)
    "description":  "Revised notes",          // Optional: String, minimum length of 1 character
    "content":      "Added new action items.", // Optional: String, minimum length of 1 character
    "project_id":   456,                      // Optional: Positive integer, ID of an associated project
    "contributors": [2, 3],                   // Optional: List of positive integers, IDs of household members
    "tags":         [102, 103]                // Optional: List of positive integers, IDs of tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User is not the author and cannot edit the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 3. Delete a Note
- **Description**: This endpoint deletes an existing note. Only the note's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not the author and cannot delete the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 4. Search Notes
- **Description**: This endpoint searches for notes within the user's household based on provided filters. If no filters are specified, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional, allowing flexible querying.
  ```jsonc
  {
    "id":         123,                        // Optional: Positive integer, specific note ID to retrieve
    "title":      "Meeting",                  // Optional: String, minimum length of 1 character, for title matching
    "visibility": "PUBLIC",                   // Optional: Enum (PUBLIC, PRIVATE), for visibility filtering
    "project_id": 456,                        // Optional: Positive integer, ID of an associated project
    "author_id":  789,                        // Optional: Positive integer, ID of the note's author
    "active":     true                        // Optional: Boolean, filter for active notes only
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of notes matching the search criteria. |
  | 400  | Bad Request   | Invalid input in the search parameters. |
  | 404  | Not Found     | Specific note ID was requested but not found. |

### 5. Add Contributor to a Note
- **Description**: This endpoint adds a contributor to an existing note. Only the note's author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example**: A JSON object containing the member ID to add.
  ```jsonc
  {
    "member_id":  123                         // Required: Positive integer, ID of the household member to add as contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added. |
  | 400  | Bad Request   | Member is already a contributor or invalid input. |
  | 403  | Forbidden     | User is not authorized to add contributors. |
  | 404  | Not Found     | Note or member does not exist. |

### 6. Remove Contributor from a Note
- **Description**: This endpoint removes a contributor from an existing note. Only the note's author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}/
  ```
- **Request Body Example**: No request body is needed, as the member ID is part of the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed. |
  | 400  | Bad Request   | Member is not a contributor or invalid input. |
  | 403  | Forbidden     | User is not authorized to remove contributors. |
  | 404  | Not Found     | Note or member does not exist. |

## Error Handling
- **400 Bad Request**: Occurs when invalid data is provided, such as non-existent contributor or tag IDs. Ensure all IDs reference existing resources in the household and verify input formats.
- **403 Forbidden**: Happens when the user lacks permission, e.g., attempting to edit or delete a note not authored by them. Confirm the user is the note's author or the relevant contributor before proceeding.
- **404 Not Found**: Triggered if the requested note or related resource (e.g., member, tag) does not exist in the household. Double-check resource IDs and ensure they belong to the current household.
- **General Troubleshooting**: Always include authentication headers and ensure a household is selected. For search operations, test with minimal filters to isolate issues. If errors persist, review the response details for specific messages.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve notes without fetching all data.
- When creating or updating notes, provide contributor and tag IDs only if they are valid and exist to avoid unnecessary errors.
- Leverage the update endpoint for partial changes to minimize data transfer and reduce the risk of overwriting unintended fields.
- For collaborative workflows, add contributors during note creation to streamline permissions.
- Regularly use the search functionality to filter by attributes like visibility or project ID for better organization.