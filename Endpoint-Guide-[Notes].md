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

The Notes endpoint allows users to manage notes within the Neatly backend API, facilitating collaboration and organization in a household context. Notes can be created, updated, deleted, searched, and managed with contributors and tags, making it easier to share information and track details across household members. This feature supports tasks like recording meeting notes, assigning contributors, and filtering content for better productivity.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with notes. Each endpoint requires authentication to ensure data security and relevance.

### 1. Create Note

- **Description**: This endpoint is used to create a new note associated with the user's household. It supports adding contributors and tags during creation.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: The request body must be in JSON format. All attributes are based on the schema, with required fields marked accordingly.
  ```jsonc
  {
    "title":        "Meeting Notes",          // Required: String, minimum length 1
    "visibility":   "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default is PUBLIC
    "description":  "Notes from the weekly meeting", // Optional: String, minimum length 1
    "content":      "Detailed content here",  // Optional: String, minimum length 1
    "project_id":   123,                      // Optional: Positive integer representing a project ID
    "contributors": [1, 2],                   // Optional: List of positive integers representing member IDs
    "tags":         [101, 102]                // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created      | Note was successfully created. |
  | 400  | Bad Request  | Invalid input data, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden    | User is not authorized to perform the action. |
  | 404  | Not Found    | Resource not found, such as invalid household. |

### 2. Update Note

- **Description**: This endpoint allows updating an existing note's details. Only the note's author can make changes, and updates can be partial, affecting only the provided fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: The request body is optional for partial updates. All fields are based on the schema and can be omitted if no change is needed.
  ```jsonc
  {
    "title":        "Updated Meeting Notes",  // Optional: String, minimum length 1
    "visibility":   "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "description":  "Revised notes",          // Optional: String, minimum length 1
    "content":      "Updated detailed content", // Optional: String, minimum length 1
    "project_id":   456,                      // Optional: Positive integer representing a project ID
    "contributors": [2, 3],                   // Optional: List of positive integers representing member IDs
    "tags":         [102, 103]                // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Note was successfully updated. |
  | 400  | Bad Request  | Invalid input data, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden    | User is not authorized to edit the note. |
  | 404  | Not Found    | Note does not exist or is not in the user's household. |

### 3. Delete Note

- **Description**: This endpoint is used to delete an existing note. Only the note's author can perform this action, and the note must belong to the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content   | Note was successfully deleted. |
  | 403  | Forbidden    | User is not authorized to delete the note. |
  | 404  | Not Found    | Note does not exist or is not in the user's household. |

### 4. Search Notes

- **Description**: This endpoint enables searching for notes within the user's household based on various filters. It returns matching notes or a single note if an ID is specified. An empty request body retrieves all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example**: The request body is optional and contains search criteria. All fields are based on the schema and can be omitted.
  ```jsonc
  {
    "id":          123,                       // Optional: Positive integer representing a note ID
    "title":       "Meeting",                 // Optional: String, minimum length 1
    "visibility":  "PUBLIC",                  // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "project_id":  456,                       // Optional: Positive integer representing a project ID
    "author_id":   789,                       // Optional: Positive integer representing a member ID
    "active":      true                       // Optional: Boolean indicating if the note is active
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Notes matching the search criteria were successfully returned. |
  | 400  | Bad Request  | Invalid input data in the search criteria. |
  | 404  | Not Found    | No notes found matching the criteria, such as a specific note ID. |

### 5. Add Contributor to Note

- **Description**: This endpoint allows adding a contributor to an existing note. Only the note's author or the contributor themselves can perform this action, and the member must exist in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example**: The request body must contain the member ID to add.
  ```jsonc
  {
    "member_id":  2                           // Required: Positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created      | Contributor was successfully added to the note. |
  | 400  | Bad Request  | Invalid input, such as the member already being a contributor or invalid ID. |
  | 403  | Forbidden    | User is not authorized to add contributors. |
  | 404  | Not Found    | Note or member does not exist. |

### 6. Delete Contributor from Note

- **Description**: This endpoint is used to remove a contributor from an existing note. Only the note's author or the contributor themselves can perform this action, and the member must be a current contributor.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the note ID and member ID are provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content   | Contributor was successfully removed from the note. |
  | 400  | Bad Request  | Invalid input, such as the member not being a contributor. |
  | 403  | Forbidden    | User is not authorized to remove contributors. |
  | 404  | Not Found    | Note or member does not exist. |

## Error Handling

When using the Notes endpoints, common errors may occur due to authentication issues, invalid input, or resource conflicts. Here are some frequent error codes and troubleshooting steps:

- **400 Bad Request**: This typically indicates invalid data in the request, such as non-existent IDs for contributors or tags. To troubleshoot, verify that all IDs are correct and exist in the system, and ensure the request body adheres to the schema constraints.
  
- **403 Forbidden**: This error means the user lacks permission, often because they are not the note's author or the action is restricted. Check that the user is logged in with the correct household selected and has the appropriate role for the note.

- **404 Not Found**: This occurs when a resource, such as a note or member, does not exist or is not accessible in the user's household. Confirm that the IDs in the request are valid and that the resource belongs to the current household.

Always review the error response details for specific messages that can guide further debugging. If issues persist, ensure the API request is formed correctly and consult the authentication setup in the Security Guide.

## Tips and Tricks

To make the most of the Notes endpoints, consider the following best practices:

- Use the search endpoint with specific filters to efficiently retrieve notes, such as by title or author, to avoid fetching unnecessary data.
- When creating or updating notes, leverage optional fields like contributors and tags to enhance collaboration, but ensure IDs are validated beforehand to prevent errors.
- For partial updates, only include the fields that need to change in the request body to minimize data transfer and reduce the risk of accidental overwrites.
- Handle household context carefully; always ensure a household is selected before making requests, as all operations are household-specific.
- Test requests with an empty search body to retrieve all notes in a household for bulk operations or initial data exploration.