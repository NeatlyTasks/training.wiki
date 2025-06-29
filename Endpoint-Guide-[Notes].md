## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Note](#1-create-a-note)
  - [2. Update a Note](#2-update-a-note)
  - [3. Delete a Note](#3-delete-a-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Remove Contributor from Note](#6-remove-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Notes endpoint in the Neatly backend API enables users to manage notes within their household, facilitating collaboration and organization. Notes can be created, updated, deleted, searched, and shared with contributors, making it easier to track information and tasks. This endpoint supports features like associating notes with projects, tags, and household members, enhancing productivity.

Authentication is required for all operations and is handled as described in the [Security Guide](Endpoint-Guide-[Security]). Users must be logged in and have a household selected to access these endpoints.

## Endpoints

This section details the available endpoints for managing notes. Each endpoint requires authentication, and the user must be logged in with a household selected.

### 1. Create a Note

- **Description**: This endpoint allows users to create a new note associated with their household. The note is automatically linked to the user as the author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: The request body must be in JSON format. All attributes are based on the schema, with required fields marked accordingly.
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: The title of the note (string, min length 1)
    "visibility":   "PUBLIC",              // Optional: The visibility setting (e.g., "PUBLIC", "PRIVATE"), defaults to PUBLIC
    "description":  "Notes from team meeting", // Optional: A brief description of the note (string, min length 1)
    "content":      "Detailed discussion points", // Optional: The full content of the note (string, min length 1)
    "project_id":   123,                   // Optional: ID of the associated project (positive integer)
    "contributors": [1, 2],                // Optional: List of member IDs to add as contributors (array of positive integers)
    "tags":         [101, 102]             // Optional: List of tag IDs to associate with the note (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The note was successfully created.       |
  | 400  | Bad Request   | Invalid contributor or tag IDs provided. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found (e.g., invalid IDs).  |

### 2. Update a Note

- **Description**: This endpoint allows the note's author to update an existing note. Only the provided fields are modified, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: The request body is optional for partial updates. All fields are optional based on the schema.
  ```jsonc
  {
    "title":        "Updated Title",       // Optional: The title of the note (string, min length 1)
    "visibility":   "PRIVATE",             // Optional: The visibility setting (e.g., "PUBLIC", "PRIVATE")
    "description":  "Updated description", // Optional: A brief description of the note (string, min length 1)
    "content":      "Updated content",     // Optional: The full content of the note (string, min length 1)
    "project_id":   456,                   // Optional: ID of the associated project (positive integer)
    "contributors": [3, 4],                // Optional: List of member IDs to update contributors (array of positive integers)
    "tags":         [103, 104]             // Optional: List of tag IDs to update tags (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The note was successfully updated.       |
  | 400  | Bad Request   | Invalid contributor or tag IDs provided. |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | The note does not exist or is inaccessible. |

### 3. Delete a Note

- **Description**: This endpoint allows the note's author to delete an existing note from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed, as the note ID is provided in the path parameter.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The note was successfully deleted.       |
  | 403  | Forbidden     | User is not the author or not authorized. |
  | 404  | Not Found     | The note does not exist or is inaccessible. |

### 4. Search Notes

- **Description**: This endpoint allows users to search for notes within their household based on various filters. If no filters are provided, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example**: The request body is used to specify search criteria. All fields are optional.
  ```jsonc
  {
    "id":          123,                    // Optional: The ID of a specific note (positive integer)
    "title":       "Meeting",              // Optional: Filter by note title (string, min length 1)
    "visibility":  "PUBLIC",               // Optional: Filter by visibility setting (e.g., "PUBLIC", "PRIVATE")
    "project_id":  456,                    // Optional: Filter by project ID (positive integer)
    "author_id":   789,                    // Optional: Filter by author ID (positive integer)
    "active":      true                    // Optional: Filter by active status (boolean)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The list of matching notes was returned. |
  | 400  | Bad Request   | Invalid request parameters provided.     |
  | 403  | Forbidden     | User is not authorized to perform the search. |
  | 404  | Not Found     | No notes match the search criteria.      |

### 5. Add Contributor to Note

- **Description**: This endpoint allows the note's author or the contributor themselves to add a member as a contributor to an existing note.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example**: The request body must include the member ID to add.
  ```jsonc
  {
    "member_id":  123                      // Required: The ID of the member to add as a contributor (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The contributor was successfully added.  |
  | 400  | Bad Request   | The member is already a contributor or invalid ID. |
  | 403  | Forbidden     | User is not the author or the contributor. |
  | 404  | Not Found     | The note or member does not exist.       |

### 6. Remove Contributor from Note

- **Description**: This endpoint allows the note's author or the contributor themselves to remove a member from the note's contributors list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as the note ID and member ID are provided in the path parameters.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The contributor was successfully removed. |
  | 400  | Bad Request   | The member is not a contributor or invalid ID. |
  | 403  | Forbidden     | User is not the author or the contributor. |
  | 404  | Not Found     | The note or member does not exist.       |

## Error Handling

Common errors when using the Notes endpoints include authentication issues, invalid input, and authorization failures. Below are typical HTTP error codes and troubleshooting steps:

- **400 Bad Request**: Occurs when invalid data is provided, such as non-existent member or tag IDs. Troubleshooting: Verify all IDs are correct and exist in the system by checking through other endpoints or the user interface.
  
- **403 Forbidden**: Indicates the user lacks permission, such as not being the note's author. Troubleshooting: Ensure the user is logged in with the correct household and has the necessary role (e.g., author of the note).
  
- **404 Not Found**: Happens when a resource like a note or member does not exist. Troubleshooting: Confirm the IDs are valid and the resource is accessible within the current household.
  
- **401 Unauthorized**: May occur if authentication fails. Troubleshooting: Refer to the [Security Guide](Endpoint-Guide-[Security]) for proper authentication setup.

Always check the response body for detailed error messages, which provide specific reasons for the failure. Testing endpoints with valid data first can help isolate issues.

## Tips and Tricks

- Use the search endpoint with an empty request body to retrieve all notes in the household efficiently.
- When creating or updating notes, validate contributor and tag IDs beforehand using other API endpoints to avoid 400 errors.
- For collaborative workflows, leverage the add and remove contributor endpoints to manage access dynamically.
- Consider using the visibility field to control note accessibility, such as setting to "PRIVATE" for sensitive information.
- Batch updates can be achieved by using the update endpoint with only the fields that need changing, reducing unnecessary data transfer.