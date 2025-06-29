## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Note](#1-create-a-note)
  - [2. Update a Note](#2-update-a-note)
  - [3. Delete a Note](#3-delete-a-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Delete Contributor from Note](#6-delete-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Notes endpoint allows users to manage notes within their household, facilitating collaboration and organization. Notes can be created, updated, deleted, searched, and shared with contributors, making it easier to track information in a shared environment. This feature supports tasks like recording meeting notes or project details, with options for visibility and tagging.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Note

- **Description**: This endpoint is used to create a new note associated with the user's household. The note includes details like title, content, and optional contributors or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body**: A JSON object is required. The example below includes all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: String, minimum length 1
    "visibility":   "PUBLIC",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description":  "Notes from team meeting", // Optional: String, minimum length 1
    "content":      "Detailed content here",   // Optional: String, minimum length 1
    "project_id":   123,                   // Optional: Positive integer, ID of a project
    "contributors": [1, 2],                // Optional: List of positive integers, IDs of members
    "tags":         [101, 102]             // Optional: List of positive integers, IDs of tags
  }
  ```
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 201  | Created             | Note created successfully. |
  | 400  | Bad Request         | Invalid contributor or tag IDs provided. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User lacks permission, such as no household selected. |

### 2. Update a Note

- **Description**: This endpoint allows updating an existing note's details, such as title or contributors. Only the note's author can make changes, and only provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body**: A JSON object is required. All fields are optional for partial updates. The example below includes all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "title":        "Updated Meeting Notes", // Optional: String, minimum length 1
    "visibility":   "PRIVATE",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "description":  "Revised notes",         // Optional: String, minimum length 1
    "content":      "Updated detailed content", // Optional: String, minimum length 1
    "project_id":   456,                     // Optional: Positive integer, ID of a project
    "contributors": [3, 4],                  // Optional: List of positive integers, IDs of members
    "tags":         [103, 104]               // Optional: List of positive integers, IDs of tags
  }
  ```
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 200  | OK                  | Note updated successfully. |
  | 400  | Bad Request         | Invalid contributor or tag IDs provided. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User is not the note's author or lacks permission. |
  | 404  | Not Found           | Note does not exist or is not in the user's household. |

### 3. Delete a Note

- **Description**: This endpoint is used to delete an existing note. Only the note's author can perform this action, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path.
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 204  | No Content          | Note deleted successfully. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User is not the note's author or lacks permission. |
  | 404  | Not Found           | Note does not exist or is not in the user's household. |

### 4. Search Notes

- **Description**: This endpoint allows searching for notes within the user's household based on various filters. If no filters are provided, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body**: A JSON object is required. All fields are optional. The example below includes all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "id":          123,                  // Optional: Positive integer, ID of a specific note
    "title":       "Meeting",            // Optional: String, minimum length 1, for title-based search
    "visibility":  "PUBLIC",             // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "project_id":  456,                  // Optional: Positive integer, ID of a project
    "author_id":   789,                  // Optional: Positive integer, ID of the author
    "active":      true                  // Optional: Boolean, indicates if the note is active
  }
  ```
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 200  | OK                  | Notes found and returned successfully. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User lacks permission or no household selected. |
  | 404  | Not Found           | Specific note ID searched but not found. |

### 5. Add Contributor to Note

- **Description**: This endpoint adds a contributor to an existing note. Only the note's author or the contributor themselves can perform this action, and the member must exist in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body**: A JSON object is required. The example below includes all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "member_id":  123                    // Required: Positive integer, ID of the member to add
  }
  ```
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 201  | Created             | Contributor added successfully. |
  | 400  | Bad Request         | Member is already a contributor or invalid ID. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User is not authorized to add contributors. |
  | 404  | Not Found           | Note or member does not exist. |

### 6. Delete Contributor from Note

- **Description**: This endpoint removes a contributor from an existing note. Only the note's author or the contributor themselves can perform this action, and the member must be a current contributor.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path.
- **Responses**:

  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 204  | No Content          | Contributor removed successfully. |
  | 400  | Bad Request         | Member is not a contributor or invalid ID. |
  | 401  | Unauthorized        | Authentication failed. |
  | 403  | Forbidden           | User is not authorized to remove contributors. |
  | 404  | Not Found           | Note or member does not exist. |

## Error Handling

Common errors when using the Notes endpoints include authentication issues, invalid input, and resource not found scenarios. For example:

- **400 Bad Request**: Occurs when invalid data is provided, such as non-existent contributor or tag IDs. To troubleshoot, verify that all IDs are correct and exist in the system.
- **401 Unauthorized**: Indicates authentication failure. Ensure the user is logged in and the session is valid. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication steps.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the note's author or not having a household selected. Check user roles and household context.
- **404 Not Found**: Returned when a note or member ID does not exist. Confirm the IDs are accurate and belong to the user's household.

Always review the response details for specific error messages, which provide clues for resolution. Testing with minimal requests can help isolate issues.

## Tips and Tricks

- Use the search endpoint with specific filters to efficiently retrieve notes, such as by title or project ID, to avoid fetching unnecessary data.
- Validate contributor and tag IDs before sending requests to reduce errors, especially when adding or updating notes.
- For updates, provide only the fields that need to change to minimize data transfer and potential conflicts.
- When creating notes, consider setting visibility appropriately to control access within the household.
- If encountering frequent authentication errors, ensure the household is selected in the user's session, as required for all operations.