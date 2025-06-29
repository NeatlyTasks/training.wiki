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
The Notes endpoint enables users to manage notes within their household in the Neatly system. Notes support collaboration through features like contributors and tags, helping to organize information, track updates, and facilitate shared access. This promotes efficient household management and teamwork.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with notes. Each endpoint requires proper authentication to ensure data security and relevance.

### 1. Create a Note
- **Description**: This endpoint allows users to create a new note associated with their household. The note can include details like title, content, and optional metadata such as contributors and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes
  ```
- **Request Body Example**: A JSON object based on the note creation schema. All possible attributes are shown below with example values and constraints.
  ```jsonc
  {
    "title":        "Meeting Notes",       // Required: string, minimum length 1
    "visibility":   "PUBLIC",              // Optional: default is PUBLIC, must be one of the defined visibility options (e.g., PUBLIC, PRIVATE)
    "description":  "Notes from the team meeting", // Optional: string
    "content":      "Detailed content here",       // Optional: string
    "project_id":   123,                       // Optional: positive integer representing a project ID
    "contributors": [1, 2, 3],                 // Optional: list of positive integers representing member IDs
    "tags":         [101, 102]                 // Optional: list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Note was successfully created. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |

### 2. Update a Note
- **Description**: This endpoint allows users to update an existing note. Only the provided fields are modified, supporting partial updates. It includes validation for any changes to contributors or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /notes/{note_id}
  ```
- **Request Body Example**: A JSON object based on the note update schema. All fields are optional, allowing for selective updates.
  ```jsonc
  {
    "title":        "Updated Title",       // Optional: string, minimum length 1
    "visibility":   "PRIVATE",             // Optional: must be one of the defined visibility options (e.g., PUBLIC, PRIVATE)
    "description":  "Updated description", // Optional: string
    "content":      "Updated content",     // Optional: string
    "project_id":   456,                   // Optional: positive integer representing a project ID
    "contributors": [2, 3],                // Optional: list of positive integers representing member IDs
    "tags":         [102, 103]             // Optional: list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Note was successfully updated. |
  | 400  | Bad Request   | Invalid data provided, such as non-existent contributor or tag IDs. |
  | 403  | Forbidden     | User is not authorized to update the note. |
  | 404  | Not Found     | The specified note does not exist. |

### 3. Delete a Note
- **Description**: This endpoint allows users to delete an existing note from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the note ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Note was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the note. |
  | 404  | Not Found     | The specified note does not exist. |

### 4. Search Notes
- **Description**: This endpoint allows users to search for notes within their household based on various filters. If no filters are provided, it returns all notes in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/search/
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional and can be used to filter results.
  ```jsonc
  {
    "id":         123,         // Optional: positive integer, if provided, returns a single note if found
    "title":      "Meeting",   // Optional: string to filter notes by title
    "visibility": "PUBLIC",    // Optional: must be one of the defined visibility options (e.g., PUBLIC, PRIVATE)
    "project_id": 456,         // Optional: positive integer to filter by project ID
    "author_id":  789,         // Optional: positive integer to filter by author ID
    "active":     true         // Optional: boolean to filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name | Description |
  |------|------|-------------|
  | 200  | OK   | List of notes matching the search criteria. |
  | 404  | Not Found | If a specific note ID is provided and not found. |

### 5. Add Contributor to Note
- **Description**: This endpoint allows users to add a contributor to an existing note. The contributor must be a valid member within the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /notes/{note_id}/contributors/
  ```
- **Request Body Example**: A JSON object specifying the member to add.
  ```jsonc
  {
    "member_id": 2  // Required: positive integer representing the member ID to add as a contributor
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Contributor was successfully added to the note. |
  | 400  | Bad Request   | The member is already a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to add contributors to this note. |
  | 404  | Not Found     | The specified note or member does not exist. |

### 6. Remove Contributor from Note
- **Description**: This endpoint allows users to remove a contributor from an existing note.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /notes/{note_id}/contributors/{member_id}
  ```
- **Request Body**: No request body is needed, as the note ID and member ID are provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Contributor was successfully removed from the note. |
  | 400  | Bad Request   | The member is not a contributor or invalid data provided. |
  | 403  | Forbidden     | User is not authorized to remove contributors from this note. |
  | 404  | Not Found     | The specified note or member does not exist. |

## Error Handling
When using the Notes endpoints, common errors may occur due to invalid input, permission issues, or missing resources. Here are some frequent HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This error typically arises from invalid data, such as non-existent IDs for contributors, tags, or other references. To troubleshoot, verify that all IDs are correct and exist in the system, and ensure data formats match the required constraints (e.g., positive integers, minimum string lengths).
  
- **403 Forbidden**: Indicates that the user lacks permission to perform the action, often because they are not the note's author or the relevant contributor. Check user roles and ensure the user is authorized for the operation.

- **404 Not Found**: Occurs when the specified resource, such as a note or member, does not exist. Confirm that the IDs used in the request are accurate and that the resource belongs to the user's household.

- **Authentication Errors**: If authentication fails, refer to the [Security Guide](Endpoint-Guide-[Security]) for details on login and household selection. Common issues include expired sessions or incorrect credentials.

Always review the response details for specific error messages, which can provide additional context for debugging.

## Tips and Tricks
To make the most of the Notes endpoints, consider the following best practices:

- Use the search endpoint with an empty request body to retrieve all notes in the household, which is useful for initial data retrieval or backups.
  
- When updating notes, provide only the fields that need to change to avoid accidentally overwriting other data. This leverages the partial update feature for efficiency.

- Incorporate tags and contributors strategically to enhance collaboration; for example, assign relevant tags for easy searching and add contributors to share responsibilities.

- Handle API responses gracefully in your application by checking HTTP status codes and error details, ensuring a robust user experience.

- For bulk operations or complex queries, start with the search endpoint to filter notes before performing actions like updates or deletions.