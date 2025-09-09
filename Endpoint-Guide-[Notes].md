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
The following summarizes key changes to the Notes API based on the most recent commits affecting the API and schema files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **September 09, 2025**:
  - Added field validation in note schemas to convert empty strings to null for optional fields like description and content. **Breaking Change:** If your application sends empty strings for these fields, they may now be treated as null, requiring updates to handle null values in requests and responses.
- **August 24, 2025**:
  - Updated internal comments in the note models for better clarity; no changes to API endpoints, schemas, or behavior.
- **August 08, 2025**:
  - Made minor corrections to schema definitions; no functional impact on API usage or endpoints.

## Overview
The Notes API enables users to manage notes within their household, supporting creation, updates, deletion, and searching to facilitate collaboration and organization. This helps in keeping track of important information efficiently.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Note
- **Description**: Creates a new note associated with the user's household. The note is linked to the current user as the author, and optional contributors and tags can be specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: A JSON object based on the note creation schema. All possible attributes are shown with example values and constraints.
  ```jsonc
  {
    "title":       "Meeting Notes",          // Required: The title of the note, must be a non-empty string
    "visibility":  "PUBLIC",                 // Optional: The visibility setting, defaults to PUBLIC if omitted. Possible values: PUBLIC, PRIVATE
    "description": "Notes from the team meeting", // Optional: A short description of the note
    "content":     "Detailed content here",  // Optional: The full content of the note
    "project_id":  123,                      // Optional: ID of the associated project, must be a positive integer
    "contributors": [1, 2],                  // Optional: List of member IDs to add as contributors, must be valid household member IDs
    "tags":        [101, 102]                // Optional: List of tag IDs to associate with the note, must be valid tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created |
  | 400  | Bad Request   | Invalid contributor or tag IDs provided |
  | 403  | Forbidden     | User lacks permission to perform the action |
  | 404  | Not Found     | Resource not found, such as invalid household |

### 2. Update Note
- **Description**: Updates an existing note. Only the author can make changes, and only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: A JSON object for partial updates. All fields are optional, with example values and constraints.
  ```jsonc
  {
    "title":        "Updated Meeting Notes", // Optional: The new title of the note, must be a non-empty string if provided
    "visibility":   "PRIVATE",               // Optional: The new visibility setting. Possible values: PUBLIC, PRIVATE
    "description":  "Revised description",   // Optional: The new short description
    "content":      "Updated detailed content", // Optional: The new full content
    "project_id":   456,                     // Optional: The new project ID, must be a positive integer
    "contributors": [2, 3],                  // Optional: List of member IDs to update contributors, must be valid household member IDs
    "tags":         [102, 103]               // Optional: List of tag IDs to update tags, must be valid tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated |
  | 400  | Bad Request   | Invalid contributor or tag IDs provided |
  | 403  | Forbidden     | User is not the author or lacks permission |
  | 404  | Not Found     | Note does not exist or is not in the user's household |

### 3. Delete Note
- **Description**: Deletes an existing note. Only the author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted |
  | 403  | Forbidden     | User is not the author or lacks permission |
  | 404  | Not Found     | Note does not exist or is not in the user's household |

### 4. Search Notes
- **Description**: Searches for notes within the user's household based on provided filters. If no filters are given, all notes in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search
  ```
- **Request Body Example**: A JSON object with optional search criteria. All possible attributes are shown with example values and constraints.
  ```jsonc
  {
    "id":         123,                       // Optional: Specific note ID to retrieve a single note, must be a positive integer
    "title":      "Meeting",                 // Optional: Filter by note title, must be a non-empty string
    "visibility": "PUBLIC",                  // Optional: Filter by visibility setting. Possible values: PUBLIC, PRIVATE
    "project_id": 456,                       // Optional: Filter by project ID, must be a positive integer
    "author_id":  789,                       // Optional: Filter by author ID, must be a positive integer
    "active":     true                       // Optional: Filter by active status, must be a boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Notes matching the search criteria were successfully returned |
  | 400  | Bad Request   | Invalid search parameters provided |
  | 404  | Not Found     | No notes found matching the criteria, such as a specific ID |

### 5. Add Contributor to Note
- **Description**: Adds a contributor to an existing note. The author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors
  ```
- **Request Body Example**: A JSON object specifying the member to add.
  ```jsonc
  {
    "member_id": 123                        // Required: ID of the member to add as a contributor, must be a positive integer and a valid household member
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note |
  | 400  | Bad Request   | Member is already a contributor or invalid member ID |
  | 403  | Forbidden     | User is not the author or the contributor being added |
  | 404  | Not Found     | Note or member does not exist |

### 6. Remove Contributor from Note
- **Description**: Removes a contributor from an existing note. The author or the contributor themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed from the note |
  | 400  | Bad Request   | Member is not a contributor or invalid member ID |
  | 403  | Forbidden     | User is not the author or the contributor being removed |
  | 404  | Not Found     | Note or member does not exist |

## Error Handling
Common errors when using the Notes API include:
- **400 Bad Request**: Occurs when invalid data is sent, such as non-existent IDs for contributors or tags. Troubleshooting: Validate all IDs against the Members or Tags API before sending requests.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to edit a note not authored by them. Troubleshooting: Ensure the user is authenticated and has the correct role or ownership.
- **404 Not Found**: Raised when a resource like a note or member does not exist. Troubleshooting: Check that the note ID or member ID is correct and belongs to the user's household.
- **General Authentication Errors**: If authentication fails, refer to the Security Guide for troubleshooting login and household selection issues.

## Tips and Tricks
- Use the Search Notes endpoint with filters to efficiently retrieve specific notes, reducing the need for multiple requests.
- Always validate IDs for contributors, tags, and projects using their respective APIs before including them in requests to avoid 400 errors.
- For updates, provide only the fields that need changing to minimize data transfer and potential errors.
- When adding or removing contributors, ensure the member is part of the same household to prevent authorization issues.
- Leverage the visibility field to control access; set notes to PRIVATE when sensitive information is involved.