## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Note](#1-create-note)
  - [2. Update Note](#2-update-note)
  - [3. Delete Note](#3-delete-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Remove Contributor from Note](#6-remove-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the most recent changes to the Notes API based on the last three commits that modified the relevant API and schema files. Changes are presented in reverse chronological order, focusing on aspects that may affect how users interact with the API.

- **August 8, 2025**:
  - Minor update to the note schema documentation; no changes to API functionality or behavior.
- **August 3, 2025**:
  - Updated endpoint paths to include trailing slashes (e.g., `/notes/{note_id}/`); **Breaking Change:** Requires updating API calls to use the new path formats to avoid errors.
  - Minor correction to documentation in the create note endpoint; no impact on API usage.
- **July 11, 2025**:
  - Minor fix to documentation in the create note endpoint; no functional changes.

## Overview
The Notes API provides functionality for managing shared notes within a household, enabling users to create, update, delete, and search notes. This feature supports collaboration through contributors and tags, helping users organize information efficiently and maintain visibility settings for access control.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Notes API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Note
- **Description**: Creates a new note associated with the user's household. The note is automatically linked to the creator as the author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: The request body must be in JSON format. Below is an example with all possible attributes, including comments on whether they are required or optional and any constraints.
  ```jsonc
  {
    "title":        "Meeting Notes",      // Required: String with at least 1 character; the title of the note
    "visibility":   "PUBLIC",             // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); defaults to PUBLIC if not provided
    "description":  "Notes from meeting", // Optional: String with at least 1 character; a short description of the note
    "content":      "Detailed content",   // Optional: String with at least 1 character; the full content of the note
    "project_id":   123,                  // Optional: Positive integer; ID of an associated project
    "contributors": [1, 2],               // Optional: List of positive integers; IDs of members to add as contributors
    "tags":         [3, 4]                // Optional: List of positive integers; IDs of tags to associate with the note
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Note was successfully created |
  | 400  | Bad Request      | Invalid input data, such as non-existent member or tag IDs |
  | 401  | Unauthorized     | Authentication failed |
  | 403  | Forbidden        | User not authorized to create notes in the household |

### 2. Update Note
- **Description**: Updates an existing note. Only the author can make changes, and only provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: The request body is optional for partial updates. Below is an example with all possible attributes.
  ```jsonc
  {
    "title":        "Updated Title",      // Optional: String with at least 1 character; updates the title if provided
    "visibility":   "PRIVATE",            // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); updates visibility if provided
    "description":  "Updated description",// Optional: String with at least 1 character; updates the description if provided
    "content":      "Updated content",    // Optional: String with at least 1 character; updates the content if provided
    "project_id":   456,                  // Optional: Positive integer; updates the project ID if provided
    "contributors": [2, 3],               // Optional: List of positive integers; updates the list of contributor IDs if provided
    "tags":         [4, 5]                // Optional: List of positive integers; updates the list of tag IDs if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Note was successfully updated |
  | 400  | Bad Request      | Invalid input data, such as non-existent member or tag IDs |
  | 401  | Unauthorized     | Authentication failed |
  | 403  | Forbidden        | User not authorized to update the note (e.g., not the author) |
  | 404  | Not Found        | Note does not exist or is not accessible to the user |

### 3. Delete Note
- **Description**: Deletes an existing note. Only the author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Note was successfully deleted |
  | 401  | Unauthorized     | Authentication failed |
  | 403  | Forbidden        | User not authorized to delete the note (e.g., not the author) |
  | 404  | Not Found        | Note does not exist or is not accessible to the user |

### 4. Search Notes
- **Description**: Searches for notes within the user's household based on provided filters. If no filters are given, all notes in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search
  ```
- **Request Body Example**: The request body is optional. Below is an example with all possible attributes for filtering.
  ```jsonc
  {
    "id":         123,                    // Optional: Positive integer; filters by specific note ID
    "title":      "Meeting",              // Optional: String with at least 1 character; filters by note title
    "visibility": "PUBLIC",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); filters by visibility
    "project_id": 456,                    // Optional: Positive integer; filters by project ID
    "author_id":  789,                    // Optional: Positive integer; filters by author ID
    "active":     true                    // Optional: Boolean; filters by active status (true or false)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Notes matching the search criteria were successfully returned |
  | 400  | Bad Request      | Invalid input data in the search criteria |
  | 401  | Unauthorized     | Authentication failed |
  | 404  | Not Found        | No notes found matching the criteria (e.g., specific ID not found) |

### 5. Add Contributor to Note
- **Description**: Adds a contributor to an existing note. Only the author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors
  ```
- **Request Body Example**: The request body must include the member ID to add.
  ```jsonc
  {
    "member_id": 123                       // Required: Positive integer; ID of the member to add as a contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Contributor was successfully added to the note |
  | 400  | Bad Request      | Invalid input, such as the member already being a contributor or invalid ID |
  | 401  | Unauthorized     | Authentication failed |
  | 403  | Forbidden        | User not authorized to add contributors (e.g., neither author nor the member) |
  | 404  | Not Found        | Note or member does not exist |

### 6. Remove Contributor from Note
- **Description**: Removes a contributor from an existing note. Only the author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the member ID is part of the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Contributor was successfully removed from the note |
  | 400  | Bad Request      | Invalid input, such as the member not being a contributor |
  | 401  | Unauthorized     | Authentication failed |
  | 403  | Forbidden        | User not authorized to remove contributors (e.g., neither author nor the member) |
  | 404  | Not Found        | Note or member does not exist |

## Error Handling
When using the Notes API, users may encounter various errors. Here are common issues and troubleshooting steps:

- **400 Bad Request**: Occurs when input data is invalid, such as providing non-existent member or tag IDs. Ensure all IDs are correct and exist in the system by verifying through the search or members endpoints before use.
- **401 Unauthorized**: Indicates authentication failure. Check that the user is logged in and has a valid session; refer to the Security Guide for authentication troubleshooting.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update or delete a note they did not author. Confirm the user's role and ensure they are the note's author or have appropriate access.
- **404 Not Found**: Returned if the note or related entities (e.g., members, tags) do not exist. Verify the IDs and use the search endpoint to list available notes before proceeding.
- **General Advice**: Always handle errors gracefully in your application by checking response codes and messages. If persistent issues occur, ensure the household is selected and the API paths are correctly formatted with trailing slashes if applicable.

## Tips and Tricks
To make the most of the Notes API, consider the following best practices:

- Use the search endpoint with an empty request body to retrieve all notes in the household efficiently.
- For updates, provide only the fields that need to change to minimize data transfer and avoid overwriting unintended values.
- Validate member and tag IDs beforehand using the relevant endpoints (e.g., search for members or tags) to prevent 400 errors.
- Leverage visibility settings to control access, ensuring notes are shared appropriately within the household.
- When adding or removing contributors, remember that only the author or the contributor can perform these actions, promoting secure collaboration.