## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Note](#1-create-note)
  - [2. Update Note](#2-update-note)
  - [3. Delete Note](#3-delete-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Delete Contributor from Note](#6-delete-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Notes` API in the last 3 commits.

## Overview
The Notes API enables users to manage notes within their household, facilitating collaboration, information sharing, and organization. It supports creating, updating, deleting, searching, and managing contributors for notes, which is useful for team-based projects or personal record-keeping.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Note
- **Description**: This endpoint allows users to create a new note associated with their household. The note includes details like title, visibility, and optional attributes such as contributors and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title":        "Meeting Notes",          // Required field; string with minimum length of 1
    "visibility":   "PUBLIC",                 // Optional field; defaults to PUBLIC, must be a valid visibility enum (e.g., PUBLIC, PRIVATE)
    "description":  "Notes from team meeting", // Optional field; string with minimum length of 1
    "content":      "Detailed discussion...",  // Optional field; string with minimum length of 1
    "project_id":   123,                      // Optional field; positive integer representing a project ID
    "contributors": [1, 2],                   // Optional field; list of positive integers representing member IDs
    "tags":         [101, 102]                // Optional field; list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Note was successfully created. |
  | 400  | Bad Request      | Invalid input, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden        | User lacks permission to perform the action. |
  | 404  | Not Found        | Resource not found, though typically not applicable here. |

### 2. Update Note
- **Description**: This endpoint allows users to update an existing note's details, such as title or contributors. Only the note's author can make changes, and updates are partial, meaning only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title":        "Updated Meeting Notes",  // Optional field; string with minimum length of 1
    "visibility":   "PRIVATE",                // Optional field; must be a valid visibility enum (e.g., PUBLIC, PRIVATE)
    "description":  "Revised notes",          // Optional field; string with minimum length of 1
    "content":      "Updated content...",     // Optional field; string with minimum length of 1
    "project_id":   456,                      // Optional field; positive integer representing a project ID
    "contributors": [2, 3],                   // Optional field; list of positive integers representing member IDs
    "tags":         [102, 103]                // Optional field; list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Note was successfully updated. |
  | 400  | Bad Request      | Invalid input, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden        | User is not the author or lacks permission. |
  | 404  | Not Found        | Note does not exist or is not in the user's household. |

### 3. Delete Note
- **Description**: This endpoint allows users to delete an existing note. Only the note's author can perform this action, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed, as the note ID is provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Note was successfully deleted. |
  | 403  | Forbidden        | User is not the author or lacks permission. |
  | 404  | Not Found        | Note does not exist or is not in the user's household. |

### 4. Search Notes
- **Description**: This endpoint allows users to search for notes within their household based on various filters. If no filters are provided, it returns all notes in the household. Specifying an ID returns a single note if found.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "id":         123,                        // Optional field; positive integer for a specific note ID
    "title":      "Meeting",                  // Optional field; string with minimum length of 1 for title filter
    "visibility": "PUBLIC",                   // Optional field; must be a valid visibility enum (e.g., PUBLIC, PRIVATE)
    "project_id": 456,                        // Optional field; positive integer for project ID filter
    "author_id":  789,                        // Optional field; positive integer for author ID filter
    "active":     true                        // Optional field; boolean to filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | List of notes matching the search criteria. |
  | 400  | Bad Request      | Invalid input in the search criteria. |
  | 404  | Not Found        | Specific note ID not found. |

### 5. Add Contributor to Note
- **Description**: This endpoint allows users to add a contributor to an existing note. Only the note's author or the contributor themselves can perform this action, and the member must exist in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "member_id":  123                         // Required field; positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Contributor was successfully added. |
  | 400  | Bad Request      | Member is already a contributor or invalid ID. |
  | 403  | Forbidden        | User is not authorized to add contributors. |
  | 404  | Not Found        | Note or member does not exist. |

### 6. Delete Contributor from Note
- **Description**: This endpoint allows users to remove a contributor from an existing note. Only the note's author or the contributor themselves can perform this action, and the member must be a current contributor.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as the note ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Contributor was successfully removed. |
  | 400  | Bad Request      | Member is not a contributor or invalid ID. |
  | 403  | Forbidden        | User is not authorized to remove contributors. |
  | 404  | Not Found        | Note or member does not exist. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid, such as non-existent IDs for contributors or tags. To troubleshoot, verify that all IDs are correct and exist in the system by using the search endpoint first.
- **403 Forbidden**: Happens when the user lacks permission, e.g., not being the note's author. Ensure the user is authenticated and has the appropriate role; check authentication status via the security guide.
- **404 Not Found**: Triggered when a note or member does not exist in the household. Confirm the IDs are valid by querying existing resources before attempting operations.
- **General Advice**: Always handle errors gracefully in your application by catching these responses and providing user-friendly messages. For household-specific errors, ensure the user has selected a household before making requests.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve notes, such as filtering by title or project ID, to avoid fetching unnecessary data.
- When creating or updating notes, include contributors and tags only if they are relevant, as they help in collaboration but may require additional validation.
- For bulk operations, consider using the search endpoint to list notes first, then perform updates or deletions individually for better control and error handling.
- Test endpoints with minimal required fields first to understand the default behaviors, like visibility settings.
- Keep note IDs and member IDs consistent across requests by storing them in your application state after initial retrieval.