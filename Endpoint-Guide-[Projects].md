## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Project](#1-create-a-project)
  - [2. Update a Project](#2-update-a-project)
  - [3. Delete a Project](#3-delete-a-project)
  - [4. Search for Projects](#4-search-for-projects)
  - [5. Add a Participant to a Project](#5-add-a-participant-to-a-project)
  - [6. Remove a Participant from a Project](#6-remove-a-participant-from-a-project)
  - [7. Add a List to a Project](#7-add-a-list-to-a-project)
  - [8. Remove a List from a Project](#8-remove-a-list-from-a-project)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
Based on the analysis of the provided commit history for the Projects API, only one relevant commit was found in the last 3 commits. The schema file had no changes. Changes are summarized in reverse chronological order.

- **July 11, 2025**
  - Updated documentation for the create project endpoint to improve clarity and remove minor formatting issues.

## Overview
The Projects endpoint enables users to manage projects within their households, facilitating organization, collaboration, and tracking. It supports creating, updating, deleting, and searching projects, as well as handling relationships with participants and lists. This helps users coordinate tasks efficiently in shared environments.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Project
- **Description**: This endpoint allows users to create a new project within their household, specifying details like title, description, dates, and optional associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects
  ```
- **Request Body Example** (JSON format, required for this endpoint):
  ```jsonc
  {
    "title":        "New Project",          // Required string, minimum length 1
    "description":  "Optional description", // Optional string
    "start_date":   "2023-01-01T00:00:00",  // Optional datetime in ISO 8601 format
    "end_date":     "2023-12-31T23:59:59",  // Optional datetime in ISO 8601 format
    "participants": [1, 2],                 // Optional list of positive integers (member IDs)
    "lists":        [3, 4],                 // Optional list of positive integers (list IDs)
    "tags":         [5, 6]                  // Optional list of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Project was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as non-existent IDs. |
  | 403  | Forbidden     | User lacks permission to perform the action. |
  | 404  | Not Found     | Resource not found, e.g., invalid household. |

### 2. Update a Project
- **Description**: This endpoint enables users to update an existing project's details, allowing partial changes to fields like title, description, dates, and associations with participants, lists, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /projects/{project_id}
  ```
- **Request Body Example** (JSON format, optional fields can be omitted for partial updates):
  ```jsonc
  {
    "title":        "Updated Title",        // Optional string, minimum length 1 if provided
    "description":  "Updated description",  // Optional string
    "start_date":   "2024-01-01T00:00:00",  // Optional datetime in ISO 8601 format
    "end_date":     "2024-12-31T23:59:59",  // Optional datetime in ISO 8601 format
    "active":       true,                   // Optional boolean
    "participants": [1, 3],                 // Optional list of positive integers (member IDs)
    "lists":        [4, 5],                 // Optional list of positive integers (list IDs)
    "tags":         [6, 7]                  // Optional list of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Project was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as non-existent IDs. |
  | 403  | Forbidden     | User is not authorized to update the project. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 3. Delete a Project
- **Description**: This endpoint allows users to permanently delete a project from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Project was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the project. |
  | 404  | Not Found     | Project does not exist or is not in the user's household. |

### 4. Search for Projects
- **Description**: This endpoint allows users to search for projects within their household based on various criteria, such as ID, title, or associated entities. If no criteria are provided, it returns all projects in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/search
  ```
- **Request Body Example** (JSON format, all fields are optional):
  ```jsonc
  {
    "id":             1,                    // Optional positive integer for specific project ID
    "title":          "Project Title",      // Optional string, minimum length 1
    "description":    "Search description", // Optional string
    "start_date":     "2023-01-01T00:00:00",// Optional datetime in ISO 8601 format (filters projects starting on or after this date)
    "end_date":       "2023-12-31T23:59:59",// Optional datetime in ISO 8601 format (filters projects ending on or before this date)
    "active":         true,                 // Optional boolean
    "author_id":      2,                    // Optional positive integer (author member ID)
    "participant_id": 3,                    // Optional positive integer (participant member ID)
    "list_id":        4,                    // Optional positive integer (associated list ID)
    "tag_id":         5                     // Optional positive integer (associated tag ID)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of projects matching the search criteria. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | Specific project ID not found. |

### 5. Add a Participant to a Project
- **Description**: This endpoint allows users to add a member as a participant to an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/participants
  ```
- **Request Body Example** (JSON format, required for this endpoint):
  ```jsonc
  {
    "member_id": 1 // Required positive integer (member ID to add as participant)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Participant was successfully added. |
  | 400  | Bad Request   | Member is already a participant or invalid input. |
  | 404  | Not Found     | Project or member does not exist. |

### 6. Remove a Participant from a Project
- **Description**: This endpoint allows users to remove a participant from an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/participants/{participant_id}
  ```
- **Request Body**: No request body is needed, as participant ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Participant was successfully removed. |
  | 400  | Bad Request   | Member is not a participant or invalid input. |
  | 404  | Not Found     | Project or member does not exist. |

### 7. Add a List to a Project
- **Description**: This endpoint allows users to associate an existing list with a project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /projects/{project_id}/lists
  ```
- **Request Body Example** (JSON format, required for this endpoint):
  ```jsonc
  {
    "list_id": 1 // Required positive integer (list ID to associate with the project)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully added to the project. |
  | 400  | Bad Request   | List is already associated or invalid input. |
  | 404  | Not Found     | Project or list does not exist. |

### 8. Remove a List from a Project
- **Description**: This endpoint allows users to disassociate a list from an existing project within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /projects/{project_id}/lists/{list_id}
  ```
- **Request Body**: No request body is needed, as list ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully removed from the project. |
  | 400  | Bad Request   | List is not associated or invalid input. |
  | 404  | Not Found     | Project or list does not exist. |

## Error Handling
Common errors when using the Projects endpoints include:
- **404 Not Found**: Occurs when a specified project, member, list, or tag does not exist. Troubleshooting: Verify the IDs are correct and belong to the user's household by checking through search endpoints or user interfaces.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the project author. Troubleshooting: Ensure the user is authenticated and has the correct role or ownership.
- **400 Bad Request**: Arises from invalid input, like non-existent IDs or duplicate associations. Troubleshooting: Validate all provided IDs and data types before sending requests, and use the search endpoint to confirm entity existence.
- **General Network Errors**: May occur due to authentication issues or server connectivity. Troubleshooting: Confirm authentication is set up correctly and check for any household selection requirements.

## Tips and Tricks
- When creating or updating projects, provide only the necessary fields to keep requests efficient, as most fields are optional.
- Use the search endpoint to verify the existence of projects or related entities before performing actions like updates or deletions.
- For managing participants and lists, handle IDs carefully to avoid errors; consider fetching available IDs via search or list endpoints first.
- If encountering frequent 400 errors, implement client-side validation to check for required fields and data formats.
- To optimize performance, limit the use of broad searches without filters, especially in large households.