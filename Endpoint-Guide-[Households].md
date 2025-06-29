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
The Households endpoint allows users to manage household-related data in the Neatly backend API. This includes creating, updating, and deleting households, as well as managing members and images. Using this endpoint helps organize shared resources efficiently, ensuring that only authorized users can perform actions. For authentication, users must be logged in as described in the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint is designed for specific operations, with requirements for authentication, request methods, and data formats.

### 1. Create Household
- **Description**: This endpoint creates a new household, automatically adding the authenticated user as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**:
  ```jsonc
  {  // Example of the request body
    "name": "Family Home"  // Required: A string with at least 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Household successfully created.      |
  | 400  | Bad Request   | Household name already exists.       |
  | 401  | Unauthorized  | User is not authenticated.           |

### 2. Update Household
- **Description**: This endpoint updates an existing household's details, such as its name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**:
  ```jsonc
  {  // Example of the request body
    "name":   "Updated Home",  // Optional: A string with at least 1 character
    "active": true             // Optional: A boolean value
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household successfully updated.      |
  | 400  | Bad Request   | New household name already exists.   |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household not found.                 |

### 3. Upload Household Image
- **Description**: This endpoint uploads or updates an image for a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image/
  ```
- **Request Body Example**:
  Note: This endpoint uses multipart/form-data for file uploads. The example below represents the schema structure.
  ```jsonc
  {  // Example of the request body
    "file": "path/to/image.jpg"  // Required: The image file to upload
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully uploaded.         |
  | 400  | Bad Request   | Invalid file provided.               |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household not found.                 |

### 4. Delete Household Image
- **Description**: This endpoint deletes the image associated with a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image/
  ```
- **Request Body Example**: No request body is needed, as this endpoint operates on the authenticated user's selected household.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully deleted.          |
  | 400  | Bad Request   | No image exists for the household.   |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household not found.                 |

### 5. Delete Household
- **Description**: This endpoint deletes an existing household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Household successfully deleted.      |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household not found.                 |

### 6. Search Households
- **Description**: This endpoint searches for households that the user is a member of, using optional filters.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search/
  ```
- **Request Body Example**:
  ```jsonc
  {  // Example of the request body
    "id":     123,               // Optional: A positive integer
    "name":   "Home Search",     // Optional: A string with at least 1 character
    "active": true               // Optional: A boolean value
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of matching households.         |
  | 404  | Not Found     | No households match the search.      |
  | 401  | Unauthorized  | User is not authenticated.           |

### 7. Join Household
- **Description**: This endpoint allows a user to join a specified household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | User successfully joined.            |
  | 400  | Bad Request   | User is already in the household.    |
  | 404  | Not Found     | Household not found.                 |

### 8. Add Member to Household
- **Description**: This endpoint adds a member to a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/
  ```
- **Request Body Example**:
  ```jsonc
  {  // Example of the request body
    "member_id": 456  // Optional: A positive integer; if omitted, uses the current user
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member successfully added.           |
  | 400  | Bad Request   | Member is already in the household.  |
  | 404  | Not Found     | Member or household not found.       |

### 9. Leave Household
- **Description**: This endpoint allows a user to remove themselves from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed, as it applies to the authenticated user.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | User successfully left.              |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household not found.                 |

### 10. Remove Member from Household
- **Description**: This endpoint removes a specified member from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member successfully removed.         |
  | 400  | Bad Request   | Member is not in the household.      |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Member or household not found.       |

## Error Handling
Common errors when using the Households endpoints include authentication failures, such as receiving a 401 Unauthorized if not logged in, or a 403 Forbidden if lacking proper access. For 404 Not Found errors, verify that the household or member ID exists and that you are a member of the relevant household. To troubleshoot, check your request details for accuracy, ensure all required fields are provided, and confirm your authentication status. If issues persist, review the response descriptions for specific details and retry with corrected inputs.

## Tips and Tricks
- Always include required fields in request bodies to avoid 400 Bad Request errors.
- Use optional filters in search operations to narrow results efficiently.
- Test endpoints with simple data first to understand responses before complex operations.
- Ensure that household IDs are correctly referenced in paths to prevent not found errors.
- Regularly verify your authentication to maintain seamless interactions across endpoints.