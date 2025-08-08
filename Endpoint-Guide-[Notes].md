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
- August 03, 2025:
  - Added trailing slash to all endpoint paths for consistency; **Breaking Change:** Update API calls to include trailing slashes (e.g., /notes/{note_id}/ instead of /notes/{note_id}).
- July 11, 2025:
  - Fixed docstring in the create note endpoint; no functional changes.
  - Fixed docstring in the create note endpoint; no functional changes.

## Overview
The Notes endpoint allows users to create, update, delete, and search notes within their household. Notes support collaboration through contributors and tags, helping with organization and sharing of information. This feature is beneficial for teams or families to document ideas, tasks, or discussions in a structured way.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Note
- **Description:** Create a new note associated with the user's household. The note is linked to the current user as the author and can include contributors and tags.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  POST /notes
  ```
- **Request body example:** (JSON payload with all possible attributes)
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: String with min length 1
    "visibility":   "PUBLIC",              // Optional: Enum (e.g., "PUBLIC", "PRIVATE"), default is PUBLIC
    "description":  "Discussion points",   // Optional: String
    "content":      "Detailed content",    // Optional: String
    "project_id":   123,                   // Optional: Positive integer, ID of a project
    "contributors": [1, 2],                // Optional: List of member IDs
    "tags":         [3, 4]                 // Optional: List of tag IDs
  }
  ```
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Note created successfully |
  | 400  | Bad Request  | Invalid input data, e.g., invalid member or tag IDs |
  | 403  | Forbidden    | Not authorized to perform the action |
  | 404  | Not Found    | Resource not found, e.g., invalid IDs in request |

### 2. Update a Note
- **Description:** Update an existing note's details. Only the note's author can make changes, and only provided fields are updated.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  PUT /notes/{note_id}/
  ```
- **Request body example:** (JSON payload with all possible attributes; all fields are optional for partial updates)
  ```jsonc
  {
    "title":        "Updated Title",       // Optional: String with min length 1
    "visibility":   "PRIVATE",             // Optional: Enum (e.g., "PUBLIC", "PRIVATE")
    "description":  "Updated description", // Optional: String
    "content":      "Updated content",     // Optional: String
    "project_id":   456,                   // Optional: Positive integer, ID of a project
    "contributors": [1, 3],                // Optional: List of member IDs
    "tags":         [4, 5]                 // Optional: List of tag IDs
  }
  ```
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | Note updated successfully |
  | 400  | Bad Request  | Invalid input data, e.g., invalid member or tag IDs |
  | 403  | Forbidden    | Not authorized to edit the note |
  | 404  | Not Found    | Note not found or not in the user's household |

### 3. Delete a Note
- **Description:** Delete an existing note. Only the note's author can perform this action.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  DELETE /notes/{note_id}/
  ```
- **Request body:** No JSON body is needed as the note ID is provided in the path.
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Note deleted successfully |
  | 403  | Forbidden    | Not authorized to delete the note |
  | 404  | Not Found    | Note not found or not in the user's household |

### 4. Search for Notes
- **Description:** Search for notes within the user's household based on provided filters. If no filters are given, all notes in the household are returned.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  POST /notes/search/
  ```
- **Request body example:** (JSON payload with all possible attributes; all fields are optional)
  ```jsonc
  {
    "id":         123,         // Optional: Positive integer, ID of a specific note
    "title":      "Meeting",   // Optional: String to match note title
    "visibility": "PUBLIC",    // Optional: Enum (e.g., "PUBLIC", "PRIVATE")
    "project_id": 456,         // Optional: Positive integer, ID of a project
    "author_id":  789,         // Optional: Positive integer, ID of the author
    "active":     true         // Optional: Boolean, filter by active status
  }
  ```
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 200  | OK           | List of notes matching the search criteria |
  | 400  | Bad Request  | Invalid input data |
  | 403  | Forbidden    | Not authorized to perform the search |
  | 404  | Not Found    | Specific note ID not found if provided |

### 5. Add a Contributor to a Note
- **Description:** Add a member as a contributor to an existing note. Only the note's author or the member being added can perform this action.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request body example:** (JSON payload with the required attribute)
  ```jsonc
  {
    "member_id": 123  // Required: Positive integer, ID of the member to add
  }
  ```
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 201  | Created      | Contributor added successfully |
  | 400  | Bad Request  | Invalid input or member already a contributor |
  | 403  | Forbidden    | Not authorized to add contributors |
  | 404  | Not Found    | Note or member not found |

### 6. Remove a Contributor from a Note
- **Description:** Remove a member from the contributors list of an existing note. Only the note's author or the member being removed can perform this action.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP method and path:**
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}/
  ```
- **Request body:** No JSON body is needed as the note ID and member ID are provided in the path.
- **HTTP responses:**
  | Code | Name          | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Contributor removed successfully |
  | 400  | Bad Request  | Member is not a contributor |
  | 403  | Forbidden    | Not authorized to remove contributors |
  | 404  | Not Found    | Note or member not found |

## Error Handling
- **400 Bad Request:** Occurs when input data is invalid, such as non-existent member or tag IDs. Troubleshooting: Verify all IDs are correct and exist in the system by querying relevant endpoints first.
- **403 Forbidden:** Happens when the user lacks permission, e.g., not the note's author or not authorized to edit. Troubleshooting: Ensure the user is logged in with the correct household and has the necessary role.
- **404 Not Found:** Returned when a resource like a note or member does not exist. Troubleshooting: Check that the ID is valid and belongs to the user's household using search endpoints.
- **401 Unauthorized:** May occur if authentication fails. Troubleshooting: Refer to the Security Guide for authentication requirements and ensure tokens are valid.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific notes without fetching all data.
- Validate member and tag IDs before making requests to avoid common 400 errors.
- When updating notes, provide only the fields that need to change to minimize data transfer and potential errors.
- Leverage contributors and tags for better collaboration; add them during creation or use dedicated endpoints for modifications.
- For large households, use the active filter in searches to focus on relevant notes and improve performance.