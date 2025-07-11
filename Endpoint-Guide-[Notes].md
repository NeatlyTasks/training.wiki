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
Based on the provided commit history for the last 3 commits, only one commit affected the Notes API. Summaries are presented in reverse chronological order, focusing on user-impacting changes.

- **July 11, 2025**
  - Minor update to the documentation of the create note endpoint. No functional changes or user impact.

No recent changes to the Notes schema in the last 3 commits.

## Overview
The Notes endpoint enables users to manage collaborative notes within their household, facilitating organization, sharing, and searching of information. This feature supports tasks like creating, updating, and deleting notes, as well as managing contributors and tags, making it ideal for team-based documentation.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Notes API. Each endpoint is designed for specific operations, with requirements for authentication, request formats, and expected responses.

### 1. Create Note
- **Description**: This endpoint allows users to create a new note associated with their household. It supports optional fields for contributors and tags, which must reference existing members and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /
  ```
- **Request Body Example**: A JSON object based on the request schema. All attributes are shown with example values and comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: String with at least 1 character; the title of the note
    "visibility":   "PUBLIC",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); defaults to PUBLIC if omitted
    "description":  "Notes from team meeting", // Optional: String with at least 1 character; brief description of the note
    "content":      "Detailed content here",    // Optional: String with at least 1 character; full content of the note
    "project_id":   123,                     // Optional: Positive integer; ID of an associated project
    "contributors": [1, 2],                  // Optional: List of positive integers; IDs of members to add as contributors
    "tags":         [101, 102]               // Optional: List of positive integers; IDs of tags to associate with the note
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created |
  | 400  | Bad Request   | Invalid input data, such as non-existent contributor or tag IDs |
  | 403  | Forbidden     | User not authorized to perform the action |

### 2. Update Note
- **Description**: This endpoint enables users to update an existing note. Only the provided fields are modified, allowing for partial updates. It includes validation for contributors and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /{note_id}
  ```
- **Request Body Example**: A JSON object based on the update schema. All fields are optional, with example values and comments indicating constraints.
  ```jsonc
  {
    "title":        "Updated Meeting Notes", // Optional: String with at least 1 character; updated title of the note
    "visibility":   "PRIVATE",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); updated visibility setting
    "description":  "Revised description",   // Optional: String with at least 1 character; updated brief description
    "content":      "Revised detailed content", // Optional: String with at least 1 character; updated full content
    "project_id":   456,                     // Optional: Positive integer; updated ID of an associated project
    "contributors": [3, 4],                  // Optional: List of positive integers; updated list of contributor IDs
    "tags":         [103, 104]               // Optional: List of positive integers; updated list of tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated |
  | 400  | Bad Request   | Invalid input data, such as non-existent contributor or tag IDs |
  | 403  | Forbidden     | User not authorized to update the note (must be the author) |
  | 404  | Not Found     | The specified note does not exist or is not accessible |

### 3. Delete Note
- **Description**: This endpoint allows users to delete an existing note. Only the note's author can perform this action, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{note_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted |
  | 403  | Forbidden     | User not authorized to delete the note (must be the author) |
  | 404  | Not Found     | The specified note does not exist or is not accessible |

### 4. Search Notes
- **Description**: This endpoint supports searching and filtering notes within the user's household based on various criteria. If no filters are provided, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /search/
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional, with example values and comments indicating constraints.
  ```jsonc
  {
    "id":          123,              // Optional: Positive integer; specific note ID to retrieve a single note
    "title":       "Meeting",        // Optional: String with at least 1 character; filter by note title
    "visibility":  "PUBLIC",         // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); filter by visibility
    "project_id":  456,              // Optional: Positive integer; filter by associated project ID
    "author_id":   789,              // Optional: Positive integer; filter by author ID
    "active":      true              // Optional: Boolean; filter by active status of the note
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of notes matching the search criteria |
  | 400  | Bad Request   | Invalid input data in the search criteria |
  | 404  | Not Found     | No notes match the search, or a specific ID was not found |

### 5. Add Contributor to Note
- **Description**: This endpoint allows adding a contributor to an existing note. Only the note's author or the contributor themselves can perform this action, with validation for member existence.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{note_id}/contributors/
  ```
- **Request Body Example**: A JSON object based on the contributor add schema. The field is required, with an example value and comment.
  ```jsonc
  {
    "member_id":  123                // Required: Positive integer; ID of the member to add as a contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note |
  | 400  | Bad Request   | Invalid input, such as the member already being a contributor or invalid ID |
  | 403  | Forbidden     | User not authorized to add contributors (must be the author or the member) |
  | 404  | Not Found     | The specified note or member does not exist |

### 6. Remove Contributor from Note
- **Description**: This endpoint enables removing a contributor from an existing note. Only the note's author or the contributor themselves can perform this action, with validation for member existence and current contribution status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed from the note |
  | 400  | Bad Request   | Invalid input, such as the member not being a contributor |
  | 403  | Forbidden     | User not authorized to remove contributors (must be the author or the member) |
  | 404  | Not Found     | The specified note or member does not exist |

## Error Handling
When using the Notes API, errors may occur due to invalid input, authorization issues, or resource not found. Here are common errors and troubleshooting steps:
- **400 Bad Request**: Indicates invalid data in the request, such as non-existent contributor or tag IDs. Ensure all IDs are valid by verifying them against the system's member and tag lists before sending the request.
- **403 Forbidden**: Occurs when the user lacks permission, for example, if they are not the note's author for update or delete operations. Confirm the user's role and ensure they are authorized for the action.
- **404 Not Found**: Happens when the specified note, member, or other resources do not exist. Double-check IDs and ensure the resource belongs to the user's household.
- **General Authentication Errors**: If authentication fails, review login status and household selection. Refer to the Security Guide for troubleshooting authentication issues.

## Tips and Tricks
- Use the search endpoint with specific filters (e.g., by title or author) to retrieve targeted results efficiently, reducing the need for multiple requests.
- When creating or updating notes, provide only necessary fields to keep requests concise and avoid unnecessary data validation errors.
- Validate contributor and tag IDs in advance using other API endpoints (if available) to prevent common 400 errors.
- For collaborative workflows, leverage the add and remove contributor endpoints to manage access dynamically without altering the core note data.
- If frequently updating notes, consider batching changes or using the search functionality to confirm note existence before modifications.