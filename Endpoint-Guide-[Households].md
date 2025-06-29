## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Join Household](#7-join-household)
  - [8. Add Member to Household](#8-add-member-to-household)
  - [9. Leave Household](#9-leave-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage groups for shared activities, such as families or teams. It provides features for creating, updating, and managing household memberships, enabling secure collaboration. Benefits include streamlined organization of members and shared resources. For authentication, refer to the authentication guide to ensure you are properly logged in.

## Endpoints
This section details the available endpoints for interacting with households.

### 1. Create Household
- **HTTP Method and Path**:
  ```
  POST /households
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Creates a new household with a unique name. The current user is automatically added as a member.
- **Request Body Example** (JSON):
  ```jsonc
  {  // Example request body for creating a household
    "name": "My Household"  // Required; a unique string for the household name
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Household successfully created.      |
  | 400  | Bad Request   | Household name already exists.       |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not authorized.              |

### 2. Update Household
- **HTTP Method and Path**:
  ```
  PUT /households
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Updates an existing household's name or active status, if the user is a member.
- **Request Body Example** (JSON):
  ```jsonc
  {  // Example request body for updating a household
    "name": "Updated Household Name",  // Optional; a unique string for the new household name
    "active": true  // Optional; a boolean to set the household's active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household successfully updated.      |
  | 400  | Bad Request   | New name is already taken.           |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 3. Upload Household Image
- **HTTP Method and Path**:
  ```
  POST /households/image/
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Uploads or updates an image for the household, if the user is a member.
- **Request Body Example** (JSON): No request body is needed; use multipart/form-data to upload the file.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully uploaded.         |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 4. Delete Household Image
- **HTTP Method and Path**:
  ```
  DELETE /households/image/
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Deletes the image associated with the household, if the user is a member.
- **Request Body Example** (JSON): No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully deleted.          |
  | 400  | Bad Request   | No image exists for the household.   |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 5. Delete Household
- **HTTP Method and Path**:
  ```
  DELETE /households/{household_id}
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Deletes a household entirely, if the user is a member.
- **Request Body Example** (JSON): No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Household successfully deleted.      |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 6. Search Households
- **HTTP Method and Path**:
  ```
  POST /households/search/
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Searches for households where the user is a member, using optional filters like ID, name, or active status.
- **Request Body Example** (JSON):
  ```jsonc
  {  // Example request body for searching households
    "id": 123,  // Optional; a positive integer for the household ID
    "name": "Search Name",  // Optional; a string for the household name
    "active": true  // Optional; a boolean for the active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of matching households returned. |
  | 404  | Not Found     | Specified household ID not found.    |
  | 401  | Unauthorized  | Authentication failed.               |

### 7. Join Household
- **HTTP Method and Path**:
  ```
  POST /households/join/{household_id}
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Allows a user to join a specified household.
- **Request Body Example** (JSON): No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | User successfully joined the household. |
  | 400  | Bad Request   | User is already in the household.    |
  | 404  | Not Found     | Household not found.                 |
  | 401  | Unauthorized  | Authentication failed.               |

### 8. Add Member to Household
- **HTTP Method and Path**:
  ```
  POST /households/members/
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Adds a member (by ID) to the household, or the current user if no ID is provided.
- **Request Body Example** (JSON):
  ```jsonc
  {  // Example request body for adding a member
    "member_id": 456  // Optional; a positive integer for the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member successfully added.           |
  | 400  | Bad Request   | Member is already in the household.  |
  | 404  | Not Found     | Household or member not found.       |
  | 403  | Forbidden     | User is not authorized.              |

### 9. Leave Household
- **HTTP Method and Path**:
  ```
  DELETE /households/members/me
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes the current user from the household.
- **Request Body Example** (JSON): No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | User successfully removed.           |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household or member not found.       |

### 10. Remove Member from Household
- **HTTP Method and Path**:
  ```
  DELETE /households/members/{member_id}
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes a specified member from the household, if the user is authorized.
- **Request Body Example** (JSON): No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member successfully removed.         |
  | 400  | Bad Request   | Member is not in the household.      |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household or member not found.       |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized), which occur if the user is not logged in; authorization issues (e.g., 403 Forbidden), which happen if the user lacks access to the household; and resource not found errors (e.g., 404 Not Found), which indicate that the specified household or member does not exist. For bad requests (e.g., 400 Bad Request), check that your input data meets the requirements, such as unique names or valid IDs. To troubleshoot, verify your authentication status first, ensure all required fields are provided in requests, and review response details for specific error messages.

## Tips and Tricks
- Always test endpoints in a development environment before production to avoid unintended changes.
- Use unique and descriptive names for households to prevent conflicts.
- When searching or joining households, provide filters incrementally to narrow results efficiently.
- Handle responses gracefully in your application, checking status codes before processing data.
- For endpoints requiring a household selection, ensure the user has one associated to avoid authorization errors.