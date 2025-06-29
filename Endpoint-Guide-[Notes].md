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
The Notes endpoint enables users to manage notes within their household in the Neatly system. Notes support collaboration through features like contributors and tags, helping to organize and share information effectively among household members.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with notes. All endpoints require proper authentication to ensure data security and relevance.

### 1. Create a Note
- **Description**: Create a new note associated with the user's household. The note can include details like title, content, and optional contributors or tags for collaboration.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example** (in JSON format, using JSONC for comments):
  ```jsonc
  {
    "title":        "Example Note",       // Required: string with at least 1 character
    "visibility":   "PUBLIC",             // Optional: defaults to PUBLIC, must be a valid visibility value (e.g., "PUBLIC", "PRIVATE")
    "description":  "A short description", // Optional: string with at least 1 character
    "content":      "Detailed note content", // Optional: string with at least 1 character
    "project_id":   123,                  // Optional: positive integer representing a project ID
    "contributors": [1, 2],               // Optional: list of positive integers representing member IDs, defaults to empty list
    "tags":         [101, 102]            // Optional: list of positive integers representing tag IDs, defaults to empty list
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |

### 2. Update a Note
- **Description**: Update an existing note's details, such as title, content, or contributors. Only the note's author can perform this action, and only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example** (in JSON format, using JSONC for comments; all fields are optional):
  ```jsonc
  {
    "title":        "Updated Title",      // Optional: string with at least 1 character
    "visibility":   "PRIVATE",            // Optional: must be a valid visibility value (e.g., "PUBLIC", "PRIVATE")
    "description":  "Updated description", // Optional: string with at least 1 character
    "content":      "Updated content",    // Optional: string with at least 1 character
    "project_id":   456,                  // Optional: positive integer representing a project ID
    "contributors": [3, 4],               // Optional: list of positive integers representing member IDs
    "tags":         [103, 104]            // Optional: list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User is not authorized to update the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 3. Delete a Note
- **Description**: Delete an existing note from the system. Only the note's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 4. Search Notes
- **Description**: Search for notes within the user's household based on various filters. If no filters are provided, all notes in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example** (in JSON format, using JSONC for comments; all fields are optional):
  ```jsonc
  {
    "id":          1,                     // Optional: positive integer representing a specific note ID
    "title":       "Meeting Notes",       // Optional: string with at least 1 character for title search
    "visibility":  "PUBLIC",              // Optional: must be a valid visibility value (e.g., "PUBLIC", "PRIVATE")
    "project_id":  123,                   // Optional: positive integer representing a project ID
    "author_id":   5,                     // Optional: positive integer representing an author member ID
    "active":      true                   // Optional: boolean indicating whether the note is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Notes matching the search criteria were successfully returned. |
  | 404  | Not Found     | No notes found matching the criteria, such as an invalid note ID. |

### 5. Add Contributor to Note
- **Description**: Add a contributor to an existing note. Only the note's author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example** (in JSON format, using JSONC for comments):
  ```jsonc
  {
    "member_id":  2                       // Required: positive integer representing the member ID to add as a contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note. |
  | 400  | Bad Request   | Member is already a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to add contributors to this note. |
  | 404  | Not Found     | Note or member does not exist. |

### 6. Delete Contributor from Note
- **Description**: Remove a contributor from an existing note. Only the note's author or the contributor themselves can perform this action.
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
  | 400  | Bad Request   | Member is not a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to remove contributors from this note. |
  | 404  | Not Found     | Note or member does not exist. |

## Error Handling
Common errors when using the Notes endpoints include:
- **400 Bad Request**: Occurs when invalid data is provided, such as non-existent IDs for contributors, tags, or other resources. To troubleshoot, verify that all IDs are correct and exist in the system.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the note's author. Ensure the user is authorized for the action and has the correct role.
- **404 Not Found**: Indicates that a resource, like a note or member, does not exist or is not accessible in the user's household. Check that the IDs and household context are accurate.
Always review the response details for specific error messages to identify the issue.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve notes, reducing the need for broad queries.
- When creating or updating notes, leverage contributors and tags to improve collaboration and organization within the household.
- Validate all IDs (e.g., note, member, tag) before making requests to minimize errors.
- For partial updates, only include the fields that need to be changed in the request body to avoid overwriting unintended data.
- If frequently managing contributors, consider using the add and remove endpoints separately for better control and error handling.