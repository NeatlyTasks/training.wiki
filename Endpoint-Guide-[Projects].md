## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Project](#1-create-project)
  - [2. Update Project](#2-update-project)
  - [3. Delete Project](#3-delete-project)
  - [4. Search Projects](#4-search-projects)
  - [5. Add Participant to Project](#5-add-participant-to-project)
  - [6. Remove Participant from Project](#6-remove-participant-from-project)
  - [7. Add List to Project](#7-add-list-to-project)
  - [8. Remove List from Project](#8-remove-list-from-project)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Projects endpoint allows users to manage projects within the Neatly backend API. Projects are used to organize collaborative tasks, events, and resources within a household, providing a structured way to track progress, assign participants, and associate related items like lists and tags. This helps users coordinate activities efficiently and maintain clear oversight of shared responsibilities.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Project

- **Description**: This endpoint is used to create a new project within the user's selected household. It supports adding initial details, participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /projects
  ```
- **Request body example**: The request body must be in JSON format. All attributes are based on the API schema.
  ```jsonc
  {
    "title":        "New Project",          // Required string, minimum length 1
    "description":  "Project description",  // Optional string
    "start_date":   "2023-10-01T00:00:00",  // Optional date-time string in ISO 8601 format
    "end_date":     "2023-12-31T23:59:59",  // Optional date-time string in ISO 8601 format
    "participants": [1, 2],                 // Optional array of integers representing member IDs
    "lists":        [101, 102],             // Optional array of integers representing list IDs
    "tags":         [201, 202]              // Optional array of integers representing tag IDs
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Project successfully created.        |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Resource not found, such as invalid participant, list, or tag IDs. |

### 2. Update Project

- **Description**: This endpoint allows updating an existing project's details. Only the provided fields are modified, supporting partial updates. It can change attributes like title, description, dates, participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request body example**: The request body is optional but must be in JSON format if provided. All attributes are optional for partial updates.
  ```jsonc
  {
    "title":        "Updated Title",        // Optional string, minimum length 1 if provided
    "description":  "Updated description",  // Optional string
    "start_date":   "2023-11-01T00:00:00",  // Optional date-time string in ISO 8601 format
    "end_date":     "2024-01-31T23:59:59",  // Optional date-time string in ISO 8601 format
    "active":       true,                   // Optional boolean indicating project status
    "participants": [3, 4],                 // Optional array of integers representing member IDs
    "lists":        [103, 104],             // Optional array of integers representing list IDs
    "tags":         [203, 204]              // Optional array of integers representing tag IDs
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Project successfully updated.        |
  | 400  | Bad Request   | Invalid input data, such as invalid IDs. |
  | 403  | Forbidden     | User is not authorized to update the project. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 3. Delete Project

- **Description**: This endpoint permanently deletes an existing project from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /projects/{project_id}
  ```
- **Request body example**: No request body is required, as all necessary information is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Project successfully deleted.        |
  | 403  | Forbidden     | User is not authorized to delete the project. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 4. Search Projects

- **Description**: This endpoint searches for projects within the user's household based on specified criteria. If no criteria are provided, it returns all projects in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /projects/search/
  ```
- **Request body example**: The request body is optional but must be in JSON format if provided. All attributes are optional.
  ```jsonc
  {
    "id":             1,                    // Optional integer representing project ID
    "title":          "Search Title",       // Optional string for title match
    "description":    "Search description", // Optional string for description match
    "start_date":     "2023-10-01T00:00:00",// Optional date-time string in ISO 8601 format for start date filter
    "end_date":       "2023-12-31T23:59:59",// Optional date-time string in ISO 8601 format for end date filter
    "active":         true,                 // Optional boolean for active status filter
    "author_id":      5,                    // Optional integer representing author member ID
    "participant_id": 6,                    // Optional integer representing participant member ID
    "list_id":        105,                  // Optional integer representing associated list ID
    "tag_id":         205                   // Optional integer representing associated tag ID
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid input data in the search criteria. |
  | 404  | Not Found     | Specific project ID not found if provided. |

### 5. Add Participant to Project

- **Description**: This endpoint adds a member as a participant to an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /projects/{project_id}/participants/
  ```
- **Request body example**: The request body must be in JSON format and contains the member ID to add.
  ```jsonc
  {
    "member_id": 7                          // Required integer representing the member ID to add
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Participant successfully added to the project. |
  | 400  | Bad Request   | Member is already a participant or invalid input. |
  | 404  | Not Found     | Project or member does not exist.    |

### 6. Remove Participant from Project

- **Description**: This endpoint removes a participant from an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}
  ```
- **Request body example**: No request body is required, as the participant ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Participant successfully removed from the project. |
  | 400  | Bad Request   | Member is not a participant or invalid input. |
  | 404  | Not Found     | Project or member does not exist.    |

### 7. Add List to Project

- **Description**: This endpoint associates an existing list with a project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /projects/{project_id}/lists/
  ```
- **Request body example**: The request body must be in JSON format and contains the list ID to add.
  ```jsonc
  {
    "list_id": 106                         // Required integer representing the list ID to add
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | List successfully added to the project. |
  | 400  | Bad Request   | List is already associated or invalid input. |
  | 404  | Not Found     | Project or list does not exist.      |

### 8. Remove List from Project

- **Description**: This endpoint disassociates a list from an existing project within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}
  ```
- **Request body example**: No request body is required, as the list ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | List successfully removed from the project. |
  | 400  | Bad Request   | List is not associated or invalid input. |
  | 404  | Not Found     | Project or list does not exist.      |

## Error Handling

Common errors when using the Projects endpoints include authentication issues, invalid input, and resource not found scenarios. For authentication-related errors (e.g., 403 Forbidden), ensure you are logged in and have a household selected, as detailed in the [Security Guide](Endpoint-Guide-[Security]). For invalid input errors (e.g., 400 Bad Request), verify that all provided IDs exist in the system and that required fields are included with correct formats, such as using ISO 8601 for date-time strings. If a resource is not found (e.g., 404 Not Found), confirm the ID is correct and belongs to your household. Troubleshooting steps include checking API responses for detailed error messages, validating data before sending requests, and ensuring proper authentication tokens are used.

## Tips and Tricks

- Use the search endpoint effectively by providing specific filters to narrow results, reducing unnecessary data transfer.
- When working with dates, use standard ISO 8601 formats (e.g., "2023-10-01T00:00:00") to avoid parsing issues.
- For endpoints involving IDs (e.g., participants or lists), first retrieve valid IDs using related endpoints or searches to prevent common errors.
- Consider using partial updates for efficiency, as the update endpoint allows modifying only necessary fields.
- Always handle potential errors gracefully in your application, such as displaying user-friendly messages based on HTTP status codes.