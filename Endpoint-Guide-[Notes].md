## Table of Contents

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

## Overview

The Notes endpoint provides functionality for managing notes within a household in the Neatly backend API. Notes are useful for storing and organizing information collaboratively, with features such as visibility settings, contributors, and tags. This allows users to share and manage content effectively. Authentication is required for all operations; refer to the Authentication Guide for details on how to authenticate requests.

## Endpoints

This section details the available endpoints for interacting with notes. Each endpoint requires proper authentication and handles specific operations related to note management.

### 1. Create Note

- **Description**: This endpoint allows users to create a new note associated with their household. The note includes details like title, visibility, and optional attributes such as contributors and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: The request body must be in JSON format. All attributes are based on the schema, with required fields marked accordingly.
  ```jsonc
  {
    "title":        "Meeting Notes",        // Required: String with minimum length of 1
    "visibility":   "PUBLIC",               // Optional: Visibility enum (e.g., PUBLIC, PRIVATE), default is PUBLIC
    "description":  "Notes from the team meeting", // Optional: String
    "content":      "Detailed content here",       // Optional: String
    "project_id":   123,                        // Optional: Positive integer representing project ID
    "contributors": [1, 2, 3],                  // Optional: List of positive integers representing member IDs
    "tags":         [101, 102]                  // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as invalid contributor or tag IDs. |

### 2. Update Note

- **Description**: This endpoint enables users to update an existing note. Only the provided fields are modified, allowing for partial updates. The user must be the note's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: The request body is optional for partial updates. All fields are based on the schema and can be omitted.
  ```jsonc
  {
    "title":        "Updated Meeting Notes",  // Optional: String with minimum length of 1
    "visibility":   "PRIVATE",                // Optional: Visibility enum (e.g., PUBLIC, PRIVATE)
    "description":  "Revised notes",          // Optional: String
    "content":      "Updated detailed content", // Optional: String
    "project_id":   456,                      // Optional: Positive integer representing project ID
    "contributors": [2, 3],                   // Optional: List of positive integers representing member IDs
    "tags":         [102, 103]                // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid contributor or tag IDs. |
  | 403  | Forbidden     | User is not authorized to update the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 3. Delete Note

- **Description**: This endpoint allows users to delete an existing note. Only the note's author can perform this action, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body Example**: No request body is needed as all required information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the note. |
  | 404  | Not Found     | Note does not exist or is not in the user's household. |

### 4. Search Notes

- **Description**: This endpoint allows users to search for notes within their household based on various filters. If no filters are provided, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example**: The request body is optional and contains search criteria. All fields are based on the schema and can be omitted.
  ```jsonc
  {
    "id":          123,                     // Optional: Positive integer representing note ID
    "title":       "Meeting",               // Optional: String with minimum length of 1
    "visibility":  "PUBLIC",                // Optional: Visibility enum (e.g., PUBLIC, PRIVATE)
    "project_id":  456,                     // Optional: Positive integer representing project ID
    "author_id":   789,                     // Optional: Positive integer representing author ID
    "active":      true                     // Optional: Boolean indicating if the note is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Notes matching the search criteria were successfully returned. |
  | 404  | Not Found     | No notes found matching the specified ID or criteria. |

### 5. Add Contributor to Note

- **Description**: This endpoint allows users to add a contributor to an existing note. The user must be the note's author or the contributor being added, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example**: The request body must contain the member ID to add.
  ```jsonc
  {
    "member_id":  123                       // Required: Positive integer representing member ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note. |
  | 400  | Bad Request   | Member is already a contributor or invalid input. |
  | 403  | Forbidden     | User is not authorized to add contributors. |
  | 404  | Not Found     | Note or member does not exist. |

### 6. Delete Contributor from Note

- **Description**: This endpoint allows users to remove a contributor from an existing note. The user must be the note's author or the contributor being removed, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body Example**: No request body is needed as all required information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed from the note. |
  | 400  | Bad Request   | Member is not a contributor. |
  | 403  | Forbidden     | User is not authorized to remove contributors. |
  | 404  | Not Found     | Note or member does not exist. |

## Error Handling

When using the Notes endpoints, various HTTP error codes may be returned. Common errors include:

- **400 Bad Request**: This occurs when the input data is invalid, such as providing non-existent contributor or tag IDs. To troubleshoot, verify that all IDs are correct and exist in the system, and ensure the request body adheres to the schema constraints.
  
- **403 Forbidden**: This indicates a lack of permission, such as attempting to update or delete a note without being the author. Ensure you are authenticated as the correct user and have the necessary roles or ownership.

- **404 Not Found**: This error is returned when a resource, like a note or member, does not exist or is not accessible in the user's household. Check that the IDs in the path or request body are valid and that the resource belongs to the current household.

- **Other Errors**: Less common errors, such as 500 Internal Server Error, may occur due to server issues. In such cases, retry the request after a short delay or contact support if the problem persists. Always include error details from the response in troubleshooting reports.

## Tips and Tricks

- **Efficient Searching**: Use the Search Notes endpoint with specific filters (e.g., title or visibility) to retrieve targeted results quickly. An empty request body returns all notes in the household, which is useful for initial data retrieval.

- **Handling Optional Fields**: When creating or updating notes, only include required fields like title in the request body to minimize errors. For updates, leverage partial updates by omitting unchanged fields to avoid overwriting data accidentally.

- **ID Management**: Ensure that contributor and tag IDs are valid before sending requests, as invalid IDs commonly cause 400 errors. Fetch available IDs through other API endpoints if needed.

- **Best Practices**: Always test endpoints in a development environment first. Use consistent naming conventions for notes and consider setting appropriate visibility levels to control access within the household.